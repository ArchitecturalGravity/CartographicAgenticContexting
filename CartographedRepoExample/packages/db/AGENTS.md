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
node: "leaf"
parent: "/packages/AGENTS.md"
path: "/packages/db/"
children: []
---

# /packages/db/AGENTS.md

## Node Orientation

### Overview
Persistence package context for JSON-backed database shape normalization and file IO.

### Frame
This package owns the database schema shape, read, write, and update helpers, and caller-supplied file-path handling used by the API runtime and tests.

### Inclusion
Keep durable persistence helpers and DB-shape rules here. Business-domain request behavior belongs in app code.
