---
name: my-skill-name
description: [What it does and when to use it. Codex uses this to select the skill.]
---

# My Skill Name

## Goal
[One short paragraph: what this skill achieves.]

## Inputs
- [What the user or context must provide.]

## Outputs
- [What must be true when done.]

## Workflow
1. [First imperative step.]
2. [Second step.]
3. [Continue until done.]

## Template
[Paste the template here, or “Use template in references/...”.]

## Notes
- [Rules, fallbacks, edge cases.]

## Example triggers
- "Create a Jira for …"
- "File a ticket for …"

## Constraints
- [Rules or things to avoid.]

## References and scripts guidance
- If content is long or reusable, move it to `references/` and keep SKILL.md lean.
- If deterministic steps are needed, put them in `scripts/` and reference them.
- If references are large, include a short pointer in SKILL.md on when to load them.

## Minimal SKILL.md principle
- Keep SKILL.md concise (aim for under ~200–300 lines). Move deep details to `references/`.
