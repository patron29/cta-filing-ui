# cta-filing-ui — agent skill

Working playbook for an agent opening the cta-filing-ui repo.
This is a stub repo: read the whole skill before assuming anything exists.

## What it is

Planned filing UI for CTA (Corporate Transparency Act) Beneficial
Ownership Information reports. Nothing is built yet.

Repo: `patron29/cta-filing-ui` (public),
remote `https://github.com/patron29/cta-filing-ui.git`,
default branch `main`, single commit `16acf6c` ("Create README.md").
Local checkout: `/Users/npatron/projects/cta-filing-ui`.
Verified 2026-12-12. Companion repo: `cti-filing-backend` (the filing API).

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
git status && git log --oneline -5
```

## Where things live

```text
README.md   # one line: "# cta-filing-ui"
.git/       # git metadata only
```

No `AGENTS.md`, no `CONTRIBUTING.md`, no docs, no source folders.

## Bootstrap (agent run steps)

1. `cd /Users/npatron/projects/cta-filing-ui` and confirm
   `git status` is clean and `git log` still shows the stub state.
2. Read `README.md` (one line) — there is nothing else to read.
3. If the task needs code that does not exist yet, stop and ask the
   owner what to scaffold; do not invent a stack or directory layout.
4. Leave the tree as you found it. Do not push unless explicitly asked.

## Buff up

Concrete improvements, once the owner decides the stack:

- Pick the stack explicitly (likely Next.js + TypeScript + Tailwind to
  match the owner's other frontends, e.g. tier-one-capital) and record
  it in `README.md` before scaffolding.
- Add `AGENTS.md` with the bootstrap steps, the verify-before-done
  commands, and the do-not-push rule.
- Add `CONTRIBUTING.md` with branch/commit conventions.
- Define the API contract with `cti-filing-backend` early (base URL,
  auth, filing endpoints) and keep a typed client in one place.
- Add env-var handling from day one (`.env.example` with names only,
  never values) for the backend URL and any auth keys.
- Set up lint + tests with the scaffold, not later, plus a CI workflow
  that runs both.

## What NOT to do

- Do not scaffold a framework, add dependencies, or invent commands
  without an explicit owner decision.
- Do not push to GitHub unless the task explicitly says to.
- Never commit secrets or env values.
