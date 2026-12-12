# Bug analysis prompt — cta-filing-ui

Diagnose a failure from a report, stack trace, or logs. Fill the
variables, then run the steps in order.

Stub note: no code, tests, or deploys exist, so most "bugs" on this
repo today are doc/skill errors or reports against something not yet
built. Confirm the target exists before diagnosing.

## Variables

- `SYMPTOM`: what goes wrong, with the exact error text or trace.
- `REPRO`: steps or input that trigger it (unknown at first is fine).
- `SCOPE`: files, routes, or jobs suspected (narrow as you go). The
  only real files today are `README.md`, `SKILLS.md`, `.skills/*`,
  and `.muse/skills/cta-filing-ui/SKILL.md`.

## Steps

1. **Confirm the target exists.** If the symptom is about app behavior,
   stop: there is no app yet — report "stub repo, nothing to
   reproduce against" and ask the owner what to scaffold. Only proceed
   for failures in real files (docs, skills).
2. **Reproduce.** Get the failure to happen on demand — a quoted doc
   contradiction, a broken link, or a failing check. (No test suite or
   server exists to reproduce against.) No repro, no fix.
3. **Isolate.** Narrow `SCOPE` to the smallest unit that still fails:
   bisect inputs, disable layers, read the relevant skill or rule file
   to learn the intended contract.
4. **Contract-check.** Compare actual behavior against the intended
   contract: `SKILLS.md`, the `.skills/rules/` files, and
   `.muse/skills/cta-filing-ui/SKILL.md`. Name the exact contract
   violated. No co-located tests, store constraints,
   `docs/architecture/`, or `docs/guides/` exist yet.
5. **Fix.** Change only the files the bug needs. No re-architecting,
   renames, or migrations of unrelated wiring as a side effect.
6. **Verify.** No gates exist (no test, build, or lint commands) —
   report "no gates" plus a targeted re-run of the reproduction from
   step 2. Once the `SKILLS.md` gate trio exists, run all three and
   report each result; all must pass before the fix is submitted.
7. **Record.** If the bug reveals a missing rule, test, or decision,
   add it: a regression test, a rules bullet, or an ADR via the
   adr-generator prompt.
