---
uid: e6537f55-e706-4a85-bcfe-d3f11da10a17
title: How can I export workspace data to a local file?
slug: export-workspace-locally
doc_type: workflow
questions:
    - How can I export workspace data to a local file?
    - How do I download an OSW or GTFS Pathways file from a workspace?
    - Can I export a workspace as an .osm file?
    - Does Download upload my workspace to TDEI?
audiences:
    - developer
products:
    - Workspaces
topics:
    - workspaces
    - export
    - formats
risk_level: medium
authority_level: explanatory
publication_status: draft
last_reviewed: 2026-12-11
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/workspaces/workflow/export-workspace.md
    - assistant/workspaces/concept/workspace-editing-boundary.md
tags:
    - Assistant
---

<!-- @format -->

# How can I export workspace data to a local file?

## Short Answer

Use **Download** on the workspace's **Export Workspace** page to save a local file. It prepares a `.zip` containing OpenSidewalks (OSW) data for an OSW workspace or a General Transit Feed Specification (GTFS) Pathways Comma-Separated Values (CSV) archive for a General Transit Feed Specification, Pathways Extension (GTFS-Pathways) workspace. It does not produce an `.osm` file; for that format, follow the [Workspace Export Guide](../../../workspaces/tutorial/workspace-export.md).

## Significance

The **Download** and **Upload to TDEI** options have different outcomes. Choosing the local-download route helps users get a file without confusing it with starting a Transportation Data Exchange Initiative (TDEI) upload.

## What This Means

For an OSW workspace, the downloaded `.zip` contains workspace data converted to OSW. For a GTFS-Pathways workspace, **Download** provides a GTFS Pathways CSV archive. Workspaces prepares the file first; the button changes to **Save** when it is ready, which may take a minute.

## What This Does Not Mean

Choosing **Download** does not use the separate **Upload to TDEI** option or submit a new dataset to TDEI. **Download** also does not produce an `.osm` file.

## How To Use This

For the User Interface (UI) download route, follow the [Export a Workspace user-manual section](../../../workspaces/user-manual/export.md):

1. Open the workspace from the Dashboard, open its actions menu, and select the export option.
2. On the **Export Workspace** page, select **Download**, then select **Start Preparing File for Download**.
3. Keep the page open while Workspaces prepares the file. When the button changes to **Save**, select it to download the file to your device.

For an `.osm` file, use the Workspaces Export Script or Application Programming Interface (API) instructions in the [Workspace Export Guide](../../../workspaces/tutorial/workspace-export.md).

## Example

A developer needs a local copy of an OSW workspace. They select **Download**, wait for the button to change to **Save**, and download the resulting `.zip` to their device instead of selecting **Upload to TDEI**.

## Assistant Guidance

Ask whether the user needs an OSW `.zip`, a GTFS Pathways CSV archive, or an `.osm` file. Cite this page and the linked user manual for UI download instructions; cite the [Workspace Export Guide](../../../workspaces/tutorial/workspace-export.md) for `.osm` instructions. For environment-specific `.osm` commands, ask which environment the user is using. Do not request or repeat API keys, or infer workspace IDs, bounding boxes, or endpoint values. If the required format or environment is missing, ask for context or abstain from command details.

## Related Concepts

- [How do I export a workspace?](../workflow/export-workspace.md)
- [Where are TDEI datasets edited?](../concept/workspace-editing-boundary.md)
