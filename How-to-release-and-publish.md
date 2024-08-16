## 1. Create a GitHub release

1. Sync `main` hotfixes to `dev` and create a new release branch from `dev`:

```bash
   git checkout main
   git pull
   git checkout dev
   git pull
   git merge main
   git checkout -b release/version-<major_minor_patch>
```

2. Bump version number in `package.json` with the [semantic versioning](https://semver.org/) format (e.g. 0.2.0). Run one of the following commands:

```bash
   npm version patch
   npm version minor
   npm version major
```

3. `git push --set-upstream origin release/version-<major_minor_patch>`
4. Create a PR from release branch to `main`
5. Merge PR
6. Create a PR from `main` to `dev`
7. Merge PR
8. Create a tag on `main` with the version number (e.g. v0.2.0)
9. Create a release on GitHub with the tag and generate release notes from the PRs

## 2. Publish to npm


1. Get latest main, build and publish
```bash
   git checkout main
   git pull
   pnpm build
   npm publish
```