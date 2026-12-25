---
uid: 065a1945-3801-4b06-b375-8b44ab3420df
title: How do TDEI jurisdiction datasets differ in coverage?
slug: jurisdiction-dataset-coverage
doc_type: concept
questions:
    - How do city, UGA, county, and statewide TDEI datasets differ?
audiences:
    - planner
    - jurisdiction
products:
    - TDEI
    - OS-CONNECT
topics:
    - tdei
    - os-connect
    - dataset-lineage
    - comparison
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-12-02
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages: []
tags:
    - Assistant
---

<!-- @format -->

# How do TDEI jurisdiction datasets differ in coverage?

## Short Answer

City, urban growth area, county, and statewide datasets represent different geographic scopes and may be released at different times.

## Significance

Choosing the wrong scope can exclude needed connections or include unrelated areas.

## What This Means

Select the dataset based on purpose, geography, version, and update date.

## What This Does Not Mean

A county dataset is not automatically the latest or a superset of every current city release.

## How To Use This

Check the dataset name, boundary, version, and portal update metadata. A metadata download may contain a dataset-area polygon nested within the metadata's JavaScript Object Notation (JSON) structure; verify whether it represents the area where work was completed before treating it as a completion boundary.

## Example

A construction project crossing counties may merge current county releases rather than use an older statewide release.

## Assistant Guidance

Ask for the intended geography and purpose before recommending a dataset.

## Related Concepts

- [How should I choose a TDEI dataset version?](dataset-version-selection.md)
