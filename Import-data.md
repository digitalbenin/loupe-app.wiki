# Import data

Use **Import data** to bring a spreadsheet of research records into an existing Loupe project. Each CSV file imports one kind of record. If you have objects, actors, events and sources in the same workbook, prepare a separate CSV for each kind.

The import creates new records. It can keep filenames for later attachment, while object ownership, actor roles, event links and citations are set up in the project after import. To reopen a whole project saved from Loupe, use **Import a project** from the projects screen. See [Project files and backups](Project-files-and-backups).

---

## Choose a record type and download its CSV template

1. Open the project you want to import into. In the sidebar under **Actions**, select **Import data**. You can also start from a record list, where **Import data** preselects its record type.
2. In **Choose entity**, select **Objects**, **Actors**, **Events** or **References**. The importer calls source records **References**, as the edit form does.
3. Select **Next**. In **Upload CSV**, use **Download** to get a template for the selected record type. Keep the header row and replace the example row with your data.

![Choose entity step showing the four record types available for CSV import](images/loupe-import-data-choose.png)

Start with a fresh template for each type. The headers are the names Loupe uses to read values, so keep their spelling and capitalization. A column may be required in the header even when its cells can be empty.

| Choose | Standard headers to keep | Values and extra columns |
| --- | --- | --- |
| **Objects** | `title`, `inventoryNumber`, `link` | Enter a title on every row. The optional `media` column holds filenames. Other supported columns become custom data. Assign **Owner** in Loupe after import. |
| **Actors** | `name`, `description`, `viafId`, `wikidataId`, `links` | Enter a name on every row. Use a pipe (`\|`) between multiple URLs in `links`. Loupe ignores extra columns. |
| **Events** | `title`, `type`, `dateEdtf`, `locationStart`, `locationEnd`, `description`, `notes`, `price`, `currency` | An event title may be empty. Enter a type from **Allowed values** and use EDTF for dates. Loupe ignores extra columns. |
| **References** | `title`, `link`, `description` | Enter a title on every row. The optional `media` column holds filenames. Loupe ignores other extra columns. |

---

## Prepare and upload a CSV file

### Format the spreadsheet

Use one row per record. Keep optional values blank when the source gives you no information. If you use a spreadsheet editor, format inventory numbers, identifiers and EDTF dates as text before entering them. This preserves values such as `0017` and stops dates such as `1897~` from being converted to a spreadsheet date. Export the sheet as a comma-separated CSV, preferably in UTF-8 to preserve accents and other characters. A semicolon-separated CSV will not be read as a table by this importer.

Use unique, non-empty headings. Loupe generates record IDs and timestamps automatically. Reserved headers such as `id`, `projectId`, `createdAt`, `updatedAt`, `metadata` and `importMedia` cause an error. The object importer also rejects `ownerId`. For custom object data, give each field its own column, such as `Material` or `Dimensions`.

In `link` or `links`, use a full URL including its scheme. Inside `media`, use semicolons between filenames. These are hints for the separate [Import media](Import-media) workflow. The CSV alone does not attach the files.

### Try a small object import

This file has two complete object titles and one deliberately incomplete row. It lets you see how Loupe preserves leading zeros, reads custom fields, and reports a row it cannot import.

```csv
title,inventoryNumber,link,media,Collection
Example object A,0017,,example-01.jpg;example-02.jpg,Collection A
Example object B,0042,,,Collection B
,0051,,,Collection A
```

`Collection` becomes **Custom Data**. Loupe displays the two filenames in **Import Media** for record `0017`. In the current object importer, the original `media` cell also appears in **Custom Data** when it has a value. A blank `link` cell is fine. The row containing `0051` is skipped because it has no title.

### Prepare event dates and types

For an event, use a value such as `1897~` or `2007-05/2008-09` in `dateEdtf`. Loupe checks non-empty values with its EDTF validator. An invalid value causes that row to be skipped. A blank date is accepted. See [Dates and uncertainty](Dates-and-uncertainty) for supported examples and differences between form validation and timeline plotting.

Use **Allowed values** on the upload step as the reference for event types. Loupe accepts the listed key or corresponding display label, regardless of capitalization. A blank or unrecognized type is imported as `unknown` and does not cause the row to be skipped. The downloaded Events template currently uses `acquisition` in its example row. Replace it with the type supported by your evidence, such as `purchase`, `donation` or `catalogued-for-auction`.

### Upload and inspect the file

On **Upload CSV**, choose the CSV file or drag it into the upload area. Check the displayed filename and select **Next**. If Loupe reports a file-level error, fix the CSV and upload it again. A missing standard header or an unterminated quoted cell prevents Loupe from opening the review.

![Upload CSV step for Objects, with the Download template link and file upload area](images/loupe-import-data-upload.png)

---

## Review and import records

On **Review**, compare the number of records ready with the number you expected. Read the preview columns to check that titles, identifiers, URLs and filename hints are in the right places. For objects, check **Custom Data** to confirm how additional columns were read. Loupe matches fields by header name.

If you see **Rows skipped**, read each message before proceeding. For example, a row can be skipped because it has no required title or name, contains an invalid URL, or has more values than there are columns. Fix the original CSV and use **Back** to upload it again if you want those rows included in this batch. If you continue, only the rows shown as ready are imported.

![Review showing two objects ready, their custom data, and a third row skipped because its title is missing](images/loupe-import-data-review.png)

Select **Import** after checking the preview. Wait for the success message to confirm how many records were saved. Select **Open objects**, or the corresponding **Open** button for the record type, to inspect the results. Use **Process another file** to start another import.

![Successful import with the count and the Open objects and Process another file actions](images/loupe-import-data-success.png)

![Objects list showing both records saved by the example import, with their leading zeros preserved](images/loupe-import-data-objects.png)

Reimporting the same file creates another set of records. If you already imported the good rows and want to add the skipped ones, prepare a CSV containing just the corrected rows and the required header. After importing, use [Objects](Objects) to assign owners, [Provenance events](Provenance-events) to connect events to objects and record the evidence, and [Import media](Import-media) to review filename matches and attach files.
