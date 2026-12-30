---
uid: 0f78d245-6287-494c-b293-78534246ba30
title: How do Adjacent and Custom Entities differ in OpenSidewalks?
slug: adjacent-vs-custom-entities
doc_type: concept
questions:
    - How do Adjacent and Custom Entities differ in OpenSidewalks?
    - Should I use an Adjacent Entity or a Custom Entity?
audiences:
    - developer
    - jurisdiction
    - planner
products:
    - OpenSidewalks
topics:
    - opensidewalks
    - vector-data
    - interoperability
risk_level: medium
authority_level: explanatory
publication_status: draft
last_reviewed: 2026-07-29
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - adjacent-entities.md
    - custom-entities.md
    - network-entities.md
    - dataset-metadata-and-provenance.md
    - ../workflow/add-custom-points-to-osw.md
tags:
    - Assistant
---

<!-- @format -->

# How do Adjacent and Custom Entities differ in OpenSidewalks?

## Short Answer

Adjacent Entities are predefined non-network features that describe the environment around a pedestrian network. Custom Entities are user-defined types for data that does not fit a predefined Core or Adjacent entity: Custom Nodes, Edges, and Zones extend graph models, while Custom Points, Lines, and Polygons extend non-network models. Additional fields that are not defined by the schema use the `ext:` prefix.

## Significance

The distinction helps data producers preserve the difference between features with established OpenSidewalks schema semantics and out-of-schema data support.

## What This Means

Use an Adjacent Entity when the feature matches a predefined OpenSidewalks type, such as an adjacent Point, Line, or Polygon. Use a Custom Entity when the feature is relevant to the dataset but does not match a predefined Core or Adjacent type. Custom Nodes, Edges, and Zones participate in the graph and require the corresponding topology fields; Custom Points, Lines, and Polygons are spatial features rather than graph primitives. Each entity needs a unique `_id`, and fields not defined by the schema must use the `ext:` prefix.

## What This Does Not Mean

Adjacent Entities and Custom Points, Lines, and Polygons do not create network connectivity. Custom Nodes, Edges, and Zones are graph entities, but custom type alone does not supply valid topology or give the feature the semantics of a predefined entity. A geometry type alone does not determine the complete entity meaning, and an `ext:` field is not automatically a standardized OpenSidewalks field.

## How To Use This

First decide whether the feature belongs in the Core network. If it does not, check whether a predefined Adjacent Entity fits. Use a Custom Entity only when no predefined type fits, choosing Node, Edge, or Zone for a graph feature and Point, Line, or Polygon for spatial context. Supply the required identifiers and topology fields, preserve nonstandard source attributes with `ext:`, and document their intended interpretation. Check the applicable schema version and validate the resulting dataset.

## Example

A bench uses a predefined Adjacent Point type. A General Transit Feed Specification (GTFS) bus stop, if it does not match a predefined type in the applicable schema version, can be represented as a Custom Point with a unique `_id`, WGS-84 coordinates in GeoJSON order, and fields such as `ext:stop_id` and `ext:stop_name`. OpenSidewalks 0.4 has predefined Points for a public transport platform and a public transport shelter, so those features do not need a Custom Point in a 0.4 dataset. Neither feature creates an Edge or connects to the pedestrian graph.

## Assistant Guidance

Ask which schema version and consumer are involved. Then ask whether the feature needs to be a routable graph element and whether a predefined Core or Adjacent entity already exists. Recommend a Custom Entity only when the feature does not match a predefined type. Do not infer routability or standardized meaning from geometry or an `ext:`-prefixed field alone. Cite the applicable schema documentation.

## Related Concepts

- [What entities does the OpenSidewalks Schema define?](network-entities.md)
- [What are Adjacent Entities in OpenSidewalks?](adjacent-entities.md)
- [What are Custom Entities in OpenSidewalks?](custom-entities.md)
- [How do I add Custom Points?](../workflow/add-custom-points-to-osw.md)
