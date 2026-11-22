---
route_created: "2026-07-01"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Repository-wide verification entrypoints, automation location, and the top-level directories that repository-owned tooling touches"
    step_reason: "Load the broadest repository rules before entering the narrower verification-script subtree"
    task: "Confirm that the requested change belongs in repository syntax-check automation and note the global constraints"

  2:
    read: "/README.md"
    expected_context: "Published contributor commands and the documented scope of the `npm run check` and `npm run verify` workflows"
    step_reason: "Load the public command contract before narrowing into implementation details"
    task: "Check which user-facing verification behavior the syntax-check change may affect"

  3:
    read: "/package.json"
    expected_context: "Declared npm script entrypoints that expose syntax checking and compose it into the broader verification command"
    step_reason: "Load the actual command contract before inspecting the script implementation or its automation consumer"
    task: "Determine how the syntax-check script is invoked locally and transitively by broader verification flows"

  4:
    read: "/scripts/AGENTS.md"
    expected_context: "Local rules for syntax-check scan scope, ignored directories, and the boundary between syntax validation and broader runtime proof"
    step_reason: "Load the narrow subtree ownership rules before reading the workflow consumer or the implementation"
    task: "Identify the durable script-level invariants that the change must preserve"

  5:
    read: "/.github/AGENTS.md"
    expected_context: "Repository automation subtree ownership and script-alignment rules for workflow consumers"
    step_reason: "Enter the repository automation subtree before reading the narrower workflow directory node"
    task: "Confirm how syntax-check automation changes interact with repository-level workflow expectations"

  6:
    read: "/.github/workflows/AGENTS.md"
    expected_context: "Workflow-local rules for keeping automation aligned with repository-owned verification commands"
    step_reason: "Load the workflow-directory consumer before inspecting the script implementation so CI coupling is explicit"
    task: "Confirm how the syntax-check change affects workflow-level verification expectations"

  7:
    read: "/.github/workflows/AgMark_CI.yml"
    expected_context: "Concrete CI invocation path that reaches `npm run verify` and therefore the syntax-check script"
    step_reason: "Inspect the concrete automation consumer before narrowing into the script implementation"
    task: "Reconstruct how CI consumes the syntax-check command path and whether workflow follow-up is required"

  8:
    read: "/scripts/check-syntax.js"
    expected_context: "Concrete scan-directory selection, hidden-directory skipping, per-file `node --check` execution, and failure behavior"
    step_reason: "Finish with the narrow implementation after loading its command contract and automation consumers"
    task: "Reconstruct the exact syntax-check behavior that the change affects and decide what proof path is required"
---

# AGENTS.route.verify-syntax-check-change.md

This route rebuilds context state in numeric sequence for validating syntax-check automation changes before verification.
