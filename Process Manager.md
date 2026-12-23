The Process Manager lists running processes and lets you monitor or terminate them.

## Process List

Shows process name, CPU usage, memory usage, and thread count. The list refreshes automatically at a configurable interval.

## Views

- **Flat** — all processes in a single list
- **Grouped** — processes grouped by their owning application

## Sorting

Click any column header to sort by name, CPU, memory, or threads.

## Terminating Processes

Select a process and use the **Terminate** button to send a termination request, or the **Force Kill** button for stubborn processes. Confirmation is required before any process is terminated.

## Protection

- **Critical system processes** — `kernel_task`, `launchd`, and other protected processes cannot be terminated
- **Whitelist** — processes that must never be terminated
- **Blacklist** — processes marked for quick termination

Protected processes show a shield icon and cannot be terminated.

## Performance

The list uses chunked lazy loading (`LazyVStack`) and memoized filtering to keep scrolling smooth with hundreds of processes.

## AI & MCP Orphans

Orphaned `node`, `bun`, `Python`, MCP server, and headless Chromium subprocesses from local AI coding agents can remain after a session ends. Detection is built directly into **Processes** with no extra tab or background monitor:

- **Privacy-preserving inspection** — `AIProcessScanner` and `ProcessSignatureRegistry` use Darwin `libproc` and `sysctl(KERN_PROCARGS2)` to read only `argc/argv` and never `envp`, so API keys and tokens are never read
- **Filtering & guards** — skips `launchd` agents, `tmux`/`zellij`/`screen` sessions, and allowlisted servers; checks `fd 0`/`fd 1` pipe state, idle time (`RUSAGE_INFO_V4` + `tty` mtime), and current-user ownership (`pbi_uid == getuid()`)
- **UI** — shows one conditional **AI & MCP Orphans** filter pill only when matches exist, displaying subprocess trees (`MCP → Chromium`) and project working directories; reuses the existing whitelist and on-device AI explanations
- **Safe 3-step shutdown** — `AIProcessTerminator` terminates trees bottom-up (leaves → root) with `pbi_start_tvsec` PID-reuse verification: `SIGTERM`, wait up to 3 seconds, then `SIGKILL` only if still alive (idle CLI agents triggered via App Intent disable `SIGKILL`). Reclaimed memory is logged to history
- **Settings & automation** — configure the idle threshold in **Settings → Processes** (`2h` / `4h` / `8h` / `Never`, default `4h`), or run **Reclaim Orphaned AI & MCP Memory** via Shortcuts (see [[Siri & Automation]])

## System Processes

Processes owned by the system or by another user cannot be terminated. The list hides processes that cannot be inspected.
