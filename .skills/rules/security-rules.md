# Security rules — cta-filing-ui

Stub-repo note: no auth, data access, endpoints, or secrets exist yet
(confirmed 2026-12-12). Standing rules apply now; the rest is
`TODO(owner)`. This UI will handle sensitive BOI filing data — keep
that bar from the first commit.

## Data access and privilege split

- None exists — TODO(owner): define the auth model and the contract
  with `cti-filing-backend` before scaffolding.

## No secrets in the repo

- Never commit secrets or env values. No env files exist yet.
- When the first var appears: add the name (only) to the example env
  file and document it in `README.md` and `SKILLS.md` in the same
  change.

## Rate limits

- No endpoints exist — TODO(owner) if the UI ever serves its own API
  routes.

## Secret comparison

- No secrets handled yet — TODO(owner) when auth exists. Standing rule:
  compare shared secrets in constant time, never with `===`; fail
  closed when the secret is unset.

## Redirects and open redirects

- No auth flows exist — TODO(owner): pass any post-login redirect
  target through an allowlist helper once login exists.

## Webhook / callback verification

- None exists — TODO(owner). Likely not applicable to a UI repo;
  confirm with the owner before adding any callback route.

## Scheduled-job auth

- No jobs and no schedules exist — TODO(owner) if ever added.

## Security headers

- No server config exists — TODO(owner): record headers where they are
  configured once the app exists. Never weaken existing headers.

## PII care

- BOI filing data is sensitive: gated views only; never in public
  feeds, logs, or client bundles beyond what the filing flow itself
  needs. Log IDs and scopes, never PII blobs. Exact boundaries —
  TODO(owner) once the UI exists.
