# web-app-studio — Claude Code Plugin

## How to Work on This Project

### Starting a session
Always run /start-session first. This loads full project context so Claude never starts blind and always knows the current state of the project.

### Making requirement changes
Always run /update-requirements before implementing any change. Never edit files directly without going through this command. This keeps docs/project-brief.md as the single source of truth.

### The source of truth hierarchy
1. docs/project-brief.md — requirements and changelog (update this first)
2. docs/design-tokens.md — brand and design system
3. docs/specs/[name].md — per-component and per-page specs
4. CLAUDE.md — project overview and agent directory

### Golden rule
If something is not in docs/project-brief.md, it does not exist. Always update the brief before implementing.

---

## What This Plugin Does

web-app-studio is a reusable Claude Code plugin that provides a full team of specialized AI agents, slash commands, and skills for building web applications with Next.js, Vercel, Cloudflare, Supabase, and Google Gemini image generation (Nano Banana 2).

---

## Agent Directory

| Agent | Trigger phrases | Hands off to |
|-------|----------------|--------------|
| intake-agent | "new site", "build a website", "/new-site" | brand-guardian |
| brand-guardian | "check brand", "design tokens", "update colors" | ui-designer |
| ui-designer | "design a page", "new component", "wireframe" | frontend-developer |
| frontend-developer | "implement", "build component", "write the code" | test-writer-fixer |
| backend-architect | "add database", "set up supabase", "activate backend" | frontend-developer |
| devops-automator | "set up deployment", "configure CI/CD" | — |
| test-writer-fixer | "write tests", "fix tests" | — |
| rapid-prototyper | "quick prototype", "fast version" | — |
| content-creator | "write copy", "page content", "SEO text" | — |
| feedback-synthesizer | "analyze feedback", "user research" | — |

---

## Slash Command Reference

| Command | Arguments | What it does |
|---------|-----------|-------------|
| /start-session | none | Load full project context — run this first every session |
| /new-site | [name] | Start a new project from scratch — runs full agent workflow |
| /update-requirements | none | Entry point for ALL requirement changes |
| /scaffold-component | [name] | Design and build a single component or page end to end |
| /generate-assets | [logo/hero/og-image/favicon/all] | Generate graphics with Nano Banana 2 |
| /setup-github | [repo-name] | Create GitHub repo and configure remote |
| /deploy-dev | none | Commit and push to trigger Vercel preview |
| /deploy-prod | [v1.0.0] | Merge to main, tag, and deploy to production |

---

## Skills Reference

| Skill | Claude uses it when... |
|-------|----------------------|
| vercel-deployment | Configuring hosting, environment vars, custom domains |
| cloudflare-setup | Setting up DNS, proxy, DDoS protection, SSL |
| nextjs-conventions | Writing any Next.js App Router code |
| supabase-schema | Database schema, migrations, RLS (when backend is active) |
| gemini-image-gen | Generating brand graphics via Nano Banana 2 |
| skill-creator | Building new reusable skills from repeated workflows |

---

## Two-Environment Model

| Environment | Branch | URL | Trigger |
|-------------|--------|-----|---------|
| Dev / Preview | feature/* or develop | projectname-git-branch.vercel.app | git push |
| Production | main + version tag | klyonlabs.com | /deploy-prod v1.0.0 |

---

## Nano Banana 2 (Google Gemini Image Generation)

All brand graphics are generated using Google Gemini Imagen 3 (marketed as "Nano Banana 2").
Command: /generate-assets [type]
Assets: logo, hero image, OG image, favicon
Saved to: public/assets/[type]/
Required: GOOGLE_GEMINI_API_KEY (free at https://aistudio.google.com/apikey)

---

## Skill Creator

Use the skill-creator skill any time you find yourself repeating the same instructions to Claude across sessions. Turn repeated workflows into reusable skills.
Trigger: "create a skill for [workflow]" or "save this as a skill"

---

## How to Install Into a New Project

Option 1 — Use as plugin dir at runtime:
claude --plugin-dir ./web-app-studio

Option 2 — Copy into project .claude folder:
cp -r web-app-studio/agents myproject/.claude/agents
cp -r web-app-studio/commands myproject/.claude/commands
cp -r web-app-studio/skills myproject/.claude/skills
cp web-app-studio/.claude-plugin/plugin.json myproject/.claude/plugin.json

---

## Phase 2 Enhancements (Not Yet Active)
- shadcn MCP server (github.com/Jpisnice/shadcn-ui-mcp-server) — for richer component generation
- superdesign.dev — for AI-generated layout and design token inspiration
