# playstore-review

**English** | [Türkçe](README.tr.md)

[![skills.sh](https://skills.sh/b/bymustfa/playstore-review)](https://skills.sh/bymustfa/playstore-review) [![installs](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbymustfa%2Fplaystore-review%2Fbadges%2Finstalls.json)](https://skills.sh/bymustfa/playstore-review/playstore-review)

An agent skill that reviews an Android app before it goes to Google Play. It reads the project, checks it
against the Play requirements that most often block a release, verifies each finding against the code, and
returns a short report: real blockers with a fix, false alarms, and the Play Console checks only you can do.

It reads only. It runs no build, makes no network calls, needs no credentials and changes no code unless you
say yes.

## Install

```bash
npx skills add bymustfa/playstore-review
```

Then ask your agent to review the app, or type `/playstore-review [path]`.

## What it checks

| Area | Checks |
|---|---|
| Build | target API level, Android App Bundle, 16 KB page size for native code, R8 in release, debug code in release |
| Payments | Play Billing for digital goods, Billing Library version, subscription disclosure on the paywall |
| Privacy | privacy policy, Data Safety (builds the data table from the SDKs it finds), account deletion, secret storage |
| Permissions | restricted permissions (SMS, call log, background location, all files, all packages, photos, exact alarms, …), runtime permission handling, foreground service types |
| Content | content rating inputs, user-generated content, generative AI, Families policy, store listing text |
| Account | closed test with 12 testers for 14 days (new personal accounts), developer verification, EU trader status |

The full list, with how each is verified and the official source, is in
[`references/play-checks.md`](references/play-checks.md). The Play Console items it hands back to you are in
[`references/console-checklist.md`](references/console-checklist.md).

Play changes its yearly requirements (target API level, Billing Library version). The skill tells the agent to
confirm dated requirements on the linked official page instead of trusting the date in the file.

## Optional scanner

If you already use a separate compliance scanner, such as the third-party
[app-store-compliance](https://github.com/mjmirza/app-store-compliance) playbook, the skill can run it read-only
and treat its output as leads to verify. It is not bundled, not required, and has its own license.

## Layout

```
SKILL.md                         the procedure the agent follows
references/play-checks.md        each Play check: requirement, how to verify, fix, source
references/console-checklist.md  Play Console items for the user
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems privately as described in
[SECURITY.md](SECURITY.md). Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE)
