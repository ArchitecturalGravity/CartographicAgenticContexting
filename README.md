# Cartographic Agentic Contexting — CAC

You can freely use, modify and redistribute CAC, including in commercial projects. When sharing CAC materials, credit [ArchitecturalGravity](https://github.com/ArchitecturalGravity) and follow the [applicable license](LICENSING.md). See [attribution examples](ATTRIBUTION.md).

<p align="center">
  <img alt="Landscape" src="./Images/LandscapeSM.png"/>
</p>

**Cartographic Agentic Contexting** is a framework to curate a cascaded contextual topology across evolving software ecosystems, through which both humans and agents sustain clean & navigable context over time.

Instead of treating repository instructions as one large prompt, this framework separates context into five main concepts:

- ***`Context Key`***  An initial preparatory contextual block to understand the system
- ***`Context Tree`***  The hierarchy of context across the entire project; the topology of the project itself
- ***`Context Map`***  An individual collection of reference pointers
- ***`Context Route`***  A predefined repeatable traversal used to rebuild a prior context state
- ***`Context Atlas`***  The index of existing Context Maps and Context Routes

The goal is to help agents operate with the **smallest sufficient context**: enough information to work coherently in the current context, without loading unrelated instructions, architecture notes, examples, validation steps, etc.

## Why This Matters

<p align="center">
  <img alt="Landscape" src="./Images/CartographedSM.png"/>
</p>

Modern software repositories accumulate context faster than humans or agents can safely consume it. Instructions, architecture notes, validation steps, conventions, examples, exceptions, etc. often end up scattered across files, duplicated across folders, or compressed into one oversized prompt.

By treating the repository as something to be *intentionally* mapped, scoped, indexed, and traversed, this framework helps agents resolve only the context needed for the work at hand.

## Governing Principle

> *"Resolve the smallest sufficient context for the current operating context"*

This solves common token wasting behavior:

- `Context Bloat` placing too much detail in one file
- `Context Overfitting` placing overly narrow detail in one file
- `Context Duplication` repeating the same detail across multiple files

## Context Key

The **Context Key** is the basic expanded structure of this system, and ***must*** be placed at the very top of every `AGENTS.md` file -- this preps the agent with the requisite expanded understanding. This boilerplate key functions as a minimal operating manual for interpreting Maps, Routes, and the Atlas before any project-specific instructions are loaded.

Since the key is repeated across all `AGENTS.md` files, there is a compounding token waste, although minimal as it's optimally written to maximize agent parsability with the least inference. The key boilerplate is however necessary since agent tasks don't always begin in the same place.

#### Context Key boilerplate
```text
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
---
```

The Context Key boilerplate and Context Tree location-aware metadata are intended to be combined into one YAML frontmatter block at the top of each `AGENTS.md` file, with the Context Key fields first, followed by the location-aware Context Tree metadata.

***Note:*** as is popular convention, it is assumed that the agent will look for an `AGENTS.md` file initially. Adjust accordingly for models that do not match this convention.

## Context Tree

<p align="center">
  <img alt="Landscape" src="./Images/ContextTreeSM.png"/>
</p>

The **Context Tree** is the hierarchical totality of all `AGENTS.md` files in the project, and their relation to each other.

Each `AGENTS.md` file contains the necessary location-aware metadata for the folder where it is located. Together, these files define the project's contextual topology.

Context Tree files are located in each folder as:

```text
AGENTS.md
```

Each `AGENTS.md` file defines context for one repository location:

- The *Root* file defines repository-wide context that applies across the project
- *Branch* files define context for intermediate scopes within narrower subtrees
- *Leaf* files define context for the most specific areas of the project

Example tree:

```text
/AGENTS.md
  → /apps/api/AGENTS.md
    → /apps/api/src/auth/AGENTS.md
```

The Context Tree answers:

> *"What contextual locations exist in this project?"*  
> *"How are those locations arranged by scope, inheritance, and containment?"*

The tree is not a generated artifact, it is the project's contextual topology as expressed through `AGENTS.md` files.

### Location-aware metadata

Each `AGENTS.md` file ***must*** contain metadata that describes its role in the Context Tree:

```text
---
node: root | branch | leaf
parent: absolute path | null
path: path/
children: [...]
---
```

The metadata describes a tree node and its durable relationships.

- `node` defines its overall tree position
- `parent` identifies the parent context that this node inherits from
- `path` narrows the context to its folder's locality
- `children` lists immediate child tree descendants, including those in immediate subfolder (if any)

The metadata is for parsing.  
The heading is for humans.

### Example tree nodes

#### Tree Root Node

```text
---
node: root
parent: null
path: "."
children: [
    "./subfolder1/AGENTS.md",
    "./subfolder2/AGENTS.md",
    "./subfolder3/AGENTS.md",
  ]
---

# /AGENTS.md

Top-level, root scoped, AGENTS context necessary for agent inference of contents, accounting for node topological adjacency.
```

#### Tree Branch Node

```text
---
node: branch
parent: "absolute_parent_path/AGENTS.md"
path: "absolute_parent_path/path_to_branch/"
children: [
    "absolute_parent_path/path_to_branch/subfolder1/AGENTS.md",
    "absolute_parent_path/path_to_branch/subfolder2/AGENTS.md",
    "absolute_parent_path/path_to_branch/subfolder3/AGENTS.md",
  ]
---

# /path/to/branch/AGENTS.md

Mid-level, branch scoped, AGENTS context necessary for agent inference of contents, accounting for node topological adjacency.
```

#### Tree Leaf Node

```text
---
node: leaf
parent: "absolute_parent_path/AGENTS.md"
path: "absolute_parent_path/path_to_leaf/"
children: []
---

# /path/to/leaf/AGENTS.md

Bottom level, leaf scoped, AGENTS context necessary for agent inference of contents, accounting for node topological adjacency.
```

Together, these files define the Context Tree.

## Context Map

<p align="center">
  <img alt="Landscape" src="./Images/ContextMapSM.png"/>
</p>

A **Context Map** is an individual and optional collection of reference pointers. It is created by necessity when a particular operating context needs an explicit collection of references.

A map links important contexts across the tree or externally, it is not restricted to the tree hierarchy, and does not need to follow parent-child relationships.

A map is represented as an individual file named:

```text
AGENTS.map.<name>.md
```

The `<name>` identifies the operating context or purpose of the map.

Examples:

```text
AGENTS.map.auth.md
AGENTS.map.release.md
AGENTS.map.billing-migration.md
```

Context Maps are located in /docs/AGENTS_files/maps/ and are made discoverable by the Context Atlas.

A map answers:

> *"Which context references are needed for this operating context?"*  
> *"Why are these references grouped together?"*  
> *"What parts of the tree or external context does this map point to?"*

Example map contents:

```text
---
references: [
    "/AGENTS.md",
    "/apps/api/AGENTS.md",
    "/apps/api/src/auth/AGENTS.md",
    "/packages/db/AGENTS.md",
    "/packages/observability/AGENTS.md",
    "https://example.com/external-auth-spec",
  ]
---

# AGENTS.map.auth.md
This map collects context references commonly needed for authentication work.
```

The references may point down one branch, across multiple branches, into related areas of the project, or to external context. The map is a contextual collection, not a new hierarchy.

## Context Route

<p align="center">
  <img alt="Landscape" src="./Images/ContextRouteSM.png"/>
</p>

A **Context Route** is an individual and predefined stepped traversal through the project.

A route is meant to rebuild a prior context state that was established by traversing the project. It enables contextual repeatability by making a previously useful traversal explicit and reusable.

Routes are useful when an agent's contextual priming is necessary to performing the same task again. Instead of rediscovering the relevant context each time, an agent can follow the same route to reconstruct the context state needed for that task.

A route is not required; it is created by necessity when a repeated navigation path should be preserved because the order of exposure matters.

A route is represented as an individual file named:

```text
AGENTS.route.<name>.md
```

The `<name>` identifies the route purpose.

Examples:

```text
AGENTS.route.auth.md
AGENTS.route.release.md
AGENTS.route.incident-response.md
```

Routes are located in /docs/AGENTS_files/routes/ and are made discoverable by the Context Atlas.

A route answers:

> *"What stepped route should an agent follow to rebuild a useful context state?"*  
> *"When was it created and how many times has it been followed?"*  
> *"Which context reference comes first?"*  
> *"Which references come next?"*  
> *"Where does the route end?"*  
> *"What task does this route prepare the agent to perform again?"*

The route data contains:
- `route_created` the route creation date
- `route_replay_count` how many times the route has been replayed
- `route_steps` contains the sequential route step contents

Each route step contains the following fields:
- `read` a reference to the target file, resource, url, etc. to read
- `expected_context` defines what knowledge should be obtained after reading
- `step_reason` defines why this step exists and why it appears at this position in the sequence
- `task` defines the concrete action/decision to perform using that step's context

The fields in each step provide the agent with the necessary understanding to accurately and reliably complete a task, as well as to be self auditing for that step.

Example route content:

```text
---
route_created: "2026-06-22"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Repository-wide guardrails and context-discovery conventions"
    step_reason: "Start with global constraints before entering narrower subtrees"
    task: "Identify repository-wide rules that govern authentication changes"

  2:
    read: "/apps/api/AGENTS.md"
    expected_context: "API-specific scope boundaries and implementation constraints"
    step_reason: "Load API-local constraints before reviewing authentication internals"
    task: "Determine handler, validation, and testing expectations for API auth changes"

  3:
    read: "/apps/api/src/auth/AGENTS.md"
    expected_context: "Authentication module rules and local workflow requirements"
    step_reason: "Move from API-wide constraints to auth-module constraints"
    task: "Identify local conventions and constraints specific to auth files"

  4:
    read: "/packages/db/AGENTS.md"
    expected_context: "Persistence-layer rules that influence auth storage interactions"
    step_reason: "Confirm data-layer constraints after module-level auth context is loaded"
    task: "Identify storage contracts and invariants that auth changes must preserve"
---

# AGENTS.route.auth.md
This route rebuilds the context state needed to perform authentication work again.
```

A route is about *ordered contextual priming*: replaying a useful traversal so an agent can rebuild the context state needed to perform a repeated task, or to return to the same state at a later time.

## Context Atlas

<p align="center">
  <img alt="Landscape" src="./Images/ContextAtlasSM.png"/>
</p>

The **Context Atlas** is the index of existing Context Maps and Context Routes.

It is represented as an individual file named:

```text
AGENTS.atlas.md
```

The Atlas is located in /docs/AGENTS_files/.

The atlas answers:

> *"Which maps and routes already exist?"*  
> *"What is each map and route for?"*

The atlas does not define context by itself -- it exists to make previously defined maps and routes discoverable.

Example atlas contents:

```text
---
maps:
  - file: "/docs/AGENTS_files/routes/AGENTS.map.auth.md"
    context: "authentication work"

  - file: "/docs/AGENTS_files/routes/AGENTS.map.release.md"
    context: "release preparation"

routes:
  - file: "/docs/AGENTS_files/routes/AGENTS.route.auth.md"
    context: "rebuild authentication context state"

  - file: "/docs/AGENTS_files/routes/AGENTS.route.release.md"
    context: "ordered release preparation"
---

# AGENTS.atlas.md
```

The atlas is useful when a repository has multiple maps and routes -- a small repository may not need one.

## Map vs Route

Context Map answers:

> *"Which references are relevant to this operating context?*"

Context Route answers:

> *"What sequence should an agent follow to rebuild a useful prior context state?"*

A map is useful when the agent needs a collection of related references. A route is useful when the order of exposure matters because the agent is being primed to perform a repeated task.

For example, authentication work may have a map containing references to API, database, logging, and security policy context -- that mapping ***defines what matters***.

A release-preparation route may walk through repository rules, changelog policy, test requirements, deployment steps, and rollback notes in a specific order -- that routing ***rebuilds a prior context state***.

## How the Concepts Work Together

A typical resolution flow is:

```text
1. Read the tree from available AGENTS.md files.
2. Check the root AGENTS.atlas.md if the atlas exists.
3. Reuse an existing AGENTS.map.<name>.md if it matches the operating context.
4. Follow an existing AGENTS.route.<name>.md if the atlas lists a relevant predefined traversal.
5. Create a new map only when an explicit reference collection is needed.
6. Load only the context references needed for the current operating context.
```

The responsibilities stay separate:

```text
Tree  → project topology and hierarchy
Atlas → index of existing maps and routes
Map   → reference pointer collection
Route → repeatable contextual priming and context-state reconstruction
```

## Inheritance and Precedence

Context flows downward through the Context Tree.

```text
Root context
  → inherited by branch context
    → specialized by leaf context
```

- Inheritance belongs to the Context Tree
- Pointer collection belongs to Context Maps
- Map and Route indexing belongs to the Context Atlas
- Repeatable contextual priming belongs to Context Routes

## Theoretical Token Savings

The primary token savings come from avoiding broad, repeated context loading. Instead of pulling every root-level instruction, architecture note, sibling package convention, validation rule, and prior example into every task, an agent can resolve the relevant Context Tree chain and then follow only the maps or routes that match the current operating context.

Typical savings depend on how much irrelevant context was previously loaded:

| Repository workflow | Expected context-token savings per task |
|---|---:|
| Already well-scoped prompts or small touched area | 10%–30% |
| Large repository with scattered docs and conventions | 30%–60% |
| Very large repository with broad default context loading | 60%–80%+ |

Example contrast:

```text
Typical Agentic Workflow:
Root instructions -> broad architecture docs -> unrelated package notes -> validation docs → task files → agentic operation

Operationalized Cartographic Agentic Contexting Workflow:
Context Key ->  relevant Context Tree chain + Context Atlas → matching Context Map or Context Route -> task files → agentic operation
```

The savings are workload-dependent, not automatic. They are highest when the framework prevents agents from repeatedly loading unrelated project areas, stale instructions, or full-repository documentation for localized work.

Initial adoption also has a token cost. Applying the system to an unmapped large repository may require substantial upfront context consumption while the repo is surveyed and the first Tree, Map, Route, and Atlas artifacts are created. Treat that setup cost as a capital expense: it pays back fastest in repositories where agents repeatedly perform work across the same high-churn or high-confusion areas.

A practical adoption strategy is to avoid operationalizing the whole repository at once. Start with the most active or context-heavy areas, add maps only when cross-tree references are repeatedly needed, and add routes only when a traversal order has proven useful enough to preserve.

## Relationship to Existing Patterns

This framework resembles nested `AGENTS.md`, `CLAUDE.md`, Copilot instructions, Cursor rules, cascading configuration files, and hierarchical retrieval systems.

The distinction is that the context concerns are separated instead of mixed together:

- Project topology and context hierarchy
- Reference pointer collections
- Indexing of existing maps and routes
- Repeatable contextual priming through predefined routes

It is not merely “put instructions near code.” It is a context-resolution model for agentic development.

## Example Repository

A complete example repository is available under [`CartographedRepoExample/`](CartographedRepoExample/). It shows Tree, Map, Atlas, and Route files working together as real repository artifacts rather than only conceptual examples.

The example includes:

- nested `AGENTS.md` files for root, branch, and leaf Context Tree nodes
- a root `AGENTS.atlas.md` that indexes available maps and routes
- API Context Maps and a Context Route for authentication work
- release, database, observability, web, and UI context files
- small application files that give the context artifacts something concrete to describe

Use this example to see how the framework can be applied across a small repository.

## Licensing and attribution

The guide, original illustrations, templates, [agent skill](Skill/) and reference prompts are licensed under [Creative Commons Attribution 4.0 International](LICENSE). This includes the Markdown context files in the example repository.

When you share these materials, credit ArchitecturalGravity, keep the supplied notices and indicate any changes. The [attribution guide](ATTRIBUTION.md) includes the source and license links in a credit you can copy.

The [example software](CartographedRepoExample/) uses the [Apache License 2.0](CartographedRepoExample/LICENSE). When redistributing it, include the license, mark modified files and preserve applicable notices, including the ArchitecturalGravity credit in [NOTICE](CartographedRepoExample/NOTICE).

Copyright © 2026 Architectural Gravity LLC.
