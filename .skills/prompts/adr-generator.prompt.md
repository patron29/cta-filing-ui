# ADR generator prompt — cta-filing-ui

Draft a new Architecture Decision Record from a proposal. Fill the
variables, then run the steps in order.

Stub note: no `docs/adr/` directory, template, or index exists yet.
The first ADR has to create that structure — confirm with the owner
before creating new top-level docs. Until then, record the decision in
the task output instead of a file.

## Variables

- `PROPOSAL`: the decision to record, in one paragraph.
- `STATUS`: `Proposed` (flip to `Accepted` when agreed).
- `DATE`: today's date, YYYY-MM-DD.
- `NUMBER`: next free ADR number — no index exists, so the first ADR
  is `0001` once `docs/adr/` is created.

## Steps

1. Read `SKILLS.md`, `README.md`,
   `.muse/skills/cta-filing-ui/SKILL.md`, and `.skills/config.yaml`
   before drafting. (`docs/adr/README.md`, `docs/adr/template.md`,
   `docs/architecture/`, and `docs/guides/` do not exist yet.)
   Every command, path, env name, number, and schedule in the ADR must
   come from those files or from source you open — never invent; mark
   anything uncertain as TODO(owner).
2. Pick the next free ADR number: the first ADR is `0001`; afterwards,
   highest `NNNN` in the `docs/adr/` index plus one, zero-padded to 4
   digits.
3. Draft the ADR with exactly these sections: `Status / Date / Context
   / Decision / Consequences / Alternatives considered`. Status starts
   as `Proposed`.
4. In Context, describe the forces using real evidence: cite the routes,
   modules, tables, env vars, and schedules involved — on this stub
   repo that list is currently empty, so say so and cite the stub
   state.
5. In Decision, state the concrete mechanism: which files, routes,
   tables, env vars, or services change. For superseding ADRs, name
   the superseded ADR number explicitly.
6. In Consequences, include operational follow-through: setup steps,
   migration notes, test updates, and doc updates the decision
   requires.
7. In Alternatives, record at least one rejected option with the reason
   it lost. The most common alternative on this repo is "do nothing
   until the owner picks a stack" — record why it lost whenever the
   decision goes the other way.
8. Create `docs/adr/README.md` (index) and `docs/adr/template.md` if
   this is the first ADR, add the ADR row to the index, and report the
   new file path.
