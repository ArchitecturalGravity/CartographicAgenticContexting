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
parent: "/docs/AGENTS.md"
path: "/docs/releases/"
children: []
---

# /docs/releases/AGENTS.md

## Node Orientation

### Overview
Release-documentation subtree under the broader docs area.

### Frame
This directory is currently empty, so future content should stay focused on versioned release notes or summaries rather than operational rules.

### Inclusion
Use this node when adding release-oriented docs. Context topology and agent-routing artifacts should remain under `/docs/AGENTS_files/`.
