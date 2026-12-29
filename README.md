# GitHub Pages Deploy Template

A reusable starting point for static games, prototypes and websites deployed automatically to GitHub Pages.

## Start a project
1. Mark this repository as a **Template repository** under Settings → General (once).
2. Choose **Use this template → Create a new repository**.
3. In the new repository, choose Settings → Pages → Build and deployment → **GitHub Actions**.
4. Commit to `main` (or merge a pull request). The workflow publishes automatically.

Published URL: `https://<owner>.github.io/<repository>/`.

## Scope
This template deploys static files from the repository root, no build step. For React/Vite or other compiled apps, adjust the workflow to build and upload the output directory.

## Checks
- Confirm the Pages Actions run succeeds.
- Open the actual published URL on desktop and mobile.
- If listing the project in a portfolio, add its exact URL to that portfolio separately; this template does not modify another repository.

GitHub Pages is public for a public repository. Respect repository rules and branch protections.

## Direct commit test

This README was updated directly on `main` through the GitHub API to verify that this repository accepts changes without a separate branch or pull request.
