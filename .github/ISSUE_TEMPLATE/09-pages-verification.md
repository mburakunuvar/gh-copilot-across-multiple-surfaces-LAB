---
name: "Step 9 — Verify GitHub Pages"
about: "Verify the completed site on GitHub Pages"
title: "Verify GitHub Pages"
assigned-agent: "GH-Copilot-in-IDE"
---

## Task
Verify the completed site published by GitHub Pages.

## assigned-agent
GH-Copilot-in-IDE

## How to work
Use Copilot Chat in VS Code's Agent mode to inspect the repository and deployment status, then perform the final check in your browser.

## Before you start
- `GitHub Pages Setup` is complete.
- All six page exercises are complete and their changes are on `main`.
- `Review the VS Code Page with Copilot` is complete.

Find exercises by their titles in the README, not by issue number. GitHub issue numbers may differ from lab step numbers.

## Suggested prompt
> Help me complete the "Verify GitHub Pages" exercise. Find the six page issues and the Copilot code-review issue by title, check that they are complete and the changes are on main, inspect the latest Pages deployment, and report the live URL. Do not close this issue yet; I will check the deployed pages in my browser first.

## Steps

1. Confirm all six page exercises are closed and their changes are on `main`.
2. Wait for the latest GitHub Pages deployment to complete. Check **Settings → Pages** and the **Actions** tab if the site has not updated.
3. Open the URL shown in **Settings → Pages**. Verify the home page, all five child-page links, and each `Back to Home` link. Use the deployed URL, not only local files.
4. Record the live URL and verification results in this issue.

## Acceptance criteria
- [ ] The latest GitHub Pages deployment succeeds.
- [ ] All six pages load at the deployed URL and all navigation links work.
- [ ] The pages have a consistent style, are readable on a narrow screen, and support keyboard navigation.
- [ ] This issue records the live URL and the verification results.

## Completion
Close this issue when all acceptance criteria are met. The lab is complete.
