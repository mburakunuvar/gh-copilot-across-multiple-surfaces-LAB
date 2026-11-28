---
name: "Step 2 — GitHub Pages Setup"
about: "Publish the site using GitHub Pages"
title: "GitHub Pages Setup"
assigned-agent: "GH-Copilot-in-IDE"
---

## Task
Publish the site from `main` using GitHub Pages.

## assigned-agent
GH-Copilot-in-IDE

## How to work
Stay on `main` and use Copilot Chat in VS Code's Agent mode to review the repository and guide setup. A repository administrator must complete the Pages settings in the browser. No code change, commit, new branch, or PR is needed.

## Prerequisites
- Repository administrator access and a repository eligible for GitHub Pages.
- `Scaffold and Beautify the Home Page` is complete, and its changes are on GitHub's `main` branch.
- The `main` branch contains `index.html` in the repository root. Do not keep secrets in the published source.

## Suggested prompt
> Help me complete the "GitHub Pages Setup" issue. Check that the site files and relative navigation links are ready, then guide me through enabling Pages from main and the repository root. Do not edit files or close the issue. I will make the settings changes in my browser.

## Steps
1. Open the repository on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select the **main** branch and **/(root)** folder, then save.
4. Wait for the Pages deployment to complete. Find the site URL in **Settings → Pages** and open it to verify the home page loads.
5. Record the live URL in this issue.

GitHub Pages publishes the current site after setup and updates it when changes are pushed to `main`; it does not wait for the page issues to close.

## Acceptance criteria
- [ ] The deployment succeeds and the home page loads at the Pages URL.
- [ ] This issue contains the live URL.

## Completion
Close this issue when both acceptance criteria are met. Continue with `GH Copilot in Web UI Page`.
