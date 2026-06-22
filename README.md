# 🧠 in-memory-tooling

> Because waiting for physical SSD writes is holding your agents back

[![PRs-Welcome](https://img.shields.io/badge/PRs-welcome-blue.svg)](https://github.com/David-T-Campos/in-memory-tooling/blob/main/CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> [!NOTE]
> This project is in early development. We're bleeding responsibly here. Expect fast iterations and breaking changes until we find a stable pattern

## Why this exists

AI agents spend half their life waiting for physical file systems to read and write code. We built in-memory-tooling to bypass the disk entirely, running full agent compilation and test loops inside a high-speed virtual memory layer. It's fast, it's typed, and it doesn't kill your SSD.

## Axioms

1. **Memory is Cheap, Disk is Slow**: Keep everything in virtual memory. Disk writes are a side-effect, not a blocker.
2. **Typesafe by Design**: If TypeScript doesn't know about the shape of your in-memory environment, neither do our agents.
3. **Statically Obvious**: Zero boilerplate. If you need a manual to understand the API, we failed.

## Quick Start

```bash
npm install in-memory-tooling
```

```typescript
import { createMemoryFS } from "in-memory-tooling";

const fs = createMemoryFS({
  "/index.ts": "console.log('in-memory peak runtime');",
});
```

## Contributing

PRs are welcome. If you want to make agents run 10x faster, open an issue or grab a ticket.

[Join the discussion on GitHub](https://github.com/David-T-Campos/in-memory-tooling/discussions)