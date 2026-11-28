---
name: "Step 10 — Verify GitHub Pages"
about: "Verify the completed site on GitHub Pages"
title: "10- Verify GitHub Pages"
assigned-agent: "GH-Copilot-in-IDE"
---

## Task
Verify the completed site published by GitHub Pages.

## assigned-agent
GH-Copilot-in-IDE

## How to work
Use Copilot Chat in VS Code's Agent mode to inspect the repository and deployment status, then perform the final check in your browser.

## Before you start
- Steps 1–9 are complete, including `4- Review the Web UI Page with Copilot` and `9- GH Copilot Code Review Page`.
- All page changes are on `main`.

Find exercises by their titles in the README, not by issue number. GitHub issue numbers may differ from lab step numbers.

## Suggested prompt
> Help me complete the "10- Verify GitHub Pages" exercise. Find the issues for Steps 1–9 by their numbered titles in the README, check that they are complete and the page changes are on main, inspect the latest Pages deployment, and report the live URL. Do not close this issue yet; I will check the deployed pages in my browser first.

## Steps

1. Confirm the issues for Steps 1–9 are closed and the page changes are on `main`.
2. Wait for the latest GitHub Pages deployment to complete. Check **Settings → Pages** and the **Actions** tab if the site has not updated.
3. Open the URL shown in **Settings → Pages**. Verify the home page, all six topic links (including **GH Copilot Code Review**), and each `Back to Home` link. Use the deployed URL, not only local files.
4. Record the live URL and verification results in this issue.

## Acceptance criteria
- [ ] The latest GitHub Pages deployment succeeds.
- [ ] All seven pages load at the deployed URL and all navigation links work.
- [ ] The pages have a consistent style, are readable on a narrow screen, and support keyboard navigation.
- [ ] This issue records the live URL and the verification results.

## Completion
Close this issue when all acceptance criteria are met. The lab is complete.
