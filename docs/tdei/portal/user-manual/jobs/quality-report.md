---
title: Quality Report
nav_order: 12
tags:
    - Guide
    - External
    - User
# exclude-from-main-guides-list
# exclude-from-parent-guides-list
---

<!-- @format -->

## Quality Report

This page explains how to use the Quality Report job to generate a quality report for a dataset.

---

### Function

Invoked quality report generation for the specified `tdei_dataset_id`.

---

### Job Creation Form

![Quality Report form](../../../../resources/images/tdei/portal/user-manual/jobs/12-quality-report-light.avif#only-light)
![Quality Report form](../../../../resources/images/tdei/portal/user-manual/jobs/12-quality-report-dark.avif#only-dark)

<div class="full-width" markdown>

| Field               | Required | Description                                          |
| :------------------ | :------- | :--------------------------------------------------- |
| **TDEI Dataset Id** | Yes      | ID of dataset for which the report will be generated |

</div>

??? quote "Full job description"

    _Initiates the Quality report generation for requested `tdei_dataset_id`._

    _The response includes a `job_id` for tracking the request._

    _To check the request status, refer to the location header in the response, which provides the URL for the status API endpoint._

Select **Create** to submit the job. Select **Cancel** to return to the Jobs list.

---

### Tracking Progress

While a quality report runs, its entry in the [Jobs](index.md) list counts progress in the report's own steps rather than the job's two overall stages. The entry shows how many steps are complete and the current step, and for some steps how far that step has got, for example:

_7/15 stages completed · Current Stage: Generate walksheds: 1,240 of 4,000 walkshed requests (31%)_

Until the report sends its first progress update, the entry shows the job's own stages, for example _1/2 Request quality report generation_.

Once the report ends, the entry keeps its step count:

| Status        | The entry shows                                                                     |
| :------------ | :---------------------------------------------------------------------------------- |
| **Completed** | Every step completed, for example _15/15 stages completed_                          |
| **Failed**    | The step where the report stopped, for example _6/15 stages completed_ at that step |
| **Abandoned** | The last step the report reached                                                    |

Select **Refresh (↻)** on the Jobs page to see the latest progress.

---

_Return to [Jobs](index.md)._
