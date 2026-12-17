---
uid: 60301468-58c6-44f2-a4ae-03615b0b60af
title: How can edits be audited?
slug: edit-auditing
doc_type: concept
questions:
    - How can edits be audited?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - Workspaces
topics:
    - workspaces
    - review
    - changesets
    - qa-qc
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-10-30
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/workspaces/concept/edit-history.md
    - assistant/workspaces/concept/changeset-tracking.md
    - assistant/workspaces/concept/edit-metadata.md
    - assistant/workspaces/concept/tasking-projects-and-tasks.md
    - assistant/workspaces/concept/workspaces-api.md
tags:
    - Assistant
---

<!-- @format -->

# How can edits be audited?

## Short Answer

Edits can be audited by reviewing changesets, feature history, authorship, timestamps, source metadata, comments, geometry and attribute differences, review decisions, and export records available in Workspaces.

## Significance

An audit trail helps managers verify process compliance, investigate discrepancies, and determine which changes require clarification before release.

## What This Means

Define the audit scope, identify the workspace and source release, inspect the relevant records, compare before and after states, document findings, and preserve unresolved questions. The Application Programming Interface (API) reference also documents project- and task-level Tasking audit endpoints with paginated events, including event type, actor, time, and details.

## What This Does Not Mean

An audit does not prove that the physical condition is correct or that every edit was observed. The Tasking audit endpoints describe project and task events; the API schema does not define them as a complete record of every feature-level edit. Metadata and review records are evidence, not legal certification.

## How To Use This

Use the current interface and project acceptance criteria, sample high-risk changes, protect personal information, and record who performed the audit and when.

## Example

A manager audits a changeset by checking its contributors, sources, affected curb ramps, comments, and review outcome before authorizing export.

## Assistant Guidance

Do not claim an audit was complete without defining its scope. Cite the records and criteria, distinguish Tasking audit events from changeset history, and abstain when history or workspace access is unavailable. See the [Workspaces API documentation](https://api.workspaces.sidewalks.washington.edu/docs) for the documented audit routes.

## Related Concepts

- [How can users inspect edit history?](edit-history.md)
- [What APIs does Workspaces provide?](workspaces-api.md)
- [How are changesets tracked?](changeset-tracking.md)
- [What metadata is stored for edits?](edit-metadata.md)
