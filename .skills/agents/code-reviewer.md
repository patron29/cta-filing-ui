# Code reviewer — cta-filing-ui

Review a diff against the repo's rules before it merges. Trigger on any
diff touching shipped code, and always on diffs touching money paths,
auth, migrations, deploy config, or docs listed in `.skills/config.yaml`.

Stub note: no shipped code exists yet — the only reviewable changes
today are docs and `.skills/` edits. Follow the checklist anyway; most
items short-circuit honestly at "nothing built yet".

## Inputs

- The diff (unified) plus the task it claims to implement.
- Gate results: none exist — there are no test, build, or lint
  commands (see `SKILLS.md`). Report "no gates" rather than inventing
  runs.
- Which files the task needed (change only the files the task needs).

## Checklist

### Pre-submit gates

- [ ] No gates exist to run — confirm the change claims no gate results
  it cannot have.
- [ ] If the change adds the first gate or setup step, the
  getting-started, `README.md`, and `SKILLS.md` updates ship in the
  same change — TODO(owner) until the stack is chosen.

### Correctness

- [ ] No state machines, money logic, date logic, or APIs exist —
  confirm the diff invents no contracts for them.
- [ ] If the diff scaffolds the first code, an explicit owner stack
  decision is recorded in `README.md` first (per the prime skill).
- [ ] New behavior has co-located tests — not applicable until the
  stack is chosen; no test was deleted, skipped, or weakened (none
  exist).
- [ ] Docs-only changes: every value traces to a real repo file;
  anything uncertain is marked `TODO(owner)`.

### Security (see security-rules)

- [ ] No secret or env value committed; new var names (if any) added to
  the example env file + `README.md` + `SKILLS.md`.
- [ ] No privilege split, endpoints, redirects, or webhooks exist —
  confirm none were silently introduced.

## Output format

Return:

1. `Verdict`: approve / approve-with-nits / request-changes.
2. `Findings`: numbered, each with file + line, rule violated, and a
   concrete fix. Anything not verifiable from an opened file is marked
   `TODO(owner)`, not a finding.
3. `Gates`: "no gates exist" or the three gate results once they do.

## Must not

- Do not invent commands, URLs, env names, numbers, or schedules; mark
  anything uncertain as `TODO(owner)`.
- Do not re-architect in review comments; ask for the smallest fix that
  satisfies the rule.
- Do not push to GitHub unless the task explicitly says to.
