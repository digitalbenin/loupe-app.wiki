# PDF reports

Use a PDF report when you want a readable copy of an object's information and provenance that you can review, print or share. Loupe can generate a report for the object you have open or combine the reports for every object in the project into one PDF.

For a spreadsheet or structured data, see [Export data](Export-data). To save a project you can reopen in Loupe, see [Project files and backups](Project-files-and-backups).

---

## Export a PDF report for one object

1. Open **Objects** in the project sidebar and select the object you want to report on.
2. If you have edited the object, select **Save changes** before exporting. The report uses the saved record and its linked provenance events.
3. Open **Export object** in the upper-right corner and select **Export PDF report**.
4. Wait for the download, then open the PDF from your browser's downloads.

![The Export object menu with Export PDF report available for the open object](images/loupe-pdf-object-menu.png)

The filename uses the inventory number when available and the object title otherwise. The report uses portrait A4 pages. Export again after changing the record if you need a current copy.

### Read the object information and timeline

The report begins with **Object info**. It includes the title, inventory number, current owner, link and custom data where available. Loupe can place one usable object image next to the information. Additional attachments remain available on the object or source records in Loupe.

![Object info page from an exported PDF, showing a generic object record and one image](images/loupe-pdf-object-info.png)

If the object has linked events, the next section is **Provenance timeline**. It shows the events on a date axis using the event types and date markings used in Loupe. The report places events in chronological order and continues the timeline on additional pages when needed. An object without linked events has an object information page only.

### Read the event details

Below the timeline, **Provenance event details** gives each linked event its own entry. Depending on what was recorded, the entry can include the type, EDTF date, start and end locations, description, source and target actors, shared event notes and reference titles.

![Provenance timeline and event details from the exported PDF for the example object](images/loupe-pdf-provenance.png)

The PDF shows a selection of fields for reading. For example, the event entry's **Notes** field contains the shared event notes, and **References** prints the reference titles. To review notes on an individual connection, intermediary actors or source attachments, open the connection in Loupe. To reuse structured connection notes, see the JSON options in [Export data](Export-data). See [Dates and uncertainty](Dates-and-uncertainty) for how to read the stored EDTF values.

---

## Export all objects as a single PDF

1. Open **Objects** in the project sidebar and select **Export all objects as PDF** above the list. The export includes every object in the project, including those without events. Searching the list or selecting checkboxes does not limit the report.
2. Select **Generate PDF**. Loupe counts and renders the objects, then finalizes the document. The progress indicator shows how many objects are included as it works.
3. When **PDF ready** appears, select **Download PDF**. Keep the dialog open until you have downloaded the file.

![Combined export dialog with the Generate PDF button](images/loupe-pdf-generate.png)

![Combined export dialog showing that the PDF is ready and can be downloaded](images/loupe-pdf-ready.png)

The download is one file named after the project with the suffix `-object-reports.pdf`. The reports are grouped by object in title order. Each object begins on a new page with its own **Object info**, followed by its provenance pages if it has linked events.

### Cancel or retry a large export

The combined export needs at least one object. Loupe warns when a project has more than 1,000 objects because rendering a large document can take a long time and use substantial browser memory. Use **Cancel** during generation to stop the export. If generating the combined report fails, reopen the dialog to try again or download individual object reports using **Export PDF report**.
