# The agent system in `.skills/`

A short install of agentic-scaffold 2.2.0. [`SKILLS.md`](../SKILLS.md) is the
table of contents, and `CLAUDE.md`, `GEMINI.md` and `AGENTS.md` all lead to it.

- **Config**: [`config.yaml`](config.yaml) lists every file here. It is a plain
  subset of YAML; the validator says which line to quote.
- **Rules**: [`rules/`](rules). A rule starts with its id, such as `AC-01`. Add
  new ones at the end and never reuse an id.
- **Decision records**: [`docs/adr/`](../docs/adr/README.md).
- **Handoffs**: copy [the template](../docs/runbooks/handoffs/template.md).

After a change, update `registry` in the config and the list in `SKILLS.md`,
then run `python3 .skills/scripts/validate.py`. Each finding says what to fix.
`TODO(owner)` marks a question for the owner and is only a warning. <!-- scaffold:allow -->

Agents, prompts, skills and the longer guides were left out because this project
is too small for them. If it grows, install them from agentic-scaffold.
