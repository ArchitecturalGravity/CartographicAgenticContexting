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
parent: "/AGENTS.md"
path: "/scripts/"
children: []
---

# /scripts/AGENTS.md

## Node Orientation

### Overview
Repository tooling context for local automation scripts.

### Frame
Current scripts focus on syntax validation across `apps`, `packages`, `scripts`, and `tests`, and they complement rather than replace runtime or test execution.

### Inclusion
Keep repository-owned command implementations here. Workflow consumers stay under `/.github/`, and business logic stays out of this subtree.
