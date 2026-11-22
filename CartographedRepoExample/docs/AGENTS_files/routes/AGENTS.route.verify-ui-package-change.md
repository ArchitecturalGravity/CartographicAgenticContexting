---
route_created: "2026-06-24"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Repository-wide layout, verification entrypoints, module-system split, and environment-sensitive behavior"
    step_reason: "Load global constraints before entering the narrower shared-package and browser-consumer context"
    task: "Confirm that the requested change belongs in the shared UI package and note repository-wide constraints"

  2:
    read: "/README.md"
    expected_context: "Published runtime surfaces, shared package roles, and documented verification commands"
    step_reason: "Load the public repository contract before narrowing into browser-side helper behavior"
    task: "Check the documented role of the shared UI package and the available verification commands"

  3:
    read: "/packages/AGENTS.md"
    expected_context: "Shared package boundaries, package ownership, and the rule to keep app orchestration out of reusable modules"
    step_reason: "Enter the shared-package subtree before choosing the narrower UI helper leaf"
    task: "Confirm that the change belongs in reusable browser helpers rather than app-local page logic"

  4:
    read: "/packages/ui/AGENTS.md"
    expected_context: "Browser-only dependency rules, DOM-helper scope, and the expectation to keep state and network orchestration in consumers"
    step_reason: "Load the durable UI-package invariants before inspecting browser consumer constraints or implementation details"
    task: "Identify the package-level boundaries and export expectations that the change must preserve"

  5:
    read: "/apps/AGENTS.md"
    expected_context: "Application-level boundaries between API and browser surfaces and the need to keep contracts aligned"
    step_reason: "Enter the application subtree before checking the browser consumer context that would use shared UI helpers"
    task: "Confirm that any consumer impact is limited to browser-side code"

  6:
    read: "/apps/web/AGENTS.md"
    expected_context: "Browser-side execution constraints, same-origin fetch usage, and the absence of a browser-specific automated harness"
    step_reason: "Load the current browser consumer constraints before choosing the verification path for a shared UI helper change"
    task: "Determine whether syntax checking is the only current proof path or whether concurrent web-app changes add runtime verification needs"

  7:
    read: "/package.json"
    expected_context: "Concrete npm script entrypoints for syntax checking, test execution, and combined verification"
    step_reason: "Load the declared command contract before selecting how to validate the package change"
    task: "Select the repository-owned script path for the intended verification pass"

  8:
    read: "/scripts/AGENTS.md"
    expected_context: "Syntax-check coverage boundaries and the distinction between syntax-only and runtime verification"
    step_reason: "Load the verification-script limits before relying on syntax checks for a browser-only package change"
    task: "Confirm the syntax-first verification path and note when extra browser runtime exercise would become necessary"

  9:
    read: "/packages/ui/components.js"
    expected_context: "Concrete DOM helper implementation, public exports, and direct browser execution assumptions"
    step_reason: "Finish with the narrow shared implementation after loading package boundaries and current verification constraints"
    task: "Reconstruct the exact helper behavior and decide whether the package change alters export shape or browser-only assumptions"
---

# AGENTS.route.verify-ui-package-change.md

This route rebuilds context state in numeric sequence for validating shared UI package changes before verification.
