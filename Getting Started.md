## Navigation

The app uses a top navigation bar with grouped icons: Dashboard, then Tools (Cleanup, Disk Space, Duplicates, Uninstaller), System (Processes, Startup Services), and Settings.

## Dashboard

Shows disk usage, system info, cleanup statistics, and recent operations. This is the default landing page.

## Smart Cleanup

1. Go to **Cleanup** in the navigation bar
2. Toggle any optional categories you want to include (`.DS_Store`, Maven, Go cache, Dart/Flutter, iCloud, Voice Memos, GarageBand/Logic, iMovie/Final Cut, Sleep Image)
3. Click **Start Scan**
4. Review the scan results — each category shows a risk badge (Safe, Moderate, Dangerous, Protected)
5. Select the items you want to remove (risky and personal-content groups start unselected)
6. Click **Clean Now**

## Find Duplicate Files

1. Go to **Duplicates**
2. Choose a folder (Home, Downloads, Documents, or custom)
3. Click **Start Scan**
4. Review duplicate groups; adjust selection with a smart strategy (Keep Oldest by default)
5. Click **Move to Trash**

## Uninstall an App

1. Go to **Uninstaller**
2. Select an app from the list or drag an `.app` bundle onto the drop zone
3. Wait for the deep scan to finish
4. Review related files grouped by confidence tier
5. Click **Uninstall**

## Automate Cleanup

Siri, Shortcuts, and Automator commands are enabled by default. See [[Siri & Automation]] for available commands and settings.

## Process Manager

The process list updates on launch. Use the toolbar to switch between Flat and Grouped view, sort by CPU/memory/name/threads, or manage whitelist/blacklist.

## Startup Services

Scan detects LaunchAgents and LaunchDaemons. Use the toggle to load or unload any service. Services are categorized as User, Third-party, or System.
