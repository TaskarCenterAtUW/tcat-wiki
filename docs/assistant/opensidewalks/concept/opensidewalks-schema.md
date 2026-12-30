---
uid: 85c9e786-df58-40a6-af7c-8e5e680061a9
title: What is the OpenSidewalks data schema?
slug: opensidewalks-schema
doc_type: concept
questions:
    - What is the OpenSidewalks data schema?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - OpenSidewalks
topics:
    - opensidewalks
    - formats
    - accessibility-data
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-12-30
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - ../index.md
    - network-entities.md
    - network-topology.md
    - dataset-metadata-and-provenance.md
tags:
    - Assistant
---

<!-- @format -->

# What is the OpenSidewalks data schema?

## Short Answer

The OpenSidewalks Schema is an explicit network schema for describing pedestrian paths, crossings, some streets, barriers, and related features as connected, graph-analyzable data.

## Significance

The graph model allows routing and analysis tools to construct network relationships from metadata rather than relying only on spatial inference.

## What This Means

Core entities include Nodes, Edges, and Zones. Custom Nodes, Edges, and Zones extend those graph models; Custom Points, Lines, and Polygons extend the non-network Adjacent models. Edges reference endpoint Nodes with `_u_id` and `_v_id`; Zones reference Nodes with `_w_id`. Data is intended to be largely compatible with OpenStreetMap but may come from other sources. Tags' keys and values follow the maximum of 255 UTF-8 Unicode code points set by the OpenStreetMap Application Programming Interface (API).

Version 0.4, released on December 21, 2026, adds to version 0.3:

- Roadside fields on roadway Edges, which describe sidewalk presence, bike lanes, paved and unpaved shoulders, and sideslopes on each side of the road
- A `cross_slope` field on all predefined Edges
- The `chipseal` and `sand` surface values
- New entity types: Cycleway, Track, Bicycle Parking, Street Cabinet, Public Transport Platform, and Public Transport Shelter

## What This Does Not Mean

Schema compatibility does not guarantee complete coverage, current conditions, or identical interpretation by every tool. Always check the dataset's `$schema` and the target consumer.

## How To Use This

Before using a dataset, identify its schema version, entity types, topology, metadata, coordinate system, and validation status. Use the maintained schema documentation for exact field requirements.

## Example

A sidewalk Edge references two endpoint Nodes, while a nearby bench is represented as an adjacent Point rather than as a traversable network Edge.

## Assistant Guidance

Do not infer a field's meaning across schema versions. Distinguish OSM tag keys from other serialized properties when discussing key-length limits, and cite the versioned schema and upstream [OpenStreetMap API v0.6 documentation](https://wiki.openstreetmap.org/wiki/API_v0.6).

## Related Concepts

- [What are the OpenSidewalks network entities?](network-entities.md)
- [What topology rules apply?](network-topology.md)
- [OpenSidewalks Schema: Schema Versions](../../../opensidewalks/schema/index.md#schema-versions)
