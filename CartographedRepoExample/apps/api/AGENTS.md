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
node: "branch"
parent: "/apps/AGENTS.md"
path: "/apps/api/"
children: [
    "/apps/api/src/AGENTS.md",
  ]
---

# /apps/api/AGENTS.md

## Node Orientation

### Overview
Application-level context for the Node HTTP server that exposes auth, notes, and billing endpoints and serves the browser app.

### Frame
This layer owns startup, environment-sensitive configuration, static file serving, and composition of the shared store and logger packages before handing domain behavior to `src`.

### Inclusion
Keep API runtime entrypoints and cross-domain server concerns here. Route implementation details belong under `/apps/api/src/`.
