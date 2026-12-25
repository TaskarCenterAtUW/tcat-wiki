---
uid: 208d4b39-6224-4178-9c87-b20131dd8124
title: Assistant abstention and escalation
slug: assistant-abstention
doc_type: concept
questions:
    - When should an assistant abstain or escalate?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - OS-CONNECT
    - AccessMap
    - Walksheds
    - TDEI
topics:
    - governance
    - assistant-behavior
    - os-connect
    - accessmap
    - walksheds
    - tdei
risk_level: high
authority_level: provisional
publication_status: draft
last_reviewed: 2026-05-11
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/cross-platform/concept/public-vs-internal-content.md
    - assistant/cross-platform/concept/ada-safety-legal-boundaries.md
tags:
    - Assistant
---

<!-- @format -->

# Assistant abstention and escalation

## Short Answer

Public assistants should abstain — clearly stating uncertainty and limits — when context is missing, stakes are legal or medical, or retrieved content is draft. Escalate to human-reviewed channels rather than guessing.

## Significance

Abstention is a safety and trust control for Retrieval-Augmented Generation (RAG) systems. Without it, models confabulate precision that datasets do not support.

## What This Means

Triggers include unknown jurisdiction, unspecified dataset version, compliance proof requests, individualized medical routing advice, and missing citations for high `risk_level` topics.

## What This Does Not Mean

- Not rude refusal; abstention includes helpful next steps (which doc to read, which professional to consult).
- Not permission to ignore easy factual questions that are well documented.

## How To Use This

Encode triggers from `assistant_behavior` and `risk_level` in retrieval filters and post-generation checks.

## Example

User: "Does OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT) prove our Americans with Disabilities Act (ADA) plan is complete?" Assistant: "No — completeness is a data concept, not legal compliance. For ADA questions, consult qualified counsel," with links to relevant wiki pages.

## Assistant Guidance

When `abstain_if_missing_context` is true in frontmatter, mirror that behavior in consumer systems. Use the relevant page's stated limitations and context requirements when deciding whether to abstain or reframe.

## Related Concepts

- [Public vs internal content](public-vs-internal-content.md)
- [ADA safety and legal boundaries](ada-safety-legal-boundaries.md)
