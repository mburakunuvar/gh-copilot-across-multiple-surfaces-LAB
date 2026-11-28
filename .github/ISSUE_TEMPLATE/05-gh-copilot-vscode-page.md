---
name: "Step 5 — GH Copilot in VS Code Page"
about: "Build the GH Copilot in VS Code child page"
title: "GH Copilot in VS Code Page"
assigned-agent: "GH-Copilot-in-IDE"
---

## Task
Build a child page for **GH Copilot in VS Code**.

- Title: **GH Copilot in VS Code**
- File name: `gh-copilot-vscode.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Use https://code.visualstudio.com/docs/agents/concepts/overview for content.

## assigned-agent
GH-Copilot-in-IDE

## How to work
Open Copilot Chat in VS Code, select Agent mode, and send the suggested prompt.

## Before you start
Complete **Review the Web UI Page with Copilot** (Step 4) and confirm the Web UI PR is merged. Create `lab/vscode-page` from the updated `main` as shown under **Start an exercise branch** in the README.

## Suggested prompt
> Complete the "GH Copilot in VS Code Page" issue. Update only gh-copilot-vscode.html, explain editor-native agent workflows using the linked reference, match the home page style, and include a Back to Home link. Do not commit, push, or close the issue yet; I will review the changes first.

## Acceptance criteria
- [ ] The page explains how Copilot agents help with an editor workflow, rather than only listing a link.
- [ ] The official reference link and the relative `Back to Home` link to `index.html` work.
- [ ] The page matches the home page and remains readable on narrow screens.

## Completion
1. Review the generated changes and preview the page locally.
2. Follow **Open a pull request** in the README to push your exercise branch, open a PR targeting `main`, and merge it after review.
3. Close this issue only after the changes are on `main`.
