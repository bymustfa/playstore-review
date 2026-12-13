# Play Console checklist

Items no code reading can settle. List the ones that apply to the app; skip those the user already marked
done. Where the code review produced evidence for an item (the Data Safety table, the permission list, the
foreground-service list), attach it so the user can fill in the form directly.

## App content (Policy → App content)

- [ ] Privacy policy URL set, reachable, and naming the app.
- [ ] Data Safety form matches the data table from the review (every SDK included).
- [ ] Account deletion web link set in Data Safety (only if the app has accounts).
- [ ] Content rating questionnaire completed and still true for this release.
- [ ] Target audience and content set; Families policy followed if children are included.
- [ ] Ads declaration matches the code (any ad SDK means "contains ads").
- [ ] Sensitive permission declarations filed for each permission from `PLAY-SENSITIVE-PERMISSIONS` kept.
- [ ] Foreground service declarations filed, with a video per type (`PLAY-FGS`).
- [ ] Government, financial, health or news app declarations, if the category applies.

## Account

- [ ] Developer identity verification complete; package name registered to the verified developer.
- [ ] EEA trader status declared (and contact details verified if trader).
- [ ] New personal account: closed test with at least 12 testers opted in for 14 consecutive days, then
      production access applied for.
- [ ] Payments profile active (only if the app sells anything).

## Release

- [ ] Upload is an `.aab` signed with the upload key; Play App Signing enabled.
- [ ] `versionCode` higher than every earlier upload on every track.
- [ ] R8 mapping file attached to the release (AGP uploads it with the bundle).
- [ ] Pre-launch report reviewed: no crashes, no accessibility blockers, no security warnings.
- [ ] In-app products and subscriptions active, with prices in every country the app ships to.
- [ ] Release notes written for each locale.

## Store listing

- [ ] Title, short and full description accurate; no other platform names; no ranking or price claims.
- [ ] Screenshots and feature graphic show this build.
- [ ] Contact email set; website set if the listing links one.
