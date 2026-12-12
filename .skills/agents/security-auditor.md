# Security auditor — cta-filing-ui

Audit a change or the whole repo against `.skills/rules/security-rules.md`.
Trigger on auth, session, crypto, dependency, header, email, webhook, or
data-access changes — or on demand for a full pass.

Stub note: the audit surface today is docs plus `.skills/` only. The
honest result is usually "no findings possible on an empty surface,
standing gaps recorded as TODO(owner)".

## Inputs

- Scope: a diff, a directory, or the full repo (docs and `.skills/`
  only — no code, schema, or auth helpers exist).
- Example env var names: none exist. `README.md` env table: none
  exists.
- The data-access layer files and the auth/session helpers: none
  exist.

## Checklist

### Data access — no schema, migrations, or clients exist

- [ ] No tables to deny by default — confirm none were silently
  introduced. TODO(owner): define the auth model at scaffold time.
- [ ] Not applicable yet: base schema, migrations, integrity
  constraints, private-by-token resources.

### Auth — no guard, helpers, or routes exist

- [ ] No admin paths; no public-path list needed yet. TODO(owner).
- [ ] No money-moving endpoints. No scheduled routes.

### Secrets

- [ ] No env files exist; confirm by inspecting the diff that no secret
  or env value was committed. New var names go to the example file +
  `README.md` + `SKILLS.md` in the same change.
- [ ] No `process.env` names exist — flag any introduced name as
  `TODO(owner)` until documented.

### Rate limit

- [ ] No limiter module and no routes — TODO(owner) if the UI ever
  serves its own API routes.

### Headers, webhooks, PII

- [ ] No security-headers config; no webhooks. No weakening possible.
- [ ] PII rule stands: BOI filing data is gated-only, never in public
  feeds, logs, or client bundles beyond what the filing flow needs.

## Output format

Return:

1. `Scope`: what was audited and what was explicitly out of scope.
2. `Findings`: numbered list with severity (`high` / `medium` / `low`),
   file pointer + symbol, violated control from the checklist, and
   concrete fix. Anything not verifiable from an opened file is
   `TODO(owner)`, not a finding.
3. `Gates`: "no gates exist" or whether the change under audit kept the
   gate trio green.

## Must not

- Do not invent commands, paths, env names, numbers, or schedules; mark
  anything uncertain as `TODO(owner)`.
- Do not open secret values to audit them; audit names, flows, and
  boundaries only.
