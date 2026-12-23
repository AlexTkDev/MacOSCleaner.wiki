The Duplicate File Finder finds exact duplicate files within a chosen folder.

## Interface

Opens to an idle screen with a drag-and-drop card and **Quick Locations**. Results appear in a master-detail split view (`HSplitView`) with thumbnails, Original/Duplicate badges, and a sticky action bar. Select a file and press Space for a Quick Look preview; photo and high-resolution image previews are supported. Long paths are displayed with middle truncation to stay readable.

## Why Use It

Duplicate files waste disk space silently. The finder locates them with certainty — only files that hash identically are reported as duplicates.

## How It Works

A staged pipeline avoids hashing every file in full:

1. **Collect files** — walk the folder, skip excluded directories and extensions
2. **Size filtering** — group files by byte size; only groups with 2+ files proceed (files under 50 KB are skipped)
3. **Header hash** — hash the first 4 KB (SHA-256) of each candidate
4. **Full hash** — stream the full content (SHA-256, 64 KB chunks) to confirm exact matches

Hashing runs in Swift actors for race-free parallelism using the CPU priority and concurrency from **Settings → Cleanup → Scan Performance** (`Economy` or `Power`).

## APFS Clones & Hardlinks

`APFSStorageIdentity` inspects allocated size (`allocatedSizeBytes`), `lstat`, hardlink counts, and APFS clone attributes instead of relying only on logical file size. Items sharing physical blocks are labeled **APFS Clone** or **Hardlink**. Reclaimable space counts `0 B` for shared blocks when deleting only part of a clone or hardlink group; shared blocks count only when all references are selected.

## Scan Exclusions

System directories, the Library folder, user-configured **Scan Exclusions** (`UserScanExclusions`), VCS folders (`.git`, `.svn`), build artifacts (DerivedData, `node_modules`, `Pods`, `.build`), caches, app bundles, and dataless iCloud items are never scanned. Source code, fonts, databases, and localization files are excluded from results — they are never suggested for deletion. External volumes (`/Volumes/...`) are scanned only when explicitly selected by the user; volume roots, Time Machine backups, and OS metadata folders (`.Spotlight-V100`, `.Trashes`) stay blocked.

## Smart Selection

After a scan, one strategy can be applied via Smart Select:

| Strategy | Result |
|---|---|
| Keep Oldest Copies (default) | Keeps the oldest file by modification date |
| Keep Newest Copies | Keeps the newest file by modification date |
| Select All | Marks every copy for removal |
| Deselect All | Clears the selection |

You can always override the selection per file before deleting.

## Deleting

Before deleting, files are re-hashed to catch changes since the scan: changed files are skipped, and at least one intact copy always stays. Selected files are moved to Trash (`trashItem(at:)`) by default; permanent removal (`removeItem(at:)`) is strictly opt-in. Only files inside the scanned folder and outside protected system paths are processed. The trash action requires confirmation.

## Search

The search field filters groups by file name or path.
