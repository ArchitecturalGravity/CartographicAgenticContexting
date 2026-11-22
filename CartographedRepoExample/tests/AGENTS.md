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
path: "/tests/"
children: [
    "/tests/integration/AGENTS.md",
    "/tests/unit/AGENTS.md",
  ]
---

# /tests/AGENTS.md

## Node Orientation

### Overview
Verification subtree for the Node test runner coverage owned by this repository.

### Frame
Tests split between end-to-end server integration and direct module-level unit checks, so choose the narrowest proof path that still validates the requested change.

### Inclusion
Use this node for test-surface selection and proof strategy. Concrete harness rules live in child nodes.
