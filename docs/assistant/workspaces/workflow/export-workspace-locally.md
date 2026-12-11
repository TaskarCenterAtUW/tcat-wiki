---
uid: e6537f55-e706-4a85-bcfe-d3f11da10a17
title: How can I export workspace data to a local file?
slug: export-workspace-locally
doc_type: workflow
questions:
    - How can I export workspace data to a local file?
audiences:
    - developer
products:
    - Workspaces
topics:
    - workspaces
    - export
    - formats
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-05-12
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

# How can I export workspace data to a local file?

## Short Answer

Use **Download** on the workspace's **Export Workspace** page to save a `.zip` file without sending it to TDEI: OSW data for an OSW workspace, or a GTFS Pathways CSV archive for a GTFS-Pathways workspace. For an `.osm` file, use the Workspaces Export Script or the API steps in the [Workspace Export Guide](../../../workspaces/tutorial/workspace-export.md).

## Significance

Local export supports developer inspection and use in other tools.

## What This Means

Choose the desired output format and preserve the workspace source and version. **Download** may take a minute to prepare; when the file is ready, the button changes to **Save**.

## What This Does Not Mean

A local export does not publish or synchronize the workspace.

## How To Use This

Use the current utility instructions and protect any private data.

## Example

A developer runs the Workspaces Export Script to save a workspace as an `.osm` file and inspect it in another editor.

## Assistant Guidance

Ask which format and environment are involved before giving command details.

## Related Concepts

- [Where are TDEI datasets edited?](../concept/workspace-editing-boundary.md)
