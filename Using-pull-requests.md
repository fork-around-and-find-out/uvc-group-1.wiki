All changes reach `dev` and `main` through a pull request (PR). Nobody can push straight to either branch. Following our [branching model](Branching-model), normal work (`feature/*` and `docs/*` branches) is merged into `dev`. Only `release/*` and `hotfix/*` branches are merged into `main`. Every PR needs a review from a teammate first. This page covers the rules GitHub enforces, the steps we follow for each PR, and why we chose them.

## Repository ruleset

GitHub enforces our PR rules through a repository ruleset called **"No Pushing To Main Directly"** (*Settings → Rules → Rulesets*). It is **active** and targets the **default branch** (`main`) and **`dev`**, so the same rules protect both branches.

| Rule | Setting | What it means for us |
| --- | --- | --- |
| Restrict deletions | On | `main` and `dev` cannot be deleted. |
| Block force pushes | On | Nobody can rewrite the history of `main` or `dev`. |
| Require a pull request before merging | On | Every change has to go through a PR. A direct `git push` to `main` or `dev` is rejected. |
| Required approvals | **1** | At least one teammate has to approve the PR before it can be merged. |
| Dismiss stale approvals when new commits are pushed | On | If the author pushes new commits after an approval, the approval is removed and the PR has to be reviewed again. |
| Require approval of the most recent reviewable push | On | The person who pushed last can't approve their own push. Someone else has to approve the final version. |
| Require code owner review | Off | We have no `CODEOWNERS` file. Any teammate can review. |
| Require conversation resolution | Off | Open comments don't block a merge, but we agree to resolve them anyway (see below). |
| Allowed merge methods | Merge, squash, rebase | All three are allowed. We normally use **Create a merge commit**, so the PR number stays in the history of `dev` and `main`. |

**Why:** GitHub enforces these rules, so the team doesn't have to remember them. Every change gets a second pair of eyes, and the PR shows who wrote which change, which the course asks for per student. The two "re-approve" rules mean that what gets merged is exactly what was reviewed, not a version someone changed after the approval.

We first tested the ruleset with PR #1 ("Add text file"), opened just to check that a direct push was blocked and a reviewed PR could be merged.

## Procedure

### 1. Start from an issue

Every PR belongs to an issue on the project board. The issue describes the work and its definition of done, and the reviewer checks against that definition. If there is no issue yet, create one first with one of the issue templates (`product-issue` or `coding-issue`).

### 2. Create a branch

Create one branch per issue and give it a name that follows the [branching model](Branching-model): `docs/<issue-number>-<short-name>` for products and wiki work, `feature/<issue-number>-<short-name>` for code. Examples: `docs/52-using-pull-requests`, `feature/12-hongkong-status`.

### 3. Open the pull request

- **Base branch:** `dev` for `feature/*` and `docs/*` branches. Choose `main` only for a `release/*` or `hotfix/*` branch (see the [branching model](Branching-model)).
- **Title:** a short description of what the PR adds or changes, for example "Add sprint 1 report".
- **Description:** what you did and anything the reviewer should look at (open questions, parts you're not sure about). Screenshots help for diagrams and UI.
- **Link the issue:** add `Closes #<number>` to the description. GitHub then closes the issue automatically when the PR is merged. If the PR covers only part of an issue, write `relates to #<number>` so the issue stays open.
- **Reviewer:** request a review from at least one teammate (*Reviewers* in the sidebar). Preferably pick someone who knows the subject, and spread reviews across the team.
- **Draft:** open the PR as a draft if it isn't ready yet but you want early feedback. Mark it "Ready for review" when it is.

### 4. Automated checks

Our GitHub Actions workflows run on every push and pull request:

- `backend-set-up.yaml` installs, lints and builds every backend service.

A red check means the PR breaks something. Fix it before you ask for a review. The ruleset doesn't block merging on checks yet. Turning on "Require status checks to pass" is a possible next step once the pipeline is stable.

### 5. Review

The reviewer:

1. Checks the change against the issue's **definition of done**.
2. Reads the files under *Files changed* and leaves comments on specific lines where something should change.
3. Submits the review as one of:
   - **Approve:** the PR can be merged.
   - **Request changes:** the author has to fix something first.
   - **Comment:** questions or suggestions that don't block the merge.

The author answers every comment, by changing the work or by explaining why not. The person who started a conversation resolves it. After new commits, the approval is reset (see the ruleset), so the reviewer has to approve again.

### 6. Merge and clean up

- Once the PR has an approval on its latest commit, the author or the reviewer merges it with **Create a merge commit**.
- Delete the branch after merging (GitHub shows a *Delete branch* button).
- Check that the linked issue was closed and moved on the board. Fill in "Time taken" on the issue.

### 7. Closing without merging

If a PR is replaced by a newer one (for example a fresh PR from a cleaned-up branch), close the old PR with a comment that links the new one. This keeps the history clear. For example, #57, #58 and #70 were closed in favour of #71 for the sprint 1 report.

## Summary

```mermaid
flowchart LR
    A[Issue] --> B[Branch per issue]
    B --> C[Open PR<br/>Closes #issue]
    C --> D{Checks pass?}
    D -- no --> B
    D -- yes --> E{1 approval on<br/>latest push?}
    E -- changes requested --> B
    E -- approved --> F[Merge commit into dev]
    F --> G[Delete branch,<br/>issue closes]
```
