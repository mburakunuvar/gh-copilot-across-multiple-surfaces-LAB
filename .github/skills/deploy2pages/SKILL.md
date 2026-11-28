---
name: deploy2pages
description: Push the reviewed site to main, verify its GitHub Pages URL, and close the "2- GitHub Pages Setup" issue.
---

# Deploy to GitHub Pages

Use for Step 2 after the student configures **Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/(root)` → Save**. Saving can trigger a deployment of the existing remote `main` before the reviewed site is pushed.

Work on `main`; do not create a branch or PR, change Pages settings, or stage `.github/skills/`. Never expose secrets.

## Publish

1. Confirm `gh auth status`, local `main`, and root `index.html`. Check that `gh repo view --json nameWithOwner`, `git remote get-url origin`, and every URL from `git remote get-url --push --all origin` point to the same student repository on GitHub.com, not a template or fork. Stop if they do not match or are ambiguous; never print credentials embedded in remote URLs.
2. Review staged and unstaged changes for scope and secrets. Stop if unrelated files are staged. Stage only reviewed site files and required assets, inspect the staged diff, and run `git diff --cached --check`. Commit if needed; do not amend commits.
3. Fetch `origin/main` and inspect divergence and every local-only commit. If remote `main` is ahead, stop and ask the student to update and re-review. If only intended commits are ahead locally, run `git push origin main`. Never force-push.

## Verify

Get the Pages URL and the SHA currently on remote `main`:

```bash
REPOSITORY="$(gh repo view --json nameWithOwner --jq .nameWithOwner)" &&
PAGES_URL="$(gh api "repos/$REPOSITORY/pages" --jq .html_url)" &&
REMOTE_REF="$(git ls-remote --exit-code origin refs/heads/main)" &&
REMOTE_SHA="${REMOTE_REF%%[[:space:]]*}" &&
gh api "repos/$REPOSITORY/pages/builds/latest" \
  --jq '[.status, .commit, .error.message // ""] | @tsv'
```

Confirm `REMOTE_SHA` matches the reviewed commit. Check the build status for up to five minutes until it reports `built` for that SHA. If that build reports `errored`, report the error. Then use `curl --fail --location --silent --show-error --max-time 15 "$PAGES_URL"` to confirm the home page loads and contains its expected title and five topic links. Check that all topic URLs load:

```bash
(
  for page in gh-copilot-vscode.html gh-copilot-web-ui.html gh-copilot-cli.html \
    gh-copilot-sdk.html gh-copilot-app.html; do
    curl --fail --location --silent --show-error --max-time 15 \
      "${PAGES_URL%/}/$page" >/dev/null || exit 1
  done
)
```

If verification fails, report the blocker and leave the issue open.

## Close the setup issue

After all checks pass, give the student the clickable `PAGES_URL` and deployed commit. Reuse the verified repository, URL, and SHA to find and close the single open issue titled `2- GitHub Pages Setup`:

```bash
ISSUE_NUMBER="$(gh api --hostname github.com --paginate \
  "repos/$REPOSITORY/issues?state=open&per_page=100" \
  --jq '.[] | select(.pull_request == null and .title == "2- GitHub Pages Setup") | .number')" &&
[[ "$ISSUE_NUMBER" =~ ^[1-9][0-9]*$ ]] &&
gh issue close "$ISSUE_NUMBER" --repo "github.com/$REPOSITORY" --reason completed \
  --comment "Deployed and verified at $PAGES_URL (commit $REMOTE_SHA)."
```

Confirm closure only if the command succeeds. If there is no unique open match or closure fails, report that without closing a different issue.
