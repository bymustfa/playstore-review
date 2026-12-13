# Google Play checks

Each check has an id, what it requires, how to verify it in the project, and the fix. Severity:

- **Blocker**: Play rejects the upload or the review, or removes the app.
- **High**: a common rejection or policy-strike cause; fix before submitting.
- **Advisory**: not a rejection cause on its own, but expected for a release build.

Dates and levels were current when this file was last updated (see the README). Play moves these every year:
when a check names a date or level, confirm it on the linked official page before calling it a blocker.

---

## PLAY-TARGET-API: target API level (Blocker)

- **Requires:** new apps and updates must target a recent API level. The level rises every year, with the
  deadline usually on 31 August and an extension available on request until 1 November. Wear OS, Android TV
  and Android Automotive OS apps may lag one level behind.
- **Verify:** read `targetSdk` (or `targetSdkVersion`) in the app module, the version catalog, or the framework's
  config (Flutter `flutter.targetSdkVersion`, React Native `rootProject.ext.targetSdkVersion`). Compare it with
  the level on the official page.
- **Fix:** raise `targetSdk` and `compileSdk`, then go through the behavior changes of every level skipped
  (edge-to-edge from API 35, foreground service types from 34, notification permission from 33, and so on).
- **Source:** https://support.google.com/googleplay/android-developer/answer/11926878

## PLAY-AAB: Android App Bundle and Play App Signing (Blocker for new apps)

- **Requires:** new apps publish as `.aab` with Play App Signing.
- **Verify:** look for `bundleRelease` in CI scripts or fastlane (`gradle(task: "bundle")`). An `assembleRelease`-only
  pipeline for a new app is a finding.
- **Fix:** build with `bundleRelease`; enroll in Play App Signing when creating the app.

## PLAY-16KB: 16 KB memory page size (Blocker when native code ships)

- **Requires:** new apps and updates that target Android 15 (API 35) or higher and ship native code must
  support 16 KB page sizes (Play requirement since 1 November 2025).
- **Verify:** look for `.so` files, `jniLibs/`, `externalNativeBuild`, and dependencies that ship native
  libraries (game engines, ML runtimes, media, database and crypto libraries, React Native / Flutter engines).
  No native code: N/A. With native code: check that the NDK is r28 or newer (16 KB aligned by default) or that
  older builds pass `-Wl,-z,max-page-size=16384`; check AGP 8.5.1 or newer for uncompressed-library alignment;
  check that each third-party native library is on a 16 KB compatible version (its changelog).
- **Fix:** update the NDK, AGP and the native dependencies; confirm with the APK Analyzer or the
  `check_elf_alignment.sh` script from the Android docs on a built artifact.
- **Source:** https://developer.android.com/guide/practices/page-sizes

## PLAY-BILLING-VERSION: Play Billing Library version (Blocker when the app sells digital goods)

- **Requires:** apps that sell digital goods use Google Play Billing, on a Billing Library version that is not
  past its deprecation date. Each major version is supported for about two years; after that, new apps and
  updates are rejected. As of the 2026 cycle, version 8 or newer is required for new apps and updates.
