# Coding standards — cta-filing-ui

Stub-repo note: no stack, source, or lint config exists yet
(confirmed 2026-12-12). The standing rules below apply from day one;
everything else is `TODO(owner)` until the stack is chosen.
Do not invent conventions to fill the gaps.

## Language and strictness

- No language or version chosen — TODO(owner): record the choice plus
  strictness settings in `README.md` before scaffolding.
- No lint gate exists — TODO(owner): add lint with the scaffold, not
  later, plus a CI workflow that runs it.
- Change only the files the task needs. No re-architecting, renames, or
  migrations as a side effect.
- Do not scaffold a framework, add dependencies, or invent commands
  without an explicit owner decision.

## Imports and module layout

- No modules exist — TODO(owner): record the import alias and where new
  modules go when scaffolding.
- The API contract with `cti-filing-backend` (base URL, auth, filing
  endpoints) must be defined early; keep a typed client in one place.

## Domain conventions

- Filing domain: CTA Beneficial Ownership Information reports. Filing
  payloads are sensitive — treat them as such from the first commit.
- Money, date-range, API error-shape, and logging conventions: no code
  exists to derive them from — TODO(owner): declare each with file
  evidence once code exists.

## Third-party usage limits

- No SDKs in use — TODO(owner): record which SDKs may run where when
  the first one is added.
- Standing rule: the backend URL and any auth keys go in env config
  (names in an example env file, never values) from day one.
