---
uid: 0a1a84b6-b514-4aa8-855d-d51fe906df54
title: Edit accessibility features in a workspace
slug: edit-accessibility-features-in-a-workspace
doc_type: workflow
questions:
    - How do I edit accessibility features in a workspace?
    - How do I open my Workspace data in Rapid?
audiences:
    - planner
    - jurisdiction
    - advocate
    - public
products:
    - Workspaces
topics:
    - workspaces
    - editing
    - accessibility-data
    - osm-interoperability
    - multi-source-stewardship
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-12-11
retrieval_priority: medium
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/workspaces/workflow/create-workspace-from-tdei-dataset.md
    - assistant/workspaces/workflow/review-workspace-edits.md
    - assistant/workspaces/concept/workspace-as-private-osm.md
    - assistant/workspaces/concept/workspace-source-options.md
    - assistant/opensidewalks/concept/workspace-editing-tools.md
    - assistant/workspaces/concept/workspace-editing-boundary.md
    - assistant/workspaces/concept/accessibility-feature-editing.md
    - workspaces/index.md
    - rapid/index.md
    - assistant/workspaces/concept/josm.md
    - aviv-scoutroute/index.md
tags:
    - Assistant
---

<!-- @format -->

# Edit accessibility features in a workspace

## Short Answer

After a workspace exists, edit pedestrian and accessibility features using OSM-compatible editors connected to Workspaces — typically **Rapid** (web), **JOSM** (desktop), or **AVIV ScoutRoute** (mobile). You can adjust **geometry** (for example sidewalk alignment), change **attributes/tags** (surface, crossings, curb ramps), and add or update features in the OpenSidewalks-oriented network. Edits stay in the workspace sandbox until review and export; they do not automatically update Transportation Data Exchange Initiative (TDEI), OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT), or OpenStreetMap.

## Significance

Workspaces is where per-feature stewardship happens. TDEI handles whole-dataset operations; Workspaces is aimed at Geographic Information System (GIS) staff, contractors, and reviewers who need a map to fix sidewalks, crossings, ramps, and related paths before the next release. Using the same editing patterns as OpenStreetMap lowers training cost and supports coordinated field-to-office workflows (mobile capture, desktop/web correction, manager review).

## What This Means

**Editors (choose by role and task)**

| Editor                                               | Typical use                      | Notes                                                                                                        |
| :--------------------------------------------------- | :------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| [Rapid](../../../rapid/index.md)                     | Web-based editing in the browser | Workspaces opens **Rapid 3** by default for OSW workspaces; **Rapid 2** remains available as a legacy choice |
| [AVIV ScoutRoute](../../../aviv-scoutroute/index.md) | Mobile / field-style capture     | Often used for on-the-ground reporting; managers may follow up in Rapid for geometry                         |

Open the workspace from the Dashboard and select **Rapid Editor**, which opens Rapid 3 for an OSW workspace; its menu also lists **Rapid 2 (legacy)**. Workspaces launches the editor for that dataset type: the General Transit Feed Specification, Pathways Extension (GTFS-Pathways) editor is a modified Rapid experience distinct from the main OSW Rapid editor. The map shows the selected workspace's data, not the global OSM planet. If you are working through a Tasking project, select a task and choose **Map a Task** instead. Verify the selected workspace before editing.

**What you can edit**

- **Geometry** — Correct linework (for example remove a spurious bend in a sidewalk polyline).
- **Attributes / tags** — Update OpenSidewalks-relevant properties on sidewalks, crossings, curb ramps, and related features.
- **New mapping** — Add missing sidewalks, entrances, pathways, Points of Interest (POIs), and connections when supported by your schema and project needs (workshop examples included venue POIs and pathways for event access planning).

**Imagery and context**

- Custom **imagery JSON** in workspace settings supports editing against aerial or other basemaps. Imagery is primarily **background context** for placing and adjusting features — not automatic extraction of sidewalks from tiles alone.
- Configure **AVIV ScoutRoute** quest definitions in workspace settings when mobile contributors need structured tasks.

**Reference layers (compare before you merge)**

