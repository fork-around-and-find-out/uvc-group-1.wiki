
We use a simple version of **Git Flow**: `main` holds the released versions, `dev` is where finished work comes together, and everything else happens on short branches.
 
### Why we use this
 
- We are five people working on different parts at the same time, so everyone needs their own branch.
- We release at the end of every sprint and want a working version to show at each demo.
- If something breaks in a release, we need a way to fix it quickly without taking half-finished work with it.
With only a `main` branch, everything would go straight into the release, so there would be no safe place to test before a demo.

We considered several alternative branching models:

| Alternative | Why it is less suitable for us |
|---|---|
| GitHub Flow | Feature branches merge directly into `main`. This has no explicit integration or stabilisation branch, so unfinished sprint work could enter the demo baseline. |
| Trunk-based development | Everyone commits frequently to `main`, relying heavily on CI, feature flags, and small changes. We maintain code, diagrams, product documents, and several microservices, making that discipline harder to enforce. |
| Classic Git Flow | It adds more branch types and merge paths, but we already need only a simple integration and release process. The extra complexity would create more coordination without a meaningful benefit. |
| Environment-based branching | Permanent branches such as `development`, `staging`, and `production` represent environments rather than individual work. They can drift and encourage promotion by branch merge instead of issue → PR → review. |
| Forking workflow | Every contributor works in a personal fork. With five collaborators sharing this repository, it adds extra remotes and pull-request complexity without improving review or traceability. |
| OneFlow | A single `main` branch with release branches and tags could work, but it removes `dev` as the clear integration area for the whole sprint and would require changing our established PR and demo process. |
 
### Why we changed our old way of working
 
Before, every branch came from `main` and went straight back into it. That meant there was no stable version for demos and no tags to see what was shown when. Branch names were also all different (`webshop_ldot`, `persona`, `lukas/use-case-specification/...`), and some branches stayed open for weeks, which caused big merge conflicts.
 
### Branches
 
| Branch | What it's for | Created from | Merged into |
|---|---|---|---|
| `main` | Released versions only, each with a tag | – | – |
| `dev` | Finished work for the next release | `main` | `release/*` |
| `feature/*` | One coding task | `dev` | `dev` |
| `docs/*` | One document or diagram | `dev` | `dev` |
| `release/*` | Preparing one release | `dev` | `main` and `dev` |
| `hotfix/*` | An urgent fix to a release | `main` | `main` and `dev` |
 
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
 
### Working on a feature
 
1. Make a branch from `dev` named after the issue, e.g. `feature/12-hongkong-status` or `docs/19-uxd-testing-plan`.
2. Merge `dev` into your branch now and then, so conflicts stay small.
3. Open a pull request into `dev`. One teammate has to approve it.
4. Delete the branch after it's merged.
### Making a release
 
1. At the end of a sprint, make `release/v1.0` (or `v2.0`, `v3.0`) from `dev`.
2. Only fix bugs on this branch, no new features. The rest of the team keeps working on `dev`.
3. When it's ready, merge it into `main`, tag it (`v1.0`), and merge it back into `dev`.

| Sprint | Release | Demo |
|---|---|---|
| 1 | `v1.0` | 30 November |
| 2 | `v2.0` | 14 December |
| 3 | `v3.0` | Final assessment |
 
### Fixing a bug in a release (hotfix)
 
1. Make `hotfix/v1.0.1` from `main`.
2. Fix only the bug.
3. Open a pull request into `main`, get it approved, merge it and tag it (`v1.0.1`).
4. Also merge it into `dev`, so the bug doesn't come back in the next release.
### Rules
 
- Nobody pushes directly to `main` or `dev`.
- Every pull request needs 1 approval and a link to its issue.
- Tags look like `v1.0` for a sprint release and `v1.0.1` for a hotfix.
 
