---
uid: f88d9666-fa8a-4e10-a8ad-0d1c74b6875f
title: Workspaces public vs private data
slug: workspace-public-vs-private-data
doc_type: concept
questions:
    - How does public data differ from private data in Workspaces?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - Workspaces
topics:
    - workspaces
    - public-vs-private-data
    - sandbox-governance
risk_level: high
authority_level: provisional
publication_status: draft
last_reviewed:
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages: []
tags:
    - Assistant
---

<!-- @format -->

# Workspaces public vs private data

## Short Answer

Workspace data is sandboxed and may be private to its project group until explicitly exported and published through the applicable Transportation Data Exchange Initiative (TDEI) workflow.

## Significance

The boundary protects review, collaboration, and controlled release while edits are being prepared.

## What This Means

Users can edit and review workspace data without changing the public source or released dataset. Two separate steps are easy to confuse:

- **Publish this workspace for external apps**, in Workspace Settings, makes the workspace available in Accessibility Verification, Improved Validation (AVIV) ScoutRoute to members of its project group.
- Exporting to TDEI and releasing the dataset there is what makes the data available outside the project group.

## What This Does Not Mean

Private workspace data is not automatically public. Turning on **Publish this workspace for external apps** does not release anything in TDEI, even though the Dashboard then shows **App Access** as **Public**.

## How To Use This

Check project-group membership, workspace access, external-app settings, export state, and TDEI release status separately.

## Example

A team tests a sidewalk edit privately, reviews it, exports it, and publishes a new TDEI version only after approval.

## Assistant Guidance

Ask which audience, environment, and release state are involved. Do not promise public visibility from a saved edit.

## Related Concepts

- [What is Workspaces?](workspaces.md)
- [What is TDEI dataset visibility?](../../tdei/concept/dataset-visibility.md)
