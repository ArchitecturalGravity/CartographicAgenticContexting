---
route_created: "2026-06-24"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Repository-wide layout, verification entrypoints, module-system split, and environment-sensitive behavior"
    step_reason: "Load global constraints before entering narrower runtime subtrees"
    task: "Confirm whether the requested runtime change belongs in apps, packages, tests, or shared repository workflow"

  2:
    read: "/README.md"
    expected_context: "Documented runtime surfaces, commands, environment variables, and public API endpoints"
    step_reason: "Load the published repository contract before narrowing into implementation rules"
    task: "Check the user-facing runtime behavior and commands that the change may affect"

  3:
    read: "/apps/AGENTS.md"
    expected_context: "Application-level boundaries between server and browser entrypoints and their contract alignment"
    step_reason: "Enter the runtime subtree before selecting the specific application surface"
    task: "Decide whether the change primarily affects the API app, the web app, or their contract"

  4:
    read: "/apps/api/AGENTS.md"
    expected_context: "API-local routing, persistence, logging, and static-serving constraints"
    step_reason: "Load the server-specific rules before inspecting source-layer implementation or verification scope"
    task: "Identify which API module owns the requested behavior and what surrounding constraints apply"

  5:
    read: "/apps/api/src/AGENTS.md"
    expected_context: "Source-layer boundaries between server composition, shared HTTP helpers, and domain route modules"
    step_reason: "Load the narrower API source context before reading the concrete runtime implementation"
    task: "Determine whether the change belongs in server composition, shared HTTP primitives, or a domain route subtree"

  6:
    read: "/docs/AGENTS_files/maps/AGENTS.map.api-change.md"
    expected_context: "Grouped API references across auth, billing, persistence, logging, and proof surfaces that may need follow-up inspection"
    step_reason: "Load the grouped API inventory before narrowing into the concrete runtime and verification files for the current change"
    task: "Identify which concrete API domain files and shared dependencies must be inspected after replaying the base route"

  7:
    read: "/packages/AGENTS.md"
    expected_context: "Shared package boundaries for persistence, observability, and browser-side helper modules"
    step_reason: "Review shared dependency ownership after selecting the API surface that consumes those packages"
    task: "Determine whether the runtime change also requires updates in shared packages"

  8:
    read: "/tests/AGENTS.md"
    expected_context: "Testing split between integration workflows and direct module-level unit coverage"
    step_reason: "Load verification expectations before reading specific proof commands and test files"
    task: "Choose the narrowest test scope that still validates the runtime change"

  9:
    read: "/tests/integration/AGENTS.md"
    expected_context: "Integration-test process model, temporary database setup, stderr expectations, and covered end-to-end flows"
    step_reason: "Load integration-harness rules before relying on the spawned-server proof path"
    task: "Confirm whether the change needs the full server integration path or only a narrower validation pass"

  10:
    read: "/package.json"
    expected_context: "Concrete script names for start, syntax check, test, and combined verification runs"
    step_reason: "Use the declared script entrypoints before inspecting implementation of those verification commands"
    task: "Select the correct repository script or script combination for the intended validation pass"

  11:
    read: "/scripts/AGENTS.md"
    expected_context: "Syntax-check coverage boundaries, ignored directories, and the distinction between syntax validation and runtime validation"
    step_reason: "Load the verification-script contract before deciding whether syntax checking is sufficient for this change"
    task: "Verify whether the change is covered by syntax checking or requires additional execution tests"

  12:
    read: "/apps/api/src/server.js"
    expected_context: "Concrete API composition for health, notes, auth, billing, static serving, error handling, and request logging"
    step_reason: "Inspect the narrow runtime entrypoint after loading its ownership and verification context"
    task: "Reconstruct the exact request path, persistence use, and static-serving behavior that the runtime change affects"

  13:
    read: "/apps/api/src/http.js"
    expected_context: "Shared JSON response, request-body parsing, and cookie parsing behavior used by API route modules"
    step_reason: "Inspect the common transport helper after the server entrypoint to capture response and request-shape assumptions"
    task: "Determine whether the runtime change also alters shared HTTP parsing or response helpers"

  14:
    read: "/tests/integration/api.test.js"
    expected_context: "End-to-end auth, notes, billing, and health workflow exercised against a spawned server with a temporary database"
    step_reason: "Finish with the narrowest repeatable runtime proof that covers the repository's primary server flow"
    task: "Decide whether the current integration coverage already proves the change or whether the proof path must expand"
---

# AGENTS.route.verify-api-runtime-change.md

This route rebuilds context state in numeric sequence for validating API runtime changes before verification.
