---
uid: f487edfc-238c-439e-85ad-17865ee31fc1
title: What happens when imagery is outdated?
slug: outdated-imagery
doc_type: concept
questions:
    - What happens when imagery is outdated?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - OS-CONNECT
topics:
    - os-connect
    - imagery
    - data-freshness
risk_level: high
authority_level: explanatory
publication_status: draft
last_reviewed: 2026-10-26
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/os-connect/index.md
    - assistant/os-connect/concept/map-layers.md
    - assistant/os-connect/workflow/report-data-error.md
tags:
    - Assistant
---

<!-- @format -->

# What happens when imagery is outdated?

## Short Answer

The viewer documents a known imagery shift that can make mapped edges appear misaligned with the Imagery basemap.

## Significance

Users may mistake a basemap offset for an error in OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT) data.

## What This Means

Compare the Raster basemap, imagery alignment, dataset version, and feature geometry before reporting a mapping error.

## What This Does Not Mean

Imagery misalignment is not by itself proof of a source-data error, and an aligned image is not proof that the feature is current.

## How To Use This

Use Raster for clearer feature inspection and Imagery for comparison. Report an issue when the mapped geometry remains wrong after accounting for the known shift.

## Example

A sidewalk appears shifted against the Imagery basemap. The user notes which basemap is active and checks the map context before reporting an issue, without treating imagery alignment alone as proof that the network geometry is wrong.

## Assistant Guidance

Ask which basemap is active and whether the issue is reproducible across sources.

## Related Concepts

- [What are the different map layers?](map-layers.md)
- [How do I report an error?](../workflow/report-data-error.md)
