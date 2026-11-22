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
parent: "/AGENTS.md"
path: "/docs/"
children: [
    "/docs/AGENTS_files/AGENTS.md",
    "/docs/releases/AGENTS.md",
  ]
---

# /docs/AGENTS.md

## Node Orientation

### Overview
Documentation subtree for cartographic artifacts and release-oriented notes.

### Frame
The active durable execution context here is the AGENTS atlas, maps, and routes. Other docs under this subtree should remain human-oriented documentation rather than extra control surfaces.

### Inclusion
Use this node for document placement and documentation ownership. Context discovery artifacts live under `/docs/AGENTS_files/`.
