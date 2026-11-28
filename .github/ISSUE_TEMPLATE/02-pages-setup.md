---
name: "Step 2 — GitHub Pages Setup"
about: "Publish the site using GitHub Pages"
title: "2- GitHub Pages Setup"
assigned-agent: "GH-Copilot-in-IDE"
---

## Task
Enable GitHub Pages in the repository settings, then push and deploy the reviewed Step 1 website from `main` and the repository root.

## assigned-agent
GH-Copilot-in-IDE

## How to work
Stay on `main` and use Copilot Chat in VS Code's Agent mode with the workspace **deploy2pages** skill (`.github/skills/deploy2pages/SKILL.md`). Review and approve the proposed commands. No new branch or PR is needed.

## Prerequisites
- An authenticated GitHub CLI that can read Pages status and close this issue, and a repository eligible for public GitHub Pages.
- `1- Scaffold and Beautify the Home Page` is complete and its reviewed changes are on local `main`, whether committed or uncommitted.
- The repository root contains `index.html`. Review all published source for secrets.

## Suggested prompt
> Use the workspace deploy2pages skill to complete the "2- GitHub Pages Setup" issue. Review the Step 1 site changes, commit and push only the intended website changes from main to my remote repository if needed, and verify the deployment. After verification, report the live URL and commit, and close the issue with a comment containing both. Do not change Pages settings or create a branch or PR. Report any blocker.

## Steps
1. On GitHub, open your repository's **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, and click **Save**. This may publish the current remote `main` immediately. If settings are unavailable, ask the instructor.
2. In VS Code, select **Agent** mode and send the suggested prompt. Review the skill's proposed commands and approve only the intended changes.
3. Confirm the reviewed site changes are committed and pushed to your remote `main`. Let the skill verify the automatic deployment through the CLI.
4. Confirm the skill gives you the live URL and closes this issue with the verified URL and commit. If verification fails, the issue stays open.

GitHub Pages publishes the current site after setup and updates it when changes are pushed to `main`; it does not wait for the page issues to close.

## Acceptance criteria
- [ ] The deployment succeeds and the home page loads at the Pages URL.
- [ ] The reviewed Step 1 website is on the student's remote `main`, and Pages is configured to publish `main` from the root.
- [ ] This issue is closed with a comment containing the verified URL and deployed commit.

## Completion
Once the skill verifies the deployment and closes this issue, continue with `3- GH Copilot in Web UI Page`.
