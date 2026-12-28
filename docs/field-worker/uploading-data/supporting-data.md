---
title: Supporting Data
sidebar_position: 5
---

Supporting data is the set of files stored with a collection's raw data that aren't raw images or, for LiDAR collections, point clouds. These files are listed on the *supporting data* tab of the [collection modal](../organizing-data/collections.md#the-collection-modal).

![The supporting data tab of a collection, listing the metadata file that IDM creates, with a Download button](img/supporting-data-tab.png)

The *supporting data* tab doesn't have a general upload button. Only a few kinds of files can be stored there. Other files, such as quality reports and field notes, are uploaded in a different place. See [Where Should My File Go?](#where-should-my-file-go)

:::info

The *supporting data* tab of a collection is not the same as the *Supporting Data* folder of a mission. The mission folder, named *accessible_support*, is where you upload documents of any type. See [Supporting Documents](../organizing-data/missions.md#supporting-documents).

:::

## Where Should My File Go?

| File | Where to upload it |
|---|---|
| Geo location (geologger) file | In a .zip or .tar.gz file, from the collection's *raw* tab. See [Geologger Files](../products/geologger.md). |
| Ground control point file | In a .zip or .tar.gz file, from the collection's *raw* tab. See [Ground Control Points](../products/ground-control-points.md). |
| Quality report (PDF), such as a Pix4D quality report | On a product row in the collection's *products* tab. See [Reports](../products/uploading-products.md#reports). |
| Other documents, such as flight plans, field notes or permits | In the mission's *accessible_support* folder. See [Supporting Documents](../organizing-data/missions.md#supporting-documents). |

## How Files Get to the Supporting Data Tab

| File on the tab | How it gets there |
|---|---|
| A file ending in `_uasmetadata.xml` | IDM creates this file from the collection's metadata and keeps it up to date. You don't need to upload it. |
| `geo.txt` | You upload a geo location file. IDM stores it as `geo.txt`, whatever its original name was. |
| `gcp_list.txt` | You upload a ground control point file. IDM stores it as `gcp_list.txt`, whatever its original name was. |

## Upload a Geo Location or Ground Control Point File

1. Add the file to the .zip or .tar.gz file that contains your raw images. If the images are already in the collection, compress the file by itself.
2. Open the collection and click the *Upload* button on the *raw* tab.
3. Check *Upload includes geo location file* or *Upload includes ground control point file*, and fill in the fields that appear. The geo location option is only shown if the collection's sensor is registered as having a geologger.
4. Select your compressed file and click *Upload*.
5. When the upload finishes, open the *supporting data* tab to confirm that the file is listed.

For the file formats and naming rules, see [Geologger Files](../products/geologger.md) and [Ground Control Points](../products/ground-control-points.md).

### Replace a File

Uploading a new geo location or ground control point file replaces the one already in the collection. You can start from the *raw* tab for either file. For `geo.txt`, you can also click *Reupload* next to the file on the *supporting data* tab, which opens the same upload form.

## Files That Are Skipped

Other files in a raw data upload, such as PDFs, spreadsheets and sensor log files (for example .json or .obs files), are not stored. IDM skips them and uploads the rest of the archive. Each skipped file is listed under *Show Messages* on the upload's task on the [Workflow Tasks](../workflow-tasks.md) page, with a message that it "is of an unsupported format and will be ignored."

![An upload task with the status Complete With Messages and its messages open, listing .obs and .json files that were ignored because their format is unsupported](img/skipped-files-messages.png)

If the archive contains only files that IDM skips, the whole upload fails. See [Upload Errors](../troubleshooting-processing-errors.md#upload-errors).

## Download Supporting Data

See [Downloading Supporting Data](../downloading-files.md#downloading-supporting-data).
