# SKILLS.md — cta-filing-ui skills system index

Planned filing UI for CTA (Corporate Transparency Act) Beneficial
Ownership Information reports. Nothing is built yet: stub repo, no stack
chosen, no live URL.
Start here, then read the rules in `.skills/rules/` before editing.
Think of this file as the table of contents: the entry point to
everything an agent needs for this repo.

Repo: `patron29/cta-filing-ui` (public), default branch `main`.
Local checkout: `/Users/npatron/projects/cta-filing-ui`.
Companion repo: `cti-filing-backend` (the filing API).
Stub state confirmed 2026-12-12: `README.md` is one line
(`# cta-filing-ui`), no manifest, no source, no tests, no CI.
Git-level facts (remote, branch, commit) below come from the prime
source `.muse/skills/cta-filing-ui/SKILL.md`, verified 2026-12-12;
the stub file layout was re-confirmed by direct inspection.

## What `.skills/` holds

- [`.skills/config.yaml`](.skills/config.yaml) — system config: project and
  version, inventory of rules/agents/prompts paths, pre-submit gates
  (none yet), schedules (none), and protected paths (none yet).
- [`.skills/rules/`](.skills/rules) — always-on working rules (see below).
- [`.skills/agents/`](.skills/agents) — task agents:
  - [code-reviewer](.skills/agents/code-reviewer.md) — review gate
  - [test-generator](.skills/agents/test-generator.md) — test author
  - [refactor-specialist](.skills/agents/refactor-specialist.md) — safe refactors
  - [security-auditor](.skills/agents/security-auditor.md) — security checklist audit
- [`.skills/prompts/`](.skills/prompts) — reusable prompts:
  - [adr-generator](.skills/prompts/adr-generator.prompt.md) — draft a new ADR
  - [bug-analysis](.skills/prompts/bug-analysis.prompt.md) — diagnose a bug
  - [cta-filing-ui](.skills/prompts/skills/cta-filing-ui.md) — project-level skill playbook

## How rules, agents, and prompts are used

- **Rules** apply to every change: follow
  [coding-standards](.skills/rules/coding-standards.md),
  [testing-guidelines](.skills/rules/testing-guidelines.md), and
  [security-rules](.skills/rules/security-rules.md) before editing, and
  re-check the protected paths in `.skills/config.yaml` before submitting.
  Until the owner picks a stack, the rules are guardrails plus
  `TODO(owner)` markers — do not invent the missing conventions.
- **Agents** are picked per task: a money-path change gets code-reviewer
  plus security-auditor; new behavior gets test-generator; cleanup gets
  refactor-specialist. Open the agent file, follow its checklist, and
  report in its output format. On this stub repo most checklists
  short-circuit at "nothing built yet" — that is the honest result.
- **Prompts** are copy-in starters for recurring jobs: fill the variables
  at the top of the prompt file, then run its steps in order.

## Exact commands

None exist. There is no install, dev, build, test, or lint command.

Read-only inspection only:

```bash
cd /Users/npatron/projects/cta-filing-ui
ls -la
```

Before submitting any change there are no automated gates to run —
TODO(owner): define test, build, and lint commands when the stack is
chosen, then record them here and in `.skills/config.yaml`.

## Links

Rules:

- [coding-standards](.skills/rules/coding-standards.md)
- [testing-guidelines](.skills/rules/testing-guidelines.md)
- [security-rules](.skills/rules/security-rules.md)

Agents and prompts:

- [code-reviewer](.skills/agents/code-reviewer.md)
- [test-generator](.skills/agents/test-generator.md)
- [refactor-specialist](.skills/agents/refactor-specialist.md)
- [security-auditor](.skills/agents/security-auditor.md)
- [adr-generator](.skills/prompts/adr-generator.prompt.md)
- [bug-analysis](.skills/prompts/bug-analysis.prompt.md)
- [cta-filing-ui project skill](.skills/prompts/skills/cta-filing-ui.md)

Repo docs that exist:

- [SKILLS.md](SKILLS.md) — this index, read first
- [README.md](README.md) — one line: `# cta-filing-ui`
- [cta-filing-ui agent skill](.muse/skills/cta-filing-ui/SKILL.md) — prime working playbook

Not yet created — TODO(owner), do not link as if they exist:
`CONTRIBUTING.md`, `CHANGELOG.md`, `docs/adr/`, `docs/architecture/`,
`docs/guides/`, `docs/runbooks/`.
