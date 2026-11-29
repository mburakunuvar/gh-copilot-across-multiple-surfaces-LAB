---
name: "Step 9 — GH Copilot Code Review Page"
about: "Add a child page explaining GitHub Copilot code review"
title: "9- GH Copilot Code Review Page"
assigned-agent: "GH-Copilot-CLI-fleet"
---

## Task
Expand the starter page `gh-copilot-code-review.html`, keeping the title **GH Copilot Code Review**. Match the other topic pages and use the [official GitHub Copilot code review overview](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review).

Explain what Copilot reviews, what feedback it provides, and how a person evaluates suggestions before merging. Add a **GH Copilot Code Review** link to `index.html` and a relative **Back to Home** link to the new page.

## assigned-agent
GH-Copilot-CLI-fleet

## Before you start
After the App page PR is merged, create `lab/code-review-page` from the updated `main` as shown under **Start an exercise branch** in the README.

## How to work
Start Copilot CLI in the repository folder and use `/fleet`. Keep source research and content planning independent, and have one agent make the final edits.

## Suggested prompt
> /fleet Complete the "9- GH Copilot Code Review Page" issue. Research the official overview and plan the content in parallel. Have one agent expand the starter gh-copilot-code-review.html and add its navigation link to index.html. Explain how to use Copilot's review feedback without treating it as approval. Match the existing pages, link to the official overview, and include a Back to Home link. Do not commit, push, or close the issue yet; I will review the changes first.

## Acceptance criteria
- [ ] The page explains Copilot code review and the developer's role in evaluating its feedback.
- [ ] The official reference, the home page link to the new page, and the `Back to Home` link work.
- [ ] The page matches the other topic pages and remains readable on narrow screens.

## Completion
1. Review the changes to both files and preview the navigation locally.
2. Follow **Open a pull request** in the README to push your branch, open a PR targeting `main`, and merge it after review.
3. Close this issue once the changes are on `main`, then continue to `10- Verify GitHub Pages`.
