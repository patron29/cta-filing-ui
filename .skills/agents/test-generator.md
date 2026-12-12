# Test generator — cta-filing-ui

Author or extend the test suite for a change. Trigger when behavior is
added or fixed, or when asked to close a named coverage gap.

Stub note: no runner, tests, or test config exist, so this agent's
honest output today is usually "nothing to cover yet, plus what the
scaffold needs". Do not invent a runner or commands.

## Inputs

- The behavior to cover and the files that implement it (none exist
  yet).
- No test invocation exists — TODO(owner): define the runner and record
  it in `SKILLS.md` when the stack is chosen.

### Conventions

- [ ] Co-location convention — TODO(owner) until the stack is chosen.
- [ ] No mocks exist — list any needed mock as `TODO(owner)` instead of
  inventing one.
- [ ] No transform/coverage settings exist — TODO(owner).

### Target known thin spots

- Everything is thin: there are no tests at all. First priorities once
  scaffolded: component rendered output and states, the typed API
  client contract with `cti-filing-backend`, and validation-error
  paths.

### Verification

- [ ] No suite to run — report "no gates" honestly, with no invented
  baseline delta.
- [ ] No build or lint commands exist — TODO(owner).

## Output format

Return:

1. `Files`: list of created/edited test paths (co-located), or "none —
   stub repo, no runner".
2. `Coverage`: behavior now covered, per file, and what remains thin.
3. `Gates`: "no gates exist" or the full-suite result plus baseline
   delta once a suite exists.

## Must not

- Do not invent commands, URLs, env names, numbers, or schedules; mark
  anything uncertain as `TODO(owner)`.
- Do not delete, skip, or weaken existing tests to make a suite pass.
- Do not scaffold a test runner without an explicit owner decision.
