> [!IMPORTANT]  **DO NOT FORK OR CLONE THIS TEMPLATE REPOSITORY FOR THE EXERCISE!**
>
> Instead, create your own repository from the template. See
> [how to create a repository from a template](#1-create-your-workshop-repository).


> [!NOTE]
> **AFTER CREATING YOUR REPOSITORY FROM TEMPLATE, WAIT 20–30 SECONDS AND THEN REFRESH YOUR BROWSER**


# GitHub Copilot in Action - Lab Guide

This is a Beginner Level Introduction Lab to experience Github Copilot in multiple surfaces such as 

- [GitHub Copilot on GitHub.com](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github)
- [GitHub Copilot in your IDE](https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-in-your-ide)
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/get-started/cli-quickstart)

Multiple agents from various different surfaces will be orchestraing together in order to complete all of the open issues in your repository. 


**NOTE**
 Some other useful alternatices such as The GitHub Copilot app, Copilot CLI GitHub Mobile are not covered in this lab. For a full list of "Where to use GitHub Copilot" you can refer to [Use Case Table](https://docs.github.com/en/copilot/get-started/where-to-use-github-copilot#where-you-can-use-copilot)



## Agenda: What Will We Build Today?

You'll build and publish a six-page website about GitHub Copilot. Set up your own repository, then complete the nine exercises in order.

| Phase | Activity | Where to work | Outcome |
| :--: | --- | --- | --- |
| Preparation | [Create Your Workshop Repository](#1-create-your-workshop-repository) | GitHub.com | Create your own copy from the template |
| Preparation | [Confirm the Exercise Issues](#3-confirm-the-exercise-issues) | GitHub Actions and Issues | Confirm automatic setup created all nine issues |
| Preparation | [Open the Repository in GitHub Codespaces](#2-open-the-repository-in-github-codespaces) | Codespaces | Open your copy in VS Code |
| Step 1 | [Build the Home Page](#step-1--build-the-home-page) | Copilot in VS Code | Preview the shared style and navigation, then push directly to `main` |
| Step 2 | [Publish the Site with GitHub Pages](#step-2--publish-the-site-with-github-pages) | Copilot in VS Code and GitHub settings | Enable Pages from `main` and verify the live home page without a code change or PR |
| Step 3 | [Build the Web UI Page](#step-3--build-the-web-ui-page) | Copilot Coding Agent on GitHub.com | Assign the issue to Copilot, then review and merge the lab's first PR |
| Step 4 | [Build the VS Code Page](#step-4--build-the-vs-code-page) | Copilot in VS Code | Build the page on a branch and leave its PR open for Step 5 |
| Step 5 | [Review the VS Code Page with Copilot](#step-5--review-the-vs-code-page-with-copilot) | Copilot Code Review on GitHub.com | Request review on the Step 4 PR, evaluate the feedback, and merge |
| Step 6 | [Build the CLI Page](#step-6--build-the-cli-page) | Copilot CLI with `/fleet` | Explain a practical terminal workflow and merge the page PR |
| Step 7 | [Build the SDK Page](#step-7--build-the-sdk-page) | Copilot CLI with `/fleet` | Explain an SDK integration use case and merge the page PR |
| Step 8 | [Build the Copilot App Page](#step-8--build-the-copilot-app-page) | Copilot CLI with `/fleet` | Introduce the app using its official repository and merge the page PR |
| Step 9 | [Check the Published Website](#step-9--check-the-published-website) | Copilot in VS Code and your browser | Check the deployment and verify all six pages and their navigation |


## 1. Create Your Workshop Repository

> [!IMPORTANT] 
> Do not fork or clone this repository. Create a repository 
> from the template so your work is isolated from other students.

1. Select **Use this template**, then **Create a new repository**.

   <p align="center">
      <img src="images/image1-createRepoFromTemplate.png" width="85%" alt="GitHub repository page with the Use this template menu highlighted">
   </p>

2. For **Owner**, select the organization provided by your instructor or use your personal repository. Enter a
   unique repository name, keep the default branch as `main`, and select
   **Create repository**.

   <p align="center">
      <img src="images/image2-createRepo.png" width="70%" alt="GitHub new repository form with the owner, repository name, and Create repository button highlighted">
   </p>


3. Before opening Codespaces, [confirm the nine exercise issues](#3-confirm-the-exercise-issues). The setup workflow runs automatically; there is no manual trigger.


## 2. Open the Repository in GitHub Codespaces

1. On the repository page, select **Code**, open the **Codespaces** tab, and
   select **Create codespace on main**. Keep the default settings.

2. Wait for Visual Studio Code and the development container to finish loading.
   Initial setup may take a few minutes.

3. If Workspace Trust appears, trust the repository and continue.

### Explore the Project

In Copilot Chat, try these prompts without asking Copilot to make changes:

```text
Briefly explain #codebase.
```

# GitHub Copilot Across Multiple Modes

A hands-on lab using **Copilot CLI**, **Agent Mode in VS Code**, and **Coding Agent on GitHub.com** to build and publish a small website.

**Start here:** [Prerequisites](#prerequisites) → [Getting Started](#getting-started) → [Lab Scenarios](#lab-scenarios).


### Content Pages

| Page | Topic | Source |
|---|---|---|
| **Home** (`index.html`) | Explore GitHub Copilot — overview with navigation to all child pages | — |
| **GH Copilot in VS Code** (`gh-copilot-vscode.html`) | Copilot agent concepts in VS Code | [How AI works in VS Code](https://code.visualstudio.com/docs/agents/concepts/overview) |
| **GH Copilot in Web UI** (`gh-copilot-web-ui.html`) | Cloud agent and code review in GitHub | [About GitHub Copilot cloud agent](https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent), [About GitHub Copilot code review](https://docs.github.com/en/copilot/concepts/agents/code-review) |
| **GH Copilot CLI** (`gh-copilot-cli.html`) | Using Copilot from terminal workflows | [Using GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview) |
| **GH Copilot SDK** (`gh-copilot-sdk.html`) | Integrating Copilot into apps and services | [github/copilot-sdk](https://github.com/github/copilot-sdk?utm_source=blog-cli-sdk-repo-cta&utm_medium=blog&utm_campaign=cli-sdk-jan-2026) |
| **GH Copilot App** (`gh-copilot-app.html`) | Releases and issues for Copilot app | [github/app](https://github.com/github/app) |

---

## Prerequisites

Before running this lab, make sure you have:

- A GitHub account and your own copy of this repository, with Issues and Actions enabled
- Administrator access to configure GitHub Pages, and a repository eligible for Pages; a public repository is the simplest choice for this lab
- Git and [GitHub CLI (`gh`)](https://cli.github.com/) installed
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview) installed, with Copilot access for your account
- VS Code with Copilot Chat and Agent mode available
- Copilot Coding Agent enabled for your account and lab repository; organization policies may require an administrator to enable it
- Copilot Code Review available on GitHub.com for your lab repository

Check GitHub CLI authentication with `gh auth status`. If you are not signed in, run `gh auth login`. Sign in to Copilot CLI with `copilot login` and to Copilot in VS Code with the same GitHub account.

Do not put passwords, API keys, or other secrets in the repository. The website will be published.

---

## Getting Started

### 1. Create your lab repository

On the template repository, select **Use this template → Create a new repository**. Choose a name such as `copilot-lab` under your own account. If you already have your own copy, use it instead.

Work in your copy, not in the shared template repository.

### 2. Clone and open your copy

Replace the placeholders below with your GitHub username or organization and repository name, for example `octocat/copilot-lab`:

```bash
gh repo clone "<owner>/<your-new-repo>"
cd "<your-new-repo>"
```

Open this folder in VS Code. Run the remaining terminal commands from this repository folder. If you already cloned your copy, open that folder instead.

### 3. Confirm the Exercise Issues

When you create your own repository from the template, its initial push to `main` triggers **Setup Lab Issues** automatically. No manual workflow run is required. GitHub Actions and Issues must be enabled, and repository policies must permit issue creation.

Open **Actions → Setup Lab Issues** and wait for the run to succeed. Its summary reports how many exercises were created or kept. Check the **Issues** tab, or optionally list the issues from your repository folder:

```bash
gh issue list --state all --limit 100
```

Confirm that all nine titles in the exercise table below are present. Setup also runs after later changes to `main`, including merges. It creates only missing titles, includes closed issues when checking, and does not overwrite existing issue bodies or reopen completed work. After an incomplete setup, the next merge or push to `main` can recover missing exercises.

The setup workflow checks for each current exercise title independently. It creates any missing issues from the templates and leaves existing issues unchanged; use the linked exercise instructions below for current prompts and acceptance criteria.

### 4. Find tasks by title

GitHub assigns issue numbers independently of lab step numbers. Find each exercise by its **title**, not by assuming Step 3 is issue number 3.

Read an issue's task and acceptance criteria before starting. Follow Steps 1–9 in order, using the mode listed below.

---

## Lab Scenarios

Each title links to the current exercise instructions. Find the matching issue in your repository to track your progress.

`assigned-agent` is descriptive task metadata, not a GitHub assignee or an instruction to start an agent automatically. Open the indicated Copilot surface yourself when beginning an exercise.

| Step | GitHub issue title | Where to work | assigned-agent |
|---|---|---|---|
| 1 | [Scaffold and Beautify the Home Page](.github/ISSUE_TEMPLATE/01-home-page.md) | Agent mode in VS Code | `GH-Copilot-in-IDE` |
| 2 | [GitHub Pages Setup](.github/ISSUE_TEMPLATE/02-pages-setup.md) | Agent mode in VS Code and browser | `GH-Copilot-in-IDE` |
| 3 | [GH Copilot in Web UI Page](.github/ISSUE_TEMPLATE/03-gh-copilot-web-ui-page.md) | Coding Agent on GitHub.com | `GH-Copilot-on-Web` |
| 4 | [GH Copilot in VS Code Page](.github/ISSUE_TEMPLATE/04-gh-copilot-vscode-page.md) | Agent mode in VS Code | `GH-Copilot-in-IDE` |
| 5 | [Review the VS Code Page with Copilot](.github/ISSUE_TEMPLATE/05-copilot-code-review.md) | Copilot Code Review on GitHub.com | `GH-Copilot-on-Web` |
| 6 | [GH Copilot CLI Page](.github/ISSUE_TEMPLATE/06-gh-copilot-cli-page.md) | Copilot CLI with `/fleet` | `GH-Copilot-CLI-fleet` |
| 7 | [GH Copilot SDK Page](.github/ISSUE_TEMPLATE/07-gh-copilot-sdk-page.md) | Copilot CLI with `/fleet` | `GH-Copilot-CLI-fleet` |
| 8 | [GH Copilot App Page](.github/ISSUE_TEMPLATE/08-gh-copilot-app-page.md) | Copilot CLI with `/fleet` | `GH-Copilot-CLI-fleet` |
| 9 | [Verify GitHub Pages](.github/ISSUE_TEMPLATE/09-pages-verification.md) | Agent mode in VS Code and browser | `GH-Copilot-in-IDE` |

Use `main` directly for Step 1 after reviewing the changes; Step 2 changes repository settings and needs no code commit. Starting with Step 3, use a separate branch and pull request for each code-page exercise. Copilot creates the Step 3 branch and PR; you create branches and PRs for the later pages you edit locally. **Let Copilot propose the changes; you remain responsible for reviewing and approving them.**

### Step 1 — Build the home page
**GitHub issue**: `Scaffold and Beautify the Home Page` · **assigned-agent**: `GH-Copilot-in-IDE`

1. Run `git status --short`. If you have unfinished changes, review them first. With a clean working tree, switch to local `main` and pull the latest changes:

   ```bash
   git switch main
   git pull --ff-only origin main
   ```

2. Open the repository folder in VS Code, select **Agent** mode in Copilot Chat, and send the issue's **Suggested prompt**.
3. [Review the diff and preview the site locally](#review-and-preview). Check the home page introduction, all five navigation buttons, the **Back to Home** links, and the shared style at a narrow screen width.
4. Confirm you are on `main`. Stage only the exercise files, commit, and push the reviewed changes directly to `main`:

   ```bash
   git add -- index.html gh-copilot-vscode.html gh-copilot-web-ui.html
   git add -- gh-copilot-cli.html gh-copilot-sdk.html gh-copilot-app.html
   git commit -m "Build the home page and style the topic pages"
   git push origin main
   ```

5. Confirm the changes are on GitHub's `main` branch, then close the issue. If a Git command fails, stop and ask your instructor for help; do not force-push.

### Step 2 — Publish the site with GitHub Pages
**GitHub issue**: `GitHub Pages Setup` · **assigned-agent**: `GH-Copilot-in-IDE`

1. Confirm the Step 1 changes are on GitHub's `main` and stay on local `main`. In VS Code, select **Agent** mode in Copilot Chat and send the exercise's **Suggested prompt** to review site readiness and guide setup. This step changes repository settings only; no code commit, branch, or PR is needed.
2. As a repository administrator, open your repository on GitHub and select **Settings**.
3. In the left menu, select **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose the `main` branch and the `/(root)` folder, then select **Save**.
6. Wait for the deployment. When GitHub Pages shows the site URL, open it and confirm the home page loads.
7. Add the URL to the `GitHub Pages Setup` issue and close that issue.

The site is now live. When you merge a PR into `main`, GitHub Pages deploys the updated site; publishing does not wait for an issue to close.

If you cannot find Pages settings or GitHub says Pages is unavailable, ask the repository administrator to check whether the repository is eligible.

### Step 3 — Build the Web UI page
**GitHub issue**: `GH Copilot in Web UI Page` · **assigned-agent**: `GH-Copilot-on-Web`

1. After completing the home page and Pages setup, open the `GH Copilot in Web UI Page` issue on GitHub.com.
2. Under **Assignees**, select **Copilot** to start Coding Agent. Let Copilot create the branch and pull request targeting `main`.
3. [Review and preview](#review-and-preview) Copilot's PR. Confirm `gh-copilot-web-ui.html` explains cloud agent and code review, matches the home page, and includes the official reference and return links.
4. Request corrections if needed. When satisfied, mark the pull request ready for review if it is a draft and merge it after any required checks pass.
5. Close the issue if merging did not close it automatically. Update your local `main` before continuing.

### Step 4 — Build the VS Code page
**GitHub issue**: `GH Copilot in VS Code Page` · **assigned-agent**: `GH-Copilot-in-IDE`

1. Follow [Start an exercise branch](#start-an-exercise-branch) to create `lab/vscode-page` from the updated `main`, including the merged Web UI changes.
2. Open the cloned repository folder in VS Code, open Copilot Chat, and select **Agent** mode.
3. Paste the issue's **Suggested prompt** into chat. Review proposed edits and approve only the permissions needed for the task.
4. Confirm `gh-copilot-vscode.html` explains an editor-based agent workflow, matches the home page, and includes the reference and return links.
5. Preview the changes and [open a pull request](#open-a-pull-request) targeting `main`. Add its link to the issue. Leave **both the PR and the issue open** for Step 5.

### Step 5 — Review the VS Code page with Copilot
**GitHub issue**: `Review the VS Code Page with Copilot` · **assigned-agent**: `GH-Copilot-on-Web`

1. Confirm the Step 1 home page changes are on `main` and Step 2 Pages setup is complete. Open the unmerged Step 4 VS Code page PR on GitHub.com. Do not assign the review exercise issue to Copilot.
2. In the PR sidebar under **Reviewers**, find **Copilot** and select **Request**. See [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=webui).
3. Read the review, decide which suggestions to apply, and make any fixes on the PR branch. Recheck the final diff and preview. Copilot's feedback does not replace your own review.
4. Merge the reviewed PR into `main`. Add the PR link and a short summary of how you handled the feedback to the Step 5 issue, then close both issues if they are still open. Update your local `main` before continuing.

### Step 6 — Build the CLI page
**GitHub issue**: `GH Copilot CLI Page` · **assigned-agent**: `GH-Copilot-CLI-fleet`

1. Follow [Start an exercise branch](#start-an-exercise-branch) to create `lab/cli-page` from the updated `main`, then start Copilot CLI from the repository folder:

   ```bash
   copilot --name copilot-lab
   ```

2. Send the exercise's **Suggested prompt**, including its `/fleet` prefix. The target is `gh-copilot-cli.html`. Let source research and content planning run independently, with one agent responsible for final page edits.
3. Confirm the page explains a practical terminal workflow and includes the official reference and return links.
4. Preview the changes, then [open and merge a pull request](#open-a-pull-request). Close the issue after merging.

### Step 7 — Build the SDK page
**GitHub issue**: `GH Copilot SDK Page` · **assigned-agent**: `GH-Copilot-CLI-fleet`

1. Follow [Start an exercise branch](#start-an-exercise-branch) to create `lab/sdk-page` from the updated `main`, then start Copilot CLI from the repository folder.
2. Send the exercise's **Suggested prompt**, including its `/fleet` prefix. The target is `gh-copilot-sdk.html`; no SDK installation is required. Keep concurrent subtasks independent and final page edits with one agent.
3. Confirm the page explains the SDK's purpose and an integration use case grounded in the official repository.
4. Preview the changes, then [open and merge a pull request](#open-a-pull-request). Close the issue after merging.

### Step 8 — Build the Copilot App page
**GitHub issue**: `GH Copilot App Page` · **assigned-agent**: `GH-Copilot-CLI-fleet`

1. Follow [Start an exercise branch](#start-an-exercise-branch) to create `lab/app-page` from the updated `main`, then start Copilot CLI from the repository folder.
2. Send the exercise's **Suggested prompt**, including its `/fleet` prefix. The target is `gh-copilot-app.html`; no App installation is required. Keep concurrent subtasks independent and final page edits with one agent.
3. Confirm the page summarizes the app using its official repository and does not invent unsupported features.
4. Preview the changes, then [open and merge a pull request](#open-a-pull-request). Close the issue after merging.

### Step 9 — Check the published website
**GitHub issue**: `Verify GitHub Pages` · **assigned-agent**: `GH-Copilot-in-IDE`

1. Open your repository folder in VS Code and send the verification exercise's **Suggested prompt** in Copilot Chat's **Agent** mode to check that Steps 1–8 are complete and the latest changes are on `main`.
2. Wait for the latest GitHub Pages deployment to finish. If the site has not updated, check **Settings → Pages** and the repository's **Actions** tab.
3. Open the deployed Pages URL, not a local file. Click each of the five links on the home page and confirm each topic page loads.
4. On every topic page, select **Back to Home** and confirm it returns to the home page.
5. Check the pages at a narrow browser width and navigate the links with the keyboard.
6. Add the site URL, the deployment result, and your navigation results to the `Verify GitHub Pages` issue. Close it when all acceptance criteria pass.

---

## Completing a page exercise

### Start an exercise branch

Use these commands for Steps 4 and 6–8. In Step 3, Coding Agent creates the branch and PR. Run `git status --short`. If you have unfinished changes from a previous exercise, finish that exercise first; do not discard your work. With a clean working tree, update `main` and create the branch named in the current exercise. This example uses the Step 4 branch:

```bash
git switch main
git pull --ff-only origin main
git switch -c lab/vscode-page
```

Stop if any command fails.

### Review and preview

Review the changes in VS Code's Source Control view or with `git diff`. For a pull request, review its **Files changed** tab and check out its branch locally, for example with `gh pr checkout <pr-number>`, to preview it.

Open `index.html` from your repository folder in a browser. These are static HTML pages, so no build or local server is required. Check the issue's acceptance criteria, all affected navigation links, readability at a narrow width, and keyboard navigation.

Use relative links such as `gh-copilot-cli.html` and `index.html`. Leading-slash links such as `/index.html` can point outside a GitHub Pages project site.

### Open a pull request

1. Run `git branch --show-current` and confirm you are on the current exercise branch, **not `main`**. Stage only the files changed for this exercise, commit them, and push that branch by name. This example shows the Step 4 file and branch; use the matching file and branch for your exercise:

   ```bash
   git add -- gh-copilot-vscode.html
   git commit -m "Build the VS Code page"
   git push -u origin lab/vscode-page
   ```

2. On GitHub.com, select **Compare & pull request**, or go to **Pull requests → New pull request**. Set **base** to `main` and **compare** to your exercise branch. Link the matching issue in the PR description (for example, `Closes #<issue-number>` with its actual GitHub number).
3. Review **Files changed**. **For Step 4, leave the PR open for Step 5.** For other page exercises, merge after your review and any required checks pass.
4. After merging, close the matching issue if it did not close automatically. Run `git switch main` and `git pull --ff-only origin main` before starting the next branch.

If Git reports a conflict or rejects a push, stop and resolve it with your instructor; do not force-push.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| Setup fails or some exercise titles are missing | Check **Actions → Setup Lab Issues** and inspect the logs. Confirm that Issues and Actions are enabled and repository policies permit issue creation. Ask your instructor to help resolve policy failures. After the cause is fixed, the next push to `main` automatically retries setup; existing exercises are kept. |
| Copilot or Agent mode is unavailable | Confirm you are signed in with an account that has Copilot access. Ask your instructor or administrator to check organization policies and Coding Agent availability. |
| Copilot is missing under **Reviewers** | Open the Step 4 pull request, not the issue. Confirm Copilot Code Review is available for your account and repository. Ask your instructor or administrator to check access before merging. |
| Pages settings are missing or publishing is unavailable | Ask the repository administrator to check your permissions and repository eligibility. |
| The live site has not updated | Confirm changes are on `main` and the latest Pages deployment succeeded. Wait for it to finish, then refresh the deployed URL. |
| A page link returns 404 | Check the filename, capitalization, and relative path. Confirm the target file is on `main`. |
| Git reports conflicts or rejects a push | Stop before pushing and ask your instructor to help resolve the divergence. Do not discard changes or force-push. |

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
| `.github/workflows/setup-issues.yml` | Automatically creates missing exercise issues with assigned-agent metadata on pushes to `main` in student copies |
| `.github/ISSUE_TEMPLATE/` | Canonical exercise titles, assigned-agent metadata, task bodies, and acceptance criteria used by the setup workflow |

To change an exercise, edit its issue template. Keep `title` and `assigned-agent` double-quoted in the frontmatter, and keep the assigned-agent value in the issue body consistent with that metadata. Setup reads those files instead of maintaining a second copy of the instructions in the workflow. Existing GitHub issue bodies are intentionally left unchanged.
