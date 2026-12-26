# GitHub Actions Delivery

Use this guidance when an architecture defines GitHub Actions validation, GitHub Pages deployment, npm publication, workflow permissions, or release triggers. Preserve established repository scripts, artifact boundaries, branch policy, environments, registries, and authentication unless the task explicitly changes them.

## Package-Manager Boundary

Use `pnpm install`, `pnpm add`, `pnpm update`, and `pnpm remove` only for local dependency operations. Assume each developer provisions the required tools; do not add a `packageManager` field, Corepack bootstrap, or repository-owned package-manager installer merely to enforce the preference.

Use npm for local development and lifecycle commands, such as `npm run <script>` and `npm pack`. Do not recommend `pnpm run`, `pnpm exec`, or generic local development with pnpm.

In GitHub Actions, install dependencies with:

```bash
npm install
```

Run package scripts with `npm run <script>`. Do not use `npm ci`, and do not enable the `actions/setup-node` npm cache. Keep scripts package-manager-independent so local and online `npm run <script>` commands exercise the same maintained behavior.

Preserve the target repository's lockfile policy. Do not require, generate, remove, or rewrite a lockfile solely to implement this split, and do not remove an existing `packageManager` field unless that cleanup is explicitly in scope. For a greenfield project with no lockfile policy, leave tracking as an explicit team decision; do not infer it from local pnpm dependency operations or online `npm install` usage.

## Separate Side-Effect Boundaries

Keep generated-site deployment and package publication in separate workflows or equivalently isolated jobs. They have different triggers, permissions, environments, artifacts, credentials, and rollback behavior. A manual Pages deployment must not imply package publication.

### GitHub Pages

Use repository-approved branch or manual triggers. Before deployment:

1. check out the intended revision and set up the repository's supported Node.js version;
2. run `npm install`;
3. run the applicable type, lint, test, documentation, SEO, PWA, and other maintained validation scripts;
4. confirm the complete generated site exists at the repository-defined output path;
5. configure Pages, upload exactly that artifact, and deploy through the protected Pages environment.

Grant only the permissions required by the selected Pages actions, normally read access to repository contents plus Pages and identity-token write access for the deployment job. Serialize deployments with a repository-appropriate concurrency group and avoid cancelling an active deployment unless the project has validated that behavior. Keep the deployment environment URL derived from the deployment result.

### Package Publication

Trigger publication only from the repository's deliberate, protected release event, such as an approved release branch or tag. Pull requests, ordinary development branches, and unrelated manual dispatches must not reach the publish step.

Before publication:

1. run `npm install` and every required validation script;
2. build the package and validate its public entry points;
3. inspect the packed contents and confirm the intended version, files, declarations, and metadata;
4. publish only after all preceding gates succeed.

Default repository permissions to read-only. Grant write permissions only to the job that requires them. Limit registry credentials to the steps that need them, using the repository's approved secret or trusted-publishing contract. Never place credentials in tracked configuration or logs.

Decide separately which registries to publish to, whether to include provenance, and whether to create releases or push tags. Do not grant permissions for one target just because another is configured.

### npm Trusted Publishing

With [trusted publishing](https://docs.npmjs.com/trusted-publishers/), npm uses OpenID Connect (OIDC) to verify the identity of a specific GitHub Actions workflow instead of relying on a long-lived publishing token. Verify current runner, Node.js, and npm requirements before choosing this approach.

1. Preserve release triggers, checks, package preparation, and cleanup during migration. Remove npm publishing tokens from the npm publish path to prevent fallback to token authentication. Keep credentials for GitHub Packages and other registries separate.
2. Grant `id-token: write` only to the job that requests the identity token. This permission covers every step in that job. Review its actions and commands, and isolate publishing where practical.
3. Confirm that the package exists on npm and its `package.json` field `repository.url` matches the publishing GitHub repository. Once the workflow exists and a release is ready, register the GitHub owner, repository, workflow filename, and optional environment in the package's npm settings. For reusable workflows, register the caller and grant `id-token: write` to both the calling and called workflows. The first successful publish must occur within two days. If the configuration expires, delete it and create a new one.
4. Allow direct `npm publish` only for direct releases. To require approval, disable direct publishing and use [`npm stage publish`](https://docs.npmjs.com/staged-publishing/) with npm 11.15.0 or later. Wait for a maintainer to approve the staged version with two-factor authentication before checking the public release.
5. After an authorized release, compare the workflow logs with the [registry checks](github-actions-workflow-examples.md#registry-checks). Confirm the version, dist-tag, and expected provenance. npm generates provenance by default for public packages published this way from public repositories. A **Valid** publisher status alone does not confirm that the intended version is available.
6. After verification, review whether to restrict token-based publishing. Check for other consumers before revoking unused tokens.

Do not publish, tag, or revoke credentials merely to validate an architecture. If a release partially succeeds, inspect each registry and subsequent cleanup or tagging step before deciding how to recover; do not blindly repeat a publish.

### Dependency Install Policy Changes

When a new npm version changes install-time security behavior, assess it separately from the publishing authentication migration. Test the target repository in an isolated checkout with its supported runtime and package-manager policy. Review blocked dependency scripts and any policy changes individually; do not approve scripts merely to silence warnings. Check the packed artifact and consumer behavior as well as the project's tests, and track dependency audit findings separately from the OIDC migration.

## Adapt and Verify

Derive Node.js versions, action versions, workflow filenames, triggers, branches, script names, artifact paths, environments, registries, access levels, and authentication from the target repository and current official platform contracts. Do not copy template values when the project differs.

Before enabling a workflow:

- run every referenced script locally with `npm run <script>`;
- verify the generated Pages artifact under its production base path;
- inspect the package with `npm pack --dry-run` or an equivalent non-publishing command;
- review branch and environment protection plus workflow permissions;
- confirm publish credentials are available only through the selected authentication boundary;
- test trigger conditions without deploying, publishing, tagging, or creating releases unless explicitly authorized.

Any failed validation must prevent the corresponding deployment or publication. Validate the artifact users receive, not only the source build or workflow syntax.
