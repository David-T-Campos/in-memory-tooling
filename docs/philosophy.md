# Philosophy: Cross-Platform Tiered Architecture

This project is built on the principle of zero-friction development through a tiered architecture that optimizes for speed and SSD longevity across different operating systems.

## Tiered Architecture by Platform

### Linux & WSL2
Utilizes Native OverlayFS combined with tmpfs. This allows for near-instantaneous file operations by layering a volatile memory-based write layer over the persistent disk storage.

### macOS
Employs APFS copy-on-write cloning (using `cp -Rc`) on a RAM disk created via `hdiutil`. This leverages macOS's native file system capabilities to provide fast, isolated workspaces without physical disk wear.

### Windows
Implements a Lazy Ghost Workspace. This strategy involves symlinking metadata and heavy directories (like `node_modules`) while copying or syncing the `src` directory to maintain high performance and compatibility.

## Sync Engine: Hybrid Debounce Sync

The core of the zero-friction experience is the Hybrid Debounce Sync engine:
- **5-Second Silence Window**: Changes are buffered and only synchronized after 5 seconds of inactivity.
- **Zero SSD Writes**: During continuous coding sessions, all intermediate states remain in memory.
- **Final Flush**: A complete synchronization to persistent storage is triggered on `SIGINT`, `SIGTERM`, or a clean `exit`.