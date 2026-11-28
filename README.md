<!-- TEMPLATE_README_START -->
> [!NOTE]
> **This repository is a template.** Click the button below to create your own copy and run the lab yourself.
> The template explanation you're reading now will be **automatically removed** from your new repository.

<a href="https://github.com/mburakunuvar/gh-copilot-across-multiple-surfaces-DEMO-DONT-DELETE/generate">
  <img src="https://img.shields.io/badge/%F0%9F%9A%80-Use%20This%20Template-2ea44f?style=for-the-badge" alt="Use This Template">
</a>

---
<!-- TEMPLATE_README_END -->

# GitHub Copilot Across Multiple Modes

A hands-on lab showcasing **GitHub Copilot across multiple modes** — CLI, Agent Mode (IDE), and Coding Agent (Web UI) — while building and publishing a small website driven by GitHub Issues.

---

## About This Lab

This lab walks through a developer workflow driven by GitHub Issues. Exercises use **Copilot CLI**, **Agent Mode (IDE)**, and **Coding Agent (Web UI)** to work on a single project. GitHub Pages publishes the site from the `main` branch.

By the end of the lab, a small website has been:
- **Built** (a home page and five topic pages using Copilot CLI, Agent Mode, and Coding Agent)
- **Published and verified** on GitHub Pages

### Content Pages

