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
parent: "/tests/AGENTS.md"
path: "/tests/unit/"
children: []
---

# /tests/unit/AGENTS.md

## Node Orientation

### Overview
Unit-test context for direct module verification without a live server.

### Frame
These tests target password hashing and store behavior under the built-in Node runner, preferring isolated filesystem or pure-function checks over full runtime orchestration.

### Inclusion
Keep narrow module proofs here. Cross-route or spawned-server coverage belongs in `/tests/integration/`.
