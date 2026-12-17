---
uid: 03dd0763-74cb-4850-aefd-0ac01f4e4920
title: What is Rapid 2 versus Rapid 3?
slug: rapid-versions
doc_type: concept
questions:
    - What is Rapid 2 versus Rapid 3?
    - What is the difference between Rapid 2 and Rapid 3?
    - Should I use Rapid 2 or Rapid 3?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - Workspaces
topics:
    - workspaces
    - editing
    - osm-interoperability
    - accessibility-data
risk_level: low
authority_level: provisional
publication_status: draft
last_reviewed: 2026-12-11
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/workspaces/concept/rapid.md
    - assistant/workspaces/concept/compatible-editors.md
    - assistant/workspaces/concept/workspace-editing-boundary.md
tags:
    - Assistant
---

<!-- @format -->

# What is Rapid 2 versus Rapid 3?

## Short Answer

Rapid 2 and Rapid 3 are two versions of the Rapid editor that Workspaces embeds. For OpenSidewalks (OSW) workspaces, Workspaces opens Rapid 3 by default and keeps Rapid 2 available as a legacy choice. General Transit Feed Specification, Pathways Extension (GTFS-Pathways) workspaces open in Rapid 3 with General Transit Feed Specification (GTFS) Pathways presets, and flex workspaces open in the separate Pathways editor; neither offers a version choice.

## Significance

Version distinctions matter when following instructions, comparing screenshots, or diagnosing an editor or workspace behavior. Older guidance and workshop notes may describe Rapid 2 as the usual or more stable choice; that no longer matches the default in Workspaces.

## What This Means

For an OSW workspace, the editor buttons in Workspaces (for example **Rapid Editor** on the Dashboard, **Edit Here** in Review, and **Map a Task** or **Validate Task** in a Tasking project) open Rapid 3. Their menus list **Rapid 3 (default)** first and **Rapid 2 (legacy)** second, so a user can still open the same workspace or task in Rapid 2.

For a GTFS-Pathways workspace, Rapid 3 loads GTFS Pathways presets in place of the OpenStreetMap (OSM) presets and shows a level panel beside the editor. Where Rapid 3 is not available, Workspaces falls back to the Pathways editor.

## What This Does Not Mean

A feature documented for one Rapid version is not automatically available in the other, and neither version validates on-the-ground accessibility or publishes edits to Transportation Data Exchange Initiative (TDEI), OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT), or OpenStreetMap. Rapid 2 being listed as legacy does not mean it has been removed from Workspaces.

## How To Use This

Identify the workspace type and which version the user opened before applying version-specific instructions. Use Rapid 3 unless a task or team guidance calls for Rapid 2, test a small edit, and review results before export.

## Example

A mapper opens an OSW workspace from the Dashboard and Rapid 3 starts. A teammate following older screenshots expects the Rapid 2 interface, so they open the **Rapid Editor** menu and select **Rapid 2 (legacy)** for the same workspace.

## Assistant Guidance

Ask which workspace type and Rapid version the user is in. Describe Rapid 3 as the default for OSW workspaces and Rapid 2 as the legacy option. Do not invent other differences between the versions; cite current Rapid or Workspaces documentation and abstain when the version or environment is unknown.

## Related Concepts

- [What is Rapid?](rapid.md)
- [What editors work with Workspaces?](compatible-editors.md)
- [Where are TDEI datasets edited?](workspace-editing-boundary.md)
