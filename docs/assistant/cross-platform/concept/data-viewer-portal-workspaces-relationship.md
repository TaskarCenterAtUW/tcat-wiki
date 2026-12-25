---
uid: d1f34cff-a68b-4671-9f2a-3ef5f66c126e
title: How do the TDEI portal, viewer, Workspaces, and AVIV ScoutRoute relate?
slug: data-viewer-portal-workspaces-relationship
doc_type: concept
questions:
    - What is the relationship between the TDEI portal and Workspaces?
    - Do I need to sign in separately to the TDEI Portal and Workspaces?
    - What happens when I log out of the TDEI Portal or Workspaces?
    - How do the data viewer and AVIV ScoutRoute fit together?
    - Where do reports submitted through the TDEI Data Viewer appear?
audiences:
    - developer
    - jurisdiction
    - planner
products:
    - Cross-Platform
    - TDEI
    - Workspaces
    - AVIV ScoutRoute
topics:
    - cross-platform
    - tdei
    - workspaces
    - aviv-scoutroute
    - tdei-ecosystem
    - feedback
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-12-08
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/cross-platform/index.md
    - assistant/workspaces/concept/workspace-extract.md
    - assistant/tdei/concept/feedback-management.md
    - assistant/workspaces/workflow/review-workspace-edits.md
    - assistant/tdei/concept/released-dataset-viewer.md
    - tdei/portal/user-manual/account-registration.md
    - tdei/data-viewer/user-manual/feature-inspection-and-feedback.md
    - tdei/portal/user-manual/feedback.md
    - workspaces/user-manual/review.md
    - workspaces/user-manual/getting-started.md
tags:
    - Assistant
---

<!-- @format -->

# How do the TDEI portal, viewer, Workspaces, and AVIV ScoutRoute relate?

## Short Answer

The Transportation Data Exchange Initiative (TDEI) Portal manages datasets, services, jobs, and releases. Workspaces supports focused collaborative editing, Accessibility Verification, Improved Validation (AVIV) ScoutRoute collects targeted mobile answers, and the viewer displays released datasets. In production, the Portal and Workspaces share a single sign-on (SSO) session, while each application creates its own local session.

## Significance

Knowing the product boundaries helps users choose the right tool. It also clarifies why an edit or contribution may not appear publicly immediately.

## What This Means

A typical data flow is source dataset to a workspace copy, targeted mobile contributions, review and export to TDEI, then release and viewing. For production sign-in, select **TDEI Login** in the application you want to open. It redirects to the shared TDEI accounts page and returns you to the application that started sign-in. If you already signed in to the other application, SSO normally avoids another credential prompt. Project managers may prepare features in Workspaces for contractors, while source geometry corrections use the OpenSidewalks COnsistent Network for accessible Navigation and Equitable Connectivity through Transit (OS-CONNECT) feedback workflow. Walksheds can model selected attributes in this dataset context, and Quality Assurance and Quality Control (QA/QC) reports analyze a particular dataset and pipeline version. The exact flow depends on project configuration.

Reports submitted through the TDEI Data Viewer for a dataset appear in the TDEI Portal's Feedback page and in the **Feedback** review list of every open Workspaces workspace created from that same dataset. In Workspaces, include **Feedback** in the review filters and refresh the list to display reports. See the [Data Viewer feedback guidance](../../../tdei/data-viewer/user-manual/feature-inspection-and-feedback.md), [Portal feedback manual](../../../tdei/portal/user-manual/feedback.md), and [Workspace Review manual](../../../workspaces/user-manual/review.md).

## What This Does Not Mean

The shared SSO session does not automatically open the other application or guarantee access to every product feature. Each application creates its own local session, and roles and permissions still determine what you can access. Logging out of either application ends the central SSO session and returns you to that application's login page. An already-open tab in the other application may remain active briefly until it refreshes or validates its token; refresh its open tabs for an immediate logout across both applications. Report visibility in multiple workspace lists does not mean that resolving a report in one workspace synchronizes its status in the others.

## How To Use This

Identify the desired action first: manage, edit, collect, publish, or view. Then check the relevant account, project group, workspace, service, and release status.

For a Data Viewer report, identify its TDEI dataset and check both the Portal's feedback list and the review lists of all open Workspaces created from that dataset.

## Example

A project manager signs in to the Portal, opens Workspaces, and selects **TDEI Login**; the shared session normally avoids another credential prompt. The manager then edits a city extract in Workspaces, collects curb-ramp answers in AVIV ScoutRoute, exports the result to TDEI, and enables the released dataset for public viewing.

A user submits a missing-curb-ramp report through the TDEI Data Viewer. The report appears in the Portal's Feedback page and in the review lists of two open Workspaces created from the same dataset.

## Assistant Guidance

Ask which product and stage the user is using before troubleshooting. For production authentication, distinguish the shared SSO session from each application's local session and permissions. For TDEI Data Viewer reports, explain their visibility in the Portal and all open Workspaces created from the same dataset, but do not infer that resolution statuses synchronize between workspaces or that the report changes the dataset. Do not claim that signing in opens the other application or infer publication or visibility from a successful mobile contribution or workspace edit.

## Related Concepts

- [What is a workspace extract?](../../workspaces/concept/workspace-extract.md)
- [How is TDEI dataset feedback managed?](../../tdei/concept/feedback-management.md)
- [How do I review workspace edits?](../../workspaces/workflow/review-workspace-edits.md)
- [What is the TDEI released-dataset viewer?](../../tdei/concept/released-dataset-viewer.md)
