---
maps:
  - file: "/docs/AGENTS_files/maps/AGENTS.map.api-change.md"
    context: "API routing, auth, billing, persistence, logging, and proof references"
  - file: "/docs/AGENTS_files/maps/AGENTS.map.ci-change.md"
    context: "CI workflow, script, and repository verification references"
  - file: "/docs/AGENTS_files/maps/AGENTS.map.db-package-change.md"
    context: "Database package boundaries, implementation, and unit-proof references"
  - file: "/docs/AGENTS_files/maps/AGENTS.map.observability-package-change.md"
    context: "Shared logging, redaction, consumer, and runtime-proof references"
  - file: "/docs/AGENTS_files/maps/AGENTS.map.syntax-check-change.md"
    context: "Syntax-check script, command contract, and workflow-consumer references"
  - file: "/docs/AGENTS_files/maps/AGENTS.map.ui-package-change.md"
    context: "Shared browser UI helper boundaries and syntax-proof references"
  - file: "/docs/AGENTS_files/maps/AGENTS.map.web-change.md"
    context: "Browser app markup, state, fetch flow, and verification references"

routes:
  - file: "/docs/AGENTS_files/routes/AGENTS.route.verify-ci-change.md"
    context: "Ordered replay for validating CI workflow changes against repo commands"
  - file: "/docs/AGENTS_files/routes/AGENTS.route.verify-db-package-change.md"
    context: "Ordered replay for validating database package changes before proof"
  - file: "/docs/AGENTS_files/routes/AGENTS.route.verify-observability-package-change.md"
    context: "Ordered replay for validating logging changes before runtime proof"
  - file: "/docs/AGENTS_files/routes/AGENTS.route.verify-api-runtime-change.md"
    context: "Ordered replay for validating API runtime changes before verification"
  - file: "/docs/AGENTS_files/routes/AGENTS.route.verify-syntax-check-change.md"
    context: "Ordered replay for validating syntax-check automation changes before verification"
  - file: "/docs/AGENTS_files/routes/AGENTS.route.verify-ui-package-change.md"
    context: "Ordered replay for validating shared UI package changes before proof"
  - file: "/docs/AGENTS_files/routes/AGENTS.route.verify-web-change.md"
    context: "Ordered replay for validating browser app changes before verification"
---

# AGENTS.atlas.md
