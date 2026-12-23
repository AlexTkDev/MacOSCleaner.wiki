The Disk Space Analyzer shows where disk space is used inside a selected folder.

## Usage

Scanning runs on demand when you choose a folder and start analysis (switching tabs does not trigger automatic re-scans), using the CPU priority and concurrency from **Settings → Cleanup → Scan Performance** (`Economy` or `Power`). The idle screen includes a drag-and-drop card and **Quick Locations**. Scans honor **Scan Exclusions** (`UserScanExclusions`). The category filter picker stays pinned above the scrollable file list:

1. Select a folder (Home, Downloads, Documents, Desktop, or any custom folder, including user-selected folders on external volumes) or drop one onto the idle screen
2. The analyzer walks the folder (hidden files are skipped) and sorts files by size
3. Filter by file category or use the search bar
4. Navigate into subfolders with breadcrumb navigation
5. Preview files in-place with Quick Look (select a file, press Space)
6. Reveal files in Finder or move them to Trash

## Navigation

The analyzer supports folder-level drill-down. Click a folder in the list to enter it. The breadcrumb bar shows the current path and lets you navigate back to any parent.

## Search

The search field filters files by name or path within the current view.

## Quick Look

Select a file and press Space to preview it with the system Quick Look panel — no need to open the file in another app.

## File Categories

Recursive category filters: Videos, Audio, Photos, Apps, Documents, Archives (or All). `.framework`, `.dSYM`, and document bundles are excluded from the Apps category.

## Sizing

Sizes use APFS allocated blocks (`totalFileAllocatedSizeKey`) so reported usage matches what the disk actually holds. Symlinks are skipped, hardlinks are deduplicated by inode, and dataless iCloud items (not yet downloaded) are skipped to avoid misleading counts. Volume and home scans list folders skipped due to permissions, count user-excluded folders (`UserScanExclusions`), and report hidden/unscanned space.

## Trash Action

Deleting a nested file while a category filter is active removes it from the list immediately and recalculates parent folder sizes. A banner confirms Trash, permanent delete, or the exact `TrashError` reason (running app, mounted disk image, file in use, protected path, or missing permission).

Files are moved to Trash (`trashItem(at:)`) by default; permanent removal is strictly opt-in. Deletion is blocked for system directories, `/Volumes` roots, Time Machine backups, OS metadata folders (`.Spotlight-V100`, `.Trashes`), and files protected by the system privacy layer.
