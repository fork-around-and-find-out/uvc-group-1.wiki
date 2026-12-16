# Release schedule

This page plans when we release the GIFTS-4-U Control Tower, for the rest of the project and after it. It follows the project schedule (three two-week sprints, each ending with a demo) and our [branching model](Branching-model): every sprint ends with a `release/*` branch that is merged into `main` and tagged, and urgent fixes go out as `hotfix/*` releases.

The schedule is agreed with both sides of the project:

- **End user:** the client (Mike, for GIFTS-4-U) sees every release at the demo, so release dates follow the demo dates. What goes into a release comes from the demo feedback ([Demonstration Feedback](Demonstration-Feedback)) and the must-have user stories.
- **Developers:** the five of us agree on the dates at sprint planning, and the feature freeze date is repeated at the daily standup in the week before it. After the freeze we only fix bugs, an action from the sprint 2 retrospective ([Retrospective Summaries](Retrospective-Summaries)).

## Version numbers

| Kind of release | Tag | When | Branch |
|---|---|---|---|
| Sprint release | `v1.0`, `v2.0`, `v3.0` | End of every sprint, before the demo | `release/vX.0` from `dev` |
| Hotfix | `v2.0.1`, `v2.0.2` | When a bug on `main` blocks the end user | `hotfix/vX.Y.Z` from `main` |
| Minor release (after the project) | `v3.1`, `v3.2` | See "After handover" | `release/vX.Y` from `dev` |

## Project schedule

| Sprint | Sprint dates | Feature freeze (`release/*` branch made) | Release | Demo / assessment | Status |
|---|---|---|---|---|---|
| 1 – analysis and design | 16-11-2026 – 29-11-2026 | – | `v1.0` (26-11-2026) | Demo 1, 30-11-2026 | Released |
| 1 – hotfixes | – | – | `v1.0.1`, `v1.0.2` (04-12-2026) | – | Released |
| 2 – first build sprint (must-haves) | 30-11-2026 – 13-12-2026 | – | `v2.0` (15-12-2026) | Demo 2, 14-12-2026 | Released |
| 3 – demo 2 feedback, should-haves, final | 14-12-2026 – 12-01-2027 | 07-01-2027 | `v3.0` (11-01-2027) | CIN assessment / "dragon's den", 13-01-2027 09:00 | Planned |
| Resit (only if needed) | – | – | `v3.0.x` or `v3.1` | CIN resit, 29-01-2027 | Only if needed |

Sprint 3 runs over the Christmas holiday. Nobody is expected to work during the break, so the sprint is longer than two weeks but has about the same number of working days. Check the dates against the HZ year calendar at sprint 3 planning and change this table if they differ.

```mermaid
gantt
    title GIFTS-4-U Control Tower – release schedule
    dateFormat YYYY-MM-DD
    axisFormat %d-%m

    section Sprint 1
    Analysis and design         :done,    s1, 2026-11-16, 2026-11-29
    v1.0 release                :milestone, done, 2026-11-26, 0d
    Demo 1                      :milestone, done, 2026-11-30, 0d
    v1.0.1 / v1.0.2 hotfixes    :milestone, done, 2026-12-04, 0d

    section Sprint 2
    Must-have user stories      :done,    s2, 2026-11-30, 2026-12-13
    Demo 2                      :milestone, done, 2026-12-14, 0d
    v2.0 release                :milestone, done, 2026-12-15, 0d

    section Sprint 3
    Demo 2 feedback, should-haves :active, s3, 2026-12-14, 2027-01-07
    Christmas break              :crit,    xmas, 2026-12-21, 2027-01-03
    Feature freeze, release/v3.0 :milestone, 2027-01-07, 0d
    Bug fixes and acceptance test :         rc, 2027-01-07, 2027-01-11
    v3.0 release                 :milestone, 2027-01-11, 0d
    CIN assessment               :milestone, 2027-01-13, 0d

    section Resit
    Hotfixes if needed           :         r, 2027-01-13, 2027-01-29
    CIN resit                    :milestone, 2027-01-29, 0d
```

## What goes into each release

| Release | Content | Source |
|---|---|---|
| `v1.0` | Analysis and design products, backend skeleton, GitHub Actions workflows, wiki pages on the pipeline, pull requests and branching model | Sprint 1 backlog |
| `v1.0.1`, `v1.0.2` | Wireflows, prototype and final sprint 1 report, which were missing from `v1.0` | Sprint report 1 |
| `v2.0` | One microservice and portal per organisation, must-have user stories US-001 – US-042, end-to-end tests of the order, re-order and exception flows | Sprint 2 backlog, [Must-have user stories](Must-have-user-stories) |
| `v3.0` | Demo 2 feedback (#267 – #270, #259: activity log higher, "Projected late", "ready for pick-up" status, supply chain overview with red/yellow/green), US-036, return flow test (#247), Swagger/OpenAPI specification (#23), rolling back a release (#287) | Demo 2 feedback, open issues of sprint 2 |
| `v3.0.x` | Only bug fixes found during or after the assessment | Hotfix issues |

Anything that is not finished at the feature freeze moves to the next release. We don't move the release date.

## Release day, step by step

Every sprint release follows the steps of the release management cycle:

1. **Request for changes:** at sprint planning the backlog is filled from the demo feedback and the user stories. Every item becomes an issue in the sprint milestone.
2. **Release planning:** at sprint planning we check this page and agree on the feature freeze and release date.
3. **Build:** every pull request into `dev` is built and tested by GitHub Actions (`backend-set-up.yaml`, `tests.yml`). See [CIN development pipeline](CIN-development-pipeline).
4. **Review:** every pull request is approved by one teammate before it is merged ([Using pull requests](Using-pull-requests)).
5. **Test:** on the freeze date the release manager makes `release/vX.0` from `dev`. The team runs the full flows together in Docker (order, re-order, exception and return flows) as a system test. Only bug fixes are merged into the release branch.
6. **Deployment:** the release branch is merged into `main` through a pull request and tagged `vX.0`. The release notes on GitHub list the user stories and fixes in it, and the branch is merged back into `dev`.
7. **Support:** at the demo the end user tries the release (acceptance test). Feedback is written on [Demonstration Feedback](Demonstration-Feedback).
8. **Issue reporting:** every feedback point and bug becomes an issue. A bug that blocks the end user becomes a hotfix; everything else goes into the next sprint.

Each release has one **release manager**, chosen at sprint planning. They make the release branch, check that the release notes are complete and publish the release. Ula was release manager for `v1.0` and `v2.0`.

## After handover (proposal for GIFTS-4-U)

The project ends after sprint 3, but the platform keeps running at GIFTS-4-U. This is how we advise releasing it after the handover, to discuss with the client at the final demo:

| Period | Releases | Why |
|---|---|---|
| February – October | A minor release (`v3.1`, `v3.2`, …) every month, on the first Monday | New features reach the supply chain partners often, in small, low-risk steps |
| 15 November – 6 January | No feature releases, only hotfixes | This is the busiest period for a gift webshop. A change in the order flow during the peak could stop orders, so production is frozen |
| January | A major release (`v4.0`) with the larger changes held back during the peak | A quiet period after the peak, with time to test with all partners |

Every partner in the supply chain (warehouse, Hong Kong Novelty Goods, PRINTZ, DHL) uses its own portal, so each release is announced to them one week ahead with its release notes.
