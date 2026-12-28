---
title: Missions
sidebar_position: 3
---

There can be one or more missions within a project. A mission defines a tactical field operation to collect data in a specific area, for a specific purpose, and within a specific time range.

:::info

Projects and missions are created as part of the [Create Collection](collections.md) form. The new mission will not be created until you successfully create a new collection using the same multi-step form you’re using to create this mission.

:::

## Create a Mission

1. From the sidebar of the Site Viewer, select a site.
2. Navigate into a project and click the *Create Collection* button at the bottom of the sidebar.

   ![](img/image-20251216-220227.png)
3. The modal for creating and managing data organization hierarchies will appear with the project section of the modal loaded by default. Select the project you want to add the mission to and click *Next*.
4. When on the section for selecting an existing mission or adding a new one, click the *Add* button. This will expand the options for creating a mission. Fill out the fields for the new mission.
5. Click *Next* to move to the next steps in the process for creating a collection.
6. Continue with the steps to [create a collection](collections.md).

![](img/image-20251210-184225.png)![](img/image-20251216-221825.png)

### Mission Fields

| Field | Description | Required |
|---|---|---|
| Mission | Set the name of the mission. | Yes |
| Contracting Office | Set the name of the office that is managing the contract for this mission. |  |
| Vendor | Set the name of the vendor who is collecting the data for this mission. |  |

## Supporting Documents

Each mission has one folder for supporting documents, named *accessible_support*. Use it for files that are relevant to the whole mission, such as flight plans, field notes or permits. You can upload any type of file, and the files don't need to be zipped.

:::info

This folder is shown under *Supporting Data* in the Site Viewer, but it is not the same as the *supporting data* tab of a collection. That tab only lists files stored with the collection's raw data, such as geo location and ground control point files. See [Supporting Data](../uploading-data/supporting-data.md).

:::

### Open the Folder

1. In the Site Viewer sidebar, navigate to the site and project, then click the mission to open it.
2. Under *Supporting Data*, at the bottom of the list, click *accessible_support*. A window opens with the files in the folder.

   ![The Supporting Data section at the bottom of the Site Viewer sidebar for a mission, with the accessible_support folder](img/accessible-support-folder.png)

### Upload Documents

1. [Open the folder](#open-the-folder).
2. Drag and drop your files onto the *Drag & Drop File* area – or – click *Browse Files* to select them from your computer. The upload starts right away.

   ![The accessible_support window, with an uploaded file, its download and trash can icons, the Drag & Drop File area and the Download all button](img/accessible-support-window.png)
3. Check that each file appears in the list. Files are listed by name, 10 to a page, so a new file may be on another page.

A file with the same name as one already in the folder replaces it without asking.

:::info

A file named exactly `geo.txt` can't be stored in this folder, because IDM reserves that name for [geo location files](../products/geologger.md). Rename the file before uploading it.

:::

### Download Documents

1. [Open the folder](#open-the-folder).
2. Click the download icon next to the file you want – or – click *Download all* to download every file in the folder.

### Delete Documents

1. [Open the folder](#open-the-folder).
2. Click the trash can icon next to the file you want to delete.
3. Click *Delete* to confirm.
