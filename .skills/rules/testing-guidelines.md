# Testing guidelines — cta-filing-ui

Stub-repo note: no tests, runner, or test config exists yet
(confirmed 2026-12-12). Do not invent a runner or commands.

## Test placement (required)

- No tests exist — TODO(owner): record the co-location convention with
  the scaffold.
- Standing rule for when code exists: new or changed logic ships its
  test in the same change.

## Runner setup and available mocks

- No runner, no config, no mocks — TODO(owner): set up tests with the
  scaffold, not later, plus a CI workflow that runs them.

## What to cover per area

- No areas exist yet. When built, cover at least: component rendered
  output, links, key interactions, and states; the typed API client
  contract with `cti-filing-backend`; validation-error paths. Exact
  per-area list — TODO(owner).

## Baseline

- Baseline (verified 2026-12-12): **no tests, no runner — nothing to
  run.** No test, build, or lint gate exists.
- Keep the baseline honest — do not claim coverage that does not exist.
  TODO(owner): define the gate trio when the stack is chosen.

## Integration tests

- None exist — TODO(owner): record where end-to-end flow tests live and
  when they run, once the harness exists. Do not add a second harness.

## Skipped-test policy

- Skips are exceptional: each needs an owner-confirmed reason recorded
  next to it. No skips exist.
