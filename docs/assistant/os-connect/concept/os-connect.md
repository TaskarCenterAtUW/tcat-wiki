---
uid: 90b52cda-ebcb-482f-bc5e-8aedb7af6b9b
title: What is OS-CONNECT?
slug: os-connect
doc_type: concept
questions:
    - What is OS-CONNECT?
    - What does WSP mean in OS-CONNECT dataset names?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - OS-CONNECT
topics:
    - os-connect
    - os-connect-overview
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
    - assistant/os-connect/index.md
    - assistant/os-connect/concept/viewer-overview.md
    - assistant/os-connect/concept/included-infrastructure-types.md
tags:
    - Assistant
---

<!-- @format -->

# What is OS-CONNECT?

## Short Answer

OS-CONNECT (OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit) is a high-resolution, connected pedestrian network dataset for Washington State. It describes sidewalks, crossings, footways, curbs, traffic islands, and related pedestrian infrastructure. For the full list of feature categories shown in the OS-CONNECT Data Viewer, see [What kinds of pedestrian infrastructure are included?](included-infrastructure-types.md)

## Significance

Connected network data supports pedestrian routing, accessibility analysis, transportation planning, and data-quality review.

## What This Means

The datasets are produced under the Washington State Proviso (WSP), and each dataset name starts with that prefix. Names follow the pattern `WSP_NAME_TYPE`, for example `WSP_Spokane_City`, where `NAME` is the jurisdiction or area and the `TYPE` suffix indicates the covered area: `City`, `UGA` (Urban Growth Area), `UI` (unincorporated area), `County`, or `CDP` (Census-Designated Place). The data is published through the Transportation Data Exchange Initiative (TDEI) and can be explored using the OS-CONNECT Data Viewer.

## What This Does Not Mean

OS-CONNECT does not certify legal compliance, physical accessibility, or current conditions. Coverage and attributes depend on the dataset version, source, and jurisdiction.

## How To Use This

Check the dataset or extract for its geographic scope, upload date, version, and its quality assurance and quality control (QA/QC) report before using data for planning or analysis.

## Example

A planner searches for a city dataset, inspects its pedestrian features, opens its QA/QC report, and checks the dataset version before using OS-CONNECT data to support analysis or planning workflows.

## Assistant Guidance

Ask for the jurisdiction, dataset ID or name, version, timestamp, and intended use. When asked which features OS-CONNECT contains, list every category from [What kinds of pedestrian infrastructure are included?](included-infrastructure-types.md) rather than a partial list with a count. Do not answer legal compliance questions from OS-CONNECT metrics alone.

## Related Concepts

- [What am I looking at in the viewer?](viewer-overview.md)
- [How should completeness scores be interpreted?](completeness-score-interpretation.md)
- [What kinds of pedestrian infrastructure are included?](included-infrastructure-types.md)
