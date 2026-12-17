---
uid: 299c33bf-9f17-4b43-a5e9-91cf8b24ff82
title: How do I create a workspace?
slug: create-workspace
doc_type: workflow
questions:
    - How do I create a workspace?
    - What roles do I need to create a workspace?
    - Why can't I create a workspace?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - Workspaces
topics:
    - workspaces
    - onboarding
    - project-groups
    - workspace-management
risk_level: low
authority_level: provisional
publication_status: draft
last_reviewed: 2026-09-29
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/workspaces/index.md
    - assistant/workspaces/concept/workspace-creation-methods.md
    - assistant/workspaces/concept/workspace-creation-mechanics.md
    - assistant/workspaces/concept/project-group-and-workspace-roles.md
tags:
    - Assistant
---

<!-- @format -->

# How do I create a workspace?

## Short Answer

Choose **Blank Workspace**, **From TDEI**, or **From File**. Provide a title and project group, supply a source dataset or file when required, submit the request, and verify the result in the dashboard. Record the source, version, environment, and workspace ID.

## Significance

A consistent creation preflight protects lineage and prevents teams from editing the wrong source or project.

## What This Means

To create a workspace, you need one of these Transportation Data Exchange Initiative (TDEI) roles in the selected project group: Point of Contact (POC), or the data generator role for the workspace's dataset type, such as `osw_data_generator` for OpenSidewalks. The **Project Group** list shows only groups where you hold one of these roles, and **Create Workspace** appears in the navigation bar only when you hold one in at least one project group. The TDEI admin role alone does not allow workspace creation.

Check permissions, source format, dataset scope, title, project group, and current environment before submitting. The duplicate-title warning checks the selected project group but does not block creation; creation can continue if the availability check fails.

## What This Does Not Mean

Creation does not guarantee successful conversion, current data, access for every collaborator, or publication.

## How To Use This

Use the Workspaces creation option matching the source. A blank workspace starts with no map data. Preserve any conversion errors and do not retry blindly if the source or destination is uncertain.

## Example

A team chooses **From File** for a prepared dataset, creates the workspace, waits for processing, and confirms the new workspace before inviting editors.

## Assistant Guidance

Cite the relevant creation method and abstain when the source or environment is unspecified. When someone cannot create a workspace, ask whether **Create Workspace** appears in their navigation bar and which roles they hold in the project group. A project group's Point of Contact assigns roles on the TDEI Portal **Members** page ([TDEI Portal Members manual](../../../tdei/portal/user-manual/members.md)).

## Related Concepts

 - [What are the workspace creation methods?](../concept/workspace-creation-methods.md)
 - [What happens during creation?](../concept/workspace-creation-mechanics.md)
 - [How do TDEI project group roles differ from Workspaces roles?](../concept/project-group-and-workspace-roles.md)
