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
parent: "/apps/api/AGENTS.md"
path: "/apps/api/src/"
children: [
    "/apps/api/src/auth/AGENTS.md",
    "/apps/api/src/billing/AGENTS.md",
  ]
---

# /apps/api/src/AGENTS.md

## Node Orientation

### Overview
Source-layer context for API composition, shared HTTP helpers, and the auth and billing route subtrees.

### Frame
Treat `server.js` as the runtime entrypoint, `http.js` as transport primitives, and child folders as domain modules layered on top of the shared store and logger packages.

### Inclusion
Use this node when deciding whether behavior belongs in request routing, HTTP parsing and response helpers, or a domain-specific subtree.
