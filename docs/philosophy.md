# Philosophy

## Axioms

- **Agents are noisy**: They run compilers, install packages, and write temp files constantly.
- **SSDs are fragile**: High-volume agentic writes destroy physical NVMe lifespans.
- **Disk I/O is the bottleneck**: RAM is orders of magnitude faster than flash memory.
- **Frictionless rollback**: If the agent hallucinates, reverting should be an atomic unmount, not a git reset.

## Architecture

We reject brittle runtime hooking (monkey-patching Node's `fs`). We reject custom virtual filesystems that break when subprocesses (like `git` or `npm`) are spawned.

Instead, we use native OS union mounting via **OverlayFS** backed by a memory-mapped **tmpfs**.

### Layering

- **Lower Layer**: Read-only mount of the host directory. Fully protected.
- **Upper Layer**: Ephemeral, high-performance `tmpfs` mapped directly to system RAM.
- **Unified Layer**: What the agent actually interacts with. 

Every read is a direct stream from your local disk. Every write is intercepted and routed to RAM.

### Commits

Changes exist in a "ghost" state. To save the work, we `rsync` the delta from the upper layer back to the lower directory. To discard, we unmount and let the RAM expire.