- Teams often need to **see** jurisdictional GIS, curb-ramp inventories, or other GeoJSON alongside the network. In Rapid within Workspaces, you can bring in **GeoJSON reference files** (for example a city sidewalk centerline file) to compare against OS-CONNECT data.
- **Full bulk import** of a new authoritative dataset into the network is handled at the **TDEI** level, not as a one-click workspace import. The workspace is the place to **overlay, inspect, and manually reconcile** differences before edits are vetted and exported.
- Capability to merge reference data into the official editable layer via drag-and-drop was described as **coming soon** at the time of the workshop — confirm current product behavior before promising it.

**Review and attribution**

- Use the workspace **Review** view (role-dependent) to walk changesets in an OSM-changeset-style UI: who edited, which editor, sources used, and when.
- Large initial imports can produce very large changesets; filters and smaller workspaces are easier to check with quality assurance (QA).

## What This Does Not Mean

- **Not a substitute for field ADA inspections** — Tagging a curb ramp in the map does not prove legal compliance or safe real-world conditions.
- **Not automatic publication** — Saving in Rapid or Java OpenStreetMap Editor (JOSM) does not release data to partners until your export/TDEI workflow completes.
- **Not live sync with TDEI** — Editing does not track a newer TDEI version unless you deliberately open a fresh workspace from that release.
- **Not identical to editing public OSM** — The private workspace graph is separate from the global OSM database.
- **Not guaranteed stability of every editor build** — Any editor build can have defects; if Rapid 3 misbehaves for a task, Rapid 2 is still available as the legacy choice, and the issue should be reported.

## How To Use This

**Recommended flow**

1. [Create or open a workspace](create-a-workspace-from-tdei.md) in the correct project group and verify its source dataset.
2. Confirm **imagery** and optional **ScoutRoute** settings if field teams are involved.
3. Choose an editor:
    - **Field / volunteer capture** → AVIV ScoutRoute (published workspaces only, per settings).
    - **Desktop GIS editing** → JOSM or Rapid.
    - **Manager geometry fixes** → Rapid after reviewing ScoutRoute or contractor submissions.
4. Edit features against imagery; use **reference GeoJSON** only as a guide unless your process explicitly promotes reconciled features into the network.
5. Run **Review** on changesets before export; document sources where the User Interface (UI) supports it.
6. Continue to [review](review-workspace-edits.md) and [export](export-workspace-edits-to-tdei.md) workflows when edits are ready for upstream release.

**Coordination tips**

- Align with schema conventions (OpenSidewalks / OS-CONNECT) before large tagging campaigns.
- Split work by geography or feature type so changesets stay reviewable.
- When comparing city GIS to OS-CONNECT, expect gaps (for example centerlines without network connections)—manual connection editing is often required.

## Example

A jurisdiction opens a Bremerton OS-CONNECT workspace in Rapid. A planner loads a city sidewalk GeoJSON as a **reference layer** and sees a newly built segment missing from OS-CONNECT. They draw the new sidewalk, connect it to the graph, and tag curb ramps at intersections. A manager uses **Review** to inspect yesterday's changeset, checks editor and source metadata, and approves the batch for export to TDEI. The public OS-CONNECT release does not change until that export and release process completes.

## Assistant Guidance

- Clarify **editor choice** (Rapid vs JOSM vs ScoutRoute) and **role** (field vs desktop vs manager).
- Separate **reference overlay** from **authoritative ingest** (TDEI jobs vs in-map reconciliation).
- Describe **Rapid 3** as the default editor for OSW workspaces and **Rapid 2** as the legacy choice. Do not promise **drag-to-merge reference data** without checking current release notes.
- For "is this Americans with Disabilities Act (ADA) compliant," redirect to [ADA compliance boundaries](../../cross-platform/concept/ada-compliance-boundaries.md) and abstain on legal proof.
- If the user describes attribute experiments on walksheds or routing outcomes, note that **Walksheds** and **AccessMap** consume released network data — they are downstream of workspace editing and export, not the same in-browser edit surface.
- Point procedural detail to [Workspaces overview](../../../workspaces/index.md) and editor manuals; avoid inventing tag keys or UI labels.

## Related Concepts

- [Create a workspace from TDEI](create-a-workspace-from-tdei.md)
- [Review workspace edits](review-workspace-edits.md)
- [Private OSM (Workspaces)](../concept/private-osm.md)
- [Multi-source stewardship](../concept/multi-source-stewardship.md)
- [Workspace editors](../concept/compatible-editors.md)
- [How are accessibility features edited?](../concept/accessibility-feature-editing.md)
