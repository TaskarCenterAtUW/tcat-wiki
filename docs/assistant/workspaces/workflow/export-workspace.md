---
uid: 9afa9a04-a794-4066-967f-6a67dc64286d
title: How do I export a workspace?
slug: export-workspace
doc_type: workflow
questions:
    - How do I export a workspace?
    - How do I download a local copy of a workspace?
    - What is the difference between Download and Upload to TDEI?
    - Does uploading a workspace to TDEI change the source workspace?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - Workspaces
    - TDEI
topics:
    - workspaces
    - tdei
    - export
    - publication-workflow
    - dataset-lineage
    - formats
    - public-vs-private-data
risk_level: high
authority_level: provisional
publication_status: draft
last_reviewed: 2026-12-11
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/workspaces/workflow/export-workspace-locally.md
    - assistant/workspaces/workflow/export-workspace-to-tdei.md
    - assistant/workspaces/concept/post-export-behavior.md
    - assistant/workspaces/concept/workspace-public-vs-private-data.md
    - assistant/workspaces/concept/dataset-lineage.md
tags:
    - Assistant
---

<!-- @format -->

# How do I export a workspace?

## Short Answer

Workspaces offers two export paths: **Download** prepares a local file, while **Upload to TDEI** creates a separate Transportation Data Exchange Initiative (TDEI) dataset and leaves the source workspace open for editing and unchanged. To download a local copy, open the workspace's actions menu on the **Dashboard**, select **Export**, choose **Download**, wait for **Save**, then select it.

## Significance

The website separates downloading a local archive from **Upload to TDEI**, which submits workspace data through a different path. Choosing the correct action avoids treating a local copy as a TDEI submission.

## What This Means

The native website download follows these steps:

1. On the Workspaces **Dashboard**, select the workspace to export, open its actions menu, and choose **Export**.
2. On the **Export Workspace** page, locate **Download** and select **Start Preparing File for Download**.
3. Wait while Workspaces prepares the file; preparation may take a minute. When the button changes to **Save**, select it to download the prepared `.zip` file to your device.
4. Workspaces processes the download as a background **Dataset-Reformat** job. Check **Jobs** in the TDEI Portal to see its status; the example job is **Completed** and shows **Download Result**.

The downloaded file depends on the workspace type. An OpenSidewalks (OSW) workspace produces a `.zip` archive; a General Transit Feed Specification (GTFS) Pathways workspace produces a GTFS Pathways Comma-Separated Values (CSV) archive.

## What This Does Not Mean

**Download** saves a local file; it does not submit a dataset to TDEI or validate, release, or publish one. For an OSW workspace, the native **Download** result is a `.zip` archive, not a single `.osm` file; a GTFS Pathways workspace produces a GTFS Pathways CSV archive. **Upload to TDEI** is separate: it creates a new TDEI dataset while leaving the source workspace open for editing and unchanged. Uploading alone does not mean the new dataset has been validated, released, or made public.

> **Aside:** If you specifically need a single `.osm` file, the [Workspaces Export Script](https://github.com/TaskarCenterAtUW/tdei-tools/blob/main/utilities/workspaces-export.ps1) from TDEI Tools is a separate option from the website's native **Download** flow.

## How To Use This

For a local copy, use **Download**. To create a TDEI dataset, choose **Upload to TDEI** and follow its on-screen requirements; see [How do I export a workspace to TDEI?](export-workspace-to-tdei.md) for required roles and post-upload verification. See the [Export a Workspace user-manual section](../../../workspaces/user-manual/export.md) for the website's export-page instructions.

## Example

The downloaded `workspace-3025-osw-export.zip` archive contains six GeoJSON files: `60416.osm.graph.nodes.geojson`, `60416.osm.graph.edges.geojson`, `60416.osm.graph.points.geojson`, `60416.osm.graph.lines.geojson`, `60416.osm.graph.zones.geojson`, and `60416.osm.graph.polygons.geojson`. The corresponding TDEI Portal job, `60416`, is listed as **Dataset-Reformat** and **Completed**, with **Download Result** available.

## Assistant Guidance

First clarify whether the user wants a local file or a TDEI dataset. For local exports, explain the website's **Dashboard** → workspace actions menu → **Export** → **Download** flow, including the preparation wait and the **Save** button. Distinguish **Download** (an OSW `.zip` or a GTFS Pathways CSV archive) from **Upload to TDEI** (a separate TDEI dataset); state that uploading leaves the source workspace open for editing and unchanged. Do not imply that a download validates or publishes data, that an upload automatically releases or makes the dataset public, or that later workspace edits update the uploaded dataset. If output-format details matter, ask whether the workspace is OSW or GTFS Pathways. If the user asks for `.osm`, do not claim the website's native **Download** provides it, and do not request Application Programming Interface (API) keys in chat. Cite this page and the linked user-manual instructions for local-download steps, and cite the linked TDEI export and post-export articles for upload requirements and outcomes. Do not infer job completion or specific output contents from a pending or failed job.

## Related Concepts

- [How can I export workspace data to a local file?](export-workspace-locally.md)
- [How do I export a workspace to TDEI?](export-workspace-to-tdei.md)
- [What happens after export to TDEI?](../concept/post-export-behavior.md)
- [How is workspace data different from public data?](../concept/workspace-public-vs-private-data.md)
- [What is dataset lineage?](../concept/dataset-lineage.md)
