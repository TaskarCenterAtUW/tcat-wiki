---
title: Import OSM Data into Workspaces
tags:
    - Tutorial
    - External
    - Developer
---

<!-- @format -->

## Import OSM Data into Workspaces

This tutorial explains how to download an area of interest from OpenStreetMap, convert it to the OpenSidewalks format, and upload it to Workspaces.

_For a list of all guides on the TCAT Wiki, refer to the [Guides List](../../guides-list/index.md)._{ .guides-list-ref }

---

### Step 1: Download Area of Interest from OpenStreetMap

1. Open [SliceOSM](https://slice.openstreetmap.us/) in your browser.

    ![SliceOSM interface showing a world map with shape selection tools, a search bar, and a Generate Slice button](../../resources/images/workspaces/tutorial/osm-to-workspaces/01-sliceosm-landing-light.avif#only-light)
    ![SliceOSM interface showing a world map with shape selection tools, a search bar, and a Generate Slice button](../../resources/images/workspaces/tutorial/osm-to-workspaces/01-sliceosm-landing-dark.avif#only-dark)

2. Search for a location or use the map to navigate to your area of interest, **draw a bounding box** (or other shape) around it, and enter a name for the area.

    ![SliceOSM interface showing a map of Covington, WA with a selected area of interest highlighted in purple](../../resources/images/workspaces/tutorial/osm-to-workspaces/02-sliceosm-bbox-light.avif#only-light)
    ![SliceOSM interface showing a map of Covington, WA with a selected area of interest highlighted in purple](../../resources/images/workspaces/tutorial/osm-to-workspaces/02-sliceosm-bbox-dark.avif#only-dark)

3. Select **Generate Slice**, then select **Download .osm.pbf** once the slice is ready.

    ![SliceOSM showing a completed extract for Covington, WA, with a Download .osm.pbf button](../../resources/images/workspaces/tutorial/osm-to-workspaces/03-sliceosm-download-light.avif#only-light)
    ![SliceOSM showing a completed extract for Covington, WA, with a Download .osm.pbf button](../../resources/images/workspaces/tutorial/osm-to-workspaces/03-sliceosm-download-dark.avif#only-dark)

---

### Step 2: Convert OSM Data to OSW Format

Use the [TDEI Portal](https://portal.tdei.us/jobs) to create and run a new **OSW - Convert** job to convert the `.osm.pbf` file to an OSW-format `.zip` package. For more information, refer to the [OSW - Convert](../../tdei/portal/user-manual/jobs/osw-convert.md) guide.

1. Log in to the [TDEI Portal](https://portal.tdei.us/).

2. Navigate to **Jobs** and select **Create Job**.

3. Set **Job Type** to **OSW - Convert**, **Source Format** to **OSM**, and **Target Format** to **OSW**. Upload your `.osm.pbf` file, then select **Create**.

    ![TDEI Portal Create Job form with Job Type set to OSW Convert, Source Format OSM, Target Format OSW, and the file us-wa-covington.osm.pbf attached](../../resources/images/workspaces/tutorial/osm-to-workspaces/04-tdei-job-create-light.avif#only-light)
    ![TDEI Portal Create Job form with Job Type set to OSW Convert, Source Format OSM, Target Format OSW, and the file us-wa-covington.osm.pbf attached](../../resources/images/workspaces/tutorial/osm-to-workspaces/04-tdei-job-create-dark.avif#only-dark)

4. After submitting, a popup will prompt you to navigate to the **Jobs** page. Go there and find your **Dataset-Reformat** job at the top of the list. Once it shows **Completed**, select **Download Result** to download the output, which will be named `<JobId>.zip`.

    ![TDEI Portal Jobs page with a Success Download has been initiated notification banner at the top](../../resources/images/workspaces/tutorial/osm-to-workspaces/05-tdei-job-download-light.avif#only-light)
    ![TDEI Portal Jobs page with a Success Download has been initiated notification banner at the top](../../resources/images/workspaces/tutorial/osm-to-workspaces/05-tdei-job-download-dark.avif#only-dark)

---

### Step 3: Upload to Workspaces

1. Navigate to [Create Workspace from File](https://workspaces.sidewalks.washington.edu/workspace/create/file) and sign in. Alternatively, use the top navigation: **Create Workspace** \> **From File** \> **Create From File**.

2. Fill in the **Workspace Title** and **Project Group**, set **Dataset Type** to **OpenSidewalks**, and upload the `<JobId>.zip` from the previous step. Select **Create Workspace**.

    ![TDEI Workspaces Create Workspace from File form with title Covington, WA, US, Dataset Type OpenSidewalks selected, and the file 35241.zip attached](../../resources/images/workspaces/tutorial/osm-to-workspaces/06-workspaces-create-light.avif#only-light)
    ![TDEI Workspaces Create Workspace from File form with title Covington, WA, US, Dataset Type OpenSidewalks selected, and the file 35241.zip attached](../../resources/images/workspaces/tutorial/osm-to-workspaces/06-workspaces-create-dark.avif#only-dark)

    Workspaces checks whether the title is already in use in the selected project group. A duplicate-title warning does not block creation; if the availability check fails, you can still submit the form.

3. The page shows **Creating workspace and uploading dataset...** while the file uploads. When the **Workspace creation initiated** message appears, select **Go to Dashboard**.

    !!! question "Taking a while? This process can take anywhere from a few seconds to several minutes, depending on the size of the area and the density of mapped features."

4. On the dashboard, the new workspace shows **Setting up...** while its data loads. Select **Refresh workspace status** to check for updates. The workspace is ready to use when its status changes to **Ready**.

    ![TDEI Workspaces dashboard showing the Covington, WA, US OSW workspace selected, with a map preview of the Covington area and workspace metadata including creation date and project group ID](../../resources/images/workspaces/tutorial/osm-to-workspaces/07-workspaces-workspace-light.avif#only-light)
    ![TDEI Workspaces dashboard showing the Covington, WA, US OSW workspace selected, with a map preview of the Covington area and workspace metadata including creation date and project group ID](../../resources/images/workspaces/tutorial/osm-to-workspaces/07-workspaces-workspace-dark.avif#only-dark)

!!! success "You have now successfully created a new workspace using a copy of the latest OSM data!"

For more information on using the Workspaces platform, refer to the [Workspaces User Manual](../user-manual/index.md).
