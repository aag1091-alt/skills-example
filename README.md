# skills-example

A small, generic starter repo with templates and examples for writing Codex skills.

## What’s in here

- `templates/skill-template.md` — full template with Goal, Inputs, Outputs, Workflow, Constraints, and guidance on references/scripts.
- `templates/skill-lite.md` — minimal template for tiny skills.
- `examples/` — three example skills showing different levels of structure.

## Why the structure matters

- **Goal** keeps the skill focused and avoids scope creep.
- **Inputs/Outputs** make the workflow deterministic and reduce guessing.
- **Workflow** turns intent into steps the agent can follow reliably.
- **Constraints** prevent unsafe or ambiguous actions.
- **Example triggers** improve automatic matching when users prompt in natural language.
- **References/scripts guidance** keeps SKILL.md lean and avoids context bloat.

## How to use

1. Copy a template into a new skill folder as `SKILL.md`.
2. Fill in the sections that matter for your workflow.
3. Add `references/` for long docs, or `scripts/` for deterministic steps.
4. Keep SKILL.md short and focused.

## Examples

- `examples/git-update-branch/SKILL.md` — a small, reliable Git workflow.
- `examples/jira-ticket/SKILL.md` — a templated issue creation flow.
- `examples/infra-safe/SKILL.md` — safety-first checks with explicit confirmation rules.

## License

MIT. See `LICENSE`.
