---
name: "Issue 8 — Verify GitHub Pages"
about: "Verify the completed site on GitHub Pages"
title: "Verify GitHub Pages"
labels: "copilot-cli"
---

## Task
Verify the completed site published by GitHub Pages.

## Pre-flight requirements
1. **GitHub Pages Setup** (Issue 1) is complete.
2. The six page issues (Issues 2–7) are complete and their changes are pushed to `main`.

## Steps

1. Confirm Issues 2–7 are closed and their changes are on `main`.
2. Wait for the latest GitHub Pages deployment to complete. Check **Settings → Pages** and the **Actions** tab if the site has not updated.
3. Open the URL shown in **Settings → Pages**. Verify the home page, all five child-page links, and each return link.
4. Record the live URL and verification results in this issue.

## Assigned to
GitHub Copilot CLI

## Completion
Once the live site is verified, close this issue:
```bash
gh issue close <this-issue-number>
```
