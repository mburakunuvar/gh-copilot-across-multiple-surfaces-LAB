---
name: "Step 4 — Review the Web UI Page with Copilot"
about: "Request Copilot Code Review on the Web UI page pull request before merging"
title: "4- Review the Web UI Page with Copilot"
assigned-agent: "GH-Copilot-Code-Review"
---

## Task
Use GitHub Copilot code review to review the Web UI PR from Step 3 before it reaches `main`. Work on the existing PR; do not open a new one.

## assigned-agent
GH-Copilot-Code-Review

## Before you start
- The Step 1 home page changes are on `main`, and `2- GitHub Pages Setup` is complete.
- The `3- GH Copilot in Web UI Page` issue links to an open PR targeting `main`.
- Copilot Code Review is available for your account and lab repository.

## How to work
1. Open the PR linked from `3- GH Copilot in Web UI Page`. In the sidebar under **Reviewers**, request a review from **Copilot**. Do not assign this issue to Copilot: that would start Coding Agent instead. See [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=webui).
2. Read the feedback. Check each suggestion against the exercise requirements and apply only changes you agree with on the PR branch. If Copilot reports no findings, note that result and still review the diff yourself.
3. Preview the final page. If you want another Copilot review after fixing findings, re-request it on the PR. Merge only after your own review and any required checks or approvals. By default, Copilot leaves comments, not an approval.

## Acceptance criteria
- [ ] Copilot reviewed the Step 3 PR before it was merged into `main`.
- [ ] You reviewed the final diff and previewed the page before merging.
- [ ] This issue records the PR link and a brief summary of the feedback and how you handled it, or that Copilot reported no findings.

## Completion
After merging, record the PR link and your review summary in this issue. Close the `3- GH Copilot in Web UI Page` issue if it did not close automatically, then close this issue. Update local `main` before starting `5- GH Copilot in VS Code Page`.
