---
title: Event Reports
nav_order: 3
tags:
    - Guide
    - External
    - User
# exclude-from-main-guides-list
---

<!-- @format -->

## Event Reports

This section explains how to read an event report, use its map, and save a copy.

_For a list of all guides on the TCAT Wiki, refer to the [Guides List](../../../guides-list/index.md)._{ .guides-list-ref }

---

### What a Report Counts

An event report covers one workspace during a set time window, usually the hours or days of the event. Mapping done before or after that window is not counted.

Some activity inside the window is also left out:

- Imports and merges that filled the workspace with existing data
- Edits made in editors that the event does not count, such as staff preparing the map in JOSM before an [AVIV ScoutRoute](../../../aviv-scoutroute/index.md) event

---

### Summary Numbers

The cards at the top of the report summarize the event. Select a card to go to the related part of the report.

![Event report showing the summary cards above the map and the Picture Gallery](../../../resources/images/workspaces/mapping-momentum/user-manual/02-event-report-light.avif#only-light)
![Event report showing the summary cards above the map and the Picture Gallery](../../../resources/images/workspaces/mapping-momentum/user-manual/02-event-report-dark.avif#only-dark)

| Card                   | What it shows                                                                               |
| :--------------------- | :------------------------------------------------------------------------------------------ |
| **Questions answered** | Answers to questions on the features edited during the event                                 |
| **Contributors**       | People credited with at least one feature or note                                           |
| **Changesets**         | Groups of edits submitted together                                                          |
| **Notes**              | Notes added to the map during the event                                                     |
| **New map features**   | Features, such as a sidewalk or a bench, that were added to the map during the event        |

!!! info "How questions are counted"

    Each question counts once per feature, even if its answer was changed several times. Text and number answers are not counted. If a feature already had answers before the event and was edited during it, its earlier answers are counted too.

---

### Event Photos, Quotes, and Video

If the event organizers supplied them, the report shows event photos, **Pictures**, **Quotes**, a **Slideshow**, and a **Video** below the summary numbers. Select an event photo in the strip at the top to enlarge it.

---

### Map

The map opens with every mapped location in view. Each symbol is one feature or note, and its shape and color match a category in the **Map Legend**.

#### See what was mapped at a location

1. Select a symbol on the map. With a keyboard, press `Tab` to move through the locations, then press `Enter`.
2. Read who submitted the edit and when. Times are in Coordinated Universal Time (UTC).
3. Choose a view, if the location offers more than one:
    - **Quest** shows the questions' answers in plain language.
    - **Tag diff** shows which tags changed in this edit.
    - **Tags** shows all of the feature's tags.

    ![Event report map with a selected feature's details open and the Quest, Tag diff, and Tags buttons](../../../resources/images/workspaces/mapping-momentum/user-manual/03-map-popup-light.avif#only-light)
    ![Event report map with a selected feature's details open and the Quest, Tag diff, and Tags buttons](../../../resources/images/workspaces/mapping-momentum/user-manual/03-map-popup-dark.avif#only-dark)

4. If the feature was edited more than once, use the **Older version** and **Newer version** arrow buttons to step through its edits.

Selecting a sidewalk, crossing, or other line also highlights it on the map.

#### Find one contributor's work

Select a name in the **Contributors** table. The map moves to that person's edits and highlights them.

#### Use the whole screen

Select the expand button in the map's top-right corner. Select it again to return to the report.

---

### Picture Gallery

The **Picture Gallery** beside the map shows photos that contributors attached to features and notes. The photos are hosted by KartaView or Panoramax.

![Picture Gallery beside the event report map, with contributor photos labeled by category and photo source](../../../resources/images/workspaces/mapping-momentum/user-manual/04-picture-gallery-light.avif#only-light)
![Picture Gallery beside the event report map, with contributor photos labeled by category and photo source](../../../resources/images/workspaces/mapping-momentum/user-manual/04-picture-gallery-dark.avif#only-dark)

- Select a photo to enlarge it. Use the `Left Arrow` and `Right Arrow` keys to move between photos, and `Esc` to close.
- Select the map pin on a photo to see where it belongs on the map.
- Select **KartaView** or **Panoramax** under a photo to open the original.

---

### Tables

- **Contributors** lists each person, the number of features and notes credited to them, and how many photos those have. A feature that several people edited is credited to the last of them.
- **Quest Types** lists how many edited features belong to each category, such as **Sidewalks** or **Crossings**. Features that match no category in the event's questions are listed as **Uncategorized**.
- **Features Created** lists the features added during the event by type: `node` for a point, `way` for a line or area, and `relation` for a group of features.
- **Questions Answered** groups the questions by category. Select a category to see each question, how many times it was answered, and how many times each answer was given.

---

### Save a Copy

Select **Export** at the top of the report to download it as a single `.html` file. The file opens in any web browser and keeps the report's text, numbers, and tables.

!!! note "Maps and photos need the internet"

    The exported file loads its map, contributor photos, slideshow, and video from the internet when you open it.

---

Previous: [Report Library](report-library.md)

Next: [Aggregate Reports](aggregate-reports.md)
