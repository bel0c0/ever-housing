---
name: deploy-dev
description: Commit current work and push to GitHub to trigger a Vercel preview deployment.
---

When this command is run:

1. Check current branch with: git branch --show-current
2. If on main branch: output warning "You are on main branch. Switch to a feature branch first." and stop.
3. Check if origin remote exists with: git remote get-url origin
   - If no remote exists, output: "No GitHub remote configured. Run /setup-github first." and stop.
4. Run: git status to show what will be committed
5. Run: git add -A
6. Generate a descriptive commit message based on recent changes (read git diff --staged)
7. Run: git commit -m "[generated message]"
8. Run: git push origin [current-branch]
9. Output: "Pushed to GitHub. Vercel preview will be available at: https://klyonlabs-site-git-[branch-name].vercel.app (allow 1-2 minutes for Vercel to build)"
