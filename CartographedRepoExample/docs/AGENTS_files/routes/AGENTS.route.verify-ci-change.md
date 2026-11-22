---
route_created: "2026-06-24"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Repository-wide layout, verification entrypoints, automation location, and global runtime constraints"
    step_reason: "Load the broadest repository rules before entering the narrower automation surface"
    task: "Confirm whether the requested change belongs in CI workflow configuration and what repository-wide constraints apply"

  2:
    read: "/README.md"
    expected_context: "Documented install, start, check, test, and verify commands that contributors expect locally"
    step_reason: "Load the published repository contract before validating automation-specific command choices"
    task: "Check whether the workflow change would diverge from the documented local verification path"

  3:
    read: "/package.json"
    expected_context: "Declared npm script entrypoints for start, syntax checking, testing, and combined verification"
    step_reason: "Load the actual script contract before deciding what CI should execute"
    task: "Determine which repository-owned script the workflow should invoke"

  4:
    read: "/scripts/AGENTS.md"
    expected_context: "Syntax-check script scope, ignored directories, and the limit between syntax-only and runtime verification"
    step_reason: "Load the verification-script boundaries before changing how CI exercises repository checks"
    task: "Confirm what behavior the workflow gains by running the syntax check path"

  5:
    read: "/tests/AGENTS.md"
    expected_context: "Repository test split between unit and integration coverage under the Node test runner"
    step_reason: "Load the test-surface contract before validating the workflow's test invocation"
    task: "Confirm what coverage the workflow gains by running the repository test path"

  6:
    read: "/.github/AGENTS.md"
    expected_context: "Repository automation subtree ownership, script-alignment rules, and durable workflow constraints"
    step_reason: "Enter the repository automation subtree before reading the narrower workflow directory node"
    task: "Confirm which automation-level constraints the CI change must preserve before inspecting workflow-local context"

  7:
    read: "/.github/workflows/AGENTS.md"
    expected_context: "Local rules for workflow ownership, script alignment, and deterministic dependency installation"
    step_reason: "Load the workflow-local rules before inspecting the concrete YAML definition"
    task: "Identify the durable workflow constraints that the CI change must preserve"

  8:
    read: "/.github/workflows/AgMark_CI.yml"
    expected_context: "Concrete push and pull-request triggers, Node setup, dependency install step, and verify command invocation"
    step_reason: "Finish with the narrowest automation implementation that applies the previously loaded repository constraints"
    task: "Reconstruct the exact CI execution path and decide whether triggers, setup, install, or verify steps need to change"
---

# AGENTS.route.verify-ci-change.md

This route rebuilds context state in numeric sequence for validating CI workflow changes against repository verification commands.
