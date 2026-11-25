An object record is the starting point for documenting the history of a cultural item. It holds the information that identifies the item, such as its title and inventory number, alongside images and any extra details you want to keep. The same record brings together the provenance events you have linked to that item.

## Create or edit an object

Open a project and select **Objects** in the left sidebar. Use **Search objects…** to find an existing record by title or inventory number. The list also shows how many provenance events are linked to each object. Select a title to open the full record.

![The Objects list filtered to object 100654, with its inventory number and linked event count visible](images/loupe-project-object-search.png)

### Create a record from scratch

1. Select **Create Object** above the list.
2. Enter a **Title** that will help you recognize the item later, such as _Carved wooden sculpture_. The title is required. You can add the inventory number, owner, catalogue link, custom data and images as you find them.
3. Select **Create Object** at the bottom of the form. Loupe opens the new record, where you can review the details and start linking provenance events.

![The Create Object form with a title entered and fields for inventory number, owner, link and custom data](images/loupe-start-create-object.png)

### Edit an existing record

Open the object from the list. Under **Object info**, edit the fields you want to update, then select **Save changes** at the bottom of the page. For example, if you start with a working title and later identify the object in a museum catalogue, you can update the title, enter the inventory number and paste the catalogue link in one edit. The **Activity** area on the right shows when the Loupe record was created and last updated.

### Import objects from a spreadsheet

Use **Import data** above the Objects list to bring in several records from a CSV file. Start from Loupe’s template so the columns match what the importer expects. Keep inventory numbers as text in your spreadsheet when they have leading zeros. Review the records Loupe reads from the file before importing them. The [Import data guide](Import-data) covers the full process.

## Inventory number, owner and link

Use these fields to make it easier to identify the object and trace where its catalogue information came from.

- **Inventory Number** holds the identifier used by the institution or collection. Copy it as it appears in the catalogue, including any letters, punctuation or leading zeros. In the sample project, the object titled `100654` also has `100654` as its inventory number. You can use a descriptive title and keep the identifier in its own field.
- **Owner** lets you choose an [actor](Actors) from the project, such as a museum, organization or person. For previous owners or changes of custody, record the relevant events under **Provenance events** so each change can have its own date, actors and evidence.
- **Link** holds a web address for the object, such as its page in an online collection catalogue. Cite the evidence for a particular provenance event through the event link, where you can also explain which part of the source supports it.

![Object 100654 in the sample project, showing its basic information and the navigation to its provenance events](images/loupe-objects-detail.png)

## Custom fields and media

### Add or remove custom data

Use **Custom fields** for details that help with your research and have no dedicated field in the form. Under **Custom Data**, type the field name in **Key** and the information in **Value**. For example, enter `Material` as the key and `Wood` as the value. Loupe adds another blank row as you type, so you can add a separate detail such as `Dimensions` with a value that includes the unit.

Reuse the same spelling and capitalization for keys you use across several records. This makes the records easier to compare, especially when you export them to a spreadsheet. To remove an entry, select the trash icon beside its row and save your changes.

### Attach or remove images

Scroll to **Media**. Click the upload area to choose files, or drag images into it from your file manager. You can attach several views of the same object, such as an overall photograph and a close-up of an inventory mark. Check the previews before saving to make sure the files belong to this record.

Use the remove control on an image preview if you selected the wrong file or want to detach an existing image. Select **Save changes** after editing media on a saved object. To attach images to many records at once, use the project’s [Import media](Import-media) workflow.

## View linked provenance events

On the object detail page, choose **Provenance events** in the **About this object** menu to jump to its linked history. The object timeline shows the linked events and their dates or date ranges. Select an event row to expand it and inspect the details, including any actors, references and notes recorded on the link.

![Linked provenance events for sample object 100654 in the object timeline](images/loupe-objects-linked-events.png)

Select the paragraph icon for **Text view** to read the linked events as a narrative. Use **Copy text** to copy the generated wording into your research notes. Return to **Timeline view** with the button next to it to inspect the events individually.

![The object's provenance text view and Copy text button](images/loupe-objects-text-view.png)

### Link an event and add evidence

1. Select **Link/add event**. Choose **Create a new event** if you are recording it for the first time, or **Link existing event** if it is already in the project.
2. For a new event, enter its type and any known details, such as its date and location. Select **Save and set** to return to the link. For an existing event, select it from the list and confirm the selection.
3. On the link, add the actors and references that apply to this object. Use **Notes** for object-specific details, such as a catalogue’s lot number or a discrepancy you found while checking sources. Select **Save** to connect the event to the object.

If several objects were catalogued in the same auction, you can reuse the auction event and cite the entry relevant to each object on its own link. See [Provenance events](Provenance-events) for more about recording the events themselves.

### Correct or remove a link

Expand an event row in the object timeline and select **Edit** to revise the link. Use **Remove** and confirm if that event was linked to the wrong object. Removing the link detaches the event from this object. The event remains available in the project and on any other objects linked to it.

## Export objects and their provenance

Open a record and select **Export object** in the upper-right corner. Choose a format based on what you want to reuse.

![Export object menu showing PDF, metadata CSV, and provenance CSV and JSON options](images/loupe-objects-export.png)

| Choose | Use it when you need |
| --- | --- |
| **Export PDF report** | A readable report with the object’s details and provenance timeline. |
| **Export object metadata (CSV)** | A spreadsheet row for the object’s descriptive information and custom fields. |
| **Export provenance events (CSV)** | A table of the object’s linked events for review or analysis in a spreadsheet. |
| **Export provenance events (JSON)** | Structured event data for use in another tool or workflow. |

To generate a single PDF for every object in the project, go back to **Objects** and choose **Export all objects as PDF**. Select **Generate PDF**, wait for the report to finish, then select **Download PDF**. See [PDF reports](PDF-reports) and [Export data](Export-data) for more on these formats.

## Delete an object

Use **Delete object** at the bottom of the object page and confirm to remove the record. This also removes its links to provenance events. To correct the history of an object you want to keep, remove the relevant event link instead.

To delete several records, select their checkboxes in the **Objects** list, choose **Delete selected**, and confirm. Review which records are selected before proceeding. If you need a recoverable copy of the project, use **Save project file** first. See [Project files and backups](Project-files-and-backups).
