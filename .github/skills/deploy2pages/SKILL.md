---
name: deploy2pages
description: Push the reviewed site to main, verify its GitHub Pages URL, and close the "2- GitHub Pages Setup" issue.
---

# Deploy to GitHub Pages

Use for Step 2 after the student configures **Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/(root)` → Save**. Saving can trigger a deployment of the existing remote `main` before the reviewed site is pushed.

Work on `main`; do not create a branch or PR, change Pages settings, or stage `.github/skills/`. Never expose secrets.

## Publish

1. Preflight once:
   - Run `gh auth status`.
   - Require the local branch to be `main` and root `index.html` to exist.
   - Require `gh repo view --json nameWithOwner --jq .nameWithOwner`, `git remote get-url origin`, and every URL from `git remote get-url --push --all origin` to identify the same student repository on GitHub.com, not a template or fork.
   - Never print credentials embedded in remote URLs.
2. Review staged and unstaged changes, including a secret scan. Stop if unrelated files are staged. Stage only reviewed site files and required assets, never `.github/skills/`; inspect the staged diff and run `git diff --cached --check`. Commit if needed; do not amend commits.
3. Fetch `origin/main`, then report and inspect every local-only commit:
   ```bash
   git fetch origin main
   git rev-list --left-right --count origin/main...HEAD
   git log --oneline origin/main..HEAD
   ```
   Stop if either `origin/main` is ahead or the histories have diverged. Stop rather than asking for an update unless the student explicitly re-runs the skill after reviewing the remote. If `HEAD` is only ahead, push once with `git push origin main`; never force-push.

## Verify

Resolve the repository, Pages URL, and remote SHA once:

```bash
REPOSITORY="$(gh repo view --json nameWithOwner --jq .nameWithOwner)" &&
PAGES_URL="$(gh api "repos/$REPOSITORY/pages" --jq .html_url)" &&
REMOTE_SHA="$(git ls-remote --exit-code origin refs/heads/main | awk '{print $1}')"
```

Poll only the latest build for up to five minutes. Stop immediately if it reports `errored`; otherwise wait while `status != built` or `commit != REMOTE_SHA`. Confirm the reviewed commit matches `REMOTE_SHA`.

```bash
for attempt in $(seq 1 30); do
  BUILD="$(gh api "repos/$REPOSITORY/pages/builds/latest" \
    --jq '[.status, .commit, .error.message // ""] | @tsv')"
  STATUS="${BUILD%%$'\t'*}"
  COMMIT="${BUILD#*$'\t'}"
  COMMIT="${COMMIT%%$'\t'*}"
  ERROR="${BUILD##*$'\t'}"
  [ "$STATUS" = "errored" ] && { printf 'Pages build errored: %s\n' "$ERROR" >&2; exit 2; }
  [ "$STATUS" = "built" ] && [ "$COMMIT" = "$REMOTE_SHA" ] && break
  [ "$attempt" -eq 30 ] && { echo "Pages build did not succeed for $REMOTE_SHA" >&2; exit 3; }
  sleep 10
done
```

Then verify the home page and topic pages in one pass:

```bash
HOME="$(curl --fail --location --silent --show-error --max-time 15 "$PAGES_URL")"
printf '%s' "$HOME" | grep -Fq 'Explore GitHub Copilot across multiple modes' &&
for page in gh-copilot-vscode.html gh-copilot-web-ui.html gh-copilot-cli.html \
  gh-copilot-sdk.html gh-copilot-app.html; do
  printf '%s' "$HOME" | grep -Fq "href=\"$page\"" &&
  curl --fail --location --silent --show-error --max-time 15 \
    "${PAGES_URL%/}/$page" >/dev/null || exit 1
done
```

If verification fails, report the blocker and leave issue #2 open.

## Close the setup issues

After all checks pass, give the student the clickable `PAGES_URL` and deployed commit. Reuse the verified repository, URL, and SHA to find and close exactly one open issue for each completed step:

```bash
for ISSUE_TITLE in \
  "1- Scaffold and Beautify the Home Page" \
  "2- GitHub Pages Setup"; do
  ISSUE_NUMBER="$(gh issue list --repo "$REPOSITORY" --state open --limit 100 \
    --json number,title --jq --arg title "$ISSUE_TITLE" \
    '.[] | select(.title == $title) | .number')"
  [[ "$ISSUE_NUMBER" =~ ^[1-9][0-9]*$ ]] || {
    echo "Expected exactly one open issue titled \"$ISSUE_TITLE\"" >&2
    exit 4
  }
  gh issue close "$ISSUE_NUMBER" --repo "$REPOSITORY" --reason completed \
    --comment "Deployed and verified at $PAGES_URL (commit $REMOTE_SHA)." || exit 5
done
```

Confirm closure only if the command succeeds. If there is no unique open match or closure fails, report that without closing a different issue.
