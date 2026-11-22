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
parent: "/apps/AGENTS.md"
path: "/apps/web/"
children: [
    "/apps/web/src/AGENTS.md",
  ]
---

# /apps/web/AGENTS.md

## Node Orientation

### Overview
Application-level context for the static document shell and browser runtime that consume the API.

### Frame
This subtree runs directly in the browser, depends on same-origin API calls, and currently relies on syntax checks plus manual served-app exercise rather than a dedicated browser harness.

### Inclusion
Use this node for web-app ownership, HTML and JS contract alignment, and browser-specific verification limits. Client-state details belong in `/apps/web/src/`.
