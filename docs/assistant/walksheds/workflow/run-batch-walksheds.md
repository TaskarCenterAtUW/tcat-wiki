---
uid: 6ef3b6e2-f7cb-4e2c-9e85-987c03142768
title: How do I run batch walksheds?
slug: run-batch-walksheds
doc_type: workflow
questions:
    - How do I run batch walksheds?
audiences:
    - planner
    - developer
products:
    - Walksheds
topics:
    - walksheds
    - automation
    - data-collection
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

# How do I run batch walksheds?

## Short Answer

Prepare a Comma-Separated Values (CSV) file with one row per walkshed, upload it in the **Batch** tab, and select **Run batch**. Each result is saved as a scenario.

## Significance

Batch processing applies one analysis design to many origins.

## What This Means

1. Prepare a CSV with the columns `lon`, `lat`, `maxuphill`, `maxdownhill`, `avoidcurbs`, `reversewalkshed`, and `maxcost`, plus an optional `name`.
2. Open the **Batch** tab, select **Browse**, and choose the file.
3. Select **Run batch** and follow the progress indicator.
4. Review the results in the **Scenarios** tab.

Slope limits, curb avoidance, and budgets are set in each row of the CSV, not in the Batch tab. See the [Batches guide](../../../walksheds/user-manual/batches.md) for the full format.

## What This Does Not Mean

Batch processing does not eliminate input, network, or per-location failures.

## How To Use This

Keep the input file, settings, failed rows, and output identifiers together.

## Example

A parks CSV has two rows per park, one with pedestrian settings and one with wheelchair settings. Rows that fail are corrected and run again.

## Assistant Guidance

Ask for the CSV headers, a sample row, and the exact failure message.

## Related Concepts

- [What input does Walksheds batch processing use?](../concept/walkshed-batch-input.md)
