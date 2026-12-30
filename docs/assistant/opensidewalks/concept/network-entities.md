---
uid: 9ceb3098-961a-4ff4-a1c3-dcef273e866b
title: What entities does the OpenSidewalks Schema define?
slug: network-entities
doc_type: concept
questions:
    - What entities does the OpenSidewalks Schema define?
    - What are Nodes, Edges, and Zones in OpenSidewalks?
audiences:
    - developer
    - jurisdiction
    - planner
products:
    - OpenSidewalks
topics:
    - opensidewalks
    - formats
    - vector-data
    - connectivity
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-07-22
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - opensidewalks-schema.md
    - network-topology.md
    - adjacent-entities.md
    - custom-entities.md
    - adjacent-vs-custom-entities.md
tags:
    - Assistant
---

<!-- @format -->

# What entities does the OpenSidewalks Schema define?

## Short Answer

OpenSidewalks defines Core Entities for the traversable network, Adjacent Entities that describe nearby features, and Custom Entities for user-defined extensions.

## Significance

Separating network structure from nearby context lets routing and analysis tools distinguish traversable geometry from useful environmental information.

## What This Means

Core entities are Nodes, Edges, and Zones. Nodes are Point vertices with unique `_id` values. Edges are directional LineStrings with unique `_id`, `_u_id`, and `_v_id` references. Zones are Polygon features whose `_w_id` list defines connected nodes. Custom Nodes, Edges, and Zones extend these graph models; Custom Edges require `_u_id` and `_v_id`, and Custom Zones require `_w_id`. Adjacent Points, Lines, and Polygons have spatial relationships but are not graph primitives. Custom Points, Lines, and Polygons extend those non-network models.

OpenSidewalks 0.4 adds these predefined entities:

- **Edges:** Cycleway (`highway=cycleway`) and Track (`highway=track`)
- **Points:** Bicycle Parking (`amenity=bicycle_parking`), Street Cabinet (`man_made=street_cabinet`), Public Transport Platform (`public_transport=platform`), and Public Transport Shelter (`public_transport=shelter`)
- **Polygons:** Public Transport Shelter (`public_transport=shelter`)

## What This Does Not Mean

A nearby Point, Line, or Polygon is not automatically a routable graph element. A Custom Point, Line, or Polygon is also not a graph element; Custom Nodes, Edges, and Zones are graph models with their own required topology fields. A geometry type alone does not determine the complete entity meaning.

## How To Use This

Inspect identifying fields, geometry, endpoint references, and schema version before transforming or analyzing an entity.

## Example

A sidewalk is an Edge between two Nodes, while a bench is an adjacent Point and a plaza can be represented as a Zone.

## Assistant Guidance

Ask whether the feature is intended to be routable, adjacent, or custom. Cite the relevant schema version.

## Related Concepts

- [What is the OpenSidewalks data schema?](opensidewalks-schema.md)
- [What are Adjacent Entities in OpenSidewalks?](adjacent-entities.md)
- [What are Custom Entities in OpenSidewalks?](custom-entities.md)
- [How do Adjacent and Custom Entities differ?](adjacent-vs-custom-entities.md)
