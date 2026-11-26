# Dev Workflow: Jira to Branch to PR

How a task goes from a Jira item to merged code.

Everything depends on one habit: **the Jira key (for example `KAN-8`) goes in the branch name and the PR title.** Jira finds our code by that key, and our board updates itself from it.

## At a glance

```
Jira item (KAN-8)  ->  branch  ->  commits  ->  PR  ->  review  ->  squash merge
     To Do             In Progress              In Review                Done
```

| Board column | Meaning | Who moves it |
|---|---|---|
| To Do | Ready to be picked up | Created in Jira |
| In Progress | A branch exists and someone is working on it | Automatic, when the branch is pushed |
| In Review | A PR is open and waiting for review | Automatic, when the PR is opened |
| Problems | Blocked, or needs a decision before work can continue | Manual |
| Done | PR merged into `main` | Automatic, when the PR is merged |

If a card does not move by itself, check that the key is in the branch name and the PR title. That is the cause almost every time.

## Step by step

### 1. Create the Jira item

- **Title:** a short action phrase, like "Add uv and explain to team".
- **Description:** what and why, plus a short "done when" checklist.
- **Size:** if it cannot be finished in a few days or in one PR, split it. One item should map to one PR.
- Assign it to yourself when you pick it up. It starts in **To Do**.

### 2. Create the branch

Format: `<type>/<KEY>-<short-description>`

```
build/KAN-5-add-uv
docs/KAN-8-update-fe-readme
docs/KAN-6-be-basic-docs
refactor/KAN-4-separate-be-fe
```

Rules:

1. `<type>` comes from the commit types table below, so branches and commits share one vocabulary.
2. The Jira key comes right after the type, **uppercase**, exactly as it appears in Jira. Lowercase keys may not link.
3. The description is lowercase kebab-case, 2 to 5 words, letters, digits and hyphens only.
4. One Jira item per branch.
5. Branch from an up-to-date `main`. Keep branches short-lived and delete them after merge.
6. Every branch has a Jira item. If the change is tiny, create a tiny item.

```bash
git switch main && git pull
git switch -c docs/KAN-8-update-fe-readme
git push -u origin docs/KAN-8-update-fe-readme
```

Pushing the branch moves the card to **In Progress**. Jira's "Create branch" button also works and adds the key for you, but check that the name still has the type prefix.

### 3. Commit

Format: `<type>(<scope>): <subject>`. The scope is optional. Write the subject in the present tense.

```
docs(fe): add setup steps to README
build: add uv and pin python version
fix(be): return 404 for unknown user
```

- The key does not need to be in every commit, because the branch and the PR carry it.
- If you want individual commits to show up on the Jira item, add a footer line: `Refs: KAN-8`.
- Scopes are optional. Since the repo is split into backend and frontend, use `be` and `fe` when a change touches only one side.

### 4. Open the PR

Title format: `<type>(<scope>): <subject> (KEY)`

```
docs(fe): update basic README (KAN-8)
```

- We squash merge, so the PR title becomes the commit on `main`. It has to follow the commit format.
- Fill in the PR template and request at least one reviewer.
- Opening the PR moves the card to **In Review**.
- Use draft PRs only for early feedback, and check how the automation treats them before relying on it.

### 5. Review

- At least one approval is needed before merging.
- Address feedback with new commits on the same branch. The card stays in **In Review**.
- If the work is blocked or a bigger problem turns up, move the card to **Problems** by hand and leave a comment saying what is wrong and who can unblock it. Move it back to **In Progress** once it is unblocked.

### 6. Merge

- Use **Squash and merge**, then delete the branch.
- The card moves to **Done**. If it does not, move it by hand and check the key.

## Reference: commit and branch types

| Type | Use it for |
|---|---|
| `feat` | Adds or removes a feature in the API or UI |
| `fix` | Fixes a bug in the API or UI |
| `refactor` | Restructures code without changing API or UI behaviour |
| `perf` | A refactor that improves performance |
| `style` | Formatting only (whitespace, semicolons), no change in meaning |
| `test` | Adds missing tests or corrects existing ones |
| `docs` | Documentation only |
| `build` | Build tooling, CI pipeline, dependencies, project version |
| `ops` | Infrastructure, deployment, backup, recovery |
| `chore` | Anything else, for example editing `.gitignore` |

## One-time setup

### Jira (admin)

Install the **GitHub for Atlassian** app and connect it to our GitHub organization. Then create these rules under the space's Automation settings:

| # | When | If | Then |
|---|---|---|---|
| 1 | Branch created | Status is To Do | Move to In Progress |
| 2 | Pull request created | Status is In Progress | Move to In Review |
| 3 | Pull request merged | Status is In Review | Move to Done |
| 4 (optional) | Pull request declined | Status is In Review | Move to In Progress |

The status check on each rule stops a late event from dragging a card backwards. Test every rule once on a throwaway item.

### GitHub (repo settings)

- Protect `main`: require a pull request and at least one approval, and block direct pushes.
- Allow squash merging and turn on "Automatically delete head branches".
- Add the PR template from the appendix at `.github/pull_request_template.md`.

## Growing the process later

Add these when the team needs them, not before.

- **Several PRs per item:** add a condition to rule 3 so Done only happens when no PRs are still open. Use the JQL `development[pullrequests].open = 0`. This check can run before Jira has finished updating its PR data, and Atlassian Community threads suggest adding a "Re-fetch issue data" step before it. Test it carefully.
- **A QA or testing step:** add a column between In Review and Done. Change rule 3 to move to it, and let a deployment trigger or a person move cards to Done.
- **More structure on the board:** use Epics to group stories, and labels or components (`BE`, `FE`) to filter.
- **Automated checks:** lint the branch name and PR title in GitHub Actions with the patterns in the appendix, and make that check required on `main`.
- **Review routing:** add a `CODEOWNERS` file so backend changes request backend reviewers and frontend changes request frontend reviewers.
- **Releases:** if you start shipping versions, add `release/<version>` branches. A hotfix is just a `fix/KEY-...` branch cut from the release branch.
- **Smart commits** (`KAN-8 #comment ...`): skip for now. Moving cards from PR events is easier to follow and to debug.

## Appendix

### Patterns for CI checks

Branch name:

```
^(feat|fix|refactor|perf|style|test|docs|build|ops|chore)/[A-Z][A-Z0-9]+-[0-9]+-[a-z0-9]+(-[a-z0-9]+)*$
```

PR title:

```
^(feat|fix|refactor|perf|style|test|docs|build|ops|chore)(\([a-z]+\))?: .+ \([A-Z][A-Z0-9]+-[0-9]+\)$
```

### PR template (`.github/pull_request_template.md`)

```markdown
## What and why
<!-- One or two sentences. -->

## How to test
<!-- Steps, or "n/a" for docs. -->

## Checklist
- [ ] Branch name and PR title include the Jira key
- [ ] PR title follows `<type>(<scope>): <subject> (KEY)`
- [ ] Docs updated if behaviour changed
```
