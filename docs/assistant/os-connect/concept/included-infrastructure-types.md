---
uid: c32dabcf-84ae-4926-8d01-fe2906b4b51b
title: What kinds of pedestrian infrastructure are included?
slug: included-infrastructure-types
doc_type: concept
questions:
    - What kinds of pedestrian infrastructure are included?
    - What kinds of features are in the OS-CONNECT pedestrian data?
    - What feature types does the OS-CONNECT Data Viewer show?
    - What is a sidewalk in OS-CONNECT?
    - What is a footway in OS-CONNECT?
    - What is a traffic island in OS-CONNECT?
    - What is the difference between a lowered, flush, and raised kerb?
    - What does Others mean in the OS-CONNECT Data Viewer?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - OS-CONNECT
topics:
    - os-connect
    - formats
risk_level: medium
authority_level: explanatory
publication_status: draft
last_reviewed: 2026-12-02
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/os-connect/index.md
    - assistant/os-connect/concept/attribute-documentation-location.md
    - assistant/os-connect/concept/crossing-attributes.md
    - assistant/os-connect/concept/sidewalk-attributes.md
    - assistant/os-connect/concept/curb-ramp-attributes.md
tags:
    - Assistant
---

<!-- @format -->

# What kinds of pedestrian infrastructure are included?

## Short Answer

The viewer manual documents nine displayed categories, which are eight specific feature types plus **Others**: sidewalks, marked crossings, unmarked crossings, footways, lowered kerbs, flush kerbs, raised kerbs, traffic islands, and **Others**. Its tag descriptions identify sidewalks, crossings, footways, curbs, and traffic islands using `highway`, `footway`, `crossing:markings`, `barrier`, and `kerb` values.

## Significance

Feature categories help users interpret the rendered network and select the attributes relevant to a question.

## What This Means

Each category follows an OpenSidewalks (OSW) schema entity. Paths are drawn as lines along their centerline, and kerbs are drawn as points where two paths meet.

- **Sidewalk**: the centerline of a sidewalk, a designated pedestrian path to the side of a street. Tagged `highway=footway` + `footway=sidewalk`. Drawn as a line.
- **Crossing (marked)** and **Crossing (unmarked)**: (part of) the centerline of a pedestrian street crossing, on the road surface only, from curb to curb. Tagged `highway=footway` + `footway=crossing`; the viewer shows `crossing:markings=yes` as marked and `crossing:markings=no` as unmarked. Drawn as a line of at least two segments, curb to street centerline to curb, joined to the sidewalk by a short footway.
- **Footway**: the centerline of a dedicated pedestrian path that is not a sidewalk, crossing, or traffic island, such as a path through a park or the short link between a sidewalk and a crossing. Tagged `highway=footway` with no `footway=*` subtag. Drawn as a line.
- **Kerb (lowered)**: a curb ramp, also called a curb cut, where the curb is lowered so people can roll between two paths. Tagged `barrier=kerb` + `kerb=lowered`. Drawn as a point where the two paths meet, usually at the end of a crossing.
- **Kerb (flush)**: a place where someone might expect a curb but there is no raised step, such as where a crossing meets a footway. Tagged `barrier=kerb` + `kerb=flush`. Drawn as a point.
- **Kerb (raised)**: a full-height curb between two paths, such as between a crossing and a sidewalk; it can be a barrier to wheelchair users. Tagged `barrier=kerb` + `kerb=raised`. Drawn as a point on top of the curb.
- **Traffic island**: the centerline of a footway across a raised island that splits a long or busy crossing into two or more crossings. Tagged `highway=footway` + `footway=traffic_island`. Drawn as a line; a person crossing moves sidewalk → footway → crossing → traffic island → crossing → footway → sidewalk.
- **Others**: any displayed feature whose tags match none of the eight types above. The viewer manual does not list which features these are. The OSW schema also defines entities such as steps (`highway=steps`), pedestrian streets (`highway=pedestrian`), living streets, and rolled or untyped curbs (`kerb=rolled`, or `barrier=kerb` alone).

## What This Does Not Mean

A painted or hatched area alone does not establish that OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT) represents a traffic island; physical separation, the feature's role in the crossing movement, and nearby pedestrian connections can affect its representation. The categories do not prove that every feature is mapped, correctly tagged, or accessible to every traveler.

## How To Use This

Use the feature type with the selected feature's attributes, geometry, dataset version, and Quality Assurance and Quality Control (QA/QC) context.

## Example

A marked crossing appears separately from an unmarked crossing so users can inspect its tags and mapped connectivity.

## Assistant Guidance

Ask which viewer category and schema version are involved. Do not infer a missing category means the physical feature is absent. When listing the categories, name all nine; do not state a count and then list only some of them. When asked what one category is, give its OSW definition, its identifying tags, and whether it is drawn as a line or a point, and cite the [OpenSidewalks Schema](../../../opensidewalks/schema/index.md). Do not name specific features as **Others** unless their tags are known.

## Related Concepts

- [What do the colors mean?](map-color-legend.md)
- [Where are attribute definitions documented?](attribute-documentation-location.md)
- [What crossing attributes are available?](crossing-attributes.md)
- [What attributes are collected for sidewalks?](sidewalk-attributes.md)
- [What attributes are collected for curb ramps?](curb-ramp-attributes.md)
- [OS-CONNECT Data Viewer feature types](../../../os-connect/data-viewer/user-manual/data.md#feature-types)
- [OpenSidewalks Schema core entities](../../../opensidewalks/schema/index.md#list-of-core-entities)
