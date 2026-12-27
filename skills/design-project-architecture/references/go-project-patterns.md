# Go Project and Workspace Patterns

Use these patterns when a design involves a Go module, a Go library with a documentation site, a Go and web desktop application, or a directory of independent Go repositories. They were distilled from maintained Go package, demo, and workspace guides. Adapt them to the target repository; do not copy their paths, versions, or tools as defaults.

## Table of Contents

- [Separate Independent Repositories](#separate-independent-repositories)
- [Define Module Authority](#define-module-authority)
- [Separate Language Minimum From Build Toolchain](#separate-language-minimum-from-build-toolchain)
- [Keep the Library Runtime Small](#keep-the-library-runtime-small)
- [Design Go and Web Desktop Applications](#design-go-and-web-desktop-applications)
- [Plan Dependency and Release Lines](#plan-dependency-and-release-lines)
- [Verify the Delivered Artifact](#verify-the-delivered-artifact)

## Separate Independent Repositories

Do not treat a directory of sibling repositories as a monorepo unless shared tooling, a workspace file, or repository instructions establish one. For each repository, keep these separate:

- applicable instructions, with nested guides overriding workspace defaults;
- Git state, branches, remotes, history, and release tags;
- module roots, `go.work` membership, replacements, and vendoring policy;
- CI, deployment, and generated output.

Discover targets explicitly. A broad scope can mean every direct child Git checkout with a root or nested `go.mod`, excluding vendored copies and build outputs; report each exclusion and its reason. Do not let a reference repository's choices change a target without target-specific evidence. Treat a workspace default target as a routing rule, not as approval to change other repositories.

## Define Module Authority

`go.mod` owns the module path. Keep imports, examples, README commands, site configuration, and generated API documentation aligned with it. Reject configuration that mirrors a different module path instead of silently correcting it.

Place the public package where consumers expect to import it. A root package avoids an extra import segment; move it under a subdirectory only when that path is an intentional consumer decision. Keep build, site, and maintenance code under `internal/` or a command package so it cannot become public API.

A major version of 2 or later changes the import path. Plan it as a consumer migration with a new module path, migration notes, and parallel maintenance if older lines remain supported.

## Separate Language Minimum From Build Toolchain

The `go` directive records the minimum language version that consumers need. A CI matrix, `toolchain` line, or deployment workflow selects the compiler for tests and artifacts. Design these separately:

- Preserve a library's minimum supported Go version unless a dependency, language feature, or support policy requires raising it. State the consumer impact when raising it.
- Test the minimum and a current patched toolchain when both are supported.
- Build deployed artifacts, such as static sites, binaries, and desktop applications, with a patched toolchain. Standard library security fixes reach those artifacts only through the compiler that builds them.
- Let a dependency raise the `go` directive only after reviewing the change and recording it as a compatibility decision.

Keep versions aligned across `go.mod`, CI, deployment workflows, site metadata, and documentation where each represents the same decision. Keep them distinct where the minimum and the build toolchain intentionally differ.

## Keep the Library Runtime Small

Prefer the standard library for a reusable package. Add a runtime dependency only for a clear consumer benefit. Keep website generators, frontend assets, and preview servers out of the package's import graph, and verify that boundary from the module's dependency list rather than from directory names.

For a library with a generated documentation site:

- generate API pages from exported declarations and GoDoc, not hand-maintained copies;
- render checked-in examples as examples, and execute them with the Go toolchain rather than claiming in-browser execution;
- keep site identity in one configuration file and derive repository URLs, base paths, and cache names;
- validate the final site artifact as described in [package-project-patterns.md](package-project-patterns.md#verify-from-the-consumer-boundary).

## Design Go and Web Desktop Applications

A desktop application that combines a Go backend with a web frontend has several coupled contracts:

- **Go methods** exposed to the frontend through generated bindings. The framework's CLI owns generated binding files; regenerate them through that tool instead of editing them.
- **Frontend build** output embedded into the Go binary. The embed path, build output directory, and asset hashes must agree.
- **Framework CLI and Go module versions.** Use a CLI that matches the module version, and record how contributors install it.
- **Frontend tooling.** A bundler major version can raise the required Node.js version and the default browser target. Compare that target with the WebView available on the lowest supported operating system.
- **Native packaging** for each operating system, including signing, bundle identifiers, minimum OS versions, and optional installers.

A browser preview of the frontend lacks the native bridge. Validate native behavior in the built application, and distinguish mock or demonstration behavior from live integrations.

## Plan Dependency and Release Lines

For Go modules, `go.sum` records checksums; it does not lock the build list. Use the selected module graph as evidence for transitive versions, and target approved modules at exact versions instead of blanket upgrades.

Release lines for tag-versioned modules come from the module path, maintenance branches, and tags. Name maintenance branches after the release line they target, and derive the next patch version from that line's latest tag. A private frontend manifest version is not the Go module version.

Keep dependency fixes isolated from unrelated work in the delivered change. When later commits share a branch, report them before review instead of presenting the branch as a pure dependency fix.

## Verify the Delivered Artifact

Choose checks that prove the delivered contract:

- module verification and tidiness for each intended module;
- tests, race tests where concurrency matters, vet, and builds on each supported toolchain;
- runnable examples and GoDoc for public packages;
- final-artifact validation for generated sites;
- vulnerability scanning against the selected build list;
- for desktop applications, the frontend build, native build, embedded asset comparison, bundle signature, and a live smoke test of affected actions;
- platform builds or packaging for each supported operating system, or an explicit record that they were not verified.

A successful `go build` does not prove that a generated site, embedded frontend, native bundle, or deployment workflow works.
