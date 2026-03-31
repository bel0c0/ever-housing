---
name: new-site
description: Start a brand new website project from scratch. Orchestrates the full agent workflow from intake to deployment setup.
argument-hint: [site-name]
---

When this command is run:

1. If a site name was provided as argument, note it. Otherwise ask: "What is the name of this project?"

2. Run agents in this exact order:
   - intake-agent: collect all requirements, produce docs/project-brief.md
   - brand-guardian: read project-brief.md, create docs/design-tokens.md with baseline brand
   - ui-designer: read both docs, produce docs/specs/home-page.md as the first spec
   - frontend-developer: read home-page spec, scaffold the Next.js project structure and home page
   - devops-automator: create vercel.json, .github/workflows/deploy.yml, .env.example

3. Run /setup-github [site-name] to create the GitHub repo and push initial code.

4. After all agents complete, output:
   - Summary of what was created
   - Next steps: fill in .env.local with GOOGLE_GEMINI_API_KEY, run /generate-assets all, run /deploy-dev
