---
name: playstore-review
description: Pre-submission Google Play review for an Android app. Reads the Android project (Gradle, manifest, dependencies, sources), checks it against the Play policies that most often block a release (target API, Data Safety, sensitive permissions, foreground services, Play Billing version, 16 KB page size, account deletion, testing-track and developer-verification requirements), verifies every finding against the code, and returns a short report of real blockers, false alarms and the Play Console checks only a person can do. Use when the user asks for a Play Store / Google Play review, says an Android app is ready for a test track or production, or types /playstore-review.
argument-hint: "[path to the Android project]"
---

# /playstore-review

Review an Android app before it goes to Google Play. The goal is a list the user can act on: real blockers
with a concrete fix, findings that turned out to be false alarms, and the Play Console checks that no code scan
can settle.

This skill only reads the project. It changes nothing, runs no build, needs no network access and asks for no
credentials. It fixes code only after the user says yes (step 6).

Reply in the language the user writes in.

## 1. Find the project

- Target: `$ARGUMENTS`, or the current working directory when empty.
- Find the Android module root: the folder with `settings.gradle(.kts)` and the app module that applies
  `com.android.application`. In a cross-platform repo this is usually `android/` (Flutter, React Native,
  Capacitor) or a `composeApp`/`androidApp` module (Kotlin Multiplatform).
- Skip build output and copies: `build/`, `.gradle/`, `.cxx/`, `intermediates/`, `node_modules/`, and any
  worktree folder. Findings there describe code that does not ship.
- No Android app module found: say so and stop.
- Note the git branch and whether the tree has uncommitted changes.

## 2. Collect the facts

Read these before judging anything. Record each value with its file and line.

| Fact | Where to look |
|---|---|
| `applicationId`, `minSdk`, `targetSdk`, `compileSdk` | app module `build.gradle(.kts)`, version catalog `gradle/libs.versions.toml`, Flutter `local.properties` / `flutter.*` values |
| Release minification (R8) | `buildTypes.release`: `isMinifyEnabled` / `minifyEnabled`, `isShrinkResources` |
| Dependencies and SDKs | app module dependencies and the version catalog; for Flutter `pubspec.yaml`, for React Native `package.json` |
| Play Billing Library version | `com.android.billingclient:billing(-ktx)`, or the version a wrapper SDK pulls in (RevenueCat, Adapty, Qonversion, `in_app_purchase`, `react-native-iap`) |
| Permissions | merged view: `AndroidManifest.xml` in every source set, plus permissions that SDKs add (check their docs or a merged manifest under `build/intermediates/merged_manifests` if one already exists; do not build) |
| Services | `<service>` entries, `android:foregroundServiceType`, `FOREGROUND_SERVICE_*` permissions, `startForeground(` calls |
| Native code | `jniLibs/`, `.so` files, `externalNativeBuild`, NDK or native-library dependencies |
| Accounts | sign-up / login screens, auth SDKs (Firebase Auth, Supabase, Auth0, Credential Manager) |
| Privacy policy | URLs or strings containing `privacy`, a settings / about screen that opens them |
| Data collection | analytics, crash, ads, attribution and AI SDKs; network calls that send user data |
| Store listing (optional) | `fastlane/metadata/android/` or another pulled listing folder |

## 3. Check against the Play requirements

Work through `references/play-checks.md`. Each check says what to look for, how to verify it in code and what
the fix is. Mark each one:

- **Real**: the project breaks the requirement.
- **False alarm**: a pattern matched but the code is fine. Give the reason in one line.
- **Manual**: only the Play Console or a person can confirm it. Goes to step 4.
- **Pass** or **N/A**.

Dates and thresholds in the reference were current when it was written. When a date has passed or a check
depends on the current Play requirement (target API level, Billing Library version), say so and point the user
to the official page listed with the check instead of guessing.

### Optional: third-party scanner

If the user already has a separate compliance scanner installed (for example the `app-store-compliance`
playbook and its guard script), you may run it read-only on the Android folder and treat its output as leads.
It is not part of this skill and not required. Verify each of its CRITICAL and HIGH findings against the code
the same way as above; pattern scanners are noisy. Do not install anything.

## 4. Manual checks

List the Play Console items from `references/console-checklist.md` that apply to this app. If the project has a
`.app-review-readiness.json` (or a similar checklist file the user keeps), skip items already marked done and
list the rest.

## 5. Report

Use this shape:

1. **Verdict**, one line: `READY`, `BLOCKED` (a real blocker exists) or `READY, manual checks open`. Never say
   ready while a real blocker stands.
2. **Must fix**: a table of real findings only, most severe first, with the check id, the Play policy, the
   `file:line` and the concrete fix.
3. **False alarms**: one line each, with the reason.
4. **Play Console checks for you**: only what no code reading can settle (step 4).
5. **Upcoming deadlines**: Play requirements from `references/play-checks.md` whose date is within the next
   90 days and that apply to this app.

End by asking whether to fix the real findings.

## 6. Fixing (only after the user says yes)

- Work on the current branch; commit only if asked.
- Change only what the finding needs. A policy fix that changes user-facing behavior (a permission removed, a
  service type changed) gets a one-line note on what the user will see.
- Re-run steps 2 and 3 for the changed areas and report the new verdict.
- Never submit, upload or change anything in the Play Console. Those stay with the user.
