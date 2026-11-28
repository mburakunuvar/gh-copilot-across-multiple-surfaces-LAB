---
name: "Issue 1 — GitHub Pages Setup"
about: "Publish the site using GitHub Pages"
title: "GitHub Pages Setup"
labels: "init-demo"
---

## Task
Publish the repository's existing site using GitHub Pages.

## Prerequisites
- Repository administrator access and a repository eligible for GitHub Pages.
- The `main` branch contains `index.html` in the repository root. Do not keep secrets in the published source.

## Steps
1. Open the repository on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select the **main** branch and **/(root)** folder, then save.
4. Wait for the Pages deployment to complete. Find the site URL in **Settings → Pages** and open it to verify the home page loads.
5. Record the live URL in this issue and close it.

GitHub Pages publishes the current site after setup and updates it when changes are pushed to `main`; it does not wait for the page issues to close.
