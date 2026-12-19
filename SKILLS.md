# cta-filing-ui

Reserved for the user interface of a filing service for the Corporate
Transparency Act (CTA), the US law on reporting who owns a company. Open
questions go to the repository owner.

This file is the entry point for AI coding assistants. Read it first, every
session.

## State of the project

**Empty.** The repository was created on 2023-12-15 and holds a README and these
instructions. No code was ever committed, and no deployment is recorded.

It belongs together with `cti-filing-backend`, the planned API (private). That
name says "cti", not "cta": use it as it is. No interface between the two was
ever defined.

Do not pick a language, framework or database, or scaffold an app: that is the
owner's decision. When it is made, record it in `docs/adr/`, and add the test,
lint and build commands here and to the config in the same change.

TODO(owner): continue this project, or archive it together with the backend?

## Commands

There is nothing to install, run, build or test. The only gate checks these
instruction files:

```bash
python3 .skills/scripts/validate.py
```

`gates` in [.skills/config.yaml](.skills/config.yaml) lists the same checks,
and `protected` there lists files with a condition. Check it before an edit.

## Rules

Read agent conduct every session, and the others before a change they cover.

| Rules | Covers |
|-------|--------|
| [Agent conduct](.skills/rules/agent-conduct.md) | Grounding, scope, approvals and honest reporting |
| [Security rules](.skills/rules/security-rules.md) | Secrets, and personal data in filings |

## Documents

| Read | For |
|------|-----|
| [README.md](README.md) | What the repository is |
| [docs/adr/](docs/adr/README.md) | Why significant choices were made (none yet) |
| [handoff template](docs/runbooks/handoffs/template.md) | Leaving unfinished work for a later session |
| [.skills/README.md](.skills/README.md) | How these files fit together and how to change them |
