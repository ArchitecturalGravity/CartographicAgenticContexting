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
path: "/packages/observability/"
children: []
---

# /packages/observability/AGENTS.md

## Node Orientation

### Overview
Observability package context for structured logging and recursive field redaction.

### Frame
This package emits console-based events for request-level and domain-level activity and must avoid leaking sensitive keys such as passwords, tokens, sessions, cookies, or authorization data.

### Inclusion
Keep shared logging helpers and redaction rules here. Specific log call sites remain in consuming app modules.
