# Contributing

- One change per pull request. It's squash-merged; its title becomes the commit.
- The title is a [Conventional Commit](https://www.conventionalcommits.org) and decides the release: `fix:` patch, `feat:` minor, `!` or a `BREAKING CHANGE:` footer breaking (a minor below 1.0, a major after); `chore:`, `docs:`, `test:`, `refactor:`, `ci:` release nothing.
- A module is released on merge, an app by hand (Actions > release). Never bump a version by hand; for a specific one, push a tag: `git tag v1.0.0 && git push origin v1.0.0`.
- Commit the lockfile with a change of dependencies ([how](https://github.com/velumbra/.github#lockfiles)).
- Before pushing, what CI runs: `pnpm lint && pnpm format:check && pnpm build && pnpm typecheck && pnpm run --if-present test`.

## Set up a repository on its own

You need Node 26, pnpm 12 and a classic GitHub token with only `read:packages`, for the `@velumbra` packages. In your `~/.npmrc`:

```ini
@velumbra:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=<token>
```

Then, in the repository's folder:

```sh
cp pnpm-standalone.yaml pnpm-workspace.yaml   # git ignores the copy
pnpm install
```

Apps need more: see their README.
