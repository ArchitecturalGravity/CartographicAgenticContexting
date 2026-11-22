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
parent: "/apps/api/src/AGENTS.md"
path: "/apps/api/src/auth/"
children: []
---

# /apps/api/src/auth/AGENTS.md

## Node Orientation

### Overview
Auth domain context for session, password, and credential route handling.

### Frame
This subtree owns registration, login, logout, session cookies, password hashing, and authorized-user lookup against the shared store.

### Inclusion
Keep authentication-only request handling and helpers here. General transport behavior stays in `/apps/api/src/`, and shared logging or persistence rules stay in packages.
