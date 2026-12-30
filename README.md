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

## Live Orb Catch images (Cloudflare)

The published page loads image URLs from `https://live.iagames.fr/orb-catch/assets/` and listens for `artwork` packets via the Durable Object WebSocket. PNG/JPEG/WebP files live in the private R2 bucket `iagames-live-assets`. The Durable Object SQLite `live_artwork` row stores only the version, `asset_url`, and an optional standalone SVG string (never embedded raster data).

An authenticated `POST https://live.iagames.fr/orb-catch/images` accepts raw PNG/JPEG/WebP bytes, validates file signatures, stores the file in R2, updates the live image pointer and broadcasts over WebSocket. It requires the existing `LIVE_WRITE_TOKEN` bearer secret. Never expose this token in client-side JS or commits. The MCP `publier_image_fichier` tool is intended to consume ChatGPT file references, but end-to-end file hydration must be validated before relying on it.

The illustration panel is designed to fill nearly the screen width. Ordinary new image updates do not need a GitHub commit; layout changes do.
