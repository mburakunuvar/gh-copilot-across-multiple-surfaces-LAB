---
name: "Step 5 — Review the VS Code Page with Copilot"
about: "Request Copilot Code Review on the VS Code page pull request before merging"
title: "Review the VS Code Page with Copilot"
assigned-agent: "GH-Copilot-on-Web"
---

## Task
Use Copilot Code Review on GitHub.com to review the `gh-copilot-vscode.html` changes before they reach `main`.

## assigned-agent
GH-Copilot-on-Web

## Before you start
- The Step 1 home page changes are on `main`, and Step 2 `GitHub Pages Setup` is complete.
- The Step 4 `GH Copilot in VS Code Page` issue links to your open, unmerged PR targeting `main`.
- Copilot Code Review is available for your account and lab repository.

## How to work
1. Open the Step 4 PR. In the sidebar under **Reviewers**, find **Copilot** and select **Request**. This reviews the PR; assigning this exercise issue to Copilot would start Coding Agent instead. See [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=webui).
2. Read the feedback. Check each suggestion against the exercise requirements and apply only changes you agree with on the PR branch. If Copilot reports no findings, note that result and still review the diff yourself.
3. Preview the final page. If you want another Copilot review after fixing findings, re-request it on the PR. Merge only after your own review and any required checks or approvals. By default, Copilot leaves comments, not an approval.

## Acceptance criteria
- [ ] Copilot reviewed the Step 4 PR before it was merged into `main`.
- [ ] You reviewed the final diff and previewed the page before merging.
- [ ] This issue records the PR link and a brief summary of the feedback and how you handled it, or that Copilot reported no findings.

## Completion
After merging, record the PR link and your review summary in this issue. Close the Step 4 issue if it did not close automatically, then close this issue. Pull the merged changes into your local `main` before starting the next page.
