Use **Import media** to attach a batch of local files to objects or sources already in your Loupe project. Loupe proposes matches based on filenames and record identifiers. The review step shows where each file would go before you save the batch.

For example, after importing an object spreadsheet, you can select a folder of photographs and let Loupe find the records that share their inventory numbers. For a single attachment whose filename is hard to match, you can also open the object or source and add it directly under **Media**.

## Choose a record type

Open the project and select **Import media** under **Actions** in the sidebar. In **Choose entity**, select the kind of record that should receive the files, then select **Next**.

| Choose | Loupe looks for |
| --- | --- |
| **Objects** | The object's **Inventory Number** and any filenames supplied in the `media` column of a previous CSV import. |
| **References** | The reference's **Title** and any filenames supplied in the `media` column of a previous CSV import. Reference records are listed under **Sources** in the sidebar. |

![Choose entity step offering Objects and References for a media import](images/loupe-import-media-choose.png)

Use separate batches for objects and references. If Loupe reports that no records of the selected type are available, create those records first or bring them in with [Import data](Import-data).

## Select media files

### Prepare filenames that Loupe can match

For objects, include the inventory number as a distinct part of the filename. For example, `0042-detail.png` can match inventory number `0042`. Keep any leading zeros. For references, a filename such as `Spring sale catalogue.pdf` can match a reference titled _Spring sale catalogue_. Loupe compares names without regard to capitalization and can also check the relative path when you select a folder.

If the files already have unrelated filenames, supply those names in the CSV's optional `media` column when creating the records. Put multiple names for the same record in one cell, separated by semicolons. Loupe uses the hint itself, its filename without any folder prefix, and the filename stem when looking for a match. The hints tell Loupe what to look for when you select the files later.

The matching rules can find a name inside a longer filename. When an identifier contains no period, Loupe looks for it at a boundary, such as next to a hyphen or underscore. Names that contain a period can match as substrings. If multiple records match a file, Loupe uses the first matching record. Check the proposed destination if the project contains repeated inventory numbers, similar reference titles or shared filename hints.

### Select a batch

On **Select assets**, choose **Select files** to pick individual files or **Select folder** to select the files in a folder. Loupe supports images, video, audio and PDFs. Check the file count under **Current selection**, then select **Next** to build the preview.

![Select assets step showing the file and folder pickers and a selection of four files](images/loupe-import-media-select.png)

### Follow the example from Import data

The [CSV example](Import-data#try-a-small-object-import) created a sculpture with inventory number `0017` and a plaque with inventory number `0042`. The sculpture's CSV row listed two filenames as media hints. This batch uses those hints as well as an inventory number.

| Selected file | Expected result |
| --- | --- |
| `sculpture-front.jpg` | Matches the sculpture through its CSV media hint. |
| `sculpture-back.jpg` | Matches the same sculpture through its second hint. |
| `0042-detail.png` | Matches the plaque through its inventory number. |
| `unassigned.png` | Has no matching identifier in this project and is skipped. |

The screenshots use four photographs from Digital Benin. The files were renamed for this exercise, and their assignments illustrate Loupe’s matching rules. [Photo 1](https://digitalbenin.org/api/assets/images/8q01xvhz/development/abb6d4557b075f53edf825b3b44ffa2d71ba727f-848x1080.jpg?w=400&q=75&auto=format) · [Photo 2](https://digitalbenin.org/api/assets/images/8q01xvhz/development/6f305a2777f0588b0410474b0e18f2714af9fa0c-2927x3000.jpg?w=400&q=75&auto=format) · [Photo 3](https://digitalbenin.org/api/assets/images/8q01xvhz/development/a70dda69862ec7aedd03834b5eb55bd65dcc1fc8-963x1200.jpg?w=400&q=75&auto=format) · [Photo 4](https://digitalbenin.org/api/assets/images/8q01xvhz/development/b397fec91a48ce41b292167679597986c645a713-3764x4195.jpg?w=400&q=75&auto=format)

## Review matches and import

### Check the proposed destinations

On **Review and import**, read the count and check each row. Loupe shows the filename, a preview where available, the matched record and its owner when available. The count is for files, so two files for the same object count as two matches. In the example, **Matched objects (3/4)** means three files found a destination across two objects.

![Review showing two files matched to the sculpture, one to the plaque and one unmatched file](images/loupe-import-media-review.png)

- If a file shows **Not matched**, check that you selected the correct record type and that the inventory number, title or CSV hint matches the filename. Unsupported files are skipped as well.
- If a file points to the wrong record, select **Back** and change the file selection or fix the filenames before analyzing again. The review shows Loupe's proposed assignments. To choose a destination yourself, attach the file under **Media** on the intended record.
- If some files are unmatched and the others are correct, you can import the matched files now and handle the rest separately.

### Save and verify

Select **Import** and wait for the progress indicator to finish. Loupe adds the matched files to the records' existing media. The success message reports both the number of assets and the number of records updated.

![Import confirmation showing three assets saved across two records](images/loupe-import-media-success.png)

Open the relevant [object](Objects#custom-fields-and-media) or [source](Sources#add-links-and-supporting-files) and check its **Media** section. For the sculpture, both the front and back files should now be attached. If a file was attached to the wrong record, remove it there and save the record, then attach it to the intended one.

![Sculpture record after import, with both example files visible under Media](images/loupe-import-media-attached.png)

If an import stops with an error, check the records before retrying. Loupe saves media one record at a time, so part of the batch may already have been attached. Select only the remaining files when you retry.
