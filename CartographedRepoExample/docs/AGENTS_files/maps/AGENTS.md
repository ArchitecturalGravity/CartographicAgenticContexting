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
path: "/docs/AGENTS_files/maps/"
children: []
---

# /docs/AGENTS_files/maps/AGENTS.md

## Node Orientation

### Overview
Map inventory for stable operating concerns where reference order is not important.

### Frame
Each file here should stay focused on one concern and point to the smallest set of AGENTS and implementation files needed to enter that concern.

### Inclusion
Keep grouped-reference artifacts here. Ordered replay workflows belong in `/docs/AGENTS_files/routes/`, and cross-artifact discovery stays in the atlas one level up.
