---
uid: 7cd47b84-24f2-470a-85ac-00d0feccd8e7
title: How do I register and verify a TDEI account?
slug: register-and-verify-tdei-account
doc_type: workflow
questions:
    - How do I register and verify a TDEI account?
    - How do I reset a TDEI password?
    - How do I sign in to the TDEI Portal with the shared SSO session?
audiences:
    - public
    - advocate
    - planner
products:
    - TDEI
topics:
    - tdei
    - onboarding
    - onboarding
risk_level: medium
authority_level: provisional
publication_status: draft
last_reviewed: 2026-11-04
retrieval_priority: high
assistant_behavior:
    allow_inference: false
    requires_citation: true
    abstain_if_missing_context: true
related_pages:
    - assistant/tdei/concept/portal-dashboard.md
    - assistant/cross-platform/concept/data-viewer-portal-workspaces-relationship.md
    - tdei/portal/user-manual/account-registration.md
tags:
    - Assistant
---

<!-- @format -->

# How do I register and verify a TDEI account?

## Short Answer

Open the Transportation Data Exchange Initiative (TDEI) Portal, choose **Register Now**, complete the account form, and verify the email. To sign in, select **TDEI Login** and authenticate with your TDEI account. Use **Forgot Password** for password recovery.

## Significance

Account verification establishes access to the portal, while project-group membership and roles determine what the user can do afterward.

## What This Means

Provide the requested name, email, optional phone, and password, agree to the terms, and create the account. Open the verification email from `admin@tdei.us`; the documented link expires after 12 hours. Resend it if needed. In production, the Portal and Workspaces share a Single Sign-On (SSO) session, so signing in to one normally avoids another credential prompt when you select **TDEI Login** in the other. Each application still creates its own local session.

## What This Does Not Mean

An account alone does not grant access to private project data, services, members, or publishing functions. A shared SSO session does not transfer roles or permissions between applications.

## How To Use This

Use the current portal URL, check spam if the message does not arrive, and never share the password or Application Programming Interface (API) key.

## Example

A new user registers, verifies the email within the validity period, signs in, and then joins the project group provided by the project administrator.

## Assistant Guidance

Do not request credentials. Ask which step failed and recommend the Portal's current recovery or resend controls. For questions about the shared production sign-in session, use the cross-platform relationship guidance.

## Related Concepts

- [What is a TDEI project group?](../concept/project-group.md)
- [What does the dashboard show?](../concept/portal-dashboard.md)
