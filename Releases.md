This page lists every release of the GIFTS-4-U Control Tower project, what is in it and how to run it. It's the place to start if you're new to the team. For when we release and how a release is made, see [Release schedule](Release-schedule) and [Branching model](Branching-model).

## The releases so far

**v1.0 – Sprint 1 (Demo 1)**, 26 November 2026
The first release, shown at Demo 1. It has all the analysis and design work (requirements, persona, journey map, use cases, activity diagrams, data flow diagram, ERD, wireframes and the user stories), a backend skeleton with one microservice per organisation, the first GitHub Actions workflow and the first unit tests.

**v1.0.1 – Hotfix**, 4 December 2026
Added the sprint 1 documents that were finished after the demo: the wireflows, the prototype, the updated UXD testing plan and the updated sprint 1 report.

**v1.0.2 – Hotfix**, 4 December 2026
Added the final sprint 1 report, also as a PDF.

**v2.0 – Demo 2**, 15 December 2026
The first working version of the whole system. All six organisations (webshop, warehouse, PRINTZ, Hong Kong, DHL and the Control Tower) have their own backend and portal, and they talk to each other through one gateway. You can follow an order from the webshop to the customer, and a restock from the warehouse to Hong Kong and back. B2B orders are handled first, and the Control Tower shows delays, tasks, stock, sales trends and dead stock.

**v2.0.1 – Hotfix**
Fixed the webshop's tests crashing after they had finished. Nothing changed for users. See [Hotfix releases](Hotfix-releases).

**v3.0 – Final release** (planned for 11 January 2027)
The demo 2 feedback and the should-haves. See [Release schedule](Release-schedule) for what's planned.

The full release notes of every release are on the [Releases page on GitHub](https://github.com/fork-around-and-find-out/uvc-group-1/releases).

## Running a release

Every release has a tag, like `v2.0`. To run that exact version, check out its tag:

    git fetch --tags
    git checkout v2.0

Then start Docker Desktop and run `npm run dev` in `code/frontend`. This starts all the backends in Docker and every portal. When you're done, go back to your own branch with `git checkout dev`.

Releases before `v2.0` only have documents and a backend skeleton, so there's nothing to run yet.

## What we update for every release

So the documentation always matches the latest release, the release manager checks these before publishing:

1. The release notes on GitHub, with what's new for each organisation.
2. This page: add the new release and what is in it.
3. [Release schedule](Release-schedule): set the release to "Released" and check the dates of the next one.
4. The README files, if setting up or running the project changed.
5. The wiki pages about anything that changed in this release, like [Tests](Tests) or [Environment parameters](Environment-parameters).
6. [Demonstration Feedback](Demonstration-Feedback), after the demo.