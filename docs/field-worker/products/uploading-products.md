---
title: Uploading Products
sidebar_position: 4
---

Products created or refined using external tools can be uploaded to the products tab of a collection for storage. Products can also be [uploaded to a project or mission without a collection](#upload-products-without-a-collection), when you have products but no raw data to store in IDM.

## Product Groups

Products in a collection are organized into product groups. Each group can hold one ortho, one DSM, one DTM and one point cloud, plus a report for each.

There are two ways to create a product group:

- **By processing.** [Processing a collection](generating-products.md#product-groups) creates a product group named after the *Product name* you enter. If a group with that name already exists, the outputs are added to it.
- **Manually.** Click *Create product group* on the collection's products tab and enter a *Product name*. The group starts empty, and you fill it by uploading products, as described in [Upload a Product](#upload-a-product). If a group with that name already exists, IDM uses that group instead of creating a new one.

One product group in each collection is the *primary* group. The primary group is the one downloaded by the collection's *Download All* button. A new product group, whether created by processing imagery or with *Create product group*, becomes the primary group.

- To make a different group primary, click *Make Primary* on it.
- To delete a group, click *Delete Group* on it. The primary group can't be deleted directly; make another group primary first.

## Upload a Product

1. Navigate to the products tab of the collection modal.
2. If you want the products in a new product group, click *Create product group*, enter a *Product name*, and click *Submit*. The name can only contain letters, numbers, periods and underscores. The new group becomes the primary group.

   ![](img/image-20260914-174233.png)
3. Click the *Actions* button on the right of the row for the type of product you want to upload, and select the upload option:
   - **Ortho:** *Upload*
   - **DEM:** *Upload DSM* or *Upload DTM*. A product group can hold both a DSM and a DTM.
   - **Ptcloud:** *Upload*

   An upload option is only shown while that slot is empty. To replace a product, first select *Remove* (or *Remove All*) from the same menu.

   ![](img/image-20260914-174432.png)
4. Select the file to upload, fill out the form, and click *Upload*.

   ![The Upload dialog for a DEM, with the Description and Processing Software fields, the supported file formats, and the file drop area](img/upload-product-dialog.png)

### Supported File Types

| Product | File types |
|---|---|
| Ortho | tif, tiff, png |
| DEM (DSM or DTM) | tif, tiff |
| Point cloud | las, laz |

Each product can also be uploaded inside a .zip or .tar.gz file.

### Upload Fields

| Field | Shown for | Description |
|---|---|---|
| Process upload | Ortho | Select whether you want IDM to generate the supporting files needed to view and stream your data or (if un-checked) to simply store the file as uploaded.<br /><br />**If checked,** IDM converts the file to a Cloud Optimized GeoTIFF (COG) and a PNG preview image (thumbnail).<br /><br />**If unchecked,** the file is still uploaded and attached to the product, but it won't have a preview and won't be viewable on IDM's map.<br /><br />Un-check this option if the file is already in the format you want to store it in and you don't want IDM to create derivatives for additional IDM functionality beyond storage.<br /><br />NOTE: Uploaded ortho and elevation products are kept in their original format while an additional COG is created to support cloud native functionality in IDM and for publishing. See [Cloud Native Formats](../../getting-started/cloud-native-formats.md). |
| Ortho Correction Model | Ortho | The elevation model the ortho was corrected (orthorectified) with: DSM, DTM or Unknown. |
| Enable Potree viewer for point cloud | Point cloud | If checked, IDM builds a tiled version of the point cloud (Potree format). This is required for the point cloud to be viewable in the web-based Potree viewer. If unchecked, the file is stored but won't render in that viewer. |
| Point Cloud EPSG Number | Point cloud | The EPSG code of the point cloud's coordinate system. |
| Point Cloud Projection Name | Point cloud | The name of the point cloud's projection. |
| Description | All | A description of the product. |
| Processing Software | All | Enter the software used to create the product being uploaded (ex: Pix4D). |

DSM and DTM uploads are always processed: IDM converts the file to a COG and generates a hillshade image from it, which is used to visualize it on the map.

### Reports

You can attach a PDF report, such as a Pix4D quality report, to each product row (*Ptcloud*, *DEM* and *Ortho*) in a product group.

1. Navigate to the products tab of the collection modal. If the collection doesn't have a product group yet, [create one](#product-groups).
2. If you also have the product itself, [upload it](#upload-a-product) first and wait for the upload to finish.
3. Click the *Actions* button on the right of the row the report belongs to, and select *Upload report*.

   ![The Actions menu open on the Ortho row of a product group, with the Remove and Upload report options](img/upload-report-menu.png)
4. Select the PDF file. The upload starts right away.
5. Click *Actions* on the same row again. When the report is stored, the menu shows *Reupload report* and *Download report*.

   ![The Actions menu open on the Ortho row of a product group that has a report, with the Remove, Reupload report and Download report options](img/reupload-report-menu.png)

Each row holds one report. The *DEM* row has a single report that covers both the DSM and the DTM. If your report covers several products, upload it to each row where you want it to be available.

To replace a report, select *Reupload report* and choose the new file. The report is always stored as `report.pdf`, so the original file name isn't kept.

:::warning

Upload the product before its report. Uploading an ortho or a point cloud deletes any report already on that row. Uploading a DSM or DTM doesn't delete the report.

Selecting *Remove* (or *Remove All*) on any row, including *DEM*, deletes the report along with the products. Download the report first if you need to keep it.

:::

[Processing a collection](generating-products.md) into an existing product group can also replace your report with IDM's own processing report. To avoid this, use a different *Product name* when you process.

## Upload Products Without a Collection

If you have products but no raw data to store in IDM, you can upload them directly to a project or mission. IDM creates a standalone product group for them, with the same metadata as a collection.

1. In the Site Viewer, navigate to the project or mission you want to add the products to.
2. Click the *Upload Products* button at the bottom of the sidebar. The button isn't shown at the site level.

   ![The Upload Products button](img/upload-products-button.png)
3. The *Upload to [project or mission name]* form opens. Fill it out:
   - *Product group name*: a name for the product group.
   - *Collection Date* (required) and *Collection End Date*: when the data was collected.
   - Optional metadata: *Short Name* (up to 8 characters), *Sunset Date*, *Project Type*, *Contracting Office* and *Vendor* (up to 50 characters each).
   - The UAV, sensor and *Collection Format* (all required), and other collection metadata. These are the same fields as when [creating a collection](../organizing-data/collections.md#collection-fields).

   ![The top of the Upload to form for a project, with the product group name, dates and project metadata fields](img/standalone-product-group-form.png)
4. Click *Create*. The new product group opens.
5. Upload each product from the actions button for its type, as described in [Upload a Product](#upload-a-product) (steps 3 and 4).

Standalone product groups are listed in the *Products* tab of the Site Viewer sidebar along with collection products. See [Viewing Products](viewing-products.md).
