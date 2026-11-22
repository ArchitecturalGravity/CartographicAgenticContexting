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
parent: "/docs/AGENTS_files/AGENTS.md"
path: "/docs/AGENTS_files/routes/"
children: []
---

# /docs/AGENTS_files/routes/AGENTS.md

## Node Orientation

### Overview
Route inventory for repeated tasks that depend on context replay order.

### Frame
Each route should move from broad constraints to narrow execution context and end at the most specific proof or implementation surface for that recurring task.

### Inclusion
Keep ordered replay artifacts here. Unordered grouped references belong in maps, and the atlas remains the discovery index.
