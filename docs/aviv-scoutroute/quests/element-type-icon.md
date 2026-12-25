---
title: Element Type Icon Guide
tags:
    - Guide
    - External
    - Developer
---

<!-- @format -->

## Element Type Icon Guide

This guide explains how to assign the correct value for the `element_type_icon` key in the Long Form Quest Definition JSON file used by AVIV ScoutRoute.

_For a list of all guides on the TCAT Wiki, refer to the [Guides List](../../guides-list/index.md)._{ .guides-list-ref }

---

These icons help the mobile app display appropriate quest icons for each element type (like sidewalks, crossings, kerbs, etc.).

The `element_type_icon` key is required for every element. Its value is the name of either a built-in icon or a custom icon.

### Use a Built-in Icon

The [Quest Definition Creator](creator/user-manual/elements.md) lists the built-in icons and fills in the name for you. To find a name yourself:

1. Open the [Icon Reference Website](https://provisodevstorage.blob.core.windows.net/projects/gig-element-icons/search.html)
2. Search for the Appropriate Icon
    1. Use the search bar on the website to search for an icon related to the element you're working with (e.g., "sidewalk", "crossing", "kerb").
3. Find the Icon Name
    1. Once you've located a suitable icon, click on it.
    2. Copy the exact icon name (e.g., sidewalk, car_charger_capacity).
4. Add It to Your Quest Definition
    1. Insert the icon name as the value for the `element_type_icon` key.
    2. Make sure to not include any file extension (like .png or .svg)

---

### Use a Custom Icon

When no built-in icon fits, define your own in the `custom-icons` list, then use its name as the `element_type_icon` value. Set the custom icon's `type` to `quest`.

```json hl_lines="4 10"
{
  "custom-icons": [
    {
      "name": "lowered-curb",
      "url": "https://example.com/lowered-curb.svg",
      "type": "quest"
    }
  ],
  "elements": [
    { "element_type_icon": "lowered-curb", ... }
  ]
}
```

Refer to [Presets and Custom Icons](creator/user-manual/presets-and-icons.md) for icon file requirements.

---

### Example:

```json hl_lines="2"
  "element_type": "Sidewalks",
  "element_type_icon": "sidewalk",
  "quest_query": "ways with (highway=footway and footway=sidewalk)",
  "quests": [ ... ]
```

---

### How the Mobile App Uses It

- The mobile app will parse the element_type_icon field from the JSON.
- If the value matches a built-in icon, that icon is shown.
- If the value matches the name of a custom icon with the `quest` type, the custom icon is shown.
- If the value doesn't match either, the app falls back to a default icon.
