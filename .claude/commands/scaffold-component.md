---
name: scaffold-component
description: Design and build a new component or page from spec to implementation to tests.
argument-hint: [component-name]
---

When this command is run:

1. If no name provided, ask: "What is the name of the component or page to scaffold?"
2. Ask: "Is this a page (full route) or a component (reusable UI element)?"
3. Run agents in order:
   - ui-designer: write spec at docs/specs/[name].md
   - Wait for spec to be complete (status: COMPLETE in the spec file)
   - frontend-developer: implement based on spec
   - test-writer-fixer: write tests for the new component or page
4. Output summary:
   - Spec created: docs/specs/[name].md
   - Component created: src/components/[name]/index.tsx or src/app/[route]/page.tsx
   - Tests created: src/__tests__/[name].test.tsx
   - Suggested next step: /deploy-dev to preview
