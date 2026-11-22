---
additional_context_file_types:
  atlas:
    file_name_pattern: "/docs/AGENTS_files/AGENTS.atlas.md"
    purpose: "Indexes available maps and routes"
    when_to_read: "Read when deciding which maps or routes are relevant to the task"
  map:
    file_name_pattern: "/docs/AGENTS_files/maps/AGENTS.map.<name>.md"
    purpose: "Points to context for one area, workflow, or concern"
    when_to_read: "Read when task matches the map name, area, workflow, or concern"
  route:
    file_name_pattern: "/docs/AGENTS_files/routes/AGENTS.route.<name>.md"
    purpose: "Defines an ordered traversal for context replay to rehydrate the agent's context to a prior state"
    when_to_read: "Read when task setup depends on reviewing context in a specific sequence"
node: "root"
parent: null
path: "."
children: [
    "/.github/AGENTS.md",
    "/apps/AGENTS.md",
    "/docs/AGENTS.md",
    "/packages/AGENTS.md",
    "/scripts/AGENTS.md",
    "/tests/AGENTS.md",
  ]
---

# /AGENTS.md

## Node Orientation

### Overview
Top-level context for a small Node.js monorepo with runtime apps, reusable packages, cartographic docs, repo tooling, and tests.

### Frame
Assume Node 18+, CommonJS for backend and shared packages, and a browser-side ES module loaded from static HTML. Repository verification entrypoints are `npm run check`, `npm run test`, and `npm run verify`.

### Inclusion
Use this node for cross-repo commands, layout, environment variables, and subtree selection. Defer app, package, automation, and proof details to child nodes and the atlas, maps, or routes under `/docs/AGENTS_files/`.
