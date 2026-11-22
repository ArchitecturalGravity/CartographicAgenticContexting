---
route_created: "2026-06-24"
route_replay_count: 0
route_steps:
  1:
    read: "/AGENTS.md"
    expected_context: "Repository-wide layout, verification entrypoints, module-system split, and environment-sensitive behavior"
    step_reason: "Load the broadest repository constraints before entering the application subtree"
    task: "Confirm whether the requested change belongs in the browser app and what global rules still apply"

  2:
    read: "/README.md"
    expected_context: "Documented runtime surfaces, commands, environment variables, and API endpoints consumed by the browser app"
    step_reason: "Load the published runtime contract before narrowing into implementation files"
    task: "Check the user-facing browser behavior and API endpoints that the change may affect"

  3:
    read: "/apps/AGENTS.md"
    expected_context: "Application-level boundaries between the API server and browser app and the need to keep their contracts aligned"
    step_reason: "Enter the application subtree before selecting the narrower browser surface"
    task: "Confirm whether the change is isolated to the web app or also needs coordinated API updates"

  4:
    read: "/apps/web/AGENTS.md"
    expected_context: "Web-local ownership of static markup, browser state, fetch behavior, direct execution constraints, and validation limits"
    step_reason: "Load the narrowest durable web rules before reading markup or browser logic"
    task: "Identify whether the change belongs in static markup, browser-side state, request handling, or multiple web files"

  5:
    read: "/apps/web/src/AGENTS.md"
    expected_context: "Browser runtime source ownership for module-load bootstrap, request helper assumptions, DOM rendering, and event flow"
    step_reason: "Load the narrower browser-source rules before choosing the validation path or inspecting implementation files"
    task: "Determine which client-side state, fetch, or rendering flows the change affects"

  6:
    read: "/package.json"
    expected_context: "Concrete script names for start, syntax check, test, and combined verification runs"
    step_reason: "Load the declared command entrypoints before choosing a validation sequence"
    task: "Select the repository command path needed to verify the browser change"

  7:
    read: "/scripts/AGENTS.md"
    expected_context: "Syntax-check coverage boundaries, ignored directories, and the distinction between syntax validation and runtime validation"
    step_reason: "Confirm what automation exists before relying on syntax checking for a browser change"
    task: "Decide whether syntax checking is sufficient or whether manual served-app exercise is also required"

  8:
    read: "/apps/web/index.html"
    expected_context: "Static document structure, inline styling, and DOM entrypoints consumed by the browser script"
    step_reason: "Inspect the document shell before reading the script that binds to its elements"
    task: "Identify markup, form, and container changes that the browser logic depends on"

  9:
    read: "/apps/web/src/app.js"
    expected_context: "Browser-side state transitions, fetch flows, DOM updates, and user-triggered event handling"
    step_reason: "Finish with the narrowest execution context that implements the interactive web behavior"
    task: "Reconstruct the exact browser behavior and decide whether the change alters request flow, rendering, or manual verification steps"
---

# AGENTS.route.verify-web-change.md

This route rebuilds context state in numeric sequence for validating browser runtime changes before verification.
