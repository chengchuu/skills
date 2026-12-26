# Reusable GitHub Actions Workflows

Use these workflows as a starting point for npm-based frontend projects that publish a generated
`docs` directory to GitHub Pages and release a public package to npm.

## Prepare the repository

Before adding the workflows, confirm that the project meets these requirements:

- Node.js 22.14.0 or later can install, validate, and build the project.
- `package.json` defines `typecheck`, `lint`, `test`, `docs`, `seo:validate`, `pwa:validate`, and
  `build` scripts.
- The documentation build writes the complete GitHub Pages artifact to `docs`.
- GitHub Pages uses **GitHub Actions** as its deployment source.
- The package exists on npm, and the maintainer can configure a trusted publisher in its settings.
- The published package's `repository.url` in `package.json` matches the GitHub repository running
  the workflow, not an upstream repository or template.

These examples use Node.js 22 and `npm install`. They disable the `actions/setup-node` npm cache.
Adjust script names only when the target project documents a different contract.

The npm publication example uses [trusted publishing](https://docs.npmjs.com/trusted-publishers/)
with OpenID Connect (OIDC), rather than a long-lived npm publishing token. It requires a
GitHub-hosted runner and npm 11.5.1 or later. Check npm's current requirements before adopting the
example.

## Use the common action versions

When updating `.github/workflows/*.yml`, use these action versions.

```yaml
- uses: actions/checkout@v7
- uses: actions/setup-node@v6
- uses: actions/configure-pages@v6
- uses: actions/upload-pages-artifact@v5
- uses: actions/deploy-pages@v5
```

Place dependency installation, validation, and build steps after `actions/setup-node@v6` and
before `actions/configure-pages@v6`.

Configure `actions/setup-node@v6` to use Node.js 22 and disable automatic npm caching:

```yaml
- uses: actions/setup-node@v6
  with:
    node-version: "22"
    package-manager-cache: false
```

Do not use `actions/cache`, the `cache` input, or `cache-dependency-path`.

## Deploy GitHub Pages

Create `.github/workflows/pages.yml` with the following workflow:

```yaml
name: Deploy GitHub Pages

env:
  NODE_VERSION: "22"

on:
  push:
    branches:
      - main
      - "release/v*"
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository
        uses: actions/checkout@v7

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: ${{ env.NODE_VERSION }}
          package-manager-cache: false

      - name: Install dependencies
        run: npm install

      - name: Check types
        run: npm run typecheck

      - name: Lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build documentation
        run: npm run docs

      - name: Validate SEO
        run: npm run seo:validate

      - name: Validate PWA
        run: npm run pwa:validate

      - name: Configure GitHub Pages
        uses: actions/configure-pages@v6

      - name: Upload the Pages artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: docs

      - name: Deploy GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

The `github-pages` environment must allow deployments from both configured branches. The
`workflow_dispatch` trigger permits a manual Pages deployment but does not affect npm publishing.

## Publish the npm package

Create `.github/workflows/publish-npm.yml` with the following workflow:

```yaml
name: Publish npm Package

env:
  NODE_VERSION: "22"

on:
  push:
    branches:
      - "release/v*"

permissions:
  contents: read

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - name: Check out the repository
        uses: actions/checkout@v7

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: ${{ env.NODE_VERSION }}
          package-manager-cache: false
          registry-url: "https://registry.npmjs.org/"

      - name: Set up npm
        run: npm install --global npm@11.18.0

      - name: Install dependencies
        run: npm install

      - name: Check types
        run: npm run typecheck

      - name: Lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build the package
        run: npm run build

      - name: Publish to npm
        run: npm publish --access public
```

The publish job's `id-token: write` permission lets GitHub Actions request an OIDC identity token.
npm checks the workflow identity against the trusted-publisher configuration before authenticating
the publish. This permission applies to the whole job, so review every action and command in it.
The example pins npm 11.18.0 to meet the trusted-publishing requirement; use a supported npm version
that has been validated for the target project.

This workflow publishes only after a push to a branch matching `release/v*`. It does not run for
pushes to `main`, pull requests, or manual dispatches. Protect release branches and update the
package version before pushing a release branch because every successful run reaches the publish
step. The example assumes a new stable version for `latest`. For a prerelease or a backport below
the highest published version, specify the intended dist-tag explicitly, for example `--tag next`
for a prerelease.

For a migration, preserve the repository's existing release triggers, checks, package preparation,
and cleanup unless the change explicitly includes them. Remove npm token authentication from the
npm publish path: npm can fall back to traditional authentication, making a successful publish
alone insufficient to prove that OIDC was used. GitHub Packages uses separate authentication;
retain credentials needed by that registry.

The example publishes only to npm. Add GitHub Packages publication or release tags only when the
target repository defines and validates those policies separately. For public packages published
from public GitHub repositories with trusted publishing, npm automatically generates provenance
unless it is disabled.

### Configure the trusted publisher

Once the workflow file exists in the repository and a release is ready, add a GitHub Actions
trusted publisher in the package's npm settings. Enter the repository owner, repository name, and
workflow filename `publish-npm.yml`. If the publish job uses a GitHub environment, enter its
matching name; the example above does not use one.

Enable direct `npm publish` for this workflow. To require maintainer approval instead, leave direct
publishing disabled and replace the publish command with `npm stage publish --access public`.
[Staged publishing](https://docs.npmjs.com/staged-publishing/) requires npm 11.15.0 or later.
The staged version is not public until a maintainer approves it with two-factor authentication.

A new trusted-publisher configuration must complete its first successful publish within two days.
If it expires before validation, delete the expired configuration and create a new one.

## Verify the setup

Before pushing either workflow:

1. Run every referenced npm script locally.
2. Confirm that `npm run docs` creates the `docs` directory.
3. Confirm that `npm pack --dry-run` contains the intended package files.
4. Review repository and environment branch-protection rules.
5. Check that the publish job has the required OIDC permission. Before releasing, confirm that the
   trusted-publisher settings match the workflow.

After an authorized release, check the workflow logs and confirm that npm resolves the package
to the public npm registry, including any scope-specific registry setting. Replace `YOUR_PACKAGE`
and `YOUR_VERSION` with the package name and exact released version:

```bash
npm view YOUR_PACKAGE@YOUR_VERSION version
npm view YOUR_PACKAGE@YOUR_VERSION dist-tags --json
npm view YOUR_PACKAGE@YOUR_VERSION dist.attestations --json
```

Check that the intended dist-tag points to that version. When provenance is expected, check the
`provenance` entry in `dist.attestations` and compare the linked build with the release workflow.
A **Valid** trusted-publisher status alone does not confirm that the intended version is available
in the registry. If a release only partly succeeds or registry results lag, inspect the published
version and the remaining cleanup, registry, and tagging steps before deciding how to recover.
Do not blindly repeat the publish.

Once trusted publishing is verified, review whether to restrict token-based publishing and revoke
unused npm tokens. Check whether another workflow still uses a token before revoking it.

When testing a newer npm version, review blocked dependency install scripts individually and
validate the packed package in a consumer. Keep dependency audit findings separate from the
authentication migration.
