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
path: "/packages/ui/"
children: []
---

# /packages/ui/AGENTS.md

## Node Orientation

### Overview
Shared browser-helper package context for small DOM component builders.

### Frame
This package is browser-only, exports direct DOM helpers, and should stay free of app-specific state, fetch orchestration, or server dependencies.

### Inclusion
Keep reusable UI element factories here. Page-specific behavior belongs in `/apps/web/src/`.
