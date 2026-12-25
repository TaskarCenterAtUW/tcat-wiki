---
uid: e31794c6-04da-4a09-8e70-d1548a535722
title: What input does a Walksheds batch amenity request need?
slug: walkshed-batch-amenity-input
doc_type: concept
questions:
    - What input does a Walksheds batch amenity request need?
audiences:
    - planner
    - developer
products:
    - Walksheds
topics:
    - walksheds
    - destinations
    - formats
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-06-02
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages: []
tags:
    - Assistant
---

<!-- @format -->

# What input does a Walksheds batch amenity request need?

## Short Answer

A batch needs a Comma-Separated Values (CSV) file with each amenity's coordinates and its walkshed settings: maximum uphill and downhill slope, curb avoidance, reverse walkshed, and maximum cost. A name is optional.

## Significance

Most amenity exports hold only names and locations, so the settings columns have to be added before upload.

## What This Means

Use the columns `lon`, `lat`, `maxuphill`, `maxdownhill`, `avoidcurbs`, `reversewalkshed`, and `maxcost`, plus the optional `name`. See the [Batches guide](../../../walksheds/user-manual/batches.md) for types and an example.

## What This Does Not Mean

Coordinates alone are not a complete batch file. Other source metadata, such as amenity type or address, is not part of the batch format.

## How To Use This

Put the amenity's name in the `name` column so its scenario can be identified, and keep the source records separately.

## Example

A park export is reduced to names and coordinates, then the slope, curb, reverse, and cost columns are filled in for each park.

## Assistant Guidance

Verify the current input schema and preserve the original Point of Interest (POI) dataset.

## Related Concepts

- [What input does Walksheds batch processing use?](walkshed-batch-input.md)
