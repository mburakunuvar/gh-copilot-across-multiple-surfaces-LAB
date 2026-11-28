---
name: "Step 2 — GitHub Pages Setup"
about: "Publish the site using GitHub Pages"
title: "GitHub Pages Setup"
assigned-agent: "GH-Copilot-in-IDE"
---

## Task
Enable GitHub Pages in the repository settings, then push and deploy the reviewed Step 1 website from `main` and the repository root.

## assigned-agent
GH-Copilot-in-IDE

## How to work
Stay on `main` and use Copilot Chat in VS Code's Agent mode with the workspace **deploy2pages** skill (`.github/skills/deploy2pages/SKILL.md`). Review and approve the proposed commands. No new branch or PR is needed.

## Prerequisites
- An authenticated GitHub CLI with access to the repository and Pages status, and a repository eligible for public GitHub Pages.
- `Scaffold and Beautify the Home Page` is complete and its reviewed changes are on local `main`, whether committed or uncommitted.
- The repository root contains `index.html`. Review all published source for secrets.

## Suggested prompt
> Use the workspace deploy2pages skill to complete the "GitHub Pages Setup" issue. Review the Step 1 site changes, commit and push only the intended website changes from main to my remote repository if needed, and verify the deployed site through the CLI. Report the live URL and commit. Do not change Pages settings, create a branch or PR, or close the issue. Report any access, policy, or Git blocker.

## Steps
1. On GitHub, open your repository's **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, and click **Save**. This may publish the current remote `main` immediately. If settings are unavailable, ask the instructor.
2. In VS Code, select **Agent** mode and send the suggested prompt. Review the skill's proposed commands and approve only the intended changes.
3. Confirm the reviewed site changes are committed and pushed to your remote `main`. Let the skill verify the automatic deployment through the CLI.
4. Record the verified URL and deployment result in this issue. To record the result and close it from the terminal, use `gh issue close <issue-number> --comment "Deployed and verified at <pages-url>"` after all criteria pass.

GitHub Pages publishes the current site after setup and updates it when changes are pushed to `main`; it does not wait for the page issues to close.

## Acceptance criteria
- [ ] The deployment succeeds and the home page loads at the Pages URL.
- [ ] The reviewed Step 1 website is on the student's remote `main`, and Pages is configured to publish `main` from the root.
- [ ] This issue contains the live URL and deployment result.

## Completion
Close this issue when all acceptance criteria are met. Continue with `GH Copilot in Web UI Page`.
