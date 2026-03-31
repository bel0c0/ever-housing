---
name: update-requirements
description: Use this command whenever project requirements change. This is the entry point for ALL requirement changes. Always run this before implementing any change.
---

When this command is run:

Step 1 — Load current state:
- Read docs/project-brief.md
- Read docs/design-tokens.md
- List all files in docs/specs/
- Read CLAUDE.md

Step 2 — Ask the user these questions one by one:
1. What do you want to change or add?
2. Is this a small change (single component/page) or a large change (new section, new feature, new technical requirement)?
3. Does this change affect the database or backend? (yes / no / not sure)
4. Does this change require new graphics or brand assets? (yes / no / not sure)
5. Should this change be saved to the reusable plugin (web-app-studio) as well, or is it klyonlabs.com only?

Step 3 — Route to the correct workflow based on answers:

IF small change, no backend, no new assets:
- Update docs/project-brief.md with the change details
- Trigger ui-designer to write or update the relevant spec in docs/specs/
- Trigger frontend-developer to implement
- Trigger test-writer-fixer to update tests
- Run /deploy-dev to preview

IF large change or new section:
- Update docs/project-brief.md with full details
- Trigger brand-guardian to check if docs/design-tokens.md needs updating
- Trigger ui-designer to write new spec files
- Trigger frontend-developer to implement
- Trigger test-writer-fixer
- Run /deploy-dev to preview

IF backend change (database, auth, AI features):
- Update docs/project-brief.md
- ACTIVATE backend-architect (remove the DORMANT notice from its extensions section)
- backend-architect creates Supabase migration files
- frontend-developer integrates the new backend feature
- test-writer-fixer writes integration tests
- Update CLAUDE.md to note that backend is now active

IF new graphics needed:
- Update docs/design-tokens.md if brand direction changed
- Run /generate-assets [type] for each asset needed
- brand-guardian reviews generated assets
- frontend-developer integrates new assets into relevant pages

IF change should also be saved to plugin:
- After implementing in klyonlabs-site, update the corresponding agent or skill in web-app-studio/
- Copy updated file: cp klyonlabs-site/.claude/agents/[name].md web-app-studio/agents/[name].md
- Commit to web-app-studio with message: "feat: [description]"

Step 4 — After all changes are implemented:
- Add a changelog entry to the top of the Changelog section in docs/project-brief.md:
  ### [TODAY'S DATE] — [short description]
  - What changed: [details]
  - Files affected: [list]
  - Agents used: [list]
  - Preview URL: [Vercel preview URL after /deploy-dev]
- Remind user: "Run /deploy-prod v[version] when ready to go live"
