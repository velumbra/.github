# .github

Velumbra's defaults for every repo (profile, `CONTRIBUTING.md`, `SECURITY.md`, issue and pull request forms), the shared workflows and the Dependabot files to copy (`dependabot/`).

| Workflow           | Does                                                                         |
| ------------------ | ---------------------------------------------------------------------------- |
| `node.yml`         | Lint, format, build, typecheck, tests; checks the pull request title         |
| `release.yml`      | semantic-release: tag, GitHub release, optionally publish to GitHub Packages |
| `docker-image.yml` | Image to `ghcr.io`, tagged with the release                                  |

A repo calls them from its `.github/workflows/ci.yml`, pinned to a release; Actions → New workflow offers it ready-made (`workflow-templates/`, library or app):

```yaml
jobs:
  check:
    uses: velumbra/.github/.github/workflows/node.yml@v0.5.2
    secrets:
      PACKAGES_TOKEN: ${{ secrets.PACKAGES_TOKEN }}
```

Inputs are described in each workflow.

## Lockfiles

Each repo commits its `pnpm-lock.yaml`, and CI installs exactly that. After changing dependencies in `package.json`, in the repo's folder:

```sh
pnpm install --lockfile-only --ignore-workspace
```

`.github/workflows/actions.lock` does the same for the actions, here and in each repo that uses any itself: it names the commit that runs, whatever a tag points to later. After changing a `uses:` (Dependabot does it itself), with `gh extension install github/gh-actions-lock`:

```sh
gh actions-lock
```

## Dependency updates

Dependabot reads its settings from each repo: copy `dependabot/library.yml` or `dependabot/app.yml` there as `.github/dependabot.yml`. Once a week it opens one pull request for all minor and patch updates and one for each major.

A new minor of one of our own packages below 1.0 is breaking. Where it is a peer dependency, it is breaking for the repo that takes it too: change the pull request's title to `feat(deps)!: …` before merging, or it is released as a patch.

## The token

`PACKAGES_TOKEN` is a classic personal access token with only `read:packages`: it lets a repo install the other repos' packages. On the Free plan private repos can't use an organization's secrets, so each has it itself, and twice, as Dependabot has secrets of its own:

```sh
gh secret set PACKAGES_TOKEN --repo velumbra/<repo>
gh secret set PACKAGES_TOKEN --repo velumbra/<repo> --app dependabot
```
