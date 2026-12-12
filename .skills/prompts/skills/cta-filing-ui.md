# cta-filing-ui — project skill playbook

Working playbook for an agent opening the cta-filing-ui repo.
This is a stub repo: read the whole playbook before assuming anything
exists.

Prime source: `.muse/skills/cta-filing-ui/SKILL.md` (verified
2026-12-12). Git-level facts below (remote, branch, commit) come from
that file; the stub file layout was re-confirmed by direct inspection
on 2026-12-12.

## What it is

Planned filing UI for CTA (Corporate Transparency Act) Beneficial
Ownership Information reports. Nothing is built yet.

Repo: `patron29/cta-filing-ui` (public),
remote `https://github.com/patron29/cta-filing-ui.git`,
default branch `main`, single commit `16acf6c` ("Create README.md").
Local checkout: `/Users/npatron/projects/cta-filing-ui`.
Companion repo: `cti-filing-backend` (the filing API).

## Stack

None yet. No manifest, no framework, no source files, no tests, no
environment variables, no secrets, no CI, no deploy config. Any stack
choice is still the owner's decision — do not scaffold one unasked.

## Exact commands

None exist. There is no install, dev, build, test, or lint command.

Read-only inspection only:

```bash
cd /Users/npatron/projects/cta-filing-ui
ls -la
```

## Where things live

```text
README.md                       # one line: "# cta-filing-ui"
SKILLS.md                       # skills system index, read first
.skills/config.yaml             # system config: paths, gates (none), schedules (none)
.skills/rules/                  # coding-standards, testing-guidelines, security-rules
.skills/agents/                 # code-reviewer, test-generator, refactor-specialist, security-auditor
.skills/prompts/                # adr-generator, bug-analysis, skills/cta-filing-ui (this playbook)
.muse/skills/cta-filing-ui/     # prime agent skill (SKILL.md)
.git/                           # git metadata only
```

No `AGENTS.md`, no `CONTRIBUTING.md`, no docs, no source folders.

## Bootstrap (agent run steps)

1. `cd /Users/npatron/projects/cta-filing-ui` and confirm the tree
   still shows the stub state (one-line `README.md`, no manifest, no
   source).
2. Read `SKILLS.md` first, then the rules in `.skills/rules/`, then
   `README.md` and the prime skill.
3. If the task needs code that does not exist yet, stop and ask the
   owner what to scaffold; do not invent a stack or directory layout.
4. Leave the tree as you found it. Do not push unless explicitly asked.

## How to use `.skills/` here

- **Rules** (`coding-standards`, `testing-guidelines`,
  `security-rules`) are guardrails plus `TODO(owner)` markers until
  the stack is chosen — follow the standing rules, do not invent the
  missing conventions.
- **Agents** per task: review/docs changes get code-reviewer; new
  behavior (once code exists) gets test-generator; cleanup gets
  refactor-specialist; auth/data changes get security-auditor.
- **Prompts**: adr-generator for decisions (creates `docs/adr/` on
  first use, with owner approval); bug-analysis for failures in real
  files only.

## Buff up

Concrete improvements, once the owner decides the stack:

- Pick the stack explicitly and record it in `README.md` before
  scaffolding.
- Add `AGENTS.md` with the bootstrap steps, the verify-before-done
  commands, and the do-not-push rule.
- Add `CONTRIBUTING.md` with branch/commit conventions.
- Define the API contract with `cti-filing-backend` early (base URL,
  auth, filing endpoints) and keep a typed client in one place.
- Add env-var handling from day one (example env file with names only,
  never values) for the backend URL and any auth keys.
- Set up lint + tests with the scaffold, not later, plus a CI workflow
  that runs both — then fill in the `TODO(owner)` gates in `SKILLS.md`
  and `.skills/config.yaml`.
- Create `docs/adr/` with an index and template alongside the first
  decision.

## What NOT to do

- Do not scaffold a framework, add dependencies, or invent commands
  without an explicit owner decision.
- Do not push to GitHub unless the task explicitly says to.
- Never commit secrets or env values.
