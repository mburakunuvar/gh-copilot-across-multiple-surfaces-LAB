---
name: "Step 8 — GH Copilot App Page"
about: "Build the GH Copilot App child page"
title: "8- GH Copilot App Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Build a child page for **GH Copilot App**.

- Title: **GH Copilot App**
- File name: `gh-copilot-app.html`
- The page should follow the same structure and style as the home page (`index.html`).
- Use https://github.com/github/app for content.

## assigned-agent
GH-Copilot-CLI-fleet

## How to work
In Copilot CLI, use `/fleet` with the suggested prompt to coordinate parallel subtasks. Source research and content planning can run independently; keep final page edits with one agent to avoid concurrent edits to the same file.

## Before you start
After the SDK page PR is merged, create `lab/app-page` from the updated `main` as shown under **Start an exercise branch** in the README. You do not need to install the Copilot App; this exercise creates an informational page.

## Suggested prompt
> /fleet Complete the "8- GH Copilot App Page" issue. Use independent subtasks for source research and content planning, with one agent responsible for final page edits. Update only gh-copilot-app.html, summarize the app using its official repository, match the home page style, and include a Back to Home link. Do not invent features that the source does not describe. Do not commit, push, or close the issue yet; I will review the changes first.

## Acceptance criteria
- [ ] The page provides a source-grounded introduction to the app, rather than only listing a link.
- [ ] The official repository link and the relative `Back to Home` link to `index.html` work.
- [ ] The page matches the home page and remains readable on narrow screens.

## Completion
1. Review the generated changes and preview the page locally.
2. Follow **Open a pull request** in the README to push your exercise branch, open a PR targeting `main`, and merge it after review.
3. Close this issue only after the changes are on `main`.
