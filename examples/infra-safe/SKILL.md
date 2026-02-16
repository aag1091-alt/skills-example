---
name: infra-safe
description: Safely run infrastructure checks with explicit confirmation before risky actions.
---

# Infra Safe Checks

## Goal
Perform read-only checks first and require explicit confirmation before any write or destructive action.

## Inputs
- Target system or resource.
- The specific check requested.

## Outputs
- A summary of findings and next safe action options.

## Workflow
1. Clarify the target resource and requested action.
2. Run read-only checks first.
3. If a write/destructive step is needed, pause and ask for confirmation.
4. Record the outcome and any follow-up actions.

## Example triggers
- "Check the health of …"
- "Investigate issue in …"

## Constraints
- Never run destructive commands without explicit user confirmation.
- If credentials or access are missing, ask the user to provide them.
