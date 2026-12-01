> [!IMPORTANT] 
> **DO NOT FORK OR CLONE THIS TEMPLATE REPOSITORY FOR THE EXERCISE!**
>
> Instead, create your own repository from the template. See
> [how to create a repository from a template](#preps-01-use-this-template-to-create-your-workshop-repository).
>
> **AFTER CREATING YOUR REPOSITORY FROM TEMPLATE, WAIT 20–30 SECONDS AND THEN REFRESH YOUR BROWSER**


# GitHub Copilot in Action

This is a Beginner Level Introduction Lab to experience Github Copilot in multiple surfaces such as 

- [GitHub Copilot on GitHub.com](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github)
- [GitHub Copilot in your IDE](https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-in-your-ide)
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/get-started/cli-quickstart)

Multiple agents from various different surfaces will be orchestrating together in order to complete all of the open issues in your repository. 


**NOTE:**
 Some other useful alternatives such as The GitHub Copilot app, Copilot CLI GitHub Mobile are not covered in this lab. For a full list of "Where to use GitHub Copilot" you can refer to [Use Case Table](https://docs.github.com/en/copilot/get-started/where-to-use-github-copilot#where-you-can-use-copilot)



## Agenda:

You'll build and publish a seven-page website about GitHub Copilot. Set up your own repository, then complete the ten exercises in order.

| Phase | Activity | Where to work | Outcome |
| :--: | --- | --- | --- |
| Preparation | [Preps 0.1. Use This template to Create Your Workshop Repository](#preps-01-use-this-template-to-create-your-workshop-repository) | GitHub.com | Create your own repo from the template |
| Preparation | [Preps 0.2. Open the Repository in GitHub Codespaces](#preps-02-open-the-repository-in-github-codespaces) | Codespaces | Create your cloud‑based development environment |
| Step 1 | [Build the home page](#step-1--build-the-home-page) | Copilot in VS Code | Review the shared style and navigation on local `main` |
| Step 2 | [Publish the site with GitHub Pages](#step-2--publish-the-site-with-github-pages) | GitHub settings and Copilot in VS Code | Enable Pages, then push and verify the site with `deploy2pages` |
| Step 3 | [Build the Web UI page](#step-3--build-the-web-ui-page) | Coding agent on GitHub.com | Have Claude open the lab's first PR and leave it open for Copilot review in Step 4 |
| Step 4 | [Review the Web UI page with Copilot](#step-4--review-the-web-ui-page-with-copilot) | GitHub Copilot code review | Review the Step 3 PR, evaluate the feedback, and merge |
| Step 5 | [Build the VS Code page](#step-5--build-the-vs-code-page) | Copilot in VS Code | Build and merge the VS Code page on its own PR |
| Step 6 | [Build the CLI page](#step-6--build-the-cli-page) | Copilot CLI | Explain a practical terminal workflow and merge the page PR |
| Steps 7–9 | [Build the SDK, Copilot App, and Code Review pages](#steps-7-8-and-9--build-the-sdk-copilot-app-and-code-review-pages) | Copilot CLI with `/fleet` | Build all three pages together, link them from the home page, and merge one PR |
| Step 10 | [Check the published website](#step-10--check-the-published-website) | Copilot in VS Code and your browser | Verify all seven deployed pages and their navigation |


## Preps 0.1. Use This template to Create Your Workshop Repository

> [!IMPORTANT] 
> Do not fork or clone this repository. Create a repository 
> from the template so your work is isolated from other students.

1. Select **Use this template**, then **Create a new repository**.

   <p align="center">
      <img src="images/image1-createRepoFromTemplate.png" width="85%" alt="GitHub repository page with the Use this template menu highlighted">
   </p>

2. For **Owner**, select the organization provided by your instructor or use your personal repository. Enter a
   unique repository name, keep the default branch as `main`, choose `public` for visibility and
   **Create repository**.

   <p align="center">
      <img src="images/image2-createRepo.png" width="70%" alt="GitHub new repository form with the owner, repository name, and Create repository button highlighted">
   </p>


3. Before proceeding with next step **WAIT 20–30 SECONDS AND THEN REFRESH YOUR BROWSE**. Open the repository's **Issues** tab and confirm that all ten exercise titles are listed.

> When you create your own repository from the template, its initial push to `main` triggers **Setup Lab Issues** automatically. If issues are missing, check the workflow logs under **Actions → Setup Lab Issues**.


## Preps 0.2. Open the Repository in GitHub Codespaces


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

###  Created Issues and the List of Agents that will be assigned 

| Step | GitHub issue title | Where to work | assigned-agent |
|---|---|---|---|
| 1 | [1- Scaffold and Beautify the Home Page](.github/ISSUE_TEMPLATE/01-home-page.md) | Agent mode in VS Code | `GH-Copilot-in-IDE` |
| 2 | [2- GitHub Pages Setup](.github/ISSUE_TEMPLATE/02-pages-setup.md) | GitHub settings and Agent mode in VS Code | `GH-Copilot-in-IDE` |
| 3 | [3- GH Copilot in Web UI Page](.github/ISSUE_TEMPLATE/03-gh-copilot-web-ui-page.md) | Coding Agent on GitHub.com | `GH-Copilot-on-Web` |
| 4 | [4- Review the Web UI Page with Copilot](.github/ISSUE_TEMPLATE/04-copilot-code-review.md) | GitHub Copilot code review | `GH-Copilot-Code-Review` |
| 5 | [5- GH Copilot in VS Code Page](.github/ISSUE_TEMPLATE/05-gh-copilot-vscode-page.md) | Agent mode in VS Code | `GH-Copilot-in-IDE` |
| 6 | [6- GH Copilot CLI Page](.github/ISSUE_TEMPLATE/06-gh-copilot-cli-page.md) | Copilot CLI | `GH-Copilot-CLI` |
| 7 | [7- GH Copilot SDK Page](.github/ISSUE_TEMPLATE/07-gh-copilot-sdk-page.md) | Copilot CLI with `/fleet` | `GH-Copilot-CLI-fleet` |
| 8 | [8- GH Copilot App Page](.github/ISSUE_TEMPLATE/08-gh-copilot-app-page.md) | Copilot CLI with `/fleet` | `GH-Copilot-CLI-fleet` |
| 9 | [9- GH Copilot Code Review Page](.github/ISSUE_TEMPLATE/09-gh-copilot-code-review-page.md) | Copilot CLI with `/fleet` | `GH-Copilot-CLI-fleet` |
| 10 | [10- Verify GitHub Pages](.github/ISSUE_TEMPLATE/10-pages-verification.md) | Agent mode in VS Code and browser | `GH-Copilot-in-IDE` |




### Step 1 — Build the home page


   <p align="center">
      <img src="images/image4-Issue1.png" width="45%" alt="Create codespace on main from the repository Code menu">
   </p>



In Copilot Chat Window

1. Select `Copilot Fusion` as the model

**Note:** [Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) is an intelligent runtime model router and orchestrator. It chooses models and execution patterns for your task, then returns a single response. For a full list of supported models and suggested use cases refer to [https://docs.github.com/en/copilot/reference/ai-models/model-comparison#recommended-models-by-task](https://docs.github.com/en/copilot/reference/ai-models/model-comparison#recommended-models-by-task)

2. Select `Allow All` for the permission 

**Note:** This is the [most privileged level of permissions](https://code.visualstudio.com/docs/agents/run/approvals) where you trust the workspace and want to skip ordinary tool confirmations, including for destructive actions. It's not a best practice for real life use cases but we'll use it for the sake of simplicity in our labs. 


3. and then type : 

```text
fix issue 1
```

It will take 2-3 minutes for Agent mode in VS Code to scaffold your home page. Walk through other available models, agent modes, and permissions while waiting. Review the generated site, then proceed to Step 2.


---

<p align="center">
   <img src="https://octodex.github.com/images/Professortocat_v2.png" height="100" alt="Professortocat celebrating your progress" />
</p>
<p align="center">
   <strong>🎉 Nice work — step complete! 🎉</strong><br />
   Ready for the next step? Keep going below! 👇
</p>

---



### Step 2 — Publish the site with GitHub Pages

1. In your GitHub repository, open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/(root)`, and click **Save**. This can trigger a deployment of the current remote `main`. If you cannot change the settings, ask your instructor or repository administrator.

   <p align="center">
      <img src="images/image5-Issue2EnablePages.png" width="60%" alt="GitHub Pages settings showing Deploy from a branch, main, the repository root, and Save">
   </p>

2. In Copilot Chat, run:

   ```text
   /deploy2pages
   ```

   The skill pushes the reviewed site to `main` and verifies the deployment. It gives you the live URL and closes **2- GitHub Pages Setup** with a comment containing the verified URL and commit. If verification fails, it leaves the issue open.

**Reminder** : [Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills) are folders of instructions, scripts, and resources that AI agents can load when relevant to perform specialized tasks. Below is a list of other building blocks for Agent customizations

| If you want to | Start with |
| --- | --- |
| Adopt an existing workflow or packaged setup | [Browse customization marketplaces](https://code.visualstudio.com/docs/agent-customization/overview#_discover-and-install-existing-customizations-preview) for skills, plugins, and integrations |
| Stop repeating project commands and conventions | [Create or refine project instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions) |
| Reuse a multi-step process specific to your team | [Create or adapt an agent skill](https://code.visualstudio.com/docs/agent-customization/agent-skills#_create-a-skill) |
| Give a recurring role focused guidance and tools | [Create a custom agent](https://code.visualstudio.com/docs/agent-customization/custom-agents) |
| Connect an external service | [Use a Copilot connector](https://code.visualstudio.com/docs/agent-customization/overview#_copilot-connectors) or [add an MCP server](https://code.visualstudio.com/docs/agent-customization/mcp-servers) |
| Run an action at a specific event in the agent workflow | [Configure a hook](https://code.visualstudio.com/docs/agent-customization/hooks) |



---

<p align="center">
   <img src="https://octodex.github.com/images/Professortocat_v2.png" height="100" alt="Professortocat celebrating your progress" />
</p>
<p align="center">
   <strong>🎉 Nice work — step complete! 🎉</strong><br />
   Ready for the next step? Keep going below! 👇
</p>

---

### Step 3 — Build the Web UI page

   <p align="center">
      <img src="images/image6-Issue3AssignToClaude.png" width="60%" alt="GitHub Pages settings showing Deploy from a branch, main, the repository root, and Save">
   </p>


   <p align="center">
      <img src="images/image6-Issue3SelectHaiku.png" width="60%" alt="GitHub Pages settings showing Deploy from a branch, main, the repository root, and Save">
   </p>  

1. After completing issues `1- Scaffold and Beautify the Home Page` and `2- GitHub Pages Setup`, open the `3- GH Copilot in Web UI Page` issue on GitHub.com.

2. Under **Assignees**, select **Claude** to start Coding Agent abd Haiku 5.5 as the model. Then let Copilot create the branch and pull request targeting `main`.


**Note** On the GitHub website [GitHub Copilot](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/copilot-surfaces/copilot-on-github) can answer questions about your repositories, plan and make changes, review pull requests, and automate repository tasks. You can use [third-party coding agents](https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents) alongside Copilot to work asynchronously on your development tasks on GitHub. 





---

<p align="center">
   <img src="https://octodex.github.com/images/Professortocat_v2.png" height="100" alt="Professortocat celebrating your progress" />
</p>
<p align="center">
   <strong>🎉 Nice work — step complete! 🎉</strong><br />
   Ready for the next step? Keep going below! 👇
</p>

---

### Step 4 — Review the Web UI page with Copilot
**GitHub issue**: `4- Review the Web UI Page with Copilot` · **assigned-agent**: `GH-Copilot-Code-Review`


   <p align="center">
      <img src="images/image7-Issue4.png" width="60%" alt="GitHub Pages settings showing Deploy from a branch, main, the repository root, and Save">
   </p>



1. Open the unmerged Step 3 Web UI PR on your repository.


2. In the PR sidebar under **Reviewers**, request a review from **Copilot**. We're going to use [Using GitHub Copilot code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review?tool=webui) to review the code generated in previous step. 

3. Read the review, decide which suggestions to apply, and make any fixes on the PR branch. Recheck the diff and preview the page. Copilot's feedback does not replace your own review. 

4. Once required checks and approvals pass, first click `Ready For Review` and then merge the PR into `main`. Add the PR link and a short review summary to the Step 4 issue, then close both issues if they are still open. 



### DON'T FORGET TO FETCH BEFORE NEXT STEP

In Step 3 and Step 4 we've used Cloud Agents that've made all the changes in our remote repository. Before proceeding with next step, ensure you've merged the Pull Request in your remote repository and closed issue 4. And then update and sync  your local repos `main` branch with remote :

```bash
$ git pull --ff-only origin main
``` 



---

<p align="center">
   <img src="https://octodex.github.com/images/Professortocat_v2.png" height="100" alt="Professortocat celebrating your progress" />
</p>
<p align="center">
   <strong>🎉 Nice work — step complete! 🎉</strong><br />
   Ready for the next step? Keep going below! 👇
</p>

---

### Step 5 — Build the VS Code page

For this issue we'll use the Agent Mode in VS Code. This time select [MAI Code 2 Flash](https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/) as the model and then type In Copilot Chat Window: 


```
list open issues
```

```
explain issue 5
```

```
fix issue5
```

Once the agent completes creating the `gh-copilot-vscode.html`, review the file and then type

```
commit, push to remote and close the issue
```

---

<p align="center">
   <img src="https://octodex.github.com/images/Professortocat_v2.png" height="100" alt="Professortocat celebrating your progress" />
</p>
<p align="center">
   <strong>🎉 Nice work — step complete! 🎉</strong><br />
   Ready for the next step? Keep going below! 👇
</p>

---

### Step 6 — Build the CLI page

For this issue we'll use GH Copilot CLI. In your terminal type below and then select `Yes` to trust files in the folder.

```bash
$ copilot --name "gh-copilot-lab" 
```

This will create our first session. Type `/model`  and then select GPT-6 Luna. Type

```
list open issues in this repo
```

```
explain issue 6
```

```
fix issue 6
```


This time we're working with [minimum previleged access](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools#permissive-options). So we'll allow all requested access manually. Once the agent completes creating the `gh-copilot-cli.html`, review the file and then type

```
commit, push to remote and close the issue
```


---

<p align="center">
   <img src="https://octodex.github.com/images/Professortocat_v2.png" height="100" alt="Professortocat celebrating your progress" />
</p>
<p align="center">
   <strong>🎉 Nice work — step complete! 🎉</strong><br />
   Ready for the next step? Keep going below! 👇
</p>

---

### Steps 7, 8, and 9 — Build the SDK, Copilot App, and Code Review pages

So far we've been assigning issues to different agents in different surfaces one by one. How about waking up a fleet of agents that'll work simultaneously for the remaining ones ?

Have a status update In Copilot CLI 

```
list open issues
```

```
explain what issue 7,8 and 9 are about 
```


1. Type `/autopilot` in Copilot CLI

- [Autopilot](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/use-autopilot-mode) in GitHub Copilot CLI is a mode where Copilot executes a full task autonomously

2. Type `/fleet fix issue 7,8 and 9` in Copilot CLI

- [Fleet mode](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/fleet-mode) is Copilot's parallel orchestration pattern for work that can be split across independent sub-agents


Review all the new code created and then type 

```
commit, push to remote and close these issues
```

---

<p align="center">
   <img src="https://octodex.github.com/images/Professortocat_v2.png" height="100" alt="Professortocat celebrating your progress" />
</p>
<p align="center">
   <strong>🎉 Nice work — step complete! 🎉</strong><br />
   Ready for the next step? Keep going below! 👇
</p>

---

### Step 10 — Check the published website


For the final issue we'll use the Agent Mode in VS Code. This agent will cross check the previous steps and confirm the final version is deployed to successfully to Github Pages. It'll also provide the end URL. 

```
list open issues
```

```
explain issue 10
```

```
fix issue10
```



---

<p align="center">
   <img src="https://octodex.github.com/images/Professortocat_v2.png" height="100" alt="Professortocat celebrating your progress" />
</p>
<p align="center">
   <strong>🎉 Nice work — lab complete! 🎉</strong><br />
   Explore the additional resources below. 👇
</p>

---

## Appendix 

1. [Inside GitHub’s new Git storage architecture](https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/)

2. [Azure Skills](https://github.com/microsoft/azure-skills) 