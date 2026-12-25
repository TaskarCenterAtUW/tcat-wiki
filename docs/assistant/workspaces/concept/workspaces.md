---
uid: 8de5fa11-c573-42d1-8dc8-5ab84d908bbd
title: What is Workspaces?
slug: workspaces
doc_type: concept
questions:
    - What is Workspaces?
    - How do I sign in to Workspaces?
    - What should I do when my Workspaces session expires?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - Workspaces
topics:
    - workspaces
    - tdei-ecosystem
    - public-support
risk_level: low
authority_level: provisional
publication_status: draft
last_reviewed: 2026-09-29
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

# What is Workspaces?

## Short Answer

Workspaces is a web-based, sandboxed editing platform for Transportation Data Exchange Initiative (TDEI) datasets. It provides OpenStreetMap-compatible editing tools for collaborative pedestrian-data work.

## Significance

The sandbox lets jurisdictions, advocates, Geographic Information System (GIS) staff, and other contributors review and enrich data before controlled export and publication.

## What This Means

Workspaces can be created from OSM or TDEI data, edited with compatible tools such as Rapid, Java OpenStreetMap Editor (JOSM), and Accessibility Verification, Improved Validation (AVIV) ScoutRoute, configured with imagery and external-app settings, reviewed, and exported to TDEI. Web sign-in uses the **TDEI Login** Single Sign-On (SSO) flow; when a session expires, users can authenticate again and return to the page they were using. Login and logout changes synchronize across open Workspaces tabs.

## What This Does Not Mean

A workspace is not the public OSM database, a released TDEI dataset, or an automatic publication channel.

## How To Use This

Identify the workspace, project group, source dataset, editor, and publication state before interpreting an edit. Do not promise that unsaved work survives session expiry; save or submit edits before signing out or reauthenticating when possible.

## Example

A jurisdiction imports a dataset into a workspace, reviews pedestrian edits, and exports an approved version to TDEI.

## Assistant Guidance

Always state whether a fact concerns the sandbox, source dataset, export, or public release. Ask for the environment when User Interface (UI) behavior may differ.

## Related Concepts

- [How is workspace data different from public data?](workspace-public-vs-private-data.md)
- [How do I export a workspace?](../workflow/export-workspace.md)
