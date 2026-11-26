# Project files and backups

Loupe stores projects in the browser where you work. A project file gives you a dated copy of your records that you can reopen in Loupe, including on another browser or device. Save a copy before clearing site data, changing browsers or making changes you may need to recover from.

---

## Save project file

1. Open the project and save any edits you want to include.
2. Select **Save project file** under **Actions** in the sidebar. You can also open the project title menu and choose **Save project file** there.
3. Look in your browser's downloads for a file ending in `-backup.json`. The filename includes the project title and export date. Keep it somewhere you can find again.

![Project menu showing the Save project file command](images/loupe-backup-save.png)

### What the project file contains

The file includes the project title and description, objects and their custom data, actors, provenance events, sources, and the connections between them. It preserves the actor roles, cited sources and notes on individual object–event connections.

Loupe keeps remote media URLs in the file. If a locally stored attachment has a recorded source URL, the backup uses that URL in place of the local copy. The project file contains no media file bytes. A local upload without a source URL is omitted from the backup. Media loaded by URL also depends on that address remaining available.

Keep the original files separately if you need to restore local photos or documents. The optional media in a [ZIP data export](Export-data#use-a-zip-to-keep-the-tables-separate) covers eligible local AVIF images. Keep the originals for the complete set of attachments.

---

## Import a saved project on another browser or device

1. Copy the `-backup.json` file to the device where you want to work, or make it available to that browser.
2. Open Loupe and go to the projects screen. If you are already inside a project, open its title menu and choose **Back to projects list**.
3. Select **Import a project** and choose the saved JSON file. Wait for the import to finish and Loupe to open the restored project's **Overview**.

![Projects screen with Import a project available above the project list](images/loupe-backup-import.png)

Import creates a separate project with the title saved in the file. If you import a backup in the same browser, the original project stays in the list and you may see two projects with the same title. Use **Edit project** to give the restored copy a distinct title if you plan to keep both.

![Restored project Overview showing object, event, actor and reference counts](images/loupe-backup-restored.png)

### Check the restored project

On **Overview**, compare the record counts with the project you saved. Open an object and check its details and linked events. Expand an event to confirm that its actors and references are still connected. If you have local attachments to restore, use [Import media](Import-media) or attach them from the relevant object or source record.

![Restored object–event connection showing the example actor and source](images/loupe-backup-connection.png)

### If Loupe cannot open the file

Use the JSON downloaded through **Save project file**. The JSON from **Export data** and the CSV templates belong to separate workflows. If Loupe reports an unsupported backup or invalid JSON, check that you selected the correct, complete download. If you still have access to the original project, save a fresh project file and try importing that copy.

---

## Keep a backup of browser data

A backup is a snapshot taken when you download it. Later edits in Loupe stay in the browser until you save another project file. Keep a dated copy after substantial changes and before clearing browser data or deleting a project. If the project uses local attachments, store the original files alongside the backup so you can reattach them.

If you need to recover older work, import the earlier project file and check the restored copy before deciding which project to continue. A saved project file does not merge records into an existing project.
