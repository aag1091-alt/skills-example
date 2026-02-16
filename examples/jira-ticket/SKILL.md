---
name: jira-ticket
description: Create a Jira ticket using a standard template and required fields.
---

# Jira Ticket

## Goal
Create a Jira ticket with consistent structure and required fields filled.

## Inputs
- Summary, description, priority.
- Optional: component, labels, assignee, doc link.

## Outputs
- A Jira ticket created with the expected fields set.

## Workflow
1. Ask for missing fields (summary, priority) if not provided.
2. Fill the ticket template (below or in references).
3. Create the ticket and confirm the key and URL.

## Template
Summary: <one-line>

Background
==========
<why this exists>

Scope
=====
<what is included/excluded>

Acceptance Criteria
===================
- [ ] <criterion 1>
- [ ] <criterion 2>

## Example triggers
- "Create a Jira ticket for …"
- "File a ticket for …"

## Constraints
- Do not guess missing fields; ask the user.
