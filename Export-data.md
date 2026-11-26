# Export data

Use **Export data** to take research records out of Loupe for analysis, sharing or reuse. You can export a whole project or download the metadata and provenance events for a single object. Choose the format according to the records and relationships you need.

To reopen a project in Loupe later, use **Save project file**. See [Project files and backups](Project-files-and-backups). To share a readable report, see [PDF reports](PDF-reports).

---

## Export project data as CSV, ZIP or JSON

1. Open your project. Under **Actions** in the sidebar, select **Export data**. You can also open it from the project title menu.
2. Under **Select the format**, choose **CSV**, **ZIP** or **JSON**. For ZIP, decide whether to tick **Include media in the export**.
3. Select **Export data** at the bottom. Wait for **Export completed**, then find the file in your browser's downloads. Loupe uses the project title and date in the filename.

![Export data page showing the three project export formats and the project object count](images/loupe-export-data-formats.png)

The current **Export data** screen runs the export across the project. Filters or searches you applied in **Timeline view** do not carry over. The object count shown on the export screen is the project total. The output can have a different number of rows because each format represents the research differently.

| Format | What you get | When to use it |
| --- | --- | --- |
| **CSV** | A flat table with one row per object–event connection. Object, event and connection columns use the prefixes `object.`, `event.` and `relation.`. | Compare linked events and object details in one spreadsheet. |
| **ZIP** | Five separate CSV tables for objects, actors, events, references and object–event connections. You can also include eligible images. | Keep records in separate tables and join them by ID when needed. |
| **JSON** | An array of objects, each with object data, owner information when available, and a `linkedEvents` array. Linked events contain the event, connection, actors by role and references. | Work with the nested relationships in another tool or script. |

### Choose a flat CSV for linked research

The flat **CSV** follows the links between objects and events. If an object has two linked events, it has two rows. If the same event is linked to several objects, each connection has its own row. Objects without links do not appear in this export. A project without any connections can produce an empty flat CSV even when the project contains objects.

Look for `event.notes` for notes on the shared event and `relation.notes` for notes on an individual object's connection. Actor names are grouped into source, target and intermediary columns, and the reference titles are in the connection columns. To preserve identifiers such as `0017` when opening a CSV in a spreadsheet, import that column as text.

### Use a ZIP to keep the tables separate

Open the ZIP to find `objects.csv`, `actors.csv`, `events.csv`, `references.csv` and `object-event-relations.csv`. The object table includes objects that have no linked events. Match `objectId` and `eventId` in the connections table to the `id` in the corresponding record table. Actor and reference ID lists in the connections table use a pipe character between entries. Human-readable names and titles are included alongside the connection IDs.

The ZIP is an export for reuse. Its tables follow a different layout from the [CSV import templates](Import-data), and **Import a project** expects a saved project file.

![ZIP selected on the export screen with Include media in the export enabled](images/loupe-export-data-zip.png)

**Include media in the export** is available only for ZIP. The current exporter adds readable local AVIF assets from objects and references under `assets/`. It skips remote media, other local file formats such as PDFs or video, and files it cannot read. Use the ZIP contents to verify which files were included. The size displayed beside the checkbox is the project's media size, rather than the final archive size.

![Export completed shown at the bottom of the ZIP export screen](images/loupe-export-data-complete.png)

### Use JSON to keep events grouped by object

Each object in the project export has its own entry. An object with no links has an empty `linkedEvents` array. For one that has links, inspect the nested `event` and `relation` fields to distinguish the shared event from the evidence and notes specific to that object. The linked actor and reference data are included within the corresponding event entry. Unlinked events, actors and sources do not appear as separate collections in this format.

---

## Export object metadata as CSV

1. Open **Objects** and select the object you want.
2. Select **Export object** at the top right.
3. Choose **Export object metadata (CSV)** and open the downloaded file.

The CSV contains one data row with the object's title, inventory number, current owner and link. Each **Custom Data** key becomes a separate column. This option is useful for reusing the description of an individual object without downloading the rest of the project.

![Export object menu showing the metadata and provenance download options](images/loupe-export-data-object-menu.png)

---

## Export an object's provenance events as CSV or JSON

From the same **Export object** menu, choose **Export provenance events (CSV)** for a spreadsheet, or **Export provenance events (JSON)** for structured data. Both are scoped to the object you opened.

| Choose | What to expect |
| --- | --- |
| **Export provenance events (CSV)** | One row per linked event with the stored EDTF date, locations, description, event notes, price and currency. Actor names are grouped by role. Reference titles, links and descriptions have their own columns. |
| **Export provenance events (JSON)** | An array of the object's linked events. Actor entries retain role information and references retain their structured fields. Shared event notes appear as `eventNotes` and connection notes as `notes`. |

The **Notes** column in the object-level provenance CSV contains the shared event's notes. To retrieve notes on the object's connection, use the object-level JSON or the project CSV's `relation.notes` column. If an object has no linked events, its provenance CSV contains headings only and its JSON contains an empty array.

The date in these exports is stored EDTF, such as `1897~`, so the value retains precision and uncertainty. See [Dates and uncertainty](Dates-and-uncertainty) for how to read it.
