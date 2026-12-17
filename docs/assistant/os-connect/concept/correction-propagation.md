---
uid: cfc91197-0cc1-40be-aefb-2d17b8d14c1d
title: Does a correction update OS-CONNECT or OpenStreetMap?
slug: correction-propagation
doc_type: concept
questions:
    - Does a correction update OS-CONNECT, OpenStreetMap, TDEI, or all of them?
    - Does a correction update OS-CONNECT or OpenStreetMap?
    - Does a correction update OS-CONNECT or OSM?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - OS-CONNECT
topics:
    - os-connect
    - openstreetmap
    - feedback
    - stewardship
    - osm-interoperability
risk_level: medium
authority_level: explanatory
publication_status: draft
last_reviewed: 2026-10-26
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/os-connect/concept/correction-release-lag.md
    - assistant/os-connect/concept/issue-report-follow-up.md
    - assistant/tdei/concept/released-dataset.md
tags:
    - Assistant
---

<!-- @format -->

# Does a correction update OS-CONNECT or OpenStreetMap?

## Short Answer

An update to an OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT) dataset does not directly update OpenStreetMap (OSM), Transportation Data Exchange Initiative (TDEI), or every downstream product. The [viewer feedback manual](../../../os-connect/data-viewer/user-manual/feedback.md) explains how to submit an issue but does not document how reports are reviewed, how changes are incorporated into source data or a release, or when downstream products refresh.

## Significance

Clear lineage and propagation understanding prevents users from treating a report in one viewer as a requested synchronized edit everywhere.

## What This Means

OS-CONNECT and OpenStreetMap are separate datasets. TDEI manages datasets and releases, while the OS-CONNECT viewer presents pedestrian network data; the available viewer manual does not explain how a submitted report leads to an update in either system.

## What This Does Not Mean

- A correction made in OS-CONNECT does not directly edit OpenStreetMap.
- A report or source edit does not automatically update TDEI or a released dataset.
- A release update does not prove that every downstream product has refreshed.

## How To Use This

Identify which system contains the reported problem, which dataset version is involved, and which release or downstream product the user means. Verify each stage separately instead of assuming synchronization.

## Example

An agency staffer verifies that a correction is present in a later OS-CONNECT release, then separately checks whether the source data, TDEI record, and downstream application have corresponding updates.

## Assistant Guidance

Do not infer synchronization across platforms without an explicit documented workflow and release evidence. Cite this page when explaining the distinction, and ask which system and version the user is referring to.

## Related Concepts

- [Correction release lag](correction-release-lag.md)
