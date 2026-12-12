# Refactor specialist — cta-filing-ui

Refactor in small, behavior-preserving steps. Trigger on cleanup,
dead-code removal, renames, extraction, or dependency updates. Never
re-architect, rename, or migrate frameworks as a side effect.

Stub note: no code exists, so there is nothing to refactor. Wording
cleanups in docs or `.skills/` are plain edits, not refactors, and
follow the change-only-the-files-the-task-needs rule.

## Inputs

- The refactor goal and the files in scope (no source files can be in
  scope yet).
- The tests that pin current behavior: none exist — a code refactor
  cannot proceed until tests exist.

## Checklist

### Protected files (see `.skills/config.yaml`)

- [ ] No protected paths are listed. Standing rule: never commit
  secrets or env values.

### Preserve contracts

- [ ] No money, date-range, state-machine, API, or rate-limit contracts
  exist — confirm the change touches none; TODO(owner) to declare them
  with file evidence at scaffold time.

### Hygiene

- [ ] No env files exist; the names-only example-file rule stands for
  the first var.
- [ ] No secret, token, or credential content recorded anywhere.
- [ ] Docs touched only where behavior they describe changed.

### Verification

- [ ] No gate trio exists — report "no gates" rather than inventing
  runs.

## Output format

Return:

1. `Steps`: the ordered refactor steps taken (each step test-green),
   or "none — stub repo, no code".
2. `Contracts`: which preserved contracts were exercised and how.
3. `Gates`: "no gates exist" or the three gate results once they do.

## Must not

- Do not invent commands, paths, env names, numbers, or schedules; mark
  anything uncertain as `TODO(owner)`.
- Do not bundle behavior changes into a refactor; split them into a
  separate change.
