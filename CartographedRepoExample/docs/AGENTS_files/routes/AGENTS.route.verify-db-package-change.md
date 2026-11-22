---
route_created: "2026-06-24"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Repository-wide layout, verification entrypoints, module-system split, and environment-sensitive behavior"
    step_reason: "Load global constraints before entering the narrower shared-package subtree"
    task: "Confirm that the requested change belongs in the shared persistence package and note repository-wide constraints"

  2:
    read: "/README.md"
    expected_context: "Published runtime surfaces, package responsibilities, and documented verification commands"
    step_reason: "Load the public repository contract before narrowing into the persistence implementation"
    task: "Check the documented package role and the command path expected for verification"

  3:
    read: "/packages/AGENTS.md"
    expected_context: "Shared package boundaries, package ownership, and the rule to keep app orchestration out of reusable packages"
    step_reason: "Enter the shared-package subtree before choosing the narrower persistence leaf"
    task: "Confirm that the change belongs in a reusable package rather than app-local code"

  4:
    read: "/packages/db/AGENTS.md"
    expected_context: "Persistence-boundary rules, database-shape normalization requirements, explicit file-path expectations, and caller IO constraints"
    step_reason: "Load the durable invariants for the database package before reading implementation or tests"
    task: "Identify the persistence behaviors and invariants that the change must preserve"

  5:
    read: "/tests/AGENTS.md"
    expected_context: "Repository test split between integration coverage and isolated unit verification"
    step_reason: "Load the testing topology before selecting the narrowest proof path"
    task: "Determine whether unit tests are sufficient or whether broader runtime verification is also required"

  6:
    read: "/tests/unit/AGENTS.md"
    expected_context: "Direct-module unit-test constraints, temporary filesystem expectations, and the preference for isolated logic verification"
    step_reason: "Load the narrow unit-test rules before choosing the concrete verification artifact"
    task: "Confirm that database-package changes should primarily prove themselves through direct unit coverage"

  7:
    read: "/package.json"
    expected_context: "Concrete npm script entrypoints for syntax checking, test execution, and combined verification"
    step_reason: "Load the declared command contract before choosing how to validate the package change"
    task: "Select the repository-owned script path for the intended verification pass"

  8:
    read: "/scripts/AGENTS.md"
    expected_context: "Syntax-check coverage boundaries and the distinction between syntax-only and runtime verification"
    step_reason: "Load the verification-script limits before relying on syntax checking for a persistence change"
    task: "Confirm that syntax checks complement but do not replace unit execution for this package"

  9:
    read: "/packages/db/store.js"
    expected_context: "Concrete persistence implementation for shape normalization, file reads and writes, and mutation orchestration"
    step_reason: "Inspect the narrow implementation after loading its ownership and verification constraints"
    task: "Reconstruct the exact database-package behavior that the change affects"

  10:
    read: "/tests/unit/store.test.js"
    expected_context: "Existing unit proof for database normalization, store reads and writes, and update behavior under temporary filesystem state"
    step_reason: "Finish with the narrowest repeatable proof artifact that validates the package behavior"
    task: "Decide whether the current unit coverage already proves the change or whether the test must be updated"
---

# AGENTS.route.verify-db-package-change.md

This route rebuilds context state in numeric sequence for validating database package changes before verification.
