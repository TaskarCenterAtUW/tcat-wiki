---
uid: bbdf5d6a-a9ee-4a83-a0e7-3a3c65d149a4
title: Configure imagery layers in a workspace
slug: configure-imagery-layers
doc_type: workflow
questions:
    - How do I configure imagery layers in a workspace?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - Workspaces
topics:
    - workspaces
    - imagery
    - configuration
    - aviv-scoutroute
risk_level: medium
authority_level: explanatory
publication_status: draft
last_reviewed: 2026-12-11
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/workspaces/workflow/create-workspace-from-tdei-dataset.md
    - assistant/workspaces/workflow/edit-accessibility-features-in-a-workspace.md
    - assistant/workspaces/concept/imagery-layer-definition.md
    - assistant/workspaces/concept/custom-imagery-configuration.md
    - workspaces/user-manual/workspace-settings.md
    - aviv-scoutroute/index.md
tags:
    - Assistant
---

<!-- @format -->

# Configure imagery layers in a workspace

## Short Answer

In **Workspace Settings**, paste or drag-and-drop a **Custom Imagery Definition**, written in JavaScript Object Notation (JSON), into **Imagery JSON Definition**, then **Save**. That list defines which **raster basemap layers** field contributors can switch among in **AVIV ScoutRoute** for that workspace. The JSON points to tile URLs — it does not upload imagery into Transportation Data Exchange Initiative (TDEI) or OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT). The workspace must be **published for external apps** for Accessibility Verification, Improved Validation (AVIV) ScoutRoute to use the configuration.

## Significance

Field teams need current, jurisdiction-specific backgrounds (aerials, local tile services, public-domain orthophotos) to place sidewalks, crossings, and curb ramps accurately. Centralizing imagery in workspace settings keeps mobile capture aligned with the same sandbox Geographic Information System (GIS) staff edit in Rapid or Java OpenStreetMap Editor (JOSM), without treating basemap pixels as authoritative network data.

## What This Means

**Where to configure**

1. Open the workspace **Settings** page (from the dashboard).
2. Under **Custom Imagery**, use **Imagery JSON Definition**.
3. Either paste the full JSON or **drag-and-drop** a `.json` file (success toast: "JSON file loaded successfully.").
4. Select **Save** ("Changes saved." below the button).

Procedural detail and screenshots: [Workspace Settings](../../../workspaces/user-manual/settings/index.md).

**What the JSON does**

