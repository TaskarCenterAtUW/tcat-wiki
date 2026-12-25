---
uid: 83f1704e-8797-4199-8536-b5a5fac76254
title: How do profiles work in Walksheds batch requests?
slug: walkshed-batch-profiles
doc_type: concept
questions:
    - How do profiles work in Walksheds batch requests?
audiences:
    - planner
    - developer
products:
    - Walksheds
topics:
    - walksheds
    - mobility-profiles
    - configuration
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-05-26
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

# How do profiles work in Walksheds batch requests?

## Short Answer

A batch has no profile column. Each Comma-Separated Values (CSV) row carries its own settings, so you represent a profile by entering its slope limits, curb avoidance, and budget in that row.

## Significance

Profile differences affect reachability comparisons.

## What This Means

The available settings are `maxuphill`, `maxdownhill`, `avoidcurbs`, `reversewalkshed`, and `maxcost`. To compare profiles for one location, add one row per profile with the same coordinates, and use the optional `name` column to tell the results apart.

## What This Does Not Mean

Batch settings do not match every interactive control. For example, the street avoidance setting is not available in a batch.

## How To Use This

Copy the slope, curb, and budget values from the profile you want to represent, and check the slope units: the CSV uses decimals, such as `0.08` for 8%. See the [Batches guide](../../../walksheds/user-manual/batches.md) for the full format.

## Example

A facility appears in two rows with the same coordinates: one with pedestrian settings and one with wheelchair settings.

## Assistant Guidance

Do not tell users to select a profile for a batch. Ask which slope, curb, and budget values they want each row to use.

## Related Concepts

- [What factors affect Walksheds travel cost?](walkshed-cost-factors.md)
