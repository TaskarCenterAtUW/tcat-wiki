---
uid: 5cd6f50d-4bf8-49ec-a4a3-277c6bb468ea
title: Is app access enabled by default for a new workspace?
slug: workspace-app-access-default
doc_type: concept
questions:
    - Is app access enabled by default for a new workspace?
audiences:
    - developer
    - jurisdiction
products:
    - Workspaces
    - AVIV ScoutRoute
topics:
    - workspaces
    - aviv-scoutroute
    - configuration
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-06-30
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages: []
tags:
    - Assistant
---

<!-- @format -->

# Is app access enabled by default for a new workspace?

## Short Answer

No. A new workspace has external app access disabled. A workspace owner or project group admin must turn on **Publish this workspace for external apps** in Workspace Settings before the workspace appears in Accessibility Verification, Improved Validation (AVIV) ScoutRoute.

## Significance

This explains why a valid workspace may not appear in the mobile app.

## What This Means

Turn on **Publish this workspace for external apps**, configure quests, select **Save**, and confirm project group membership before testing. The app lists only OpenSidewalks workspaces.

## What This Does Not Mean

App enablement does not make the workspace public. The Dashboard shows **App Access** as **Public** once the setting is on, but the workspace is still listed only for members of its project group.

## How To Use This

Check **App Access** under **Workspace Information** on the Dashboard, or the **External Apps** section of [Workspace Settings](../../../workspaces/user-manual/settings/general.md).

## Example

A project creates a workspace, enables app access, and then makes its quest definition available.

## Assistant Guidance

Ask for workspace settings and project membership before diagnosing missing app access.

## Related Concepts

- [What is an app-enabled workspace?](../../aviv-scoutroute/concept/app-enabled-workspaces.md)
