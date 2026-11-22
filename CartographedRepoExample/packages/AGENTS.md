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
path: "/packages/"
children: [
    "/packages/db/AGENTS.md",
    "/packages/observability/AGENTS.md",
    "/packages/ui/AGENTS.md",
  ]
---

# /packages/AGENTS.md

## Node Orientation

### Overview
Shared package subtree for reusable persistence, observability, and browser-helper modules.

### Frame
Keep package code reusable and narrow. Packages should expose focused helpers without taking ownership of app orchestration or repository automation.

### Inclusion
Use this node to decide whether behavior belongs in a reusable package versus an app-local module. Package-specific invariants live in child nodes.