- The definition is a **list of basemap options** (names + tile template URLs), following the [AVIV ScoutRoute Custom Imagery schema](https://raw.githubusercontent.com/TaskarCenterAtUW/asr-imagery-list/refs/heads/main/schema/schema.json).
- Example structure: [asr-imagery-list example](https://raw.githubusercontent.com/TaskarCenterAtUW/asr-imagery-list/refs/heads/main/examples/example.json).
- Examples included a minimal list using **standard OSM raster basemaps**; jurisdictions can add orthophotos or other **raster tile** sources they are licensed to use.
- **Raster tiles only** for custom imagery (image tiles, not vector style JSON). Vector vs raster distinction matters for OpenStreetMap (OSM) editing elsewhere, but custom workspace imagery is for **background visualization**, not selectable map objects.

**Who sees which layers**

- Layers appear in AVIV ScoutRoute's **imagery layer control** (map interface). Available backgrounds depend on what was configured for **that workspace** (see [AVIV ScoutRoute](../../../aviv-scoutroute/index.md) user manual).
- Configure **Publish this Workspace for external apps** in the same Settings area so AVIV ScoutRoute can access the workspace.

**Paste vs URL (product gap)**

- **Quest definitions** can be pasted in full or loaded from an external URL.
- **Custom imagery** must be pasted **in full** in the Imagery JSON box. Do not tell users they can point Settings at a GitHub Hypertext Markup Language (HTML) page instead of raw JSON — invalid JSON can break workspace configuration.

**Licensing and access**

- Teams may self-host definitions in their own repos or paste project-specific JSON.
- Tile endpoints must be reachable by client apps; confirm whether URLs require Application Programming Interface (API) keys, Virtual Private Network (VPN), or referer restrictions with your provider, project group point of contact, or Taskar Center for Accessible Technology (TCAT) support.
- Use sources you have rights to redistribute to field volunteers.

**Relationship to other editing surfaces**

| Surface                         | Imagery source                                                                                                       |
| :------------------------------ | :------------------------------------------------------------------------------------------------------------------- |
| AVIV ScoutRoute                 | Workspace **Imagery JSON Definition**                                                                                |
| Rapid / JOSM in Workspaces      | Editor basemap controls (OSM-style); not driven by the workspace Settings JSON                                       |
| Rapid in a Tasking project task | The project's own **Imagery JSON Definition** (one imagery object), added and selected as the background             |
| Reference GeoJSON in Rapid      | Separate overlay for comparison — not basemap tiles ([edit workflow](edit-accessibility-features-in-a-workspace.md)) |

Basemaps are **context for human mapping**: you move sidewalk or crossing geometry against the background; the basemap does not auto-create network features.

## What This Does Not Mean

- **Not a dataset import** — Imagery JSON does not replace TDEI ingest of sidewalks or curb ramps.
- **Not automatic feature extraction** — New pavement visible on aerials still requires manual digitizing and tagging.
- **Not used by Rapid on the workspace edit page** — Saving imagery JSON in Workspace Settings does not change which layers appear when Rapid is opened from the Dashboard. A Tasking project's own **Imagery JSON Definition** is separate: Workspaces adds it to Rapid and selects it as the background when a task in that project is opened.
- **Not proof of conditions** — A clear aerial does not document Americans with Disabilities Act (ADA) compliance, slope, or tactile paving without field verification and attributes.
- **Not vector tile styling** — Custom imagery list is for raster tile templates, not MapLibre style JSON.

## How To Use This

**Recommended flow**

1. [Create or open a workspace](create-a-workspace-from-tdei.md) for the jurisdiction and dataset version.
2. Draft imagery JSON using the schema and an example from [asr-imagery-list](https://github.com/TaskarCenterAtUW/asr-imagery-list).
3. Paste or drag-and-drop into **Imagery JSON Definition** → **Save**.
4. Enable **Publish this Workspace for external apps** if AVIV ScoutRoute teams should map now.
5. Optionally configure **AVIV ScoutRoute Long Form Quest Definitions** in the same External Apps section (separate JSON).
6. Have a field tester open AVIV ScoutRoute, switch basemaps, and confirm tiles load over the workspace extent.
7. Proceed to [editing](edit-accessibility-features-in-a-workspace.md) in Rapid/JOSM for geometry Quality Assurance (QA) using appropriate editor basemaps plus reference layers.

**Practical tips**

- Start with one reliable layer (for example ESRI/USGS or OSM standard tiles) before adding many experimental endpoints.
- Label layers clearly in JSON so volunteers pick the intended year or source.
- If tiles fail to load, check HTTPS, Cross-Origin Resource Sharing (CORS), API keys, and that the URL is a **tile template** (`{z}/{x}/{y}`), not a static image of the whole city.
- Re-save Settings after edits; AVIV ScoutRoute picks up the saved definition for that workspace.

## Example

A city loads a workspace from the latest OS-CONNECT TDEI release. The project lead pastes imagery JSON with two raster layers: a public-domain orthophoto tile service and OpenStreetMap standard tiles. After **Save** and **Publish**, volunteers in ScoutRoute switch to the orthophoto to map a new crossing, while a GIS analyst in Rapid uses the editor's basemap plus a city sidewalk GeoJSON reference to reconcile linework before export.

## Assistant Guidance

- Direct users to [Workspace Settings](../../../workspaces/user-manual/settings/index.md) for User Interface (UI) labels and save steps.
- Emphasize **AVIV ScoutRoute** as the consumer of the workspace Settings Imagery JSON. For a Rapid background in Tasking work, point to the project's own imagery setting ([Edit a project](../../../workspaces/user-manual/projects/edit.md)).
- If asked for "imagery URL only," note the workshop gap (paste full JSON today; URL support may ship later — confirm with TCAT).
- Warn against pasting GitHub **web** links instead of raw JSON content for any Settings JSON field.
- For "Can I use our ArcGIS tile server," abstain on auth/CORS specifics; suggest a small test workspace and staff verification.
- Pair with [imagery layers concept](../concept/imagery-layers.md) when authored.

## Related Concepts

- [Create a workspace from TDEI](create-a-workspace-from-tdei.md)
- [Edit accessibility features in a workspace](edit-accessibility-features-in-a-workspace.md)
- [Imagery layers (Workspaces)](../concept/imagery-layers.md)
- [Workspace Settings (guide)](../../../workspaces/user-manual/settings/index.md)
- [AVIV ScoutRoute](../../../aviv-scoutroute/index.md)
