---
name: "Step 6 — GH Copilot CLI Page"
about: "Build the GH Copilot CLI child page"
title: "GH Copilot CLI Page"
assigned-agent: "GH-Copilot-CLI"
---

## Task
Build a child page for **GH Copilot CLI**.

- Title: **GH Copilot CLI**
- File name: `gh-copilot-cli.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Use https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview for content.

## assigned-agent
GH-Copilot-CLI

## How to work
Start `copilot` from the repository folder and send the suggested prompt directly. Do not use `/fleet` for this exercise.

## Before you start
Complete **GH Copilot in VS Code Page** (Step 5) and confirm its PR is merged. Create `lab/cli-page` from the updated `main` as shown under **Start an exercise branch** in the README.

## Suggested prompt
> Complete the "GH Copilot CLI Page" issue. Update only gh-copilot-cli.html, explain a terminal-based Copilot workflow using the linked reference, match the home page style, and include a Back to Home link. Do not commit, push, or close the issue yet; I will review the changes first.

## Acceptance criteria
- [ ] The page explains a practical terminal workflow, rather than only listing a link.
- [ ] The official reference link and the relative `Back to Home` link to `index.html` work.
- [ ] The page matches the home page and remains readable on narrow screens.

## Completion
1. Review the generated changes and preview the page locally.
2. Follow **Open a pull request** in the README to push your exercise branch, open a PR targeting `main`, and merge it after review.
3. Close this issue only after the changes are on `main`.
