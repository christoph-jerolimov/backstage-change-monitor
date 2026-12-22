# Backstage Release 1.59.0-next.0 changelog

Changes between 1.58.0 and 1.59.0-next.0 — 2 added, 0 removed, 185 upgraded, 39 unchanged packages.

## Summary

- [Newly added packages](#newly-added-packages): 2 packages
- [Breaking changes](#breaking-changes): 6 packages
- [0.x patch version bumps](#0x-patch-version-bumps): 44 packages
- [Other patch version bumps](#other-patch-version-bumps): 11 packages
- [Excluded dependency updates](#excluded-dependency-updates): 124 packages

## Table of contents

- [Newly added packages](#newly-added-packages)
  - [`@backstage/cli-module-report-api` (new, 0.0.1-next.0)](#backstagecli-module-report-api-new-001-next0)
  - [`@backstage/repo-tools-defaults` (new, 0.0.1-next.0)](#backstagerepo-tools-defaults-new-001-next0)
- [Breaking changes](#breaking-changes)
  - [`@backstage/backend-defaults` (0.20.0 → 0.20.1-next.0)](#backstagebackend-defaults-0200--0201-next0)
  - [`@backstage/backend-plugin-api` (1.12.1 → 1.13.0-next.0)](#backstagebackend-plugin-api-1121--1130-next0)
  - [`@backstage/backend-test-utils` (1.13.0 → 1.14.0-next.0)](#backstagebackend-test-utils-1130--1140-next0)
  - [`@backstage/cli-module-migrate` (0.2.4 → 0.2.5-next.0)](#backstagecli-module-migrate-024--025-next0)
  - [`@backstage/cli-node` (0.4.0 → 0.5.0-next.0)](#backstagecli-node-040--050-next0)
  - [`@backstage/plugin-events-node` (0.5.1 → 0.5.2-next.0)](#backstageplugin-events-node-051--052-next0)
- [0.x patch version bumps](#0x-patch-version-bumps)
  - [`@backstage/backend-dynamic-feature-service` (0.9.0 → 0.9.1-next.0)](#backstagebackend-dynamic-feature-service-090--091-next0)
  - [`@backstage/cli` (0.37.0 → 0.37.1-next.0)](#backstagecli-0370--0371-next0)
  - [`@backstage/cli-common` (0.4.0 → 0.4.1-next.0)](#backstagecli-common-040--041-next0)
  - [`@backstage/cli-module-build` (0.2.0 → 0.2.1-next.0)](#backstagecli-module-build-020--021-next0)
  - [`@backstage/cli-module-config` (0.1.10 → 0.1.11-next.0)](#backstagecli-module-config-0110--0111-next0)
  - [`@backstage/cli-module-eslint` (0.1.1 → 0.1.2-next.0)](#backstagecli-module-eslint-011--012-next0)
  - [`@backstage/cli-module-github` (0.1.7 → 0.1.8-next.0)](#backstagecli-module-github-017--018-next0)
  - [`@backstage/cli-module-info` (0.1.7 → 0.1.8-next.0)](#backstagecli-module-info-017--018-next0)
  - [`@backstage/cli-module-maintenance` (0.1.8 → 0.1.9-next.0)](#backstagecli-module-maintenance-018--019-next0)
  - [`@backstage/cli-module-new` (0.1.10 → 0.1.11-next.0)](#backstagecli-module-new-0110--0111-next0)
  - [`@backstage/cli-module-test-jest` (0.1.9 → 0.1.10-next.0)](#backstagecli-module-test-jest-019--0110-next0)
  - [`@backstage/cli-module-translations` (0.1.7 → 0.1.8-next.0)](#backstagecli-module-translations-017--018-next0)
  - [`@backstage/core-components` (0.18.17 → 0.18.18-next.0)](#backstagecore-components-01817--01818-next0)
  - [`@backstage/create-app` (0.9.5 → 0.9.6-next.0)](#backstagecreate-app-095--096-next0)
  - [`@backstage/eslint-plugin` (0.4.0 → 0.4.1-next.0)](#backstageeslint-plugin-040--041-next0)
  - [`@backstage/plugin-api-docs` (0.14.10 → 0.14.11-next.0)](#backstageplugin-api-docs-01410--01411-next0)
  - [`@backstage/plugin-app` (0.6.2 → 0.6.3-next.0)](#backstageplugin-app-062--063-next0)
  - [`@backstage/plugin-app-visualizer` (0.2.11 → 0.2.12-next.0)](#backstageplugin-app-visualizer-0211--0212-next0)
  - [`@backstage/plugin-auth-backend` (0.32.0 → 0.32.1-next.0)](#backstageplugin-auth-backend-0320--0321-next0)
  - [`@backstage/plugin-auth-backend-module-gitlab-provider` (0.4.10 → 0.4.11-next.0)](#backstageplugin-auth-backend-module-gitlab-provider-0410--0411-next0)
  - [`@backstage/plugin-catalog-backend-module-aws` (0.4.31 → 0.4.32-next.0)](#backstageplugin-catalog-backend-module-aws-0431--0432-next0)
  - [`@backstage/plugin-catalog-backend-module-gcp` (0.3.26 → 0.3.27-next.0)](#backstageplugin-catalog-backend-module-gcp-0326--0327-next0)
  - [`@backstage/plugin-catalog-backend-module-github` (0.14.4 → 0.14.5-next.0)](#backstageplugin-catalog-backend-module-github-0144--0145-next0)
  - [`@backstage/plugin-catalog-backend-module-gitlab` (0.8.12 → 0.8.13-next.0)](#backstageplugin-catalog-backend-module-gitlab-0812--0813-next0)
  - [`@backstage/plugin-catalog-backend-module-msgraph` (0.10.9 → 0.10.10-next.0)](#backstageplugin-catalog-backend-module-msgraph-0109--01010-next0)
  - [`@backstage/plugin-catalog-graph` (0.7.0 → 0.7.1-next.0)](#backstageplugin-catalog-graph-070--071-next0)
  - [`@backstage/plugin-catalog-import` (0.13.21 → 0.13.22-next.0)](#backstageplugin-catalog-import-01321--01322-next0)
  - [`@backstage/plugin-catalog-unprocessed-entities` (0.2.38 → 0.2.39-next.0)](#backstageplugin-catalog-unprocessed-entities-0238--0239-next0)
  - [`@backstage/plugin-config-schema` (0.1.87 → 0.1.88-next.0)](#backstageplugin-config-schema-0187--0188-next0)
  - [`@backstage/plugin-devtools` (0.1.46 → 0.1.47-next.0)](#backstageplugin-devtools-0146--0147-next0)
  - [`@backstage/plugin-devtools-backend` (0.5.24 → 0.5.25-next.0)](#backstageplugin-devtools-backend-0524--0525-next0)
  - [`@backstage/plugin-events-backend-module-aws-sqs` (0.4.29 → 0.4.30-next.0)](#backstageplugin-events-backend-module-aws-sqs-0429--0430-next0)
  - [`@backstage/plugin-events-backend-module-github` (0.5.1 → 0.5.2-next.0)](#backstageplugin-events-backend-module-github-051--052-next0)
  - [`@backstage/plugin-home` (0.9.13 → 0.9.14-next.0)](#backstageplugin-home-0913--0914-next0)
  - [`@backstage/plugin-kubernetes-backend` (0.22.0 → 0.22.1-next.0)](#backstageplugin-kubernetes-backend-0220--0221-next0)
  - [`@backstage/plugin-mcp-actions-backend` (0.2.5 → 0.2.6-next.0)](#backstageplugin-mcp-actions-backend-025--026-next0)
  - [`@backstage/plugin-mui-to-bui` (0.2.14 → 0.2.15-next.0)](#backstageplugin-mui-to-bui-0214--0215-next0)
  - [`@backstage/plugin-notifications` (0.6.3 → 0.6.4-next.0)](#backstageplugin-notifications-063--064-next0)
  - [`@backstage/plugin-org` (0.8.2 → 0.8.3-next.0)](#backstageplugin-org-082--083-next0)
  - [`@backstage/plugin-scaffolder-backend-module-bitbucket-server` (0.2.29 → 0.2.30-next.0)](#backstageplugin-scaffolder-backend-module-bitbucket-server-0229--0230-next0)
  - [`@backstage/plugin-signals-backend` (0.3.22 → 0.3.23-next.0)](#backstageplugin-signals-backend-0322--0323-next0)
  - [`@backstage/plugin-user-settings` (0.9.10 → 0.9.11-next.0)](#backstageplugin-user-settings-0910--0911-next0)
  - [`@backstage/repo-tools` (0.20.0 → 0.20.1-next.0)](#backstagerepo-tools-0200--0201-next0)
  - [`@backstage/ui` (0.20.1 → 0.20.2-next.0)](#backstageui-0201--0202-next0)
- [Other patch version bumps](#other-patch-version-bumps)
  - [`@backstage/config-loader` (1.11.6 → 1.11.7-next.0)](#backstageconfig-loader-1116--1117-next0)
  - [`@backstage/core-app-api` (1.20.9 → 1.20.10-next.0)](#backstagecore-app-api-1209--12010-next0)
  - [`@backstage/plugin-catalog` (2.2.0 → 2.2.1-next.0)](#backstageplugin-catalog-220--221-next0)
  - [`@backstage/plugin-catalog-backend` (4.1.0 → 4.1.1-next.0)](#backstageplugin-catalog-backend-410--411-next0)
  - [`@backstage/plugin-catalog-react` (4.1.0 → 4.1.1-next.0)](#backstageplugin-catalog-react-410--411-next0)
  - [`@backstage/plugin-scaffolder` (1.41.1 → 1.41.2-next.0)](#backstageplugin-scaffolder-1411--1412-next0)
  - [`@backstage/plugin-scaffolder-react` (3.1.0 → 3.1.1-next.0)](#backstageplugin-scaffolder-react-310--311-next0)
  - [`@backstage/plugin-search` (1.8.1 → 1.8.2-next.0)](#backstageplugin-search-181--182-next0)
  - [`@backstage/plugin-search-react` (1.13.0 → 1.13.1-next.0)](#backstageplugin-search-react-1130--1131-next0)
  - [`@backstage/plugin-techdocs` (1.20.1 → 1.20.2-next.0)](#backstageplugin-techdocs-1201--1202-next0)
  - [`@backstage/plugin-techdocs-backend` (2.5.0 → 2.5.1-next.0)](#backstageplugin-techdocs-backend-250--251-next0)
- [Excluded dependency updates](#excluded-dependency-updates)

## Newly added packages

### `@backstage/cli-module-report-api` (new, [0.0.1-next.0](../../changelogs/@backstage/cli-module-report-api.md#001-next0))

#### 0.0.1-next.0

##### Patch Changes

- [`d0cd19e`](https://github.com/backstage/backstage/commit/d0cd19e): Added a CLI module that provides the `api-reports` command for generating API, CLI and SQL reports.

### `@backstage/repo-tools-defaults` (new, [0.0.1-next.0](../../changelogs/@backstage/repo-tools-defaults.md#001-next0))

#### 0.0.1-next.0

##### Patch Changes

- [`2114da9`](https://github.com/backstage/backstage/commit/2114da9): Added the default set of CLI modules for the `backstage-repo-tools` CLI.

## Breaking changes

### `@backstage/backend-defaults` (0.20.0 → [0.20.1-next.0](../../changelogs/@backstage/backend-defaults.md#0201-next0))

#### 0.20.1-next.0

##### Patch Changes

- [`5d64e02`](https://github.com/backstage/backstage/commit/5d64e02): The alpha Actions Registry and its test utilities now accept schemas directly in `register` if they support Standard Schema validation and Standard JSON Schema conversion to draft-07. Upgrade the backend registry before deploying plugins that pass schemas directly. Zod v3 callbacks are deprecated.

  **BREAKING ALPHA**: If you supply explicit type arguments to `register`, remove them so TypeScript can infer the schema types. The types `ActionsRegistryActionOptions`, `ActionsRegistryActionContext`, and `ActionsRegistryActionExample` now take one type argument for the entire `schema` object. Existing calls with inferred Zod callbacks continue to work.

  The registry validates input and secrets before the handler runs and validates the handler's output before returning it. Each step applies any transformations defined by the schema. Discovery schemas and examples describe the values callers send and receive.

  **BREAKING PRODUCERS**: Custom implementations and mocks of `ActionsRegistryService` must support both forms of `register`. Check for `~standard` on the input schema before treating it as a callback. Some Standard Schema implementations are functions.

- [`fba12b4`](https://github.com/backstage/backstage/commit/fba12b4): Added a `backend.auth.pluginTokenAlgorithm` configuration option for the algorithm used when minting plugin-to-plugin tokens with the database key store. Defaults to ES256. Set it to ML-DSA-65 if your runtime supports that algorithm (Node 24+); the backend probes key generation at startup and rejects algorithms the runtime cannot use. Invalid algorithm names are also rejected at startup. Static `pluginKeyStore` keys continue to use each key's own `algorithm` setting for both key loading and token minting; values outside the supported allowlist (previously accepted as free-form strings) now stop the backend at startup.

### `@backstage/backend-plugin-api` (1.12.1 → [1.13.0-next.0](../../changelogs/@backstage/backend-plugin-api.md#1130-next0))

#### 1.13.0-next.0

##### Minor Changes

- [`5d64e02`](https://github.com/backstage/backstage/commit/5d64e02): The alpha Actions Registry and its test utilities now accept schemas directly in `register` if they support Standard Schema validation and Standard JSON Schema conversion to draft-07. Upgrade the backend registry before deploying plugins that pass schemas directly. Zod v3 callbacks are deprecated.

  **BREAKING ALPHA**: If you supply explicit type arguments to `register`, remove them so TypeScript can infer the schema types. The types `ActionsRegistryActionOptions`, `ActionsRegistryActionContext`, and `ActionsRegistryActionExample` now take one type argument for the entire `schema` object. Existing calls with inferred Zod callbacks continue to work.

  The registry validates input and secrets before the handler runs and validates the handler's output before returning it. Each step applies any transformations defined by the schema. Discovery schemas and examples describe the values callers send and receive.

  **BREAKING PRODUCERS**: Custom implementations and mocks of `ActionsRegistryService` must support both forms of `register`. Check for `~standard` on the input schema before treating it as a callback. Some Standard Schema implementations are functions.

### `@backstage/backend-test-utils` (1.13.0 → [1.14.0-next.0](../../changelogs/@backstage/backend-test-utils.md#1140-next0))

#### 1.14.0-next.0

##### Minor Changes

- [`5d64e02`](https://github.com/backstage/backstage/commit/5d64e02): The alpha Actions Registry and its test utilities now accept schemas directly in `register` if they support Standard Schema validation and Standard JSON Schema conversion to draft-07. Upgrade the backend registry before deploying plugins that pass schemas directly. Zod v3 callbacks are deprecated.

  **BREAKING ALPHA**: If you supply explicit type arguments to `register`, remove them so TypeScript can infer the schema types. The types `ActionsRegistryActionOptions`, `ActionsRegistryActionContext`, and `ActionsRegistryActionExample` now take one type argument for the entire `schema` object. Existing calls with inferred Zod callbacks continue to work.

  The registry validates input and secrets before the handler runs and validates the handler's output before returning it. Each step applies any transformations defined by the schema. Discovery schemas and examples describe the values callers send and receive.

  **BREAKING PRODUCERS**: Custom implementations and mocks of `ActionsRegistryService` must support both forms of `register`. Check for `~standard` on the input schema before treating it as a callback. Some Standard Schema implementations are functions.

### `@backstage/cli-module-migrate` (0.2.4 → [0.2.5-next.0](../../changelogs/@backstage/cli-module-migrate.md#025-next0))

#### 0.2.5-next.0

##### Patch Changes

- [`7cbf0ab`](https://github.com/backstage/backstage/commit/7cbf0ab): `versions:bump` no longer fails when the lockfile can't be read, for example when a build system manages the installs. It warns and skips the report of possibly breaking updates instead.
- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-node` (0.4.0 → [0.5.0-next.0](../../changelogs/@backstage/cli-node.md#050-next0))

#### 0.5.0-next.0

##### Minor Changes

- [`ebc4a7b`](https://github.com/backstage/backstage/commit/ebc4a7b): Added an experimental package manager API in the new `@backstage/cli-node/alpha` entry point. `detectPackageManager()` returns the `PackageManager` of a workspace, which installs dependencies, runs scripts, packs packages, fetches package information, and reads the lockfile. When a signal ends a command that it runs, it rejects with an error that has the name of the signal in its `signal` property. Yarn and pnpm are supported, and pnpm requires version 11.28 or a later 11.x release, or 12.7 or later. The pnpm version is checked the first time pnpm runs, so detecting the package manager and reading the lockfile work where pnpm is not installed. The package manager is picked from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, then from the lockfile, then from `pnpm-workspace.yaml` or the `workspaces` field. The API may change in any release while it is experimental.

  **BREAKING**: The package now has an `exports` field in its `package.json`, which comes with the new entry point. Imports of files inside the package, such as `@backstage/cli-node/dist/...`, no longer work.

- [`b260675`](https://github.com/backstage/backstage/commit/b260675): **BREAKING**: `GitUtils.listChangedFiles` now only lists files inside the workspace root, with paths relative to it, and `GitUtils.readFileAtRef` reads paths relative to the workspace root. Tracked changes and the files at a ref previously used paths relative to the root of the git repository, which made the `--since` option of `repo build`, `repo test`, and `repo lint` miss committed and uncommitted changes to tracked files when the workspace root is in a subdirectory of the repository. Paths with other characters than ASCII are also no longer quoted and escaped. Otherwise nothing changes when the workspace root is the root of the repository.

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): `isMonoRepo` now also recognizes a workspace that declares its packages in `pnpm-workspace.yaml`, as groundwork for pnpm support. `PackageGraph.listTargetPackages` reads the packages of such a workspace from that file also when the root `package.json` has a `workspaces` field, lists only the packages inside a Backstage installation that is in a subdirectory of the workspace, and lists a directory that is not the root of a workspace as a single package. `detectPackageManager` now reads the `packageManager` and `devEngines.packageManager` fields of the root `package.json` before the lockfiles, like the lookup of the workspace root does. Yarn is still the only supported package manager, and is also used for a project that names another one.
- [`ebc4a7b`](https://github.com/backstage/backstage/commit/ebc4a7b): The `Lockfile` class is now called `YarnLockfile`, since it only reads `yarn.lock` files. `Lockfile` is still exported as a deprecated alias, so existing imports keep working.
- [`ebc4a7b`](https://github.com/backstage/backstage/commit/ebc4a7b): `PackageGraph.listChangedPackages` with `analyzeLockfile` now treats every package as changed when the changed lockfile can't be compared with the one at the given ref. This includes a changed lockfile of another package manager, such as a `pnpm-lock.yaml` in a Yarn workspace, which was previously ignored. The `--since` option of `repo build`, `repo test`, and `repo lint` uses this.

### `@backstage/plugin-events-node` (0.5.1 → [0.5.2-next.0](../../changelogs/@backstage/plugin-events-node.md#052-next0))

#### 0.5.2-next.0

##### Patch Changes

- [`d908992`](https://github.com/backstage/backstage/commit/d908992): Set `instances: 'all'` when subscribing to deliver each event to every active instance of the subscriber. By default, instances with the same subscriber ID continue to share the work.

  **BREAKING PRODUCERS**: If you provide a custom `EventsService`, make sure it delivers each event to every subscribed instance when `instances: 'all'` is set. The Signals backend relies on this behavior to reach clients connected to different instances.

## 0.x patch version bumps

### `@backstage/backend-dynamic-feature-service` (0.9.0 → [0.9.1-next.0](../../changelogs/@backstage/backend-dynamic-feature-service.md#091-next0))

#### 0.9.1-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): The dynamic plugins root directory is now resolved from the root of the Backstage installation, while modules shared with the backend are still resolved from the root of the workspace. The two differ in a pnpm workspace with the Backstage installation in a subdirectory. In a Yarn workspace both are the same directory, so nothing changes.
- [`ef099c5`](https://github.com/backstage/backstage/commit/ef099c5): This package no longer depends on `@backstage/cli-node`, so that the libraries that the CLI uses to read pnpm lockfiles stay out of backend installs. The `BackstagePackageJson`, `PackageRole`, and `PackagePlatform` types that the API of this package refers to are now exported from it.

### `@backstage/cli` (0.37.0 → [0.37.1-next.0](../../changelogs/@backstage/cli.md#0371-next0))

#### 0.37.1-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-common` (0.4.0 → [0.4.1-next.0](../../changelogs/@backstage/cli-common.md#041-next0))

#### 0.4.1-next.0

##### Patch Changes

- [`58649be`](https://github.com/backstage/backstage/commit/58649be): Added an alpha entry point, `@backstage/cli-common/alpha`, that exports `detectProjectPackageManager` and `detectProjectWorkspace`. They decide the package manager of a project, and the kind of workspace that a directory is the root of, from its `package.json` file, lockfiles, and `pnpm-workspace.yaml` file in the same way as the lookup of the workspace root in `targetPaths`.
- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): `targetPaths` now has two roots. `workspaceRootDir` is the root of the package manager workspace, and `installationRootDir` is the root of the Backstage installation. `targetPaths` finds the root of a pnpm workspace through its `pnpm-workspace.yaml` file, and inside a pnpm workspace the nearest directory with a `backstage.json` file is the root of a Backstage installation. In a Yarn workspace both roots are the workspace root, and a Yarn project inside a pnpm workspace is a workspace of its own. `backstageJsonPath` is the `backstage.json` file in the installation root, and `resolveWorkspaceRoot` and `resolveInstallationRoot` resolve paths relative to each root.

  The workspace root is now also found through a `pnpm-workspace.yaml` file with a `packages` field. Below such a file, a `workspaces` field in a directory that is not a Yarn project no longer starts a workspace of its own.

  `rootDir` and `resolveRoot` are deprecated. They keep returning the workspace root, as does the deprecated `findPaths`, so switch to whichever of the two roots you need. `overrideTargetPaths` accepts `workspaceRootDir`, `installationRootDir`, and `backstageJsonPath` options.

### `@backstage/cli-module-build` (0.2.0 → [0.2.1-next.0](../../changelogs/@backstage/cli-module-build.md#021-next0))

#### 0.2.1-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): `package start --link` now also accepts a linked workspace that declares its packages in `pnpm-workspace.yaml`, as groundwork for pnpm support. In a Yarn project that file is not read.
- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Frontend builds no longer fail under the pnpm `isolated` node linker when a default module federation shared dependency is only available through the packages that pnpm hoists for its own use. Such a dependency is now skipped, as when it is not installed, and is shared again once the app declares it. The large dependencies of the initial page load also get one chunk per package under the `isolated` linker, as with the other linkers, rather than a single chunk for all of them.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): In pnpm projects, the dist workspace that `build-workspace` and backend package builds create now has what `pnpm install --frozen-lockfile` needs: `pnpm-workspace.yaml`, the patch files and the pnpmfiles that the install reads, and a `pnpm-lock.yaml` without the dependencies of bundled packages such as the app, and without the workspace packages that the dist workspace doesn't contain. Packages that are repacked keep their `workspace:` and `catalog:` dependency ranges, so that workspace packages are linked rather than looked up in the registry. The backend `skeleton.tar.gz` also contains these files. A pnpmfile that loads other local files, or a patch file that is missing, fails the build with an error that names them, since only the pnpmfile itself is copied.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-module-config` (0.1.10 → [0.1.11-next.0](../../changelogs/@backstage/cli-module-config.md#0111-next0))

#### 0.1.11-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.

### `@backstage/cli-module-eslint` (0.1.1 → [0.1.2-next.0](../../changelogs/@backstage/cli-module-eslint.md#012-next0))

#### 0.1.2-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.
- [`7cbf0ab`](https://github.com/backstage/backstage/commit/7cbf0ab): When the success cache is enabled but the lockfile can't be read, `repo lint` and `repo test` now warn and run without the cache instead of failing.

### `@backstage/cli-module-github` (0.1.7 → [0.1.8-next.0](../../changelogs/@backstage/cli-module-github.md#018-next0))

#### 0.1.8-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.

### `@backstage/cli-module-info` (0.1.7 → [0.1.8-next.0](../../changelogs/@backstage/cli-module-info.md#018-next0))

#### 0.1.8-next.0

##### Patch Changes

- [`7cbf0ab`](https://github.com/backstage/backstage/commit/7cbf0ab): `info` now includes a `packageManager` field with the name and version of the package manager in its JSON output. For Yarn projects the `yarn` field is still there, and the text output shows the Yarn version as before. When the lockfile can't be read, `info` warns and leaves out the installed packages instead of failing. Local packages are now read from the workspace, so `info` also lists the ones with a `backstage` field that aren't linked into the root `node_modules`, or that the lockfile doesn't list, as in Yarn 1 projects.
- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-module-maintenance` (0.1.8 → [0.1.9-next.0](../../changelogs/@backstage/cli-module-maintenance.md#019-next0))

#### 0.1.9-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-module-new` (0.1.10 → [0.1.11-next.0](../../changelogs/@backstage/cli-module-new.md#0111-next0))

#### 0.1.11-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`714b7b0`](https://github.com/backstage/backstage/commit/714b7b0): The `new` command now adds the dependency on a new plugin to the app or backend also when it runs in a subdirectory of the project. It used to fail there, or write the `package.json` to a path below the current directory.
- [`ef3b09d`](https://github.com/backstage/backstage/commit/ef3b09d): `new` now stops, reports that it failed to create the package, and exits with a failing exit code when it gets a signal, for example from Ctrl+C, while it installs or lints, rather than carry on and report success.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-module-test-jest` (0.1.9 → [0.1.10-next.0](../../changelogs/@backstage/cli-module-test-jest.md#0110-next0))

#### 0.1.10-next.0

##### Patch Changes

- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): `repo test` now finds the packages of pnpm workspaces, which are declared in `pnpm-workspace.yaml` rather than in the `workspaces` field of the root `package.json`.
- [`c013c8c`](https://github.com/backstage/backstage/commit/c013c8c): `repo test` now finds the packages to test in the same way as the other `repo` commands, as groundwork for pnpm support. Workspace patterns that start with `!` leave packages out, `node_modules` directories are not searched, and a workspace package without a `name` fails the command, as it does for `repo lint` and `repo build`.
- [`7cbf0ab`](https://github.com/backstage/backstage/commit/7cbf0ab): When the success cache is enabled but the lockfile can't be read, `repo lint` and `repo test` now warn and run without the cache instead of failing.

### `@backstage/cli-module-translations` (0.1.7 → [0.1.8-next.0](../../changelogs/@backstage/cli-module-translations.md#018-next0))

#### 0.1.8-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.

### `@backstage/core-components` (0.18.17 → [0.18.18-next.0](../../changelogs/@backstage/core-components.md#01818-next0))

#### 0.18.18-next.0

##### Patch Changes

- [`d86adf0`](https://github.com/backstage/backstage/commit/d86adf0): Deprecated `HorizontalScrollGrid` and `HorizontalScrollGridClassKey`. Use a flex container with `overflow-x: auto` for native horizontal scrolling.
- [`52d2b56`](https://github.com/backstage/backstage/commit/52d2b56): Deprecated `OAuthRequestDialog` and `OAuthRequestDialogClassKey`. The new frontend system provides the dialog automatically, so you can remove it from your app root when migrating.
- [`71e3f01`](https://github.com/backstage/backstage/commit/71e3f01): Fixed `LogViewer` styles not being reset by ANSI reset codes such as `ESC[0m`, which made colors leak into the following text and lines. Combined codes such as `ESC[1;31m` are now applied as well.
- [`1351e00`](https://github.com/backstage/backstage/commit/1351e00): Updated dependency `@dagrejs/dagre` to `^3.0.0`.

### `@backstage/create-app` (0.9.5 → [0.9.6-next.0](../../changelogs/@backstage/create-app.md#096-next0))

#### 0.9.6-next.0

##### Patch Changes

- Bumped create-app version.

### `@backstage/eslint-plugin` (0.4.0 → [0.4.1-next.0](../../changelogs/@backstage/eslint-plugin.md#041-next0))

#### 0.4.1-next.0

##### Patch Changes

- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): The fix for `no-undeclared-imports` now uses pnpm to add and remove dependencies in pnpm workspaces, which it recognizes from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, also for a Backstage installation in a subdirectory of a pnpm workspace. Workspace packages are added with a `workspace:^` range.

### `@backstage/plugin-api-docs` (0.14.10 → [0.14.11-next.0](../../changelogs/@backstage/plugin-api-docs.md#01411-next0))

#### 0.14.11-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`be9f6d3`](https://github.com/backstage/backstage/commit/be9f6d3): Updated dependency `@asyncapi/react-component` to `^3.0.0`.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-app` (0.6.2 → [0.6.3-next.0](../../changelogs/@backstage/plugin-app.md#063-next0))

#### 0.6.3-next.0

##### Patch Changes

- [`d0f35db`](https://github.com/backstage/backstage/commit/d0f35db): Fixed a bug where the first `dialog.update()` call on a dialog opened with JSX could reset form values and keyboard focus.
- [`6681a4c`](https://github.com/backstage/backstage/commit/6681a4c): The default 404 page now uses Backstage UI. Users can go back to the previous page or follow the support link configured in `app.support.url`.

  To customize the page text, use the `notFound.*` keys in the `app` translation namespace. Overrides for `errorPage.*` in `core-components` no longer apply to this page.

- [`155f36a`](https://github.com/backstage/backstage/commit/155f36a): The OAuth login dialog now uses Backstage UI and the Dialog API. Only the most recent dialog in the stack is rendered. The login dialog retains pending sign-ins and errors while another dialog is open, and disables login buttons during sign-in. After rejecting all requests, you can start a new login even if the previous sign-in popup is still open.
- [`e0e958c`](https://github.com/backstage/backstage/commit/e0e958c): Updated dependency `react-aria-components` to `~1.22.0`.

### `@backstage/plugin-app-visualizer` (0.2.11 → [0.2.12-next.0](../../changelogs/@backstage/plugin-app-visualizer.md#0212-next0))

#### 0.2.12-next.0

##### Patch Changes

- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): Added `appVisualizerTranslationRef`. The visualizer page title and its tab titles can now be translated.

### `@backstage/plugin-auth-backend` (0.32.0 → [0.32.1-next.0](../../changelogs/@backstage/plugin-auth-backend.md#0321-next0))

#### 0.32.1-next.0

##### Patch Changes

- [`1a68f60`](https://github.com/backstage/backstage/commit/1a68f60): Fixed a race condition in the OIDC server where concurrent token exchange or authorization session resolution requests could reuse a single-use authorization code or overwrite an already resolved authorization session.

### `@backstage/plugin-auth-backend-module-gitlab-provider` (0.4.10 → [0.4.11-next.0](../../changelogs/@backstage/plugin-auth-backend-module-gitlab-provider.md#0411-next0))

#### 0.4.11-next.0

##### Patch Changes

- [`eaeb51c`](https://github.com/backstage/backstage/commit/eaeb51c): Fixed additional GitLab scopes being lost on a page reload or in a new tab, which made the login popup appear again. The scopes granted to a session are now persisted and requested again on every token refresh.

### `@backstage/plugin-catalog-backend-module-aws` (0.4.31 → [0.4.32-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-aws.md#0432-next0))

#### 0.4.32-next.0

##### Patch Changes

- [`ca1c69b`](https://github.com/backstage/backstage/commit/ca1c69b): The scheduled refreshes of the AWS S3 and GKE entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-gcp` (0.3.26 → [0.3.27-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-gcp.md#0327-next0))

#### 0.3.27-next.0

##### Patch Changes

- [`2aa3cca`](https://github.com/backstage/backstage/commit/2aa3cca): Updated dependency `@google-cloud/container` to `^7.0.0`.
- [`ca1c69b`](https://github.com/backstage/backstage/commit/ca1c69b): The scheduled refreshes of the AWS S3 and GKE entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-github` (0.14.4 → [0.14.5-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-github.md#0145-next0))

#### 0.14.5-next.0

##### Patch Changes

- [`97ba2b2`](https://github.com/backstage/backstage/commit/97ba2b2): Updated the `@octokit/auth-callback` dependency to `^6.0.0`.
- [`ce010ad`](https://github.com/backstage/backstage/commit/ce010ad): The scheduled refreshes of the GitHub entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-gitlab` (0.8.12 → [0.8.13-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab.md#0813-next0))

#### 0.8.13-next.0

##### Patch Changes

- [`2c476d5`](https://github.com/backstage/backstage/commit/2c476d5): Fixed `GitlabOrgDiscoveryEntityProvider` ingesting project and group access token bots from `gitlab.user_create` events on self-managed instances. The event now uses the same filtered user lookup as the full refresh.

### `@backstage/plugin-catalog-backend-module-msgraph` (0.10.9 → [0.10.10-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph.md#01010-next0))

#### 0.10.10-next.0

##### Patch Changes

- [`bde8a30`](https://github.com/backstage/backstage/commit/bde8a30): Documented the required `Organization.Read.All` Microsoft Graph application permission.

### `@backstage/plugin-catalog-graph` (0.7.0 → [0.7.1-next.0](../../changelogs/@backstage/plugin-catalog-graph.md#071-next0))

#### 0.7.1-next.0

##### Patch Changes

- [`dbd136a`](https://github.com/backstage/backstage/commit/dbd136a): The `height` option of `CatalogGraphCard` and the `entity-card:catalog-graph/relations` extension is now a minimum height. The graph fills a card that is taller than this value, instead of leaving unused space below it, and a large graph still cannot stretch the card.
- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-catalog-import` (0.13.21 → [0.13.22-next.0](../../changelogs/@backstage/plugin-catalog-import.md#01322-next0))

#### 0.13.22-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-catalog-unprocessed-entities` (0.2.38 → [0.2.39-next.0](../../changelogs/@backstage/plugin-catalog-unprocessed-entities.md#0239-next0))

#### 0.2.39-next.0

##### Patch Changes

- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): Added `catalogUnprocessedEntitiesTranslationRef` to both the main and `/alpha` exports. The Unprocessed Entities page title and its DevTools tab title in the new frontend system can now be translated.
- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-config-schema` (0.1.87 → [0.1.88-next.0](../../changelogs/@backstage/plugin-config-schema.md#0188-next0))

#### 0.1.88-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-devtools` (0.1.46 → [0.1.47-next.0](../../changelogs/@backstage/plugin-devtools.md#0147-next0))

#### 0.1.47-next.0

##### Patch Changes

- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): Added `devToolsTranslationRef` to both the main and `/alpha` exports. The DevTools page title and its tab titles in the new frontend system can now be translated.
- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-devtools-backend` (0.5.24 → [0.5.25-next.0](../../changelogs/@backstage/plugin-devtools-backend.md#0525-next0))

#### 0.5.25-next.0

##### Patch Changes

- [`c013c8c`](https://github.com/backstage/backstage/commit/c013c8c): The Info tab now reads `backstage.json` from the root of the Backstage installation and the lockfile from the root of the workspace, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): The Info tab now reads the package versions from `pnpm-lock.yaml` in pnpm projects, and lists the packages of the workspace with the versions in their `package.json` files. For a Backstage installation in a subdirectory of a pnpm workspace, the `backstage.json` version is read from the installation. The Config tab now reads the configuration schema of each workspace package from the directory of the package, so that it also hides the secrets that those packages declare in pnpm workspaces, where the packages may not be resolvable by name.

### `@backstage/plugin-events-backend-module-aws-sqs` (0.4.29 → [0.4.30-next.0](../../changelogs/@backstage/plugin-events-backend-module-aws-sqs.md#0430-next0))

#### 0.4.30-next.0

##### Patch Changes

- [`91c82e7`](https://github.com/backstage/backstage/commit/91c82e7): The AWS SQS event consumer now stops polling when the scheduler aborts the task, for example when the backend shuts down, instead of waiting for the current receive call or idle wait to finish.

### `@backstage/plugin-events-backend-module-github` (0.5.1 → [0.5.2-next.0](../../changelogs/@backstage/plugin-events-backend-module-github.md#052-next0))

#### 0.5.2-next.0

##### Patch Changes

- [`97ba2b2`](https://github.com/backstage/backstage/commit/97ba2b2): Updated the `@octokit/auth-callback` dependency to `^6.0.0`.

### `@backstage/plugin-home` (0.9.13 → [0.9.14-next.0](../../changelogs/@backstage/plugin-home.md#0914-next0))

#### 0.9.14-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-kubernetes-backend` (0.22.0 → [0.22.1-next.0](../../changelogs/@backstage/plugin-kubernetes-backend.md#0221-next0))

#### 0.22.1-next.0

##### Patch Changes

- [`2aa3cca`](https://github.com/backstage/backstage/commit/2aa3cca): Updated dependency `@google-cloud/container` to `^7.0.0`.

### `@backstage/plugin-mcp-actions-backend` (0.2.5 → [0.2.6-next.0](../../changelogs/@backstage/plugin-mcp-actions-backend.md#026-next0))

#### 0.2.6-next.0

##### Patch Changes

- [`1499958`](https://github.com/backstage/backstage/commit/1499958): Authentication and permission failures on the MCP endpoints now return `401` and `403` responses instead of `500`

### `@backstage/plugin-mui-to-bui` (0.2.14 → [0.2.15-next.0](../../changelogs/@backstage/plugin-mui-to-bui.md#0215-next0))

#### 0.2.15-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-notifications` (0.6.3 → [0.6.4-next.0](../../changelogs/@backstage/plugin-notifications.md#064-next0))

#### 0.6.4-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-org` (0.8.2 → [0.8.3-next.0](../../changelogs/@backstage/plugin-org.md#083-next0))

#### 0.8.3-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-scaffolder-backend-module-bitbucket-server` (0.2.29 → [0.2.30-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-server.md#0230-next0))

#### 0.2.30-next.0

##### Patch Changes

- [`ded64e9`](https://github.com/backstage/backstage/commit/ded64e9): Preserve the context path configured in `apiBaseUrl` when building the git remote URL in `publish:bitbucketServer:pull-request`.

### `@backstage/plugin-signals-backend` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-signals-backend.md#0323-next0))

#### 0.3.23-next.0

##### Patch Changes

- [`d908992`](https://github.com/backstage/backstage/commit/d908992): Signals now requests fan-out from the events service. If you provide a custom events service, support `instances: 'all'` so clients connected to any backend instance receive signals.

### `@backstage/plugin-user-settings` (0.9.10 → [0.9.11-next.0](../../changelogs/@backstage/plugin-user-settings.md#0911-next0))

#### 0.9.11-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/repo-tools` (0.20.0 → [0.20.1-next.0](../../changelogs/@backstage/repo-tools.md#0201-next0))

#### 0.20.1-next.0

##### Patch Changes

- [`2114da9`](https://github.com/backstage/backstage/commit/2114da9): The `backstage-repo-tools` CLI now runs through the standard Backstage CLI module system. All commands and options are invoked in the same way as before, but the help output for the top-level command and command groups now uses the same format as the Backstage CLI. Commands that have moved to CLI modules may now exit with a code other than 1 for some failures, for example 74 for invalid input, so scripts that check for an exit code of exactly 1 should check for any non-zero code instead.
- [`6c3a20a`](https://github.com/backstage/backstage/commit/6c3a20a): `package-docs` no longer fails outside the Backstage repository, and it now finds the root `tsconfig.json` from a package at any depth below the root, where it used to assume two levels. The OpenAPI `diff` commands now find the specs at the base ref when the project is in a subdirectory of the git repository. Commands also find the root of a pnpm workspace. In a Backstage installation in a subdirectory of a larger workspace, they work on the packages and files of the installation, and find the tools that the package manager installed in a parent directory.
- [`0dbd6a4`](https://github.com/backstage/backstage/commit/0dbd6a4): The commands that need TypeScript, Prettier or TypeDoc now always use the versions installed in your project root. If a command needs TypeScript or TypeDoc and it isn't installed there, it now fails with an error that tells you to add it to your root `package.json`. Prettier is still optional, and formatting is skipped when it isn't installed. A warning is printed if the installed version is outside the supported range, which is `>=5.0.0` for TypeScript, `^2.8.1 || ^3.8.1` for Prettier and `^0.28.0` for TypeDoc. The `@microsoft/api-extractor-model`, `@microsoft/tsdoc` and `@microsoft/tsdoc-config` packages are no longer peer dependencies and are installed with the package.
- [`40f0884`](https://github.com/backstage/backstage/commit/40f0884): The OpenAPI schema commands and `generate-patch` now run external tools without going through a shell, so paths containing spaces or special characters are handled correctly, and a failing command now reports a proper error with its exit code.

### `@backstage/ui` (0.20.1 → [0.20.2-next.0](../../changelogs/@backstage/ui.md#0202-next0))

#### 0.20.2-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`e756329`](https://github.com/backstage/backstage/commit/e756329): Fixed the bottom fade of a scrollable `Card` body so that it shows while the content is scrolled to the top, instead of only appearing after scrolling down.

  **Affected components:** Card

- [`4b87611`](https://github.com/backstage/backstage/commit/4b87611): Added optional First and Last page controls for tables using complete or offset pagination. Enable them with `paginationOptions.showFirstLastButtons: true` in `useTable`, or set `showFirstLastButtons` and provide navigation handlers when controlling pagination directly. The controls are hidden by default.

  In offset and cursor modes, pending reloads are preserved when navigation changes, and pagination is temporarily disabled while changed search, sort, filter, or page-size inputs wait to reload to not serve stale content.

  **Affected components:** Table, TablePagination, `useTable`

## Other patch version bumps

### `@backstage/config-loader` (1.11.6 → [1.11.7-next.0](../../changelogs/@backstage/config-loader.md#1117-next0))

#### 1.11.7-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): When no root directory is given, the default configuration sources now read the configuration files from the root of the Backstage installation rather than the root of the workspace. The two differ in a pnpm workspace with the Backstage installation in a subdirectory. In a Yarn workspace both are the same directory, so nothing changes.
- [`f700742`](https://github.com/backstage/backstage/commit/f700742): Fixed a potential mismatch between the TypeScript version used to create the compiler program and the one used by `ts-json-schema-generator` when collecting config schemas. Both now always use the same TypeScript instance, the one provided by `ts-json-schema-generator`, and the direct `typescript` dependency of `@backstage/config-loader` was removed.

### `@backstage/core-app-api` (1.20.9 → [1.20.10-next.0](../../changelogs/@backstage/core-app-api.md#12010-next0))

#### 1.20.10-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`1bf7bc3`](https://github.com/backstage/backstage/commit/1bf7bc3): Fixed an issue where completing a previously rejected OAuth popup could sign in a later request for the same provider and scopes.
- [`e0e958c`](https://github.com/backstage/backstage/commit/e0e958c): Updated dependency `react-aria-components` to `~1.22.0`.

### `@backstage/plugin-catalog` (2.2.0 → [2.2.1-next.0](../../changelogs/@backstage/plugin-catalog.md#221-next0))

#### 2.2.1-next.0

##### Patch Changes

- [`83be4bf`](https://github.com/backstage/backstage/commit/83be4bf): Added the `entity-card:catalog/dependency-of-components` entity card to the new frontend system, so component entity pages can show which components depend on them.
- [`d86adf0`](https://github.com/backstage/backstage/commit/d86adf0): The default entity page layout now displays legacy `summary` cards alongside regular content cards in their original order, without a separate horizontal row or console warning.
- [`a8b47e0`](https://github.com/backstage/backstage/commit/a8b47e0): Fixed entity pages that repeated the same catalog requests several times while loading. Asynchronous `EntitySwitch` conditions, such as the check for processing errors, now run once per page load.
- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-catalog-backend` (4.1.0 → [4.1.1-next.0](../../changelogs/@backstage/plugin-catalog-backend.md#411-next0))

#### 4.1.1-next.0

##### Patch Changes

- [`c0ee448`](https://github.com/backstage/backstage/commit/c0ee448): Fixed catalog text searches that treated underscores and percent signs as wildcards. Searching for `payments_api` now excludes `payments-api` from results, counts, and exports.

### `@backstage/plugin-catalog-react` (4.1.0 → [4.1.1-next.0](../../changelogs/@backstage/plugin-catalog-react.md#411-next0))

#### 4.1.1-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-scaffolder` (1.41.1 → [1.41.2-next.0](../../changelogs/@backstage/plugin-scaffolder.md#1412-next0))

#### 1.41.2-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-scaffolder-react` (3.1.0 → [3.1.1-next.0](../../changelogs/@backstage/plugin-scaffolder-react.md#311-next0))

#### 3.1.1-next.0

##### Patch Changes

- [`9df70e4`](https://github.com/backstage/backstage/commit/9df70e4): `Stepper` now honors `formProps.omitExtraData` and `formProps.liveOmit` so inactive conditional schema branch values (such as `dependencies` / `oneOf` branches) are omitted from the review step and submitted values while preserving values from other steps. `Stepper` also disables form edits and step navigation (`Back` and step labels) while async validation is pending.

  With `omitExtraData` enabled, steps that share an object or array key replace that key's entire value when submitted or live-omitted; nested values from another step are not merged. Custom fields that store a plain object without declared properties need `additionalProperties: true` in their schema to preserve those values.

### `@backstage/plugin-search` (1.8.1 → [1.8.2-next.0](../../changelogs/@backstage/plugin-search.md#182-next0))

#### 1.8.2-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-search-react` (1.13.0 → [1.13.1-next.0](../../changelogs/@backstage/plugin-search-react.md#1131-next0))

#### 1.13.1-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-techdocs` (1.20.1 → [1.20.2-next.0](../../changelogs/@backstage/plugin-techdocs.md#1202-next0))

#### 1.20.2-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-techdocs-backend` (2.5.0 → [2.5.1-next.0](../../changelogs/@backstage/plugin-techdocs-backend.md#251-next0))

#### 2.5.1-next.0

##### Patch Changes

- [`4018b1e`](https://github.com/backstage/backstage/commit/4018b1e): Fixed a memory leak when TechDocs builds docs locally. A failed build kept a timer running forever that logged a progress message every 10 seconds. With a custom build log transport, every build request also left a reference behind. On instances where builds fail often, memory kept growing until the backend ran out of heap.

## Excluded dependency updates

- `@backstage/app-defaults` (1.8.1 → [1.8.2-next.0](../../changelogs/@backstage/app-defaults.md#182-next0))
- `@backstage/backend-app-api` (1.9.1 → [1.9.2-next.0](../../changelogs/@backstage/backend-app-api.md#192-next0))
- `@backstage/backend-openapi-utils` (0.8.0 → [0.8.1-next.0](../../changelogs/@backstage/backend-openapi-utils.md#081-next0))
- `@backstage/cli-defaults` (0.1.9 → [0.1.10-next.0](../../changelogs/@backstage/cli-defaults.md#0110-next0))
- `@backstage/cli-module-actions` (0.1.6 → [0.1.7-next.0](../../changelogs/@backstage/cli-module-actions.md#017-next0))
- `@backstage/cli-module-ai` (0.1.1 → [0.1.2-next.0](../../changelogs/@backstage/cli-module-ai.md#012-next0))
- `@backstage/cli-module-auth` (0.1.7 → [0.1.8-next.0](../../changelogs/@backstage/cli-module-auth.md#018-next0))
- `@backstage/cli-module-catalog` (0.2.2 → [0.2.3-next.0](../../changelogs/@backstage/cli-module-catalog.md#023-next0))
- `@backstage/cli-module-lint` (0.2.0 → [0.2.1-next.0](../../changelogs/@backstage/cli-module-lint.md#021-next0))
- `@backstage/cli-module-oxlint` (0.1.1 → [0.1.2-next.0](../../changelogs/@backstage/cli-module-oxlint.md#012-next0))
- `@backstage/cli-module-package-manager-yarn` (0.1.6 → [0.1.7-next.0](../../changelogs/@backstage/cli-module-package-manager-yarn.md#017-next0))
- `@backstage/cli-module-plugin-analyzer` (0.1.0 → [0.1.1-next.0](../../changelogs/@backstage/cli-module-plugin-analyzer.md#011-next0))
- `@backstage/cli-module-scaffolder` (0.2.2 → [0.2.3-next.0](../../changelogs/@backstage/cli-module-scaffolder.md#023-next0))
- `@backstage/cli-module-search` (0.2.2 → [0.2.3-next.0](../../changelogs/@backstage/cli-module-search.md#023-next0))
- `@backstage/core-compat-api` (0.6.1 → [0.6.2-next.0](../../changelogs/@backstage/core-compat-api.md#062-next0))
- `@backstage/dev-utils` (1.2.1 → [1.2.2-next.0](../../changelogs/@backstage/dev-utils.md#122-next0))
- `@backstage/frontend-app-api` (1.0.2 → [1.0.3-next.0](../../changelogs/@backstage/frontend-app-api.md#103-next0))
- `@backstage/frontend-defaults` (0.5.9 → [0.5.10-next.0](../../changelogs/@backstage/frontend-defaults.md#0510-next0))
- `@backstage/frontend-dev-utils` (1.0.1 → [1.0.2-next.0](../../changelogs/@backstage/frontend-dev-utils.md#102-next0))
- `@backstage/frontend-test-utils` (1.0.1 → [1.0.2-next.0](../../changelogs/@backstage/frontend-test-utils.md#102-next0))
- `@backstage/plugin-app-backend` (0.5.21 → [0.5.22-next.0](../../changelogs/@backstage/plugin-app-backend.md#0522-next0))
- `@backstage/plugin-app-module-user-settings` (0.1.5 → [0.1.6-next.0](../../changelogs/@backstage/plugin-app-module-user-settings.md#016-next0))
- `@backstage/plugin-app-node` (0.1.52 → [0.1.53-next.0](../../changelogs/@backstage/plugin-app-node.md#0153-next0))
- `@backstage/plugin-auth` (0.1.15 → [0.1.16-next.0](../../changelogs/@backstage/plugin-auth.md#0116-next0))
- `@backstage/plugin-auth-backend-module-atlassian-provider` (0.5.2 → [0.5.3-next.0](../../changelogs/@backstage/plugin-auth-backend-module-atlassian-provider.md#053-next0))
- `@backstage/plugin-auth-backend-module-auth0-provider` (0.4.9 → [0.4.10-next.0](../../changelogs/@backstage/plugin-auth-backend-module-auth0-provider.md#0410-next0))
- `@backstage/plugin-auth-backend-module-aws-alb-provider` (0.5.0 → [0.5.1-next.0](../../changelogs/@backstage/plugin-auth-backend-module-aws-alb-provider.md#051-next0))
- `@backstage/plugin-auth-backend-module-azure-easyauth-provider` (0.2.27 → [0.2.28-next.0](../../changelogs/@backstage/plugin-auth-backend-module-azure-easyauth-provider.md#0228-next0))
- `@backstage/plugin-auth-backend-module-bitbucket-provider` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-provider.md#0323-next0))
- `@backstage/plugin-auth-backend-module-bitbucket-server-provider` (0.2.22 → [0.2.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-server-provider.md#0223-next0))
- `@backstage/plugin-auth-backend-module-cloudflare-access-provider` (0.5.4 → [0.5.5-next.0](../../changelogs/@backstage/plugin-auth-backend-module-cloudflare-access-provider.md#055-next0))
- `@backstage/plugin-auth-backend-module-gcp-iap-provider` (0.4.22 → [0.4.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-gcp-iap-provider.md#0423-next0))
- `@backstage/plugin-auth-backend-module-github-provider` (0.5.10 → [0.5.11-next.0](../../changelogs/@backstage/plugin-auth-backend-module-github-provider.md#0511-next0))
- `@backstage/plugin-auth-backend-module-google-provider` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-google-provider.md#0323-next0))
- `@backstage/plugin-auth-backend-module-guest-provider` (0.2.26 → [0.2.27-next.0](../../changelogs/@backstage/plugin-auth-backend-module-guest-provider.md#0227-next0))
- `@backstage/plugin-auth-backend-module-microsoft-provider` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-microsoft-provider.md#0323-next0))
- `@backstage/plugin-auth-backend-module-oauth2-provider` (0.4.22 → [0.4.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-provider.md#0423-next0))
- `@backstage/plugin-auth-backend-module-oauth2-proxy-provider` (0.3.6 → [0.3.7-next.0](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-proxy-provider.md#037-next0))
- `@backstage/plugin-auth-backend-module-oidc-provider` (0.4.24 → [0.4.25-next.0](../../changelogs/@backstage/plugin-auth-backend-module-oidc-provider.md#0425-next0))
- `@backstage/plugin-auth-backend-module-okta-provider` (0.2.22 → [0.2.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-okta-provider.md#0223-next0))
- `@backstage/plugin-auth-backend-module-onelogin-provider` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-onelogin-provider.md#0323-next0))
- `@backstage/plugin-auth-backend-module-openshift-provider` (0.1.14 → [0.1.15-next.0](../../changelogs/@backstage/plugin-auth-backend-module-openshift-provider.md#0115-next0))
- `@backstage/plugin-auth-backend-module-pinniped-provider` (0.3.21 → [0.3.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-pinniped-provider.md#0322-next0))
- `@backstage/plugin-auth-backend-module-vmware-cloud-provider` (0.5.21 → [0.5.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-vmware-cloud-provider.md#0522-next0))
- `@backstage/plugin-auth-node` (0.8.0 → [0.8.1-next.0](../../changelogs/@backstage/plugin-auth-node.md#081-next0))
- `@backstage/plugin-auth-react` (0.1.34 → [0.1.35-next.0](../../changelogs/@backstage/plugin-auth-react.md#0135-next0))
- `@backstage/plugin-catalog-backend-module-ai-model` (0.1.7 → [0.1.8-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-ai-model.md#018-next0))
- `@backstage/plugin-catalog-backend-module-azure` (0.3.26 → [0.3.27-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-azure.md#0327-next0))
- `@backstage/plugin-catalog-backend-module-backstage-openapi` (0.5.21 → [0.5.22-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-backstage-openapi.md#0522-next0))
- `@backstage/plugin-catalog-backend-module-bitbucket-cloud` (0.5.18 → [0.5.19-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-cloud.md#0519-next0))
- `@backstage/plugin-catalog-backend-module-bitbucket-server` (0.5.18 → [0.5.19-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-server.md#0519-next0))
- `@backstage/plugin-catalog-backend-module-gerrit` (0.3.21 → [0.3.22-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-gerrit.md#0322-next0))
- `@backstage/plugin-catalog-backend-module-gitea` (0.1.19 → [0.1.20-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-gitea.md#0120-next0))
- `@backstage/plugin-catalog-backend-module-github-org` (0.3.29 → [0.3.30-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-github-org.md#0330-next0))
- `@backstage/plugin-catalog-backend-module-gitlab-org` (0.2.28 → [0.2.29-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab-org.md#0229-next0))
- `@backstage/plugin-catalog-backend-module-incremental-ingestion` (0.9.2 → [0.9.3-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-incremental-ingestion.md#093-next0))
- `@backstage/plugin-catalog-backend-module-ldap` (0.13.1 → [0.13.2-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-ldap.md#0132-next0))
- `@backstage/plugin-catalog-backend-module-logs` (0.1.29 → [0.1.30-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-logs.md#0130-next0))
- `@backstage/plugin-catalog-backend-module-msgraph-incremental` (0.1.7 → [0.1.8-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph-incremental.md#018-next0))
- `@backstage/plugin-catalog-backend-module-openapi` (0.2.29 → [0.2.30-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-openapi.md#0230-next0))
- `@backstage/plugin-catalog-backend-module-puppetdb` (0.2.29 → [0.2.30-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-puppetdb.md#0230-next0))
- `@backstage/plugin-catalog-backend-module-scaffolder-entity-model` (0.2.27 → [0.2.28-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-scaffolder-entity-model.md#0228-next0))
- `@backstage/plugin-catalog-backend-module-unprocessed` (0.6.19 → [0.6.20-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-unprocessed.md#0620-next0))
- `@backstage/plugin-catalog-node` (4.0.0 → [5.0.0-next.0](../../changelogs/@backstage/plugin-catalog-node.md#500-next0))
- `@backstage/plugin-events-backend` (0.6.9 → [0.6.10-next.0](../../changelogs/@backstage/plugin-events-backend.md#0610-next0))
- `@backstage/plugin-events-backend-module-azure` (0.3.1 → [0.3.2-next.0](../../changelogs/@backstage/plugin-events-backend-module-azure.md#032-next0))
- `@backstage/plugin-events-backend-module-bitbucket-cloud` (0.2.38 → [0.2.39-next.0](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-cloud.md#0239-next0))
- `@backstage/plugin-events-backend-module-bitbucket-server` (0.1.19 → [0.1.20-next.0](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-server.md#0120-next0))
- `@backstage/plugin-events-backend-module-gerrit` (0.2.38 → [0.2.39-next.0](../../changelogs/@backstage/plugin-events-backend-module-gerrit.md#0239-next0))
- `@backstage/plugin-events-backend-module-gitlab` (0.4.1 → [0.4.2-next.0](../../changelogs/@backstage/plugin-events-backend-module-gitlab.md#042-next0))
- `@backstage/plugin-events-backend-module-google-pubsub` (0.2.10 → [0.2.11-next.0](../../changelogs/@backstage/plugin-events-backend-module-google-pubsub.md#0211-next0))
- `@backstage/plugin-events-backend-module-kafka` (0.3.11 → [0.3.12-next.0](../../changelogs/@backstage/plugin-events-backend-module-kafka.md#0312-next0))
- `@backstage/plugin-events-backend-test-utils` (0.1.62 → [0.1.63-next.0](../../changelogs/@backstage/plugin-events-backend-test-utils.md#0163-next0))
- `@backstage/plugin-gateway-backend` (1.1.12 → [1.1.13-next.0](../../changelogs/@backstage/plugin-gateway-backend.md#1113-next0))
- `@backstage/plugin-home-react` (0.1.45 → [0.1.46-next.0](../../changelogs/@backstage/plugin-home-react.md#0146-next0))
- `@backstage/plugin-kubernetes` (0.12.26 → [0.12.27-next.0](../../changelogs/@backstage/plugin-kubernetes.md#01227-next0))
- `@backstage/plugin-kubernetes-cluster` (0.0.44 → [0.0.45-next.0](../../changelogs/@backstage/plugin-kubernetes-cluster.md#0045-next0))
- `@backstage/plugin-kubernetes-node` (0.4.11 → [0.4.12-next.0](../../changelogs/@backstage/plugin-kubernetes-node.md#0412-next0))
- `@backstage/plugin-kubernetes-react` (0.7.0 → [0.7.1-next.0](../../changelogs/@backstage/plugin-kubernetes-react.md#071-next0))
- `@backstage/plugin-notifications-backend` (0.6.12 → [0.6.13-next.0](../../changelogs/@backstage/plugin-notifications-backend.md#0613-next0))
- `@backstage/plugin-notifications-backend-module-email` (0.3.28 → [0.3.29-next.0](../../changelogs/@backstage/plugin-notifications-backend-module-email.md#0329-next0))
- `@backstage/plugin-notifications-backend-module-slack` (0.4.9 → [0.4.10-next.0](../../changelogs/@backstage/plugin-notifications-backend-module-slack.md#0410-next0))
- `@backstage/plugin-notifications-node` (0.2.33 → [0.2.34-next.0](../../changelogs/@backstage/plugin-notifications-node.md#0234-next0))
- `@backstage/plugin-org-react` (0.1.57 → [0.1.58-next.0](../../changelogs/@backstage/plugin-org-react.md#0158-next0))
- `@backstage/plugin-permission-backend` (0.7.19 → [0.7.20-next.0](../../changelogs/@backstage/plugin-permission-backend.md#0720-next0))
- `@backstage/plugin-permission-backend-module-allow-all-policy` (0.2.26 → [0.2.27-next.0](../../changelogs/@backstage/plugin-permission-backend-module-allow-all-policy.md#0227-next0))
- `@backstage/plugin-permission-node` (0.11.7 → [0.11.8-next.0](../../changelogs/@backstage/plugin-permission-node.md#0118-next0))
- `@backstage/plugin-proxy-backend` (0.6.21 → [0.6.22-next.0](../../changelogs/@backstage/plugin-proxy-backend.md#0622-next0))
- `@backstage/plugin-proxy-node` (0.1.22 → [0.1.23-next.0](../../changelogs/@backstage/plugin-proxy-node.md#0123-next0))
- `@backstage/plugin-scaffolder-backend` (4.3.2 → [4.3.3-next.0](../../changelogs/@backstage/plugin-scaffolder-backend.md#433-next0))
- `@backstage/plugin-scaffolder-backend-module-azure` (0.2.29 → [0.2.30-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-azure.md#0230-next0))
- `@backstage/plugin-scaffolder-backend-module-bitbucket-cloud` (0.3.14 → [0.3.15-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-cloud.md#0315-next0))
- `@backstage/plugin-scaffolder-backend-module-confluence-to-markdown` (0.3.29 → [0.3.30-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-confluence-to-markdown.md#0330-next0))
- `@backstage/plugin-scaffolder-backend-module-cookiecutter` (0.3.30 → [0.3.31-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-cookiecutter.md#0331-next0))
- `@backstage/plugin-scaffolder-backend-module-gcp` (0.3.1 → [0.3.2-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-gcp.md#032-next0))
- `@backstage/plugin-scaffolder-backend-module-gerrit` (0.2.28 → [0.2.29-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-gerrit.md#0229-next0))
- `@backstage/plugin-scaffolder-backend-module-gitea` (0.2.28 → [0.2.29-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitea.md#0229-next0))
- `@backstage/plugin-scaffolder-backend-module-github` (0.10.5 → [0.10.6-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-github.md#0106-next0))
- `@backstage/plugin-scaffolder-backend-module-gitlab` (0.12.5 → [0.12.6-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitlab.md#0126-next0))
- `@backstage/plugin-scaffolder-backend-module-notifications` (0.1.29 → [0.1.30-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-notifications.md#0130-next0))
- `@backstage/plugin-scaffolder-backend-module-rails` (0.5.28 → [0.5.29-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-rails.md#0529-next0))
- `@backstage/plugin-scaffolder-backend-module-sentry` (0.4.3 → [0.4.4-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-sentry.md#044-next0))
- `@backstage/plugin-scaffolder-backend-module-workspace-database` (0.1.3 → [0.1.4-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-workspace-database.md#014-next0))
- `@backstage/plugin-scaffolder-backend-module-yeoman` (0.4.29 → [0.4.30-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-yeoman.md#0430-next0))
- `@backstage/plugin-scaffolder-node` (2.0.0 → [3.0.0-next.0](../../changelogs/@backstage/plugin-scaffolder-node.md#300-next0))
- `@backstage/plugin-scaffolder-node-test-utils` (0.3.18 → [0.3.19-next.0](../../changelogs/@backstage/plugin-scaffolder-node-test-utils.md#0319-next0))
- `@backstage/plugin-search-backend` (2.1.10 → [2.1.11-next.0](../../changelogs/@backstage/plugin-search-backend.md#2111-next0))
- `@backstage/plugin-search-backend-module-catalog` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-search-backend-module-catalog.md#0323-next0))
- `@backstage/plugin-search-backend-module-elasticsearch` (2.0.3 → [2.0.4-next.0](../../changelogs/@backstage/plugin-search-backend-module-elasticsearch.md#204-next0))
- `@backstage/plugin-search-backend-module-explore` (0.3.21 → [0.3.22-next.0](../../changelogs/@backstage/plugin-search-backend-module-explore.md#0322-next0))
- `@backstage/plugin-search-backend-module-pg` (0.5.62 → [0.5.63-next.0](../../changelogs/@backstage/plugin-search-backend-module-pg.md#0563-next0))
- `@backstage/plugin-search-backend-module-stack-overflow-collator` (0.3.27 → [0.3.28-next.0](../../changelogs/@backstage/plugin-search-backend-module-stack-overflow-collator.md#0328-next0))
- `@backstage/plugin-search-backend-module-techdocs` (0.4.21 → [0.4.22-next.0](../../changelogs/@backstage/plugin-search-backend-module-techdocs.md#0422-next0))
- `@backstage/plugin-search-backend-node` (1.4.11 → [1.4.12-next.0](../../changelogs/@backstage/plugin-search-backend-node.md#1412-next0))
- `@backstage/plugin-signals` (0.0.38 → [0.0.39-next.0](../../changelogs/@backstage/plugin-signals.md#0039-next0))
- `@backstage/plugin-signals-node` (0.2.8 → [0.2.9-next.0](../../changelogs/@backstage/plugin-signals-node.md#029-next0))
- `@backstage/plugin-techdocs-addons-test-utils` (2.1.1 → [2.1.2-next.0](../../changelogs/@backstage/plugin-techdocs-addons-test-utils.md#212-next0))
- `@backstage/plugin-techdocs-backend-module-zensical` (0.1.3 → [0.1.4-next.0](../../changelogs/@backstage/plugin-techdocs-backend-module-zensical.md#014-next0))
- `@backstage/plugin-techdocs-module-addons-contrib` (1.2.1 → [1.2.2-next.0](../../changelogs/@backstage/plugin-techdocs-module-addons-contrib.md#122-next0))
- `@backstage/plugin-techdocs-node` (2.4.0 → [2.4.1-next.0](../../changelogs/@backstage/plugin-techdocs-node.md#241-next0))
- `@backstage/plugin-techdocs-react` (1.5.1 → [1.5.2-next.0](../../changelogs/@backstage/plugin-techdocs-react.md#152-next0))
- `@backstage/plugin-user-settings-backend` (0.4.10 → [0.4.11-next.0](../../changelogs/@backstage/plugin-user-settings-backend.md#0411-next0))
- `@backstage/test-utils` (1.8.1 → [1.8.2-next.0](../../changelogs/@backstage/test-utils.md#182-next0))
- `@techdocs/cli` (1.15.1 → [1.15.2-next.0](../../changelogs/@techdocs/cli.md#1152-next0))