- **Verify:** find the version of `com.android.billingclient:billing` directly, or the version the wrapper SDK
  bundles (check the wrapper's release notes). No digital goods: N/A.
- **Fix:** upgrade the library or the wrapper; re-test purchase, restore and pending-purchase flows.
- **Source:** https://developer.android.com/google/play/billing/deprecation-faq

## PLAY-PAYMENTS: digital goods go through Play Billing (Blocker)

- **Requires:** in-app digital goods and subscriptions are sold through Google Play Billing, except where an
  approved alternative billing or external-offers program applies to the user's region and the developer
  enrolled in it.
- **Verify:** search for card forms, Stripe / PayPal / Braintree SDKs, and links to a web checkout from inside
  the app. Physical goods and services consumed outside the app are allowed to use other payment methods.
- **Fix:** move digital purchases to Play Billing, or document the program enrollment.
- **Source:** https://support.google.com/googleplay/android-developer/answer/9858738

## PLAY-SUBSCRIPTION-UI: subscription disclosure (High)

- **Requires:** the paywall shows the price and billing period clearly, the free-trial terms if there is one,
  that the subscription renews automatically, and how to cancel. Users can manage or cancel from the app or
  from a clear link to the Play subscription center.
- **Verify:** read the paywall screen. Prices must come from the Billing Library (`ProductDetails`), not
  hard-coded strings. A "free trial" label must match an offer configured in Play.
- **Fix:** show the store price and terms; add a "Manage subscription" link
  (`https://play.google.com/store/account/subscriptions?sku=…&package=…`).
- **Source:** https://support.google.com/googleplay/android-developer/answer/140504

## PLAY-PRIVACY-POLICY: privacy policy (Blocker)

- **Requires:** every app has a privacy policy URL in the store listing and, when it handles personal or
  sensitive data, a way to reach the policy inside the app.
- **Verify:** search the sources and string resources for `privacy` URLs and for a settings or about screen that
  opens one. A pattern scanner that only looks for a literal like `privacyPolicy` misses keys such as
  `legal_url_privacy`: search widely before calling it missing.
- **Fix:** add the link in-app; set the URL in Play Console (Policy → App content → Privacy policy).

## PLAY-DATA-SAFETY: Data Safety form matches the code (High, Manual)

- **Requires:** the Data Safety form declares every data type the app and its SDKs collect or share, why, and
  whether it is encrypted in transit and deletable.
- **Verify:** list every SDK that collects data (analytics, crash reporting, ads, attribution, AI or image
  services, auth, push) and every place the app sends user data off the device. Produce a table: data type,
  collected / shared, SDK or endpoint, purpose. The form itself is in the Play Console, so the comparison is a
  manual item; the table is what the user needs to do it.
- **Fix:** update the form; remove SDKs that collect more than declared.
- **Source:** https://support.google.com/googleplay/android-developer/answer/10787469

## PLAY-ACCOUNT-DELETION: account deletion (Blocker when accounts exist)

- **Requires:** an app that lets users create an account lets them request deletion of the account and its data
  from inside the app, and also from a web link given in the Data Safety form (usable without reinstalling).
- **Verify:** find sign-up flows; then find a delete-account path in settings and the call it makes. Signing
  out is not deletion. No accounts: N/A.
- **Fix:** add an in-app delete flow and a web deletion page.
- **Source:** https://support.google.com/googleplay/android-developer/answer/13327111

## PLAY-SENSITIVE-PERMISSIONS: restricted permissions (Blocker if undeclared)

- **Requires:** these permissions need a Play Console declaration and a core-feature reason, or must not be
  used at all:
  - `READ_SMS`, `RECEIVE_SMS`, `SEND_SMS`, `READ_CALL_LOG`, `WRITE_CALL_LOG`, `PROCESS_OUTGOING_CALLS`
    (default SMS / phone handler only);
  - `ACCESS_BACKGROUND_LOCATION`;
  - `MANAGE_EXTERNAL_STORAGE` (All files access);
  - `QUERY_ALL_PACKAGES`;
  - `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` (only when broad photo access is core; otherwise use the Photo
    Picker);
  - `USE_EXACT_ALARM` (alarm and calendar apps only) and `SCHEDULE_EXACT_ALARM`;
  - `REQUEST_INSTALL_PACKAGES`;
  - `BIND_ACCESSIBILITY_SERVICE` (AccessibilityService API);
  - `USE_FULL_SCREEN_INTENT` (calling and alarm apps only, from target API 34);
  - `BIND_VPN_SERVICE` (VpnService).
- **Verify:** list every `uses-permission` across source sets and the ones SDKs add. For each listed above,
  find the feature that needs it. One added by an SDK but never used: remove it with
  `tools:node="remove"`.
- **Fix:** remove it, switch to the narrower API (Photo Picker, `ACTION_OPEN_DOCUMENT`, package visibility
  `<queries>`), or prepare the declaration and a demo video.
- **Source:** https://support.google.com/googleplay/android-developer/answer/9888170

## PLAY-RUNTIME-PERMISSIONS: runtime permission handling (High)

- **Requires:** dangerous permissions are requested in context, with a reason, and the app still works (or
  explains) when the user denies them.
- **Verify:** for camera, location, microphone, contacts, notifications (`POST_NOTIFICATIONS`, target 33+),
  find the request call and the denied branch. Do not judge by function names alone; read the screen.
- **Fix:** add a rationale and a denied state that does not dead-end the user.

## PLAY-FGS: foreground services (Blocker from target API 34)

- **Requires:** each foreground service declares `android:foregroundServiceType`, holds the matching
  `FOREGROUND_SERVICE_<TYPE>` permission, and is declared in the Play Console (Policy → App content →
  Foreground service permissions) with a description and a video for each type.
- **Verify:** list `<service>` entries and `startForeground(` calls, including those from SDKs (media playback,
  location tracking, uploads). Check that the type matches what the service really does; `dataSync` and
  `specialUse` get extra scrutiny. Work that can be deferred belongs in WorkManager, not a foreground service.
- **Fix:** add the type and permission, move deferrable work to WorkManager, and prepare the console
  declaration.
- **Source:** https://support.google.com/googleplay/android-developer/answer/13392821

## PLAY-R8: release build shrinking (Advisory)

- **Requires:** nothing by policy, but a release build without R8 ships larger, easier to reverse-engineer
  code, and crash reports need the mapping file.
- **Verify:** `isMinifyEnabled = true` (and usually `isShrinkResources = true`) in `buildTypes.release`, with
  keep rules for reflection-based libraries.
- **Fix:** enable R8, add the keep rules, test the release build, and upload `mapping.txt` (AGP does this with
  the bundle).

## PLAY-DEBUG-LEAKS: debug code in release (High)

- **Requires:** release builds do not ship test endpoints, mock purchases, debug menus, or
  `android:debuggable="true"`.
- **Verify:** search for mock or fake billing, stub transports and hard-coded test accounts outside the `debug`
  source set or `BuildConfig.DEBUG` checks; check `usesCleartextTraffic` and the network security config.
- **Fix:** move them to the `debug` source set or guard them.

## PLAY-SECURE-STORAGE: secrets and tokens (High)

- **Requires:** tokens and secrets are not stored in plain `SharedPreferences` or shipped as API keys for
  paid services in the APK.
- **Verify:** check what is actually written to prefs. A pattern that fires because `getSharedPreferences` and
  the word "token" appear in the same file is not enough. Search for secret keys in `BuildConfig` fields,
  resources and assets.
- **Fix:** Android Keystore / `EncryptedSharedPreferences` or DataStore with Tink; move paid-service keys to a
  server.

## PLAY-TESTING-TRACK: closed test for new personal accounts (Blocker for production access)

- **Requires:** a personal developer account created after 13 November 2023 must run a closed test with at
  least 12 testers who stay opted in for 14 consecutive days before it can apply for production access.
  Organization accounts are exempt.
- **Verify:** Manual. Ask which account type is used and how far the closed test is.
- **Source:** https://support.google.com/googleplay/android-developer/answer/14151465

## PLAY-DEV-VERIFICATION: Android developer verification (Manual)

- **Requires:** Android is rolling out developer verification for apps installed on certified devices. It
  started in selected countries in 2026 and is planned to apply worldwide in 2027. Play Console developers
  meet it through the Play Console identity verification; the package name must be registered to the verified
  developer.
- **Verify:** Manual. Ask whether the account's identity verification is complete and the package is
  registered.
- **Source:** https://developer.android.com/developer-verification

## PLAY-TRADER-STATUS: EU trader declaration (Manual)

- **Requires:** developers distributing in the EEA declare whether they are a trader under the EU Digital
  Services Act. Traders show verified contact details on the listing.
- **Verify:** Manual.

## PLAY-CONTENT-RATING: content rating (Blocker)

- **Requires:** the IARC content rating questionnaire is complete and matches the app (user-generated content,
  chat, gambling-like mechanics, ads, location sharing).
- **Verify:** Manual. From the code, list the features that change the answers (chat, UGC, ads, purchases,
  random rewards) so the user can check them.

## PLAY-UGC: user-generated content (High when present)

- **Requires:** apps with user-generated content have terms users accept, in-app reporting of content and
  users, blocking, and moderation.
- **Verify:** find posting, comment or chat features; then find report and block actions. None: N/A.

## PLAY-AI: generative AI features (High when present)

- **Requires:** apps that generate content with AI prevent restricted content, let users report or flag
  offensive output from inside the app, and disclose AI data use in Data Safety.
- **Verify:** find AI calls (on-device models, cloud model APIs); find a report or flag action on the output.
  Check that images or text sent to a third-party AI service are declared in Data Safety.
- **Source:** https://support.google.com/googleplay/android-developer/answer/13985936

## PLAY-FAMILIES: apps for children (Blocker when targeting children)

- **Requires:** apps whose target audience includes children follow the Families policy: only self-certified
  ad SDKs, no advertising ID or precise location from children, appropriate content.
- **Verify:** ask the target audience; list ad and analytics SDKs and whether they are on Google's
  Families self-certified list.
- **Source:** https://support.google.com/googleplay/android-developer/answer/9893335

## PLAY-LISTING: store listing text (High, when a listing folder exists)

- **Requires:** the listing describes only what the app does, has no keyword stuffing, no ranking or price
  claims in the title or icon, no other platforms' names ("iPhone", "App Store"), and no misleading
  screenshots.
- **Verify:** read `fastlane/metadata/android/<locale>/` (title, short and full description, changelogs).
- **Source:** https://support.google.com/googleplay/android-developer/answer/9898842
