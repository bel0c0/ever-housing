---
name: start-session
description: Run this at the beginning of EVERY Claude Code session. Loads full project context so Claude never starts blind.
---

When this command is run, do the following in order:

1. Read CLAUDE.md
2. Read docs/project-brief.md
3. Read docs/design-tokens.md (if it exists)
4. List all files in docs/specs/ and read any spec with status: IN PROGRESS
5. Run: git status
6. Run: git log --oneline -10

Then output a session briefing in exactly this format:

## Session Briefing — [project name from project-brief.md]

**Project status:** [one line summary from project-brief.md]
**Last change:** [most recent changelog entry from project-brief.md]
**Current branch:** [from git status]
**Uncommitted changes:** [list of changed files, or "none"]
**Recent commits:** [last 3 lines from git log]
**In-progress specs:** [list specs marked IN PROGRESS, or "none"]

**Ready. What would you like to do?**

Suggested commands:
- /update-requirements — make a change to requirements
- /scaffold-component [name] — add a new component or page
- /generate-assets [type] — create graphics with Nano Banana 2
- /deploy-dev — push current work to Vercel preview
- /deploy-prod [version] — go live (e.g. /deploy-prod v1.0.0)
