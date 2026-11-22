---
route_created: "2026-06-24"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Repository-wide layout, verification entrypoints, module-system split, and environment-sensitive behavior"
    step_reason: "Load global constraints before entering the narrower shared-package and API runtime subtrees"
    task: "Confirm that the requested change belongs in shared observability logic and note repository-wide constraints"

  2:
    read: "/README.md"
    expected_context: "Published runtime surfaces, package responsibilities, and documented verification commands"
    step_reason: "Load the public repository contract before narrowing into logging behavior and call sites"
    task: "Check the documented runtime surfaces and command path affected by an observability change"

  3:
    read: "/packages/AGENTS.md"
    expected_context: "Shared package boundaries, package ownership, and the rule to keep reusable helpers separate from app orchestration"
    step_reason: "Enter the shared-package subtree before choosing the narrower observability leaf"
    task: "Confirm that the change belongs in shared logging helpers rather than API-local code"

  4:
    read: "/packages/observability/AGENTS.md"
    expected_context: "Structured logging ownership, recursive redaction requirements, and the distinction between request logging and general event logging"
    step_reason: "Load the durable observability invariants before inspecting implementation or consumers"
    task: "Identify the redaction and logging guarantees that the change must preserve"

  5:
    read: "/apps/AGENTS.md"
    expected_context: "Application-level boundaries between API and browser surfaces and the need to keep contracts aligned"
    step_reason: "Enter the application subtree before narrowing into the API call sites that consume observability helpers"
    task: "Confirm which application surface consumes the logging package and whether cross-app coordination is needed"

  6:
    read: "/apps/api/AGENTS.md"
    expected_context: "API-local routing, persistence, logging, and static-serving constraints"
    step_reason: "Load the API-local ownership rules before inspecting source-layer logging call sites"
    task: "Identify where API behavior relies on shared observability helpers"

  7:
    read: "/apps/api/src/AGENTS.md"
    expected_context: "Source-layer boundaries between server composition, shared HTTP primitives, and domain route modules"
    step_reason: "Load the source-layer ownership rules before reading the concrete logger implementation and its consumers"
    task: "Determine which server and route modules are expected to call shared logging helpers"

  8:
    read: "/tests/AGENTS.md"
    expected_context: "Repository test split between integration workflows and isolated module-level verification"
    step_reason: "Load the testing topology before selecting the best proof path for an observability change"
    task: "Determine whether the change needs end-to-end exercise in addition to syntax validation"

  9:
    read: "/tests/integration/AGENTS.md"
    expected_context: "Spawned-server integration harness rules, temporary environment setup, and covered auth, notes, billing, and health flows"
    step_reason: "Load the integration-harness expectations before relying on runtime tests that exercise logging call sites"
    task: "Confirm how the integration suite exercises the server paths that emit shared logs"

  10:
    read: "/package.json"
    expected_context: "Concrete npm script entrypoints for syntax checking, test execution, and combined verification"
    step_reason: "Load the declared command contract before deciding how to validate the observability change"
    task: "Select the repository-owned script path for the intended verification run"

  11:
    read: "/scripts/AGENTS.md"
    expected_context: "Syntax-check coverage boundaries and the distinction between syntax-only and runtime verification"
    step_reason: "Load the verification-script limits before relying on syntax checks for a logging change with runtime consumers"
    task: "Confirm that syntax checking must be paired with runtime exercise for shared observability changes"

  12:
    read: "/packages/observability/logger.js"
    expected_context: "Concrete redaction traversal, structured-event emission, and request-log composition behavior"
    step_reason: "Inspect the narrow shared implementation after loading its ownership, call-site, and verification context"
    task: "Reconstruct the exact logger behavior that the change affects"

  13:
    read: "/apps/api/src/server.js"
    expected_context: "Top-level request handling, static serving, error handling, and the request-log call site in the server lifecycle"
    step_reason: "Inspect the first concrete API consumer that invokes shared request logging on every request path"
    task: "Confirm how the server lifecycle depends on the shared request logger"

  14:
    read: "/apps/api/src/auth/routes.js"
    expected_context: "Authentication route behavior and event-log call sites for registration and login flows"
    step_reason: "Inspect a domain-level consumer that emits shared event logs for auth activity"
    task: "Confirm how auth flows depend on shared structured logging and redaction behavior"

  15:
    read: "/apps/api/src/billing/routes.js"
    expected_context: "Billing route behavior and event-log call sites for subscription activity"
    step_reason: "Inspect the second domain-level consumer that emits shared event logs during billing changes"
    task: "Confirm how billing flows depend on shared structured logging and redaction behavior"

  16:
    read: "/tests/integration/api.test.js"
    expected_context: "End-to-end auth, notes, billing, and health flows that exercise the server and its shared logging consumers"
    step_reason: "Finish with the narrowest repeatable runtime proof artifact that exercises the main logging call paths"
    task: "Decide whether the current integration coverage already exercises the change or whether the proof path must expand"
---

# AGENTS.route.verify-observability-package-change.md

This route rebuilds context state in numeric sequence for validating observability package changes before verification.
