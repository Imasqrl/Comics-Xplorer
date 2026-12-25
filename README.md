# Comics Xplorer

A personal, offline-capable comic library for modern desktop, iPad, and Android browsers. This is an installable web app, not an App Store or Play Store app.

- Import CBZ and PDF comics for offline reading, with cover thumbnails, tags, search, sorting, and grid or compact views.
- Read in single-page or two-page mode, zoom and pan, and return to the last-read page or a named bookmark.
- Optionally browse and download comics from the app's OneDrive folder, and sync selected comics' reading progress and bookmarks across devices.
- Export and restore a JSON backup of local bookmarks, progress, and tags.

## Develop and test on a PC

Install Node.js 22.13 or later, then open PowerShell in the project folder:

```powershell
cd "C:\path\to\Comics-Xplorer"
npm ci
npm test
npm run build
npm run preview
```

`npm test` runs the automated test suite. `npm run build` creates the production site in `dist`. Open the address printed by `npm run preview` to test that build, and press Ctrl+C to stop the server. For development with live updates, use `npm run dev`. These servers bind to localhost and are for testing on the PC itself; their addresses are not accessible from your phone or iPad.

## Use on an iPad or Android phone

1. Publish the contents of `dist` to an HTTPS static website host. The site must serve `index.html`, `sw.js`, `manifest.webmanifest`, and the other generated files together, including the `assets` and `pdfjs-wasm` folders. The latter contains PDF image decoders needed by some comics. A static host is sufficient; there is no server-side database.
2. Visit that HTTPS address in Safari on the iPad, or Chrome on Android, while online. Allow the initial app download to finish.
3. On iPad, use Safari's Share menu and choose **Add to Home Screen**. On Android, use Chrome's menu and choose **Install app** or **Add to Home screen**, depending on the browser version.
4. Open Comics Xplorer from its Home Screen icon. Choose **Add comics**, then select CBZ or PDF files from Files or another supported file provider. If OneDrive is not visible, install and sign in to the OneDrive app and enable its location in the device's file picker. Your files must finish importing before going offline.

The website hosts only the app. Selecting a file imports a copy into the browser's storage on that device; the app does not upload the comic to the host or modify the original OneDrive file. Browser/provider behavior can vary, and the system picker controls how OneDrive filenames are displayed. Comics Xplorer displays full filenames after import.

Open the installed app once online and wait for the offline-ready message before relying on it offline. You can then read successfully imported comics without internet. Large files require enough available device storage. Web storage may be limited or cleared by the device or user; keep your original comics elsewhere.

If an import reports insufficient browser storage, free space on the device or remove downloaded comics from the app and try again. An unsuccessful import does not add a partial comic. Libraries created by earlier versions remain readable; their existing files are left in place, while new imports use the updated storage format.

CBZ files are imported in small chunks to reduce peak memory use. Keep the app open until the import completes. If the browser is interrupted, temporary data from that unfinished import is removed when the app is opened again after 24 hours. Very large PDFs still require the whole file in memory and may not import on memory-constrained devices.

For GitHub Pages, publish the contents of `dist` at `https://<account>.github.io/Comics-Xplorer/` and open that exact HTTPS address. Do not upload the enclosing `dist` folder as a subfolder. Each URL and Home Screen installation has separate local data, so changing the host or path will not transfer an existing library.

To update an existing installation, redeploy the new `dist` contents to the same address, then open the app online and allow it to update. Export bookmarks and tags first as a precaution. Do not remove the Home Screen app or clear its website data to update it; that can remove its local library.

## OneDrive catalog and metadata sync (in development)

### Connect and find the app folder

1. Choose **Connect OneDrive** and sign in to your own personal Microsoft account. The app requests access to its app folder, not your whole OneDrive.
2. In OneDrive, find the app folder under **My files > Apps**. It is typically named after the app registration, such as `Comics Xplorer Sync`; its name or location can differ if it was renamed or moved. Connecting the app creates the folder if needed.
3. Place CBZ or PDF files directly in that folder or in its subfolders. The app does not automatically upload your comic files. Leave the `comic-...` folders alone: they contain sync metadata, not copies of the comics.
4. In Comics Xplorer, choose **Refresh catalog**. The app lists eligible files in the app folder and subfolders, plus selected synced titles. Other OneDrive folders are not searched.

Catalog refresh may take time, particularly when loading many folders, metadata files, or thumbnails. If a newly added comic or cover is missing, confirm OneDrive has finished syncing, check the signed-in account and folder, and refresh the catalog again. After deploying an app update, open the app online and allow it to update before refreshing. Do not clear browser data or uninstall the app to troubleshoot: that can erase the local library.

### Catalog and custom covers