| Page | Topic | Source |
|---|---|---|
| **Home** (`index.html`) | Welcome to GH Copilot — overview with navigation to all child pages | — |
| **GH Copilot in VS Code** (`gh-copilot-vscode.html`) | Copilot agent concepts in VS Code | [How AI works in VS Code](https://code.visualstudio.com/docs/agents/concepts/overview) |
| **GH Copilot in Web UI** (`gh-copilot-web-ui.html`) | Cloud agent and code review in GitHub | [About GitHub Copilot cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent), [About GitHub Copilot code review](https://docs.github.com/en/copilot/concepts/agents/code-review) |
| **GH Copilot CLI** (`gh-copilot-cli.html`) | Using Copilot from terminal workflows | [Using GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview) |
| **GH Copilot SDK** (`gh-copilot-sdk.html`) | Integrating Copilot into apps and services | [github/copilot-sdk](https://github.com/github/copilot-sdk?utm_source=blog-cli-sdk-repo-cta&utm_medium=blog&utm_campaign=cli-sdk-jan-2026) |
| **GH Copilot App** (`gh-copilot-app.html`) | Releases and issues for Copilot app | [github/app](https://github.com/github/app) |

---

## Prerequisites

Before running this lab, make sure you have:

- A copy of this repository on GitHub, with permission to change its Pages settings
- GitHub Copilot access for the repository
- GitHub CLI (`gh`) installed and signed in; check by running `gh auth status`
- GitHub Copilot CLI installed and signed in for the CLI exercises
- VS Code with Copilot Agent Mode
- Access to GitHub.com to use Copilot Coding Agent

First, create the lab issues as described in [Getting Started](#getting-started). Then follow Steps 1–8 below in order.

---

## Getting Started

After creating your repository from this template, the eight lab issues are not created automatically. GitHub does not run the setup workflow when the template repository is first copied.

Create the issues and labels once:

```bash
gh workflow run "Setup Lab Issues" --repo "<owner>/<your-new-repo>"
```

Replace `<owner>/<your-new-repo>` with your GitHub username or organization and the name of your new repository. For example, `octocat/copilot-lab`.

Wait for the workflow to finish, then check that the issues were created:

```bash
gh issue list --repo "<owner>/<your-new-repo>"
```

You can run the same workflow in the browser: open your repository, select **Actions**, choose **Setup Lab Issues**, then select **Run workflow**.

> **Finding an exercise:** GitHub assigns issue numbers when it creates issues. Those numbers may differ from the step numbers in this guide. Find each exercise by its title in the repository's **Issues** tab.

To edit the website files on your computer, clone the repository and open that local folder in VS Code:

```bash
gh repo clone "<owner>/<your-new-repo>"
cd "<your-new-repo>"
```

Replace the placeholders with your GitHub username or organization and repository name. If you already have the repository open in VS Code, use that folder instead.

---

## Lab Scenarios

Work through these steps in order. Each step corresponds to a GitHub issue with the title shown below. Open the issue, follow its task instructions, and use the label to choose the right Copilot mode. For CLI and VS Code tasks, work in the repository folder you cloned above. Review each change before it reaches `main`. If Copilot creates a pull request, review and merge it; otherwise follow the issue's instructions to push the change. Then close the matching issue.

### Step 1 — Publish the site with GitHub Pages
**GitHub issue**: `GitHub Pages Setup` · **Label**: `init-demo`

1. Open your repository on GitHub and select **Settings**.
2. In the left menu, select **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose the `main` branch and the `/(root)` folder, then select **Save**.
5. Wait for the deployment. When GitHub Pages shows the site URL, open it and confirm the home page loads.
6. Add the URL to the `GitHub Pages Setup` issue and close that issue.

Do not put passwords, API keys, or other secrets anywhere in the published repository. GitHub Pages publishes files from the repository root.

If you cannot find Pages settings or GitHub says Pages is unavailable, ask the repository administrator to check whether the repository is eligible.

### Step 2 — Build the home page
**GitHub issue**: `Scaffold and Beautify the Home Page` · **Label**: `copilot-cli`

1. Open the issue and start GitHub Copilot CLI from the repository folder on your computer.
2. Ask Copilot to update `index.html` into an overview of GitHub Copilot across multiple modes. For example: “Complete the Scaffold and Beautify the Home Page issue. Follow its requirements and update the home page.”
3. Check that the page has navigation links to all five topic pages listed in the [Content Pages](#content-pages) table.
4. Review the changes, make sure they are pushed to `main`, and close the issue.

### Step 3 — Build the Web UI page
**GitHub issue**: `GH Copilot in Web UI Page` · **Label**: `coding-agent`

1. Open the issue and use Copilot Coding Agent on GitHub.com to complete it.
2. Ask Copilot to build `gh-copilot-web-ui.html` in the same style as the home page, with links to the cloud agent and code review references in the issue.
3. Review the result and confirm it links back to the home page.
4. Make sure the changes are pushed to `main`, then close the issue.

### Step 4 — Build the VS Code page
**GitHub issue**: `GH Copilot in VS Code Page` · **Label**: `agent-mode`

1. Open the cloned repository folder in VS Code, then open Copilot Chat and select **Agent** mode.
2. Paste the task from the `GH Copilot in VS Code Page` issue into chat and ask Copilot to complete it. The task builds `gh-copilot-vscode.html` in the home page's style and includes a reference link.
3. Review the result and confirm it links back to the home page.
4. Make sure the changes are pushed to `main`, then close the issue.

### Step 5 — Build the CLI page
**GitHub issue**: `GH Copilot CLI Page` · **Label**: `copilot-cli`

1. Open a terminal in the cloned repository folder and start GitHub Copilot CLI.
2. Ask Copilot to complete the `GH Copilot CLI Page` issue by building `gh-copilot-cli.html` in the home page's style and using the official reference linked in the issue.
3. Review the result and confirm it links back to the home page.
4. Make sure the changes are pushed to `main`, then close the issue.

### Step 6 — Build the SDK page
**GitHub issue**: `GH Copilot SDK Page` · **Label**: `copilot-cli`

1. Open a terminal in the cloned repository folder and start GitHub Copilot CLI.
2. Ask Copilot to complete the `GH Copilot SDK Page` issue by building `gh-copilot-sdk.html` in the home page's style and using the SDK reference linked in the issue.
3. Review the result and confirm it links back to the home page.
4. Make sure the changes are pushed to `main`, then close the issue.

### Step 7 — Build the Copilot App page
**GitHub issue**: `GH Copilot App Page` · **Label**: `copilot-cli`

1. Open a terminal in the cloned repository folder and start GitHub Copilot CLI.
2. Ask Copilot to complete the `GH Copilot App Page` issue by building `gh-copilot-app.html` in the home page's style and using the official app reference linked in the issue.
3. Review the result and confirm it links back to the home page.
4. Make sure the changes are pushed to `main`, then close the issue.

### Step 8 — Check the published website
**GitHub issue**: `Verify GitHub Pages` · **Label**: `copilot-cli`

1. Confirm Steps 1–7 are complete and the latest changes are on `main`.
2. Wait for the latest GitHub Pages deployment to finish. If the site has not updated, check **Settings → Pages** and the repository's **Actions** tab.
3. Open the Pages URL. Click each of the five links on the home page and confirm each topic page loads.
4. On every topic page, select **Back to Home** and confirm it returns to the home page.
5. Add the site URL and your verification results to the `Verify GitHub Pages` issue, then close it.

---

## Copilot Modes & Publishing

The steps use three Copilot modes. Use the GitHub issue's title to find the task and its label to identify the suggested mode:

| Copilot mode | Label | Steps |
|---|---|---|
| **Copilot CLI** | `copilot-cli` | 2, 5, 6, 7, 8 |
| **Agent Mode (IDE)** | `agent-mode` | 4 |
| **Coding Agent (Web UI)** | `coding-agent` | 3 |

After Step 1, GitHub Pages publishes the site and updates it when changes are pushed to `main`. Publishing does not wait for an issue to be closed; Step 8 is your final check that the finished site works.

---

## Quick Reference

| Step | GitHub issue title | Label |
|---|---|---|
| 1 | GitHub Pages Setup | `init-demo` |
| 2 | Scaffold and Beautify the Home Page | `copilot-cli` |
| 3 | GH Copilot in Web UI Page | `coding-agent` |
| 4 | GH Copilot in VS Code Page | `agent-mode` |
| 5 | GH Copilot CLI Page | `copilot-cli` |
| 6 | GH Copilot SDK Page | `copilot-cli` |
| 7 | GH Copilot App Page | `copilot-cli` |
| 8 | Verify GitHub Pages | `copilot-cli` |

---

## Repo Contents

| File | Description |
|---|---|
| `README.md` | This file |
| `index.html` | Home page — GitHub Copilot overview with navigation |
| `gh-copilot-vscode.html` | Child page — GH Copilot in VS Code |
| `gh-copilot-web-ui.html` | Child page — GH Copilot in Web UI |
| `gh-copilot-cli.html` | Child page — GH Copilot CLI |
| `gh-copilot-sdk.html` | Child page — GH Copilot SDK |
| `gh-copilot-app.html` | Child page — GH Copilot App |
| `.github/workflows/setup-issues.yml` | Creates issues and labels — trigger manually after using the template (see [Getting Started](#getting-started)) |
| `.github/ISSUE_TEMPLATE/` | Issue templates for the lab exercises |
