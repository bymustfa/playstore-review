# Contributing

Thanks for helping. This repo is a set of instructions that AI agents follow on other people's machines, so every
change is reviewed with that in mind.

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## What helps most

- **A wrong, missing or outdated check.** Open an issue with the official source (the Apple or Google page) and, if
  you can, a small code or config example.
- **A false alarm.** Show the code that triggered it and why it is fine.
- **A README translation.** See [Translations](#translations).

## Rules for changes

- The skill stays read-only. No scripts, binaries, hooks, install steps, network calls or telemetry, and no commands
  that change the user's files or system. A pull request that adds any of these is closed.
- No instructions that tell the agent to fetch and follow remote content, run downloaded code, read credentials or
  send data anywhere.
- Every rule links its official source. A dated requirement states its date.
- Keep the `SKILL.md` frontmatter valid. Change `name` or `description` only with a reason.
- Skill files are in English. One topic per pull request.
- No secrets, personal data or private URLs, in files or in examples.

## Translations

`README.md` (English) is the source. A translation sits next to it as `README.<language code>.md`, for example
`README.tr.md`, and is added to the language line at the top of every README. Only the README is translated; the
skill files stay in English. When `README.md` changes, update the translations in the same pull request or say which
ones are now out of date.

## Sending a change

1. Fork the repo, create a branch and commit.
2. Open a pull request against `main` and fill in the template.
3. The maintainer reviews every pull request. `main` is protected: no direct pushes from contributors, no force
   pushes, no deletion.

By contributing you agree that your work is released under this repo's [MIT license](LICENSE).
