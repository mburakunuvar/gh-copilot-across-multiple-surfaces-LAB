> [!IMPORTANT] 
> **DO NOT FORK OR CLONE THIS TEMPLATE REPOSITORY FOR THE EXERCISE!**
>
> Instead, create your own repository from the template. See
> [how to create a repository from a template](#1-create-your-workshop-repository).
>
> **AFTER CREATING YOUR REPOSITORY FROM TEMPLATE, WAIT 20–30 SECONDS AND THEN REFRESH YOUR BROWSER**


# GitHub Copilot in Action

This is a Beginner Level Introduction Lab to experience Github Copilot in multiple surfaces such as 

- [GitHub Copilot on GitHub.com](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github)
- [GitHub Copilot in your IDE](https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-in-your-ide)
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/get-started/cli-quickstart)

Multiple agents from various different surfaces will be orchestraing together in order to complete all of the open issues in your repository. 


**NOTE:**
 Some other useful alternatices such as The GitHub Copilot app, Copilot CLI GitHub Mobile are not covered in this lab. For a full list of "Where to use GitHub Copilot" you can refer to [Use Case Table](https://docs.github.com/en/copilot/get-started/where-to-use-github-copilot#where-you-can-use-copilot)



## Agenda: What Will We Build Today?

You'll build and publish a six-page website about GitHub Copilot. Set up your own repository, then complete the ten exercises in order.

| Phase | Activity | Where to work | Outcome |
| :--: | --- | --- | --- |
| Preparation | [Create Your Workshop Repository](#1-create-your-workshop-repository) | GitHub.com | Create your own repo from the template |
| Preparation | [Open the Repository in GitHub Codespaces](#2-open-the-repository-in-github-codespaces) | Codespaces | Create your cloud‑based development environment |
| Step 1 | [Build the Home Page](#step-1--build-the-home-page) | Copilot in VS Code | Review the shared style and navigation on local `main` |
| Step 2 | [Publish the Site with GitHub Pages](#step-2--publish-the-site-with-github-pages) | GitHub settings and Copilot in VS Code | Enable Pages, then push and verify the site with `deploy2pages` |
| Step 3 | [Build the Web UI Page](#step-3--build-the-web-ui-page) | Copilot Coding Agent on GitHub.com | Have Coding Agent open the lab's first PR and leave it open for review |
| Step 4 | [Review the Web UI Page with Copilot](#step-4--review-the-web-ui-page-with-copilot) | GitHub Copilot code review | Review the Step 3 PR, evaluate the feedback, and merge |
| Step 5 | [Build the VS Code Page](#step-5--build-the-vs-code-page) | Copilot in VS Code | Build and merge the VS Code page on its own PR |
| Step 6 | [Build the CLI Page](#step-6--build-the-cli-page) | Copilot CLI | Explain a practical terminal workflow and merge the page PR |
| Step 7 | [Build the SDK Page](#step-7--build-the-sdk-page) | Copilot CLI with `/fleet` | Explain an SDK integration use case and merge the page PR |
| Step 8 | [Build the Copilot App Page](#step-8--build-the-copilot-app-page) | Copilot CLI with `/fleet` | Introduce the app using its official repository and merge the page PR |
| Step 9 | [Build the Code Review Page](#step-9--build-the-code-review-page) | Copilot CLI with `/fleet` | Add a page about Copilot code review and link it from the home page |
| Step 10 | [Check the Published Website](#step-10--check-the-published-website) | Copilot in VS Code and your browser | Verify all seven deployed pages and their navigation |

The current lab has ten exercises. You publish the six-page starter in Step 2 and add a seventh page in Step 9.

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


3. Before opening Codespaces, open the repository's **Issues** tab and confirm that all ten exercise titles listed below are present.


When you create your own repository from the template, its initial push to `main` triggers **Setup Lab Issues** automatically. If issues are missing, check the workflow logs under **Actions → Setup Lab Issues**.


## 2. Open the Repository in GitHub Codespaces


1. On the repository page, select **Code**, open the **Codespaces** tab, and
   select **Create codespace on main**. Keep the default settings.

   <p align="center">
      <img src="images/image3-codeSpaces.png" width="45%" alt="Create codespace on main from the repository Code menu">
   </p>

2. Wait for Visual Studio Code and the development container to finish loading.
   Initial setup may take a few minutes.

3. If Workspace Trust appears, trust the repository and continue. [GitHub Codespaces](https://github.com/features/codespaces) provide a fully configured, cloud‑based development environment that eliminates the need for local setup.



### Explore the Project

In Copilot Chat, try these prompts without asking Copilot to make changes:

```text
Briefly explain #codebase.
```

```text
list open issues in this repo
```
---

## Lab Steps


| Step | GitHub issue title | Where to work | assigned-agent |
|---|---|---|---|
| 1 | [Scaffold and Beautify the Home Page](.github/ISSUE_TEMPLATE/01-home-page.md) | Agent mode in VS Code | `GH-Copilot-in-IDE` |
| 2 | [GitHub Pages Setup](.github/ISSUE_TEMPLATE/02-pages-setup.md) | GitHub settings and Agent mode in VS Code | `GH-Copilot-in-IDE` |
| 3 | [GH Copilot in Web UI Page](.github/ISSUE_TEMPLATE/03-gh-copilot-web-ui-page.md) | Coding Agent on GitHub.com | `GH-Copilot-on-Web` |
| 4 | [Review the Web UI Page with Copilot](.github/ISSUE_TEMPLATE/04-copilot-code-review.md) | GitHub Copilot code review | `GH-Copilot-Code-Review` |
| 5 | [GH Copilot in VS Code Page](.github/ISSUE_TEMPLATE/05-gh-copilot-vscode-page.md) | Agent mode in VS Code | `GH-Copilot-in-IDE` |
| 6 | [GH Copilot CLI Page](.github/ISSUE_TEMPLATE/06-gh-copilot-cli-page.md) | Copilot CLI | `GH-Copilot-CLI` |
| 7 | [GH Copilot SDK Page](.github/ISSUE_TEMPLATE/07-gh-copilot-sdk-page.md) | Copilot CLI with `/fleet` | `GH-Copilot-CLI-fleet` |
| 8 | [GH Copilot App Page](.github/ISSUE_TEMPLATE/08-gh-copilot-app-page.md) | Copilot CLI with `/fleet` | `GH-Copilot-CLI-fleet` |
| 9 | [GH Copilot Code Review Page](.github/ISSUE_TEMPLATE/09-gh-copilot-code-review-page.md) | Copilot CLI with `/fleet` | `GH-Copilot-CLI-fleet` |
| 10 | [Verify GitHub Pages](.github/ISSUE_TEMPLATE/10-pages-verification.md) | Agent mode in VS Code and browser | `GH-Copilot-in-IDE` |


### Step 1 — Build the home page


   <p align="center">
      <img src="images/image4-Issue1.png" width="45%" alt="Create codespace on main from the repository Code menu">
   </p>



In Copilot Chat Window

1. Select Copilot Fusion as the model

**Note:** [Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) is an intelligent runtime model router and orchestrator. It chooses models and execution patterns for your task, then returns a single response

2. Select Allow All for the permission 

**Note:** This is the [highest level of permissions](https://code.visualstudio.com/docs/agents/run/approvals) where you trust the workspace and want to skip ordinary tool confirmations, including for destructive actions. It's not a best practice for real life use cases but we'll use it for the sake of simplicity in our labs. 


3. and then type : 

```text
fix issue 1
```

It will take 2-3 minutes for Agent mode in VS Code to scaffold your home page. Walk through other available models, agent modes, and permissions while waiting. Review the generated site, then proceed to Step 2.


### Step 2 — Publish the site with GitHub Pages

1. In your GitHub repository, open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, and click **Save**. This can trigger a deployment of the current remote `main`. If you cannot change the settings, ask your instructor or repository administrator.

   <p align="center">
      <img src="images/image5-Issue2EnablePages.png" width="60%" alt="GitHub Pages settings showing Deploy from a branch, main, the repository root, and Save">
   </p>

2. In Copilot Chat, run:

   ```text
   /deploy2pages
   ```

   The skill pushes the reviewed site to `main` and verifies the deployment. It gives you the live URL and closes **GitHub Pages Setup** with a comment containing the verified URL and commit. If verification fails, it leaves the issue open.


### Step 3 — Build the Web UI page
**GitHub issue**: `GH Copilot in Web UI Page` · **assigned-agent**: `GH-Copilot-on-Web`

1. After completing the home page and Pages setup, open the `GH Copilot in Web UI Page` issue on GitHub.com.
2. Under **Assignees**, select **Copilot** to start Coding Agent. Let Copilot create the branch and pull request targeting `main`.
3. [Review and preview](#review-and-preview) Copilot's PR. Confirm `gh-copilot-web-ui.html` explains cloud agent and code review, matches the home page, and includes the official reference and return links.
4. Request corrections if needed. Link the PR in the issue, mark it ready for review if it is a draft, and leave **both the PR and the issue open** for Step 4.

### Step 4 — Review the Web UI page with Copilot
**GitHub issue**: `Review the Web UI Page with Copilot` · **assigned-agent**: `GH-Copilot-Code-Review`

1. Open the unmerged Step 3 Web UI PR on GitHub.com. Do not assign the review issue to Copilot or open a second PR.
2. In the PR sidebar under **Reviewers**, request a review from **Copilot**. See [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=webui).
3. Read the review, decide which suggestions to apply, and make any fixes on the PR branch. Recheck the diff and preview the page. Copilot's feedback does not replace your own review.
4. Once required checks and approvals pass, merge the PR into `main`. Add the PR link and a short review summary to the Step 4 issue, then close both issues if they are still open. Update local `main` before continuing.

### Step 5 — Build the VS Code page
**GitHub issue**: `GH Copilot in VS Code Page` · **assigned-agent**: `GH-Copilot-in-IDE`

1. Follow [Start an exercise branch](#start-an-exercise-branch) to create `lab/vscode-page` from the updated `main`, including the merged Web UI changes.
2. Open the cloned repository folder in VS Code, open Copilot Chat, and select **Agent** mode.
3. Paste the issue's **Suggested prompt** into chat. Review proposed edits and approve only the permissions needed for the task.
4. Confirm `gh-copilot-vscode.html` explains an editor-based agent workflow, matches the home page, and includes the reference and return links.
5. Preview the changes, then [open and merge a pull request](#open-a-pull-request). Close the issue after merging.

### Step 6 — Build the CLI page
**GitHub issue**: `GH Copilot CLI Page` · **assigned-agent**: `GH-Copilot-CLI`

1. Follow [Start an exercise branch](#start-an-exercise-branch) to create `lab/cli-page` from the updated `main`, then start Copilot CLI from the repository folder:

   ```bash
   copilot
   ```

2. Send the exercise's **Suggested prompt** directly, without `/fleet`. The target is `gh-copilot-cli.html`.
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

### Step 9 — Build the Code Review page
**GitHub issue**: `GH Copilot Code Review Page` · **assigned-agent**: `GH-Copilot-CLI-fleet`

1. Follow [Start an exercise branch](#start-an-exercise-branch) to create `lab/code-review-page` from the updated `main`, then start Copilot CLI.
2. Send the exercise's **Suggested prompt** with `/fleet`. Use the [official GitHub Copilot code review overview](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review) as the source, with one agent responsible for final edits.
3. Preview `gh-copilot-code-review.html` and confirm the new link from `index.html` and the **Back to Home** link both work.
4. [Open and merge a pull request](#open-a-pull-request) for the two files. Close the issue after merging.

### Step 10 — Check the published website
**GitHub issue**: `Verify GitHub Pages` · **assigned-agent**: `GH-Copilot-in-IDE`

1. Open your repository folder in VS Code and send the verification exercise's **Suggested prompt** in Copilot Chat's **Agent** mode to check that Steps 1–9 are complete and the latest changes are on `main`.
2. Wait for the latest GitHub Pages deployment to finish. If the site has not updated, check **Settings → Pages** and the repository's **Actions** tab.
3. Open the deployed Pages URL, not a local file. Open all six topic links on the home page, including **GH Copilot Code Review**.
4. On every topic page, select **Back to Home** and confirm it returns to the home page.
5. Check the pages at a narrow browser width and navigate the links with the keyboard.
6. Add the site URL, the deployment result, and your navigation results to the `Verify GitHub Pages` issue. Close it when all acceptance criteria pass.

---

## Completing a page exercise

### Start an exercise branch

Use these commands for Steps 5–9. Coding Agent creates the Step 3 branch and PR; Step 4 reviews that same PR. Run `git status --short`. If you have unfinished changes from a previous exercise, finish that exercise first; do not discard your work. With a clean working tree, update `main` and create the branch named in the current exercise. This example uses the Step 5 branch:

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

1. Run `git branch --show-current` and confirm you are on the current exercise branch, **not `main`**. Stage only the files changed for this exercise, commit them, and push that branch by name. This example shows the Step 5 file and branch; use the matching files and branch for your exercise:

   ```bash
   git add -- gh-copilot-vscode.html
   git commit -m "Build the VS Code page"
   git push -u origin lab/vscode-page
   ```

2. On GitHub.com, select **Compare & pull request**, or go to **Pull requests → New pull request**. Set **base** to `main` and **compare** to your exercise branch. Link the matching issue in the PR description (for example, `Closes #<issue-number>` with its actual GitHub number).
3. Review **Files changed** and merge after your review and any required checks pass. The Web UI PR from Step 3 is handled separately in Step 4.
4. After merging, close the matching issue if it did not close automatically. Run `git switch main` and `git pull --ff-only origin main` before starting the next branch.

If Git reports a conflict or rejects a push, stop and resolve it with your instructor; do not force-push.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| Setup fails or some exercise titles are missing | Check **Actions → Setup Lab Issues** and inspect the logs. Confirm that Issues and Actions are enabled and repository policies permit issue creation. Ask your instructor to help resolve policy failures. After the cause is fixed, the next push to `main` automatically retries setup; existing exercises are kept. |
| Copilot or Agent mode is unavailable | Confirm you are signed in with an account that has Copilot access. Ask your instructor or administrator to check organization policies and Coding Agent availability. |
| Copilot is missing under **Reviewers** | Open the Step 3 Web UI pull request, not the Step 4 issue. Confirm GitHub Copilot code review is available for your account and repository. Ask your instructor or administrator to check access before merging. |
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
| `gh-copilot-code-review.html` | Child page — added in Step 9 |
| `.github/workflows/setup-issues.yml` | Automatically creates missing exercise issues with assigned-agent metadata on pushes to `main` in student copies |
| `.github/ISSUE_TEMPLATE/` | Canonical exercise titles, assigned-agent metadata, task bodies, and acceptance criteria used by the setup workflow |

To change an exercise, edit its issue template. Keep `title` and `assigned-agent` double-quoted in the frontmatter, and keep the assigned-agent value in the issue body consistent with that metadata. Setup reads those files instead of maintaining a second copy of the instructions in the workflow. Existing GitHub issue bodies are intentionally left unchanged.
