---
uid: 7fd81643-1365-4494-9909-5bbd70961c74
title: How are AVIV ScoutRoute quest element icons selected?
slug: quest-definition-element-icons
doc_type: concept
questions:
    - How are AVIV ScoutRoute quest element icons selected?
    - What does element_type_icon do in a quest definition?
audiences:
    - developer
    - jurisdiction
products:
    - AVIV ScoutRoute
topics:
    - aviv-scoutroute
    - quests
    - configuration
risk_level: low
authority_level: explanatory
publication_status: draft
last_reviewed: 2026-08-14
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - quest-definition-element-targeting.md
    - ../workflow/update-quest-definition-in-workspace.md
    - ../../../aviv-scoutroute/quests/element-type-icon.md
tags:
    - Assistant
---

<!-- @format -->

# How are AVIV ScoutRoute quest element icons selected?

## Short Answer

The `element_type_icon` value in a Long Form Quest Definition tells Accessibility Verification, Improved Validation (AVIV) ScoutRoute which icon to use for the targeted element type. It is required, and it can name a built-in icon or a custom icon defined in the same quest definition.

## Significance

A suitable icon helps contributors recognize the feature represented by a quest on the map.

## What This Means

Choose a built-in icon name from the current icon reference list, or define a custom icon with the `quest` type and use its name. Add the exact name without a file extension, and test the definition. A feature-presets block can also associate a configured feature name with an icon for features contributors may add.

## What This Does Not Mean

The field does not create a new icon, and an arbitrary filename or extension is not a supported icon value. A custom icon has to be defined in `custom-icons` first. A feature preset does not make an arbitrary image file a supported app icon.

## How To Use This

Search the icon reference for the target feature, copy the exact icon name, place it in `element_type_icon` or the applicable feature preset, and verify the resulting map display in the app.

## Example

A sidewalk quest definition uses `"element_type_icon": "sidewalk"` so the app can display the corresponding sidewalk icon. A feature preset can similarly give an addable feature a configured name and supported icon.

## Assistant Guidance

Explain the concept of element icons. Do not assume that a visually similar name or an icon's filename is supported. For a custom icon, confirm that it is defined in the quest definition with the `quest` type. Provide a link to the [Element Type Icon Documentation](../../../aviv-scoutroute/quests/element-type-icon.md).

## Related Concepts

- [How do quest definitions target element types?](quest-definition-element-targeting.md)
- [How is a quest definition applied?](quest-definition-application.md)
- [What are AVIV ScoutRoute quest definition custom icons?](quest-definition-custom-icons.md)
