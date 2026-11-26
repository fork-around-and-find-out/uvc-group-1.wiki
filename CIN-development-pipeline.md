# CIN development pipeline

## Development pipeline choice

We chose **GitHub Actions** as the CI/CD tool for our development pipeline.

Our whole way of working already lives on GitHub: every piece of work starts as an issue, is planned on the `SCM_control_tower` project board, is built on its own branch and is merged through a reviewed pull request. GitHub Actions runs inside that same platform, so the pipeline plugs straight into the process we already follow. A workflow starts automatically when a pull request is opened or updated, and its result shows up as a status check on that PR. Combined with branch protection on `main` and `dev`, this lets us require that the build and tests pass, and that a teammate has approved, before anything can be merged. That enforces our "no direct commits to main" and "every PR gets reviewed" rules instead of relying on everyone remembering them.

The pipeline is defined as code in YAML files under `.github/workflows/`. Pipeline changes therefore go through the same issue → branch → PR → review flow as the rest of our work, and they stay versioned and traceable in the repository's history. Nobody has to configure a separate server through a web interface that the rest of the team can't see.

GitHub Actions also suits our codebase. The backend is a monorepo of independent Node.js 24 / TypeScript microservices, one folder per service under `code/backend/`, each with its own `package.json`, npm scripts (`build`, `type-check`, `test:api`) and `Dockerfile`. With **path filters** and a **matrix strategy** we can build and test only the services that changed, in parallel. Ready-made actions from the GitHub Marketplace (`actions/checkout`, `actions/setup-node`, `docker/build-push-action`) cover almost every step we need, and Docker images can be published to the GitHub Container Registry with the repository's built-in token, so we don't have to manage extra accounts or secrets.

Finally, there is nothing extra to host or pay for. GitHub provides the runners, and our repository is covered by the free minutes for public repositories and GitHub Education. For a student team on a short timeline, that matters a lot: we can spend our time on the product instead of on maintaining CI infrastructure.

### Alternatives we considered

| Criterion | GitHub Actions | Jenkins | GitLab CI/CD | CircleCI |
| --- | --- | --- | --- | --- |
| Integration with our GitHub issues, PRs and board | Native | Via plugins/webhooks | Needs a repo mirror or migration to GitLab | Via GitHub app |
| Infrastructure to maintain | None (hosted runners) | Our own server, updates, plugins | None if we move to GitLab | None |
| Pipeline as code, reviewed in PRs | Yes (`.github/workflows/*.yml`) | Yes (Jenkinsfile), but server config lives outside the repo | Yes (`.gitlab-ci.yml`) | Yes (`.circleci/config.yml`) |
| Cost for our team | Free | Free software, but hosting costs time/money | Free tier, but costs a platform switch | Limited free tier, separate account |
| Learning curve | Low, large community and Marketplace | Higher | Low/medium | Low/medium |

**Jenkins** is very flexible, but we would have to host, secure and update a server ourselves, which adds work without adding value for this project. **GitLab CI/CD** is a strong tool, but it would mean moving our repository, issues and board away from GitHub or keeping a mirror in sync. **CircleCI** works with GitHub, but it adds a second platform and account with a more limited free tier, and gives us nothing GitHub Actions doesn't already do.

### How it fits our workflow

```mermaid
flowchart LR
    A[Issue on project board] --> B[Feature branch]
    B --> C[Pull request]
    C --> D{GitHub Actions:<br/>install, type-check,<br/>build, test, Docker build}
    D -- fails --> B
    D -- passes --> E[Peer review & approval]
    E --> F[Merge to dev]
    F --> G[Publish images / deploy]
```

**In short:** GitHub Actions is integrated with the tools and process we already use, enforces our PR and review rules automatically, keeps the pipeline versioned in our own repository, fits our microservice monorepo, and costs us nothing to run or maintain.

## Using pull requests

How we open, review and merge pull requests, and the ruleset that protects `main` and `dev`, is described on the [Using pull requests](Using-pull-requests) page.
