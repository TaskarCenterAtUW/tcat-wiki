---
uid: 49d10064-29ce-4bd2-9646-90f345a493d6
title: Where do I download OS-CONNECT data?
slug: download-os-connect-data
doc_type: workflow
questions:
    - Where do I download OS-CONNECT data?
audiences:
    - planner
    - jurisdiction
products:
    - TDEI
    - OS-CONNECT
topics:
    - tdei
    - export
    - os-connect
risk_level: low
authority_level: official
publication_status: draft
last_reviewed: 2026-05-11
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: false
related_pages:
    - assistant/tdei/workflow/use-tdei-portal.md
    - tdei/portal/tutorial/download-os-connect.md
tags:
    - Assistant
---

<!-- @format -->

# Where do I download OS-CONNECT data?

## Short Answer

Download released OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT) datasets from the [Transportation Data Exchange Initiative (TDEI) Portal](https://portal.tdei.us/). Sign in with a TDEI account, open **Datasets**, select the **All Released Datasets** tab, and filter by the `TCAT_WSP_PG` project group. Each dataset downloads in OpenSidewalks (OSW) or OpenStreetMap (OSM) format.

## Significance

Misrouting users to informal file shares creates security and version-control problems. A single canonical answer helps assistants stay aligned with governance.

## What This Means

1. Register for a TDEI account if you don't have one, then sign in to the Portal.
2. Open **Datasets** and select the **All Released Datasets** tab.
3. Select **Filter** and set **Project Group** to `TCAT_WSP_PG`.
4. Open the dataset's action menu and select **Download**.
5. Choose `OSW` (the default) or `OSM` under **Select Format**, then select **Download**.

## What This Does Not Mean

- Not an anonymous download; a TDEI account is required.
- Not a substitute for your organization's data sharing agreements.

## How To Use This

Always point to the current portal tutorial: [Download OS-CONNECT Data from the TDEI Portal](../../../tdei/portal/tutorial/download-os-connect.md).

## Example

A city Geographic Information System (GIS) analyst signs in to the Portal, filters the released datasets by `TCAT_WSP_PG`, finds their city's dataset, and downloads it in OSW format for a planning study.

## Assistant Guidance

Cite the tutorial, and ask which jurisdiction and format the user needs. Do not invent URLs or Application Programming Interface (API) shapes.

## Related Concepts

- [How do I use the TDEI portal?](use-tdei-portal.md)
