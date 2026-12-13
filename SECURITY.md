# Security policy

## Reporting a vulnerability

Please do not open a public issue for a security problem. Report it privately through GitHub:
**Security → Report a vulnerability**
(<https://github.com/bymustfa/playstore-review/security/advisories/new>). You will get a reply within 7 days.

## In scope

- Text in `SKILL.md` or `references/` that could make an agent run commands, change files, read secrets or send data
  beyond what the README describes.
- Prompt-injection paths: content the skill tells the agent to read that could take over its behaviour.
- Anything in the repo that exposes secrets or personal data.

## Out of scope

Problems in the agent itself, in the `skills` CLI or in the optional third-party playbook. Report those to their own
projects.

## Supported versions

Only the latest commit on `main`.