The catalog groups files with the same filename apart from `.cbz` or `.pdf` when there is exactly one of each format. Each format has its own **Download** or **Read** action. Downloaded comics are stored on that device for offline reading. For a previously synced title, the app verifies the downloaded file against its fingerprint; other downloads are validated as comics but have no prior fingerprint for comparison. A download does not automatically enable progress sync unless that exact file was already selected for sync.

The catalog prefers a matching custom cover, then a synced cover or an available OneDrive thumbnail. If none is available, it displays a filename placeholder without downloading the comic. To add a custom cover:

1. Create a `Comics Xplorer Covers` folder directly inside the OneDrive app folder.
2. Place a JPEG, PNG, or WebP image no larger than 512 KiB in that folder. Give it the comic's filename with the image extension instead of `.cbz` or `.pdf`, such as `issue-1.jpg` for `issue-1.cbz` and `issue-1.pdf`.
3. Wait for OneDrive to sync the image and choose **Refresh catalog**.

One custom cover is shared by unambiguous matching CBZ and PDF versions. If multiple comics or images have the same name, the app does not guess which cover to use. The app does not currently generate or approve custom catalog covers automatically; provide the image yourself.

### Reading progress and bookmarks

Choose **Sync progress** for an individual local comic. The app reads its file in chunks to identify identical copies, then syncs reading progress, device names, bookmarks, and a catalog entry containing the filename, file details, and cover thumbnail. Comic files and tags are not uploaded. Each user signs in to their own account, and each device must use the same account and the same exact comic file to share that file's progress.

CBZ and PDF versions grouped under one cover are separate files: their progress and bookmarks do **not** automatically sync with each other. When progress is available from another device, the reader offers that device's last-read and furthest-read pages without changing the current page unless you choose one. Named bookmarks show their originating device and timestamp when sync is enabled.

After sync is enabled, changes are saved locally and retried when the app is open and reconnected. Use **Sync now** to request a sync. **Stop sync** pauses syncing for that comic without deleting existing OneDrive metadata or its catalog entry; **Resume sync** sends subsequent local changes. The device names and progress shown in the catalog are last reported, not a live list of devices holding the comic. Local reading and backups do not require a connection.

### Privacy and app registration

Each user signs in to their own personal Microsoft account and consents to access to the Comics Xplorer app folder. The public application client ID identifies the app; it does not grant access to an account. No password or client secret is included in this project. Authentication tokens are held in browser session storage, and the user may need to sign in again after closing the browser session. **Disconnect OneDrive** clears this app's cached account and tokens without deleting local comics or OneDrive files.

The project currently uses the public client ID in `src\onedrive.js`. To use your own Microsoft Entra app registration, replace its `CLIENT_ID` with your registration's Application (client) ID, register each exact app base URL as a single-page application redirect URI, and enable the delegated `Files.ReadWrite.AppFolder` permission. The configured authority supports personal Microsoft accounts. The connection requires HTTPS (or localhost for development). Never add a client secret or account credentials to this public client.

## Library and reader

- Switch between large covers and compact rows using the buttons beside the search box. Sort by date added, filename, format, or size; search filenames and tags.
- The **Pick up where you left off** section shows the last-read comic and its cover; the **Continue reading** filter shows previously opened comics. The **Downloads** navigation item currently opens the general library, not a separate downloads-only list.
- Use **Edit tags** on a comic to enter comma-separated tags. **Remove** deletes that device's local comic and its metadata, not the original.
- The reader remembers the last page for each comic. Use **Bookmark** to name additional pages and **Bookmarks** to return to or remove them.
- Use **Single** or **Two pages**, the zoom buttons, or pinch and drag on a touch screen. Tap the left or right half of a single page, or the left or right page of a spread, to turn pages. You can also tap the outer thirds of the surrounding reader area; dragging or pinching does not turn a page. Two-page mode advances two pages at a time; it does not automatically detect comic panels or reading direction.
- CBZ image pages are ordered by filename using natural numeric sorting. Supported images are JPEG, PNG, WebP, GIF, and BMP when supported by the browser. Password-protected PDFs and encrypted CBZ pages are not supported.

## Back up bookmarks and tags

Use **Export bookmarks & tags** to save a JSON backup outside the app. To restore, first import the original comics, then choose **Restore backup** and select that JSON file. Restore matches comics by filename and file size and replaces matching titles' tags, bookmarks, and reading progress; missing or ambiguous matches are skipped. The backup does not contain comics.

Each device and browser installation has its own separate local library. Optional OneDrive sync transfers selected comics' metadata, not their comic files. Export and restore can also transfer metadata between devices when the same files have been imported; it is useful before clearing browser data or removing the app.
