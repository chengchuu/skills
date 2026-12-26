# GitHub Actions Workflow Examples

Use these versioned examples with the [workflow validation checklist](github-actions-delivery.md#adapt-and-verify). Adapt them to the target repository rather than treating them as universal defaults.

Both workflows assume GitHub-hosted runners and Node.js 22.14.0 or later. The YAML specifies the action versions, npm commands, and cache settings.

## GitHub Pages

The `.github/workflows/pages.yml` example uses GitHub Actions as the Pages deployment source and expects the documentation build to produce `docs`.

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

The `github-pages` environment must allow the configured branches. Manual Pages deployment does not trigger npm publication.

## npm Trusted Publishing

The `.github/workflows/publish-npm.yml` example uses [npm trusted publishing](github-actions-delivery.md#npm-trusted-publishing). Register `publish-npm.yml` without an environment and allow direct `npm publish`. Protect `release/v*` and update the package version before pushing to a matching branch.

The example assumes a new stable version for `latest`. For a prerelease or a backport below the highest published version, specify the intended dist-tag explicitly, for example `--tag next` for a prerelease.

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

## Registry Checks

After an authorized release, confirm that npm resolves the package to the intended registry, including any scope-specific setting. Replace `YOUR_PACKAGE` and `YOUR_VERSION` with the package name and exact released version:

```bash
npm view YOUR_PACKAGE@YOUR_VERSION version
npm view YOUR_PACKAGE@YOUR_VERSION dist-tags --json
npm view YOUR_PACKAGE@YOUR_VERSION dist.attestations --json
```

Check that the intended dist-tag points to that version. When provenance is expected, check the `provenance` entry in `dist.attestations` and compare the linked build with the release workflow.
