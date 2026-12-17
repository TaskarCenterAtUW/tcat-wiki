---
uid: 34430d5c-010a-42e3-b3a7-f67b5c5462a5
title: What are the different workspace creation methods?
slug: workspace-creation-methods
doc_type: concept
questions:
    - What are the different workspace creation methods?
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
last_reviewed: 2026-11-24
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/workspaces/index.md
    - assistant/workspaces/workflow/create-workspace.md
    - assistant/workspaces/workflow/create-workspace-from-tdei.md
tags:
    - Assistant
---

<!-- @format -->

# What are the different workspace creation methods?

## Short Answer

Workspaces can be created as a blank workspace, from a Transportation Data Exchange Initiative (TDEI) dataset, or from a supported uploaded data file. The current user manual lists OpenSidewalks and General Transit Feed Specification (GTFS) Pathways for blank and file-based creation; TDEI datasets also include Flex, but the manual does not document Flex as a blank or file-upload option.

## Significance

Choosing the method affects lineage, conversion, scope, and the steps required before editing.

## What This Means

Choose a blank workspace when starting without map data, a TDEI source when using a managed dataset, or a file workflow when starting from a supported local package. The title-availability check is scoped to the selected project group. A duplicate-title warning or a failed availability check does not prevent submission; use a distinct title when it will help identify the workspace.

## What This Does Not Mean

The creation method does not guarantee identical metadata, freshness, permissions, or publication results.

## How To Use This

Ask where the data currently lives, its format, and the desired destination before recommending a method.

## Example

A team creates a blank workspace before data is ready, while another converts an OpenStreetMap (OSM) extract to OpenSidewalks format and creates a workspace from file.

## Assistant Guidance

Cite the current creation workflow and abstain if the source format or environment is unknown.

## Related Concepts

- [How do I create a workspace?](../workflow/create-workspace.md)
- [How do I create a workspace from TDEI?](../workflow/create-workspace-from-tdei.md)
- [What sources and dataset types can create a workspace?](workspace-source-options.md)
