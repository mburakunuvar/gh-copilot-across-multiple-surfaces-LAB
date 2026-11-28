---
name: "Step 6 — GH Copilot CLI Page"
about: "Build the GH Copilot CLI child page"
title: "GH Copilot CLI Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Build a child page for **GH Copilot CLI**.

- Title: **GH Copilot CLI**
- File name: `gh-copilot-cli.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Use https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview for content.

## assigned-agent
GH-Copilot-CLI-fleet

## How to work
In Copilot CLI, use `/fleet` with the suggested prompt to coordinate parallel subtasks. Source research and content planning can run independently; keep final page edits with one agent to avoid concurrent edits to the same file.

## Before you start
Complete the Copilot code-review exercise and confirm the VS Code page PR is merged. Create `lab/cli-page` from the updated `main` as shown under **Start an exercise branch** in the README.

## Suggested prompt
> /fleet Complete the "GH Copilot CLI Page" issue. Use independent subtasks for source research and content planning, with one agent responsible for final page edits. Update only gh-copilot-cli.html, explain a terminal-based Copilot workflow using the linked reference, match the home page style, and include a Back to Home link. Do not commit, push, or close the issue yet; I will review the changes first.

## Acceptance criteria
- [ ] The page explains a practical terminal workflow, rather than only listing a link.
- [ ] The official reference link and the relative `Back to Home` link to `index.html` work.
- [ ] The page matches the home page and remains readable on narrow screens.

## Completion
1. Review the generated changes and preview the page locally.
2. Follow **Open a pull request** in the README to push your exercise branch, open a PR targeting `main`, and merge it after review.
3. Close this issue only after the changes are on `main`.
