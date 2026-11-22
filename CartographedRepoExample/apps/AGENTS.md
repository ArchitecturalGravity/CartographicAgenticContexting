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
path: "/apps/"
children: [
    "/apps/api/AGENTS.md",
    "/apps/web/AGENTS.md",
  ]
---

# /apps/AGENTS.md

## Node Orientation

### Overview
Runtime application subtree for the API server and browser client that together make up the demo surface.

### Frame
App changes often cross the API and web contract boundary, so first decide whether the task is server-only, browser-only, or coordinated across both apps.

### Inclusion
Use this node for app ownership and contract alignment. HTTP internals and browser runtime specifics live in child nodes.
