## What a hotfix is

A hotfix is a small release that fixes a bug in a version that's already out, without waiting for the next sprint. A fix for `v2.0` becomes `v2.0.1`.

## How we make one

1. Make a `hotfix/vX.Y.Z` branch from `main`.
2. Fix only the bug.
3. Open a pull request into `main`, get one approval and merge it.
4. Make a release on GitHub with the new tag, like `v2.0.1`.
5. Open a pull request from the same branch into `dev`, so the fix is in the next release too.

```mermaid
gitGraph
    commit id: "v2.0" tag: "v2.0"
    branch dev
    checkout dev
    commit id: "sprint 3 work"
    checkout main
    branch hotfix/v2.0.1
    checkout hotfix/v2.0.1
    commit id: "fix webshop tests"
    checkout main
    merge hotfix/v2.0.1 tag: "v2.0.1"
    checkout dev
    merge hotfix/v2.0.1
```

## Our hotfix: v2.0.1

After all the webshop tests passed, `npm test` still crashed. The webshop made a password hash as soon as CustomerService loaded, and the return flow test finished before the hash was done. Now the hash is only made when a login needs it. Users didn't notice anything, but our test runs failed for no reason.

- Issue: [#288](https://github.com/fork-around-and-find-out/uvc-group-1/issues/288)
- Fix into main: [#299](https://github.com/fork-around-and-find-out/uvc-group-1/pull/299)
- Release: [v2.0.1](https://github.com/fork-around-and-find-out/uvc-group-1/releases/tag/v2.0.1)
- Fix into dev: [#301](https://github.com/fork-around-and-find-out/uvc-group-1/pull/301)

We also made two earlier hotfixes, [v1.0.1](https://github.com/fork-around-and-find-out/uvc-group-1/releases/tag/v1.0.1) and [v1.0.2](https://github.com/fork-around-and-find-out/uvc-group-1/releases/tag/v1.0.2), which added sprint 1 documents that were finished after Demo 1.