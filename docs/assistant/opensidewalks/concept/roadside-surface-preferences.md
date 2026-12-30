---
uid: 38a79ef1-99e7-4c10-bcce-8416abde198c
title: How can roadside surface data support route preferences?
slug: roadside-surface-preferences
doc_type: concept
questions:
    - How can roadside surface data support route preferences?
audiences:
    - public
    - planner
products:
    - OpenSidewalks
    - AccessMap
topics:
    - opensidewalks
    - accessmap
    - rural
    - routing
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-07-14
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/opensidewalks/index.md
    - assistant/accessmap/concept/profile-responsive-map.md
tags:
    - Assistant
---

<!-- @format -->

# How can roadside surface data support route preferences?

## Short Answer

Surface data such as paved, gravel, grass, or other unpaved materials can help travelers choose routes that fit their needs and conditions.

## Significance

Different people tolerate surfaces differently, especially with mobility devices or seasonal weather.

## What This Means

More granular schema fields can support configurable routing preferences.

OpenSidewalks 0.4 adds roadside fields to roadway Edges. For each side of a road, a dataset can record whether a paved shoulder, unpaved shoulder, bike lane, or sideslope is present, along with its surface, width, incline, cross slope, and separation. For example, `unpaved_shoulder:right=yes` and `unpaved_shoulder:right:surface=gravel` describe a gravel shoulder on the right side of the road.

## What This Does Not Mean

A surface label does not guarantee current traction, firmness, or accessibility. A field in the schema does not mean that a dataset includes it or that a routing application uses it.

## How To Use This

Treat surface information as decision support and consider weather and local knowledge.

## Example

A traveler accepts gravel shoulders but excludes grass during wet weather.

## Assistant Guidance

Avoid treating preferences as universal accessibility judgments.

## Related Concepts

- [How does AccessMap respond to mobility profiles?](../../accessmap/concept/profile-responsive-map.md)
- [What is the OpenSidewalks data schema?](opensidewalks-schema.md)
- [OpenSidewalks Schema: Roadside Fields](../../../opensidewalks/schema/index.md#roadside-fields)
