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
path: "/tests/integration/"
children: []
---

# /tests/integration/AGENTS.md

## Node Orientation

### Overview
Integration-test context for spawned-server API workflow verification.

### Frame
These tests boot the real server on a free port, use a temporary DB file, exercise auth, notes, and billing flows through HTTP, and treat unexpected stderr as failure.

### Inclusion
Keep end-to-end runtime proofs here. Isolated module checks belong in `/tests/unit/`.
