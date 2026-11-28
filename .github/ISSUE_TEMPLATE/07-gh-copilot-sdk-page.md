---
name: "Step 7 — GH Copilot SDK Page"
about: "Build the GH Copilot SDK child page"
title: "7- GH Copilot SDK Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Build a child page for **GH Copilot SDK**.

- Title: **GH Copilot SDK**
- File name: `gh-copilot-sdk.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Use https://github.com/github/copilot-sdk?utm_source=blog-cli-sdk-repo-cta&utm_medium=blog&utm_campaign=cli-sdk-jan-2026 for content.

## assigned-agent
GH-Copilot-CLI-fleet

## How to work
In Copilot CLI, use `/fleet` with the suggested prompt to coordinate parallel subtasks. Source research and content planning can run independently; keep final page edits with one agent to avoid concurrent edits to the same file.

## Before you start
After the CLI page PR is merged, create `lab/sdk-page` from the updated `main` as shown under **Start an exercise branch** in the README. You do not need to install the SDK; this exercise creates an informational page.

## Suggested prompt
> /fleet Complete the "7- GH Copilot SDK Page" issue. Use independent subtasks for source research and content planning, with one agent responsible for final page edits. Update only gh-copilot-sdk.html, explain what the SDK enables using the linked repository, match the home page style, and include a Back to Home link. Do not commit, push, or close the issue yet; I will review the changes first.

## Acceptance criteria
- [ ] The page explains the SDK's purpose and an integration use case, rather than only listing a link.
- [ ] The official repository link and the relative `Back to Home` link to `index.html` work.
- [ ] The page matches the home page and remains readable on narrow screens.

## Completion
1. Review the generated changes and preview the page locally.
2. Follow **Open a pull request** in the README to push your exercise branch, open a PR targeting `main`, and merge it after review.
3. Close this issue only after the changes are on `main`.
