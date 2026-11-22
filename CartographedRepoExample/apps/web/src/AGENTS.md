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
parent: "/apps/web/AGENTS.md"
path: "/apps/web/src/"
children: []
---

# /apps/web/src/AGENTS.md

## Node Orientation

### Overview
Browser source context for the single module that binds page elements to auth, notes, and billing flows.

### Frame
This layer owns fetch orchestration, active-user state, DOM rendering, and event handling against the markup in `/apps/web/index.html`.

### Inclusion
Keep client-side state transitions, request helpers, and rendering logic here. Shared browser helpers belong in `/packages/ui/`.
