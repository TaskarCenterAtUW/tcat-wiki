---
uid: f9ddd765-ced4-4e75-b325-bdd0b685d800
title: How often is AccessMap updated?
slug: update-cadence
doc_type: concept
questions:
    - How often is AccessMap updated?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - AccessMap
topics:
    - accessmap
    - data-freshness
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-10-29
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/accessmap/concept/data-sources.md
    - assistant/accessmap/concept/local-datasets-routing-quality.md
    - assistant/cross-platform/concept/data-freshness.md
tags:
    - Assistant
---

<!-- @format -->

# How often is AccessMap updated?

## Short Answer

AccessMap's update timing depends on the source dataset, processing workflow, and product release. Do not assume a single real-time or universal cadence without current version-specific documentation.

## Significance

Freshness affects route interpretation, especially when construction, new infrastructure, or corrected accessibility information matters.

## What This Means

- Check the dataset and product version or date.
- Compare the release information with the date of the observed condition.
- Report stale or incorrect data through the current feedback path.

OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT) source-data changes and AccessMap updates are separate steps. An OS-CONNECT dataset may be re-released after a reported issue is corrected or jurisdictional data is incorporated, but AccessMap may need a separate update to use that version. No guaranteed propagation time is defined.

## What This Does Not Mean

An update date does not prove that every local feature was recently surveyed or that downstream products have refreshed. A current release can still contain gaps or errors.

## How To Use This

Record the version and access date in analyses and ask the responsible steward when a current cadence is required.

## Example

An agency sees a recently released map but knows that construction changed a crossing afterward. It records the release date and verifies the site rather than assuming the map is current.

## Assistant Guidance

Do not invent a schedule or claim real-time coverage. Cite release metadata, ask for the location and version, and abstain when freshness cannot be verified.

## Related Concepts

- [AccessMap data sources](data-sources.md)
- [Local datasets and routing quality](local-datasets-routing-quality.md)
- [Data freshness](../../cross-platform/concept/data-freshness.md)
