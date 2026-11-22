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
path: "/apps/api/src/billing/"
children: []
---

# /apps/api/src/billing/AGENTS.md

## Node Orientation

### Overview
Billing domain context for plan catalog and subscription endpoints.

### Frame
This subtree assumes an authorized user, reads the static plan catalog, writes subscription and invoice records, and emits billing events through shared logging.

### Inclusion
Keep billing-specific route behavior and plan metadata here. Shared auth, transport, and persistence rules remain in ancestor or package nodes.
