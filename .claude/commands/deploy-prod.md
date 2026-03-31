---
name: deploy-prod
description: Merge to main, tag the release, and deploy to klyonlabs.com production.
argument-hint: [version e.g. v1.0.0]
---

When this command is run:

1. Check that a version argument was provided (e.g. v1.2.0). If not provided, output: "Version required. Usage: /deploy-prod v1.0.0" and stop.
2. Validate version follows semver format (vX.X.X). If not valid, stop and explain.
3. Check current branch. If already on main, warn and stop.
4. Check if origin remote exists with: git remote get-url origin
   - If no remote exists, output: "No GitHub remote configured. Run /setup-github first." and stop.
5. Run pre-flight checks:
   - git status (must be clean, no uncommitted changes)
   - npm run lint
   - npm run type-check
   - npm run test
   If any fail, stop and report the failure.
6. If all checks pass:
   git checkout main
   git merge [previous-branch] --no-ff -m "release: [version]"
   git tag [version]
   git push origin main
   git push origin [version]
7. Output: "Release [version] pushed to main. GitHub Actions will deploy to klyonlabs.com via Vercel. Monitor at: https://github.com/[repo]/actions — Live at: https://klyonlabs.com (allow 2-5 minutes)"
8. Add release entry to docs/project-brief.md changelog.
