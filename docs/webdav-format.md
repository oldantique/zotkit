# Zotero's WebDAV attachment storage format

Zotero can sync attachment *files* to a WebDAV server provided by the user instead of
Zotero File Storage. For such libraries the Web API can neither serve nor accept file
contents, so a headless tool must implement the WebDAV layout itself. The format is
undocumented. The description below was determined by interoperability inspection of a
real library (uploading with zotkit, then verifying that desktop clients sync and open
the files normally), and it is what zotkit implements.

## Layout

Zotero stores all objects in a flat layout inside the `zotero/` directory on the
WebDAV server (the desktop app appends `/zotero/` to the configured URL). For an attachment item
with key `K` (an 8-character Zotero item key):

| Object | Content |
|---|---|
| `K.zip` | A ZIP archive containing the attachment file, named **exactly** as the item's `filename` field. One file per archive for normal attachments. |
| `K.prop` | A small XML document with the file's modification time and MD5 (see below). |

`K.prop`:

```xml
<properties version="1"><mtime>1720512345678</mtime><hash>d41d8cd98f00b204e9800998ecf8427e</hash></properties>
```

- `mtime`: the file's modification time in **milliseconds** since the epoch.
- `hash`: the MD5 of the **original file**, not of the zip.

## Upload flow (what zotkit does)

1. Compute `md5` and `mtime` (ms) of the local file.
2. Create the child attachment item through the Web API with
   `linkMode = "imported_file"`, `filename`, `contentType`, **and the `md5` and
   `mtime` fields set directly**. For WebDAV-backed libraries, the API accepts these
   fields on item creation and update. For libraries on Zotero File Storage, the
   dedicated file-upload endpoints must be used instead, and the API manages these
   fields itself.
3. `PUT <webdav>/zotero/K.zip`: a zip archive containing the file, with arcname = `filename`.
4. `PUT <webdav>/zotero/K.prop`: the XML document above.

The item's `md5`/`mtime` must match `K.prop`, and both must match the file inside
`K.zip`. Desktop clients check this agreement when they decide whether their local
copy is current. When the three agree, every synced desktop client downloads and
opens the file normally.

## Download flow

`GET K.zip` and extract the single member. `K.prop` can be used to verify the MD5
after extraction. `attach --verify` performs this download immediately after an upload
and compares the member's MD5 with the local file.

To determine whether a file is stored without downloading it (`show --attachments`):
`HEAD K.zip` → 200 stored, 404 missing.

## Notes and caveats

- The desktop client also maintains a `lastsync.txt` marker file in the directory.
  zotkit does not modify it, and desktop syncs have not been affected in practice.
- Zotero applies the same layout to group libraries only when they use its own storage;
  WebDAV sync is available for **personal libraries only** (a Zotero limitation, not a
  zotkit limitation).
- Linked-file attachments (`linkMode = "linked_file"`) store no file contents on
  WebDAV; only `imported_file`/`imported_url` attachments have `K.zip`/`K.prop` pairs.
- Reference implementation: `zotkit/core.py` → `Zot.attach` / `Zot.fetch`.

## Compatibility baseline

This format is **undocumented and carries no stability promise from Zotero**. It is
whatever the desktop client implements. Interoperability was validated against the
maintainer's macOS desktop client with the sequence upload via zotkit → desktop sync →
open → re-sync, in which every step behaved normally. That client is **Zotero 10.0.6**
as of 2026-10-20 (previously 9.0.6, 2026-08-05). After a major desktop release, run
this sequence once more (`attach` → desktop sync → open) before relying on bulk
writes. If the client changes the layout, this document and `Zot.attach`/`Zot.fetch`
must be changed together.
