---
uid: 5f372d9f-4ee7-489f-9c5c-98bd4a1c7c9a
title: What attributes are collected for crossings?
slug: crossing-attributes
doc_type: concept
questions:
    - What attributes are collected for crossings?
    - How are crossings defined in OS-CONNECT?
    - What is a crossing in OpenSidewalks data?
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
    - editing
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-11-24
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/os-connect/concept/pedestrian-feature-attributes.md
    - assistant/os-connect/concept/curb-ramp-attributes.md
    - assistant/os-connect/concept/intersection-attributes.md
    - assistant/os-connect/concept/os-connect-entities-and-attributes.md
    - assistant/os-connect/concept/crossing-edge.md
    - assistant/os-connect/concept/included-infrastructure-types.md
tags:
    - Assistant
---

<!-- @format -->

# What attributes are collected for crossings?

## Short Answer

In OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT), which follows the OpenSidewalks schema, a crossing is (part of) the centerline of a pedestrian street crossing. It exists only on the road surface, from curb to curb, and is identified by `highway=footway` and `footway=crossing`. The `crossing:markings` field records whether the crossing has surface markings, and the OS-CONNECT Data Viewer shows marked and unmarked crossings as separate categories.

Crossing records may include fields describing location, geometry, crossing type, connections, control or signal information, surface or access conditions, and relationships to nearby pedestrian features. The exact fields and allowed values depend on the OpenSidewalks schema and dataset release.

## Significance

Crossing attributes help users and network processes distinguish a pedestrian movement across a roadway from the sidewalks or paths that approach it.

## What This Means

Read the field definitions and release metadata together. Check whether a value is observed, inferred, required, optional, or missing, and preserve unknown values instead of filling them by assumption.

Because a crossing is connected to the street network, it is represented by at least two edges: one from the first curb interface to the street centerline and one from the street centerline to the second curb interface. A crossing does not connect directly to a sidewalk centerline; a short footway joins the two. `crossing:markings=yes` means the crossing has markings of an unspecified type, `no` means it has none, and other values such as `zebra` or `lines` name the marking type.

## What This Does Not Mean

The presence of a crossing record does not prove that the crossing is safe, accessible, signalized, or usable for every traveler. A list of fields is not a complete inventory of all crossing conditions.

## How To Use This

Use the exact schema documentation for the release, record the source and version, and validate important crossings with imagery, local records, or field observations.

## Example

A crossing has geometry connecting two sidewalk approaches and a field describing its crossing type. An analyst can use that information to screen connectivity, but still needs local evidence for current accessibility.

## Assistant Guidance

Name the attribute and its definition rather than inferring meaning from a field name. Abstain when the release, schema, or value domain is not known.

## Related Concepts

- [What attributes are included for pedestrian features?](pedestrian-feature-attributes.md)
- [What attributes are collected for curb ramps?](curb-ramp-attributes.md)
- [What attributes are collected for intersections?](intersection-attributes.md)
- [OS-CONNECT entities and collected attributes](os-connect-entities-and-attributes.md)
- [What is a crossing edge?](crossing-edge.md)
- [OpenSidewalks Schema: Crossing](../../../opensidewalks/schema/index.md#crossing)
