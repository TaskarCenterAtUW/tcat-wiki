---
uid: 2c004a6d-ce79-4e97-8e51-32c84268c974
title: How are crossings inferred?
slug: crossing-inference
doc_type: concept
questions:
    - How are crossings inferred?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - OS-CONNECT
topics:
    - os-connect
    - crossings
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-12-02
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/os-connect/concept/crossing-edge.md
    - assistant/os-connect/concept/complex-intersection-handling.md
    - assistant/os-connect/concept/confidence-measures.md
tags:
    - Assistant
---

<!-- @format -->

# How are crossings inferred?

## Short Answer

Crossings may be inferred from pedestrian geometry, roadway relationships, imagery, source inventories, or processing rules. The exact method is release-specific, and an inferred crossing should be distinguished from a directly observed or agency-confirmed feature. Whether a driveway or property entrance counts as a crossing can vary by jurisdiction and purpose; do not assume a universal threshold.

## Significance

Inference can help construct a connected pedestrian graph where source data do not explicitly encode every relationship. It also introduces uncertainty that should be visible during review.

## What This Means

Check the inference method, source dates, geometry, confidence information, and validation status. When classifying a driveway, parking-lot entrance, or other access point, check the jurisdiction's definition and the dataset's criteria rather than applying a threshold from another jurisdiction. Inspect complex intersections and important routes locally, and preserve whether a feature was inferred or confirmed.

## What This Does Not Mean

An inferred connection between two sidewalk approaches can identify a candidate crossing for network analysis. It does not prove that the crossing is marked, accessible, safe, or currently present.

## How To Use This

Inference is not field observation, legal certification, or a guarantee that the network is complete. Absence of an inferred crossing does not prove that no crossing exists.

## Example

Use inferred features for screening with appropriate caveats, compare them against imagery or local records, and report specific omissions or false connections through the current channel.

## Assistant Guidance

Name the source and method, distinguish inferred from observed information, and ask for the jurisdiction and purpose when a crossing definition is unclear. Do not generalize local legal thresholds or make definitive claims when processing or validation evidence is unknown.

## Related Concepts

- [What is a crossing edge?](crossing-edge.md)
- [How are complex intersections handled?](complex-intersection-handling.md)
- [What confidence measures exist?](confidence-measures.md)
