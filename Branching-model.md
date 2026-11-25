## Branching model
 
We use a simplified version of **Git Flow**. It gives us a stable `main` branch for releases, a `dev` branch where features come together, and separate branches for features, releases and hotfixes.
 
### Why this model
 
- **Multiple features at once:** five people work on different organisations (Control Tower, Warehouse, Hong Kong, PRINTZ, DHL) at the same time. Each feature gets its own branch, so unfinished work never breaks someone else's.
- **Multiple releases:** we deliver a release at the end of every sprint (3 in total). A release branch lets us prepare and test a release while the rest of the team keeps working on the next sprint.
- **Hotfixes:** if a bug is found in a release (for example just before a client demo), we can fix it straight from `main` without taking unfinished features along.
- **Simpler alternatives don't fit:** with only a `main` branch (GitHub Flow), every merge goes straight into the release, so there is no safe place to finish and test a sprint's work before the demo.
### Why the current model changes
 
Right now, every branch is created from `main` and merged straight back into it. This causes a few problems:
 
- **No stable version.** Everything goes directly into `main`, so there is no tested version to show at a demo, and no place to prepare a release.
- **No releases or tags.** The repository has 0 tags, so we can't tell which version was shown at which demo, or go back to it.
- **Inconsistent branch names.** Names like `webshop_ldot`, `uxd-testing`, `persona` and `lukas/use-case-specification/re-order-stock` follow different styles and aren't linked to an issue, so it's hard to see what each branch is for or whether it's still in use.
- **Long-lived branches per organisation.** Branches like `webshop_ldot` and `warehouse_ldot` stay open for a long time, so they drift away from `main` and cause big merge conflicts later.
The model below fixes this with a `dev` branch, release tags, and short-lived branches named after their issue.
 
### Branches
 
| Branch | Purpose | Branches off | Merges into | Lifetime |
|---|---|---|---|---|
| `main` | Released, working versions only. Every commit is a release with a tag. | – | – | Permanent |
| `dev` | All finished features for the next release | `main` | `release/*` | Permanent |
| `feature/*` | One user story or coding task | `dev` | `dev` | Until merged |
| `docs/*` | One product or document (persona, requirements, diagrams, wiki) | `dev` | `dev` | Until merged |
| `release/*` | Preparing and testing one release | `dev` | `main` and `dev` | Until released |
| `hotfix/*` | An urgent fix to a release | `main` | `main` and `dev` | Until merged |
 
### Diagram
 
```mermaid
gitGraph
    commit id: "v0.0" tag: "v0.0"
    branch dev
    checkout dev
    commit id: "setup"
    branch feature/12-hongkong-status
    checkout feature/12-hongkong-status
    commit id: "HK statuses"
    checkout dev
    branch feature/15-dashboard
    checkout feature/15-dashboard
    commit id: "dashboard"
    checkout dev
    merge feature/12-hongkong-status
    merge feature/15-dashboard
    branch release/v1.0
    checkout release/v1.0
    commit id: "fix before demo"
    checkout main
    merge release/v1.0 tag: "v1.0"
    checkout dev
    merge release/v1.0
    checkout main
    branch hotfix/v1.0.1
    checkout hotfix/v1.0.1
    commit id: "urgent fix"
    checkout main
    merge hotfix/v1.0.1 tag: "v1.0.1"
    checkout dev
    merge hotfix/v1.0.1
```
 
### Multiple features
 
1. Create a branch from `dev` for each issue: `feature/<issue-number>-<short-name>` for code, or `docs/<issue-number>-<short-name>` for products such as diagrams and documents. For example `feature/12-hongkong-status` or `docs/19-uxd-testing-plan`. One branch per issue, not one branch per organisation or per person.
2. Work and commit on that branch only.
3. Keep it up to date by merging `dev` into it regularly, so conflicts stay small.
4. Open a pull request into `dev`. At least **1 teammate reviews** it before it's merged.
5. Delete the branch after merging.
**Why:** small branches per issue are easy to review, and the pull requests show who wrote which code, which the course requires per student.
 
### Multiple releases
 
1. At the end of a sprint, create `release/v<sprint>.0` from `dev`, for example `release/v1.0`.
2. On this branch, only bug fixes, text fixes and version numbers are allowed. No new features.
3. The team keeps merging new features into `dev` for the next sprint in the meantime.
4. When the release is ready, merge it into `main` and tag it (`v1.0`), then merge it back into `dev` so the fixes aren't lost.

| Sprint | Release | Demo |
|---|---|---|
| Sprint 1 | `v1.0` | 30 November |
| Sprint 2 | `v2.0` | 14 December |
| Sprint 3 | `v3.0` | Final assessment |
 
Each release matches a GitHub milestone (`demo 1`, `demo 2`, …): a release is ready when all issues in its milestone are closed.
 
**Why:** the client demo is always on a working, tested version, while new work continues without waiting.
 
### Hotfixes
 
1. Create `hotfix/v<version>` from `main`, for example `hotfix/v1.0.1`.
2. Fix only the bug.
3. Open a pull request into `main`, get 1 review, merge, and tag the new version (`v1.0.1`).
4. Merge the hotfix into `dev` too (and into an open `release/*` branch, if there is one), so the bug doesn't come back.
**Why:** a hotfix starts from the released code, so it can go out quickly without including unfinished features from `dev`.
 
### Rules
 
- Nobody pushes directly to `main` or `dev`. Both are protected and only accept pull requests.
- Every pull request needs **1 approving review** and a link to its issue.
- Version tags follow `v<major>.<minor>.<patch>`: the major number is the sprint release, the patch number is a hotfix.
