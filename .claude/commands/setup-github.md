---
name: setup-github
description: Create a GitHub repository and configure the remote for the current project.
argument-hint: [repo-name]
---

When this command is run:

1. Check if an `origin` remote already exists with: `git remote get-url origin`
   - If it exists, output: "GitHub remote already configured: [url]. Nothing to do." and stop.

2. Determine the repo name:
   - If an argument was provided, use it as the repo name.
   - Otherwise, use the current directory name.

3. Get the GitHub username with: `gh api user --jq '.login'`

4. Create the GitHub repository:
   ```
   gh repo create [owner]/[repo-name] --private --source=. --remote=origin
   ```

5. Ensure both `main` and `develop` branches exist locally:
   - If `main` exists but `develop` does not: `git branch develop main`
   - If `develop` exists but `main` does not: `git branch main develop`
   - If neither exists, error and stop.

6. Push all branches: `git push -u origin --all`

7. Set the default branch to `main`: `gh repo edit [owner]/[repo-name] --default-branch main`

8. Output:
   - Repository URL: `https://github.com/[owner]/[repo-name]`
   - Branches pushed: list of branches
   - Next steps: "Connect this repo to Vercel at https://vercel.com/new to enable preview deployments."
