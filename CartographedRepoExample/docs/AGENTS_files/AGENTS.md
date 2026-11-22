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
parent: "/docs/AGENTS.md"
path: "/docs/AGENTS_files/"
children: [
    "/docs/AGENTS_files/maps/AGENTS.md",
    "/docs/AGENTS_files/routes/AGENTS.md",
  ]
---

# /docs/AGENTS_files/AGENTS.md

## Node Orientation

### Overview
Indexing subtree for cartographic context artifacts, anchored by the atlas in this directory and the map and route collections below it.

### Frame
This area exists to help agents discover grouped or ordered context without embedding that routing logic into every directory node.

### Inclusion
Keep only artifact indices and discoverability structures here. Directory-scoped operating rules remain in the `AGENTS.md` tree.
