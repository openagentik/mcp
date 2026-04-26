# @openagentik/mcp

> MCP toolkit for the openagentik stack — coerce pipeline + connectors.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status: scaffold](https://img.shields.io/badge/status-scaffold-orange.svg)](#status)

A multi-package monorepo of utilities for agencies built on the [Model Context Protocol](https://modelcontextprotocol.io). The pieces an MCP-aware agency runtime needs but shouldn't reinvent.

## Status

**Scaffold.** Code lands in waves over the next 4-6 weeks. This repo exists today so the [openagentik stack](https://github.com/openagentik/stack)'s BOM links resolve and so contributors can subscribe to releases.

## Planned packages

```
@openagentik/mcp                    (this repo, monorepo root)
├── packages/
│   ├── coerce/                     ← @openagentik/mcp-coerce
│   │   3-layer string→typed pipeline (LLMs return strings; tools want number/bool/object)
│   ├── connectors/                 ← @openagentik/mcp-connectors
│   │   Base interfaces: hosted / external / sandbox connector contracts
│   ├── connector-notion/           ← @openagentik/mcp-connector-notion
│   ├── connector-github/           ← @openagentik/mcp-connector-github
│   ├── connector-stripe/           ← @openagentik/mcp-connector-stripe
│   └── connector-postiz/           ← @openagentik/mcp-connector-postiz
└── examples/
```

Each package publishes independently to npm under the `@openagentik` scope, so consumers only install what they need.

## Why these specifically

- **Coerce** — every LLM returns text. Most tools want typed args (numbers, booleans, dates, nested objects). The coerce pipeline is 3 layers deep with sensible defaults at each, and ~150 lines of code. Open-sourcing the pattern saves every team 2-3 weeks of subtle bug-hunting.
- **Connectors** — Notion + GitHub + Stripe + Postiz cover ~80% of solo-founder + small-agency workflows. The base interfaces ensure you can swap one for another without touching agent code.

## Roadmap

| Milestone | ETA |
|---|---|
| `@openagentik/mcp-coerce` v0.1 | Q3 2026 |
| `@openagentik/mcp-connectors` interfaces | Q3 2026 |
| First connector (Notion or GitHub) | Q3 2026 |
| Remaining 3 connectors | Q4 2026 |
| v1.0 (stable APIs) | end-2026 |

## Subscribe to releases

Watch this repo with "Releases only". Every package publishes a versioned release here.

## Contributing

Code isn't here yet, but issues are open. File requests, propose connectors, share schemas you've already designed.

License: MIT.
