---
title: TDEI Performance Dashboard
---

<!-- @format -->

## TDEI Performance Dashboard

The [TDEI Performance Dashboard](https://metrics.tdei.us/) is a public web page that summarizes how the Transportation Data Exchange Initiative (TDEI) is used and how much data it holds. It shows system usage, dataset totals for OpenSidewalks (OSW), GTFS-Flex, and GTFS-Pathways data, dataset counts for the TDEI demonstration regions, and key performance indicators for TDEI applications. No account or sign-in is needed to view it.

Source code is available on GitHub for the [TDEI Performance Dashboard](https://github.com/TaskarCenterAtUW/TDEI-Performance-Dashboard).

---

### Page Layout

The dashboard is a single scrolling page with three sections. The links in the top bar (**System usage metrics**, **Data metrics**, and **TDEI metrics**) scroll to each section. On narrow screens, these links are in the menu at the top right.

Hover over a card to see a short description of what it measures.

!!! info "Loading"

    The **System Usage Metrics** and **Data Metrics** sections load their figures from the TDEI when the page opens. Cards may show `0` for a few seconds until the figures arrive.

---

### System Usage Metrics

This section shows how the TDEI platform is used.

| Card                  | What it shows                                                                                   |
| --------------------- | ----------------------------------------------------------------------------------------------- |
| **Users**             | Total number of users registered in the TDEI                                                    |
| **Project Groups**    | Total number of project groups                                                                  |
| **Services**          | Total number of services                                                                        |
| **Dataset Uploads**   | Number of datasets uploaded (**Uploads**) and their total size (**Size Uploaded**)              |
| **Dataset Downloads** | Number of datasets downloaded (**Downloads**) and their total size (**Size Downloaded**)        |
| **Services By Type**  | Share of services by data type: **OSW**, **Flex**, and **Pathways**                             |
| **Monthly Downloads** | Dataset downloads per month for the last six months, including the current month                |
| **Total API Calls**   | Total number of calls to the TDEI API, followed by a scrollable list of calls for each endpoint |

![System Usage Metrics with user, service, dataset transfer, monthly download, and API call cards](../../resources/images/tdei/performance-dashboard/01-system-usage-metrics-light.avif#only-light)
![System Usage Metrics with user, service, dataset transfer, monthly download, and API call cards](../../resources/images/tdei/performance-dashboard/01-system-usage-metrics-dark.avif#only-dark)

---

### Data Metrics

This section shows how much data the TDEI holds, by data type.

#### OSW Stats

The **OSW Stats** card shows the number of OSW **Datasets**, their **Total Size**, and totals across those datasets:

- **Crossings**: number of crossings
- **Sidewalks (km)**: length of sidewalks, in kilometers
- **Edges**: number of edges in the pedestrian network
- **Nodes**: number of nodes in the pedestrian network
- **Area (km²)**: area covered, in square kilometers

Large numbers are shortened, for example `21.7M` for 21.7 million.

#### Flex Stats and Pathways Stats

The **Flex Stats** and **Pathways Stats** cards show the number of **Datasets** and the **Total Size** for GTFS-Flex and GTFS-Pathways data.

#### TDEI Demonstration Regions

This part shows one card for each service in the **US DOT ITS4US** project group. Each card shows the region's name, its number of datasets, and their total size.

![Data Metrics with OSW totals, Flex and Pathways statistics, and regional dataset totals](../../resources/images/tdei/performance-dashboard/02-data-metrics-light.avif#only-light)
![Data Metrics with OSW totals, Flex and Pathways statistics, and regional dataset totals](../../resources/images/tdei/performance-dashboard/02-data-metrics-dark.avif#only-dark)

---

### TDEI Metrics

This section shows key performance indicators for applications that use TDEI data.

| Card                                   | What it shows                                                                                                                                                                                                     |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Annual Trips**                       | Total number of annual trips recorded                                                                                                                                                                             |
| **Unique Configurations**              | Number of unique configurations used                                                                                                                                                                              |
| **Trips Attempted to Completed Ratio** | Ratio of attempted to completed trips                                                                                                                                                                             |
| **Paying Tenants**                     | Number of paying tenants using the platform                                                                                                                                                                       |
| **Satisfaction Rates by Category**     | User satisfaction ratings for [AccessMap](../../accessmap/index.md), [Audiom](https://www.audiom.net/), and [Walksheds](../../walksheds/index.md)                                                                 |
| **Route Coverage %**                   | Percent of origin-destination pairs successfully routed for pedestrians without mobility constraints. Each pair is an apartment building in the covered area and the nearest critical service within half a mile. |
| **Wheelchair Validation %**            | Percent of the same origin-destination pairs successfully routed for wheelchair users                                                                                                                             |

![TDEI Metrics with trip, configuration, satisfaction, route coverage, and wheelchair validation measures](../../resources/images/tdei/performance-dashboard/03-tdei-metrics-light.avif#only-light)
![TDEI Metrics with trip, configuration, satisfaction, route coverage, and wheelchair validation measures](../../resources/images/tdei/performance-dashboard/03-tdei-metrics-dark.avif#only-dark)

---

### Related Pages

- [TDEI](../index.md): overview of the Transportation Data Exchange Initiative
- [TDEI Data Viewer](../data-viewer/index.md): browse public project groups, released datasets, and mapped features
- [TDEI Portal](../portal/index.md): register, manage project groups, and upload or download datasets
