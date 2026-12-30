# Backstage Release 1.59.0-next.1 changelog

Changes between 1.58.0 and 1.59.0-next.1 — 3 added, 0 removed, 218 upgraded, 6 unchanged packages.

## Summary

- [Newly added packages](#newly-added-packages): 3 packages
- [Breaking changes](#breaking-changes): 8 packages
- [0.0.x patch version bumps](#00x-patch-version-bumps): 1 package
- [0.x patch version bumps](#0x-patch-version-bumps): 55 packages
- [Minor version bumps](#minor-version-bumps): 1 package
- [Other patch version bumps](#other-patch-version-bumps): 17 packages
- [Excluded dependency updates](#excluded-dependency-updates): 136 packages

## Table of contents

- [Newly added packages](#newly-added-packages)
  - [`@backstage/cli-module-report-api` (new, 0.1.0-next.1)](#backstagecli-module-report-api-new-010-next1)
  - [`@backstage/repo-tools-defaults` (new, 0.0.1-next.1)](#backstagerepo-tools-defaults-new-001-next1)
  - [`@backstage/ui-devx` (new, 0.1.1-next.0)](#backstageui-devx-new-011-next0)
- [Breaking changes](#breaking-changes)
  - [`@backstage/backend-defaults` (0.20.0 → 0.20.1-next.1)](#backstagebackend-defaults-0200--0201-next1)
  - [`@backstage/backend-plugin-api` (1.12.1 → 1.13.0-next.1)](#backstagebackend-plugin-api-1121--1130-next1)
  - [`@backstage/backend-test-utils` (1.13.0 → 1.14.0-next.1)](#backstagebackend-test-utils-1130--1140-next1)
  - [`@backstage/cli-module-migrate` (0.2.4 → 0.2.5-next.1)](#backstagecli-module-migrate-024--025-next1)
  - [`@backstage/cli-node` (0.4.0 → 0.5.0-next.1)](#backstagecli-node-040--050-next1)
  - [`@backstage/plugin-events-node` (0.5.1 → 0.5.2-next.1)](#backstageplugin-events-node-051--052-next1)
  - [`@backstage/plugin-scaffolder-backend-module-gitlab` (0.12.5 → 0.13.0-next.1)](#backstageplugin-scaffolder-backend-module-gitlab-0125--0130-next1)
  - [`@backstage/repo-tools` (0.20.0 → 0.21.0-next.1)](#backstagerepo-tools-0200--0210-next1)
- [0.0.x patch version bumps](#00x-patch-version-bumps)
  - [`@backstage/plugin-kubernetes-cluster` (0.0.44 → 0.0.45-next.1)](#backstageplugin-kubernetes-cluster-0044--0045-next1)
- [0.x patch version bumps](#0x-patch-version-bumps)
  - [`@backstage/backend-dynamic-feature-service` (0.9.0 → 0.9.1-next.1)](#backstagebackend-dynamic-feature-service-090--091-next1)
  - [`@backstage/cli` (0.37.0 → 0.37.1-next.1)](#backstagecli-0370--0371-next1)
  - [`@backstage/cli-common` (0.4.0 → 0.4.1-next.1)](#backstagecli-common-040--041-next1)
  - [`@backstage/cli-module-auth` (0.1.7 → 0.1.8-next.1)](#backstagecli-module-auth-017--018-next1)
  - [`@backstage/cli-module-build` (0.2.0 → 0.2.1-next.1)](#backstagecli-module-build-020--021-next1)
  - [`@backstage/cli-module-config` (0.1.10 → 0.1.11-next.1)](#backstagecli-module-config-0110--0111-next1)
  - [`@backstage/cli-module-eslint` (0.1.1 → 0.1.2-next.1)](#backstagecli-module-eslint-011--012-next1)
  - [`@backstage/cli-module-github` (0.1.7 → 0.1.8-next.0)](#backstagecli-module-github-017--018-next0)
  - [`@backstage/cli-module-info` (0.1.7 → 0.1.8-next.0)](#backstagecli-module-info-017--018-next0)
  - [`@backstage/cli-module-maintenance` (0.1.8 → 0.1.9-next.1)](#backstagecli-module-maintenance-018--019-next1)
  - [`@backstage/cli-module-new` (0.1.10 → 0.1.11-next.1)](#backstagecli-module-new-0110--0111-next1)
  - [`@backstage/cli-module-test-jest` (0.1.9 → 0.1.10-next.1)](#backstagecli-module-test-jest-019--0110-next1)
  - [`@backstage/cli-module-translations` (0.1.7 → 0.1.8-next.0)](#backstagecli-module-translations-017--018-next0)
  - [`@backstage/core-compat-api` (0.6.1 → 0.6.2-next.1)](#backstagecore-compat-api-061--062-next1)
  - [`@backstage/core-components` (0.18.17 → 0.18.18-next.1)](#backstagecore-components-01817--01818-next1)
  - [`@backstage/create-app` (0.9.5 → 0.9.6-next.1)](#backstagecreate-app-095--096-next1)
  - [`@backstage/eslint-plugin` (0.4.0 → 0.4.1-next.0)](#backstageeslint-plugin-040--041-next0)
  - [`@backstage/frontend-adapter-react-router-v6` (0.2.1 → 0.2.2-next.0)](#backstagefrontend-adapter-react-router-v6-021--022-next0)
  - [`@backstage/frontend-adapter-react-router-v7` (0.2.1 → 0.2.2-next.0)](#backstagefrontend-adapter-react-router-v7-021--022-next0)
  - [`@backstage/frontend-adapter-tanstack-router` (0.3.0 → 0.3.1-next.0)](#backstagefrontend-adapter-tanstack-router-030--031-next0)
  - [`@backstage/plugin-api-docs` (0.14.10 → 0.14.11-next.1)](#backstageplugin-api-docs-01410--01411-next1)
  - [`@backstage/plugin-app` (0.6.2 → 0.6.3-next.1)](#backstageplugin-app-062--063-next1)
  - [`@backstage/plugin-app-visualizer` (0.2.11 → 0.2.12-next.1)](#backstageplugin-app-visualizer-0211--0212-next1)
  - [`@backstage/plugin-auth-backend` (0.32.0 → 0.32.1-next.1)](#backstageplugin-auth-backend-0320--0321-next1)
  - [`@backstage/plugin-auth-backend-module-gitlab-provider` (0.4.10 → 0.4.11-next.0)](#backstageplugin-auth-backend-module-gitlab-provider-0410--0411-next0)
  - [`@backstage/plugin-auth-react` (0.1.34 → 0.1.35-next.1)](#backstageplugin-auth-react-0134--0135-next1)
  - [`@backstage/plugin-catalog-backend-module-aws` (0.4.31 → 0.4.32-next.1)](#backstageplugin-catalog-backend-module-aws-0431--0432-next1)
  - [`@backstage/plugin-catalog-backend-module-azure` (0.3.26 → 0.3.27-next.1)](#backstageplugin-catalog-backend-module-azure-0326--0327-next1)
  - [`@backstage/plugin-catalog-backend-module-gcp` (0.3.26 → 0.3.27-next.1)](#backstageplugin-catalog-backend-module-gcp-0326--0327-next1)
  - [`@backstage/plugin-catalog-backend-module-github` (0.14.4 → 0.14.5-next.1)](#backstageplugin-catalog-backend-module-github-0144--0145-next1)
  - [`@backstage/plugin-catalog-backend-module-gitlab` (0.8.12 → 0.8.13-next.1)](#backstageplugin-catalog-backend-module-gitlab-0812--0813-next1)
  - [`@backstage/plugin-catalog-backend-module-ldap` (0.13.1 → 0.13.2-next.1)](#backstageplugin-catalog-backend-module-ldap-0131--0132-next1)
  - [`@backstage/plugin-catalog-backend-module-msgraph` (0.10.9 → 0.10.10-next.1)](#backstageplugin-catalog-backend-module-msgraph-0109--01010-next1)
  - [`@backstage/plugin-catalog-graph` (0.7.0 → 0.7.1-next.1)](#backstageplugin-catalog-graph-070--071-next1)
  - [`@backstage/plugin-catalog-import` (0.13.21 → 0.13.22-next.1)](#backstageplugin-catalog-import-01321--01322-next1)
  - [`@backstage/plugin-catalog-unprocessed-entities` (0.2.38 → 0.2.39-next.1)](#backstageplugin-catalog-unprocessed-entities-0238--0239-next1)
  - [`@backstage/plugin-config-schema` (0.1.87 → 0.1.88-next.1)](#backstageplugin-config-schema-0187--0188-next1)
  - [`@backstage/plugin-devtools` (0.1.46 → 0.1.47-next.1)](#backstageplugin-devtools-0146--0147-next1)
  - [`@backstage/plugin-devtools-backend` (0.5.24 → 0.5.25-next.1)](#backstageplugin-devtools-backend-0524--0525-next1)
  - [`@backstage/plugin-devtools-common` (0.1.29 → 0.1.30-next.0)](#backstageplugin-devtools-common-0129--0130-next0)
  - [`@backstage/plugin-events-backend` (0.6.9 → 0.6.10-next.1)](#backstageplugin-events-backend-069--0610-next1)
  - [`@backstage/plugin-events-backend-module-aws-sqs` (0.4.29 → 0.4.30-next.1)](#backstageplugin-events-backend-module-aws-sqs-0429--0430-next1)
  - [`@backstage/plugin-events-backend-module-github` (0.5.1 → 0.5.2-next.1)](#backstageplugin-events-backend-module-github-051--052-next1)
  - [`@backstage/plugin-home` (0.9.13 → 0.9.14-next.1)](#backstageplugin-home-0913--0914-next1)
  - [`@backstage/plugin-kubernetes` (0.12.26 → 0.12.27-next.1)](#backstageplugin-kubernetes-01226--01227-next1)
  - [`@backstage/plugin-kubernetes-backend` (0.22.0 → 0.22.1-next.1)](#backstageplugin-kubernetes-backend-0220--0221-next1)
  - [`@backstage/plugin-mcp-actions-backend` (0.2.5 → 0.2.6-next.1)](#backstageplugin-mcp-actions-backend-025--026-next1)
  - [`@backstage/plugin-mui-to-bui` (0.2.14 → 0.2.15-next.1)](#backstageplugin-mui-to-bui-0214--0215-next1)
  - [`@backstage/plugin-notifications` (0.6.3 → 0.6.4-next.1)](#backstageplugin-notifications-063--064-next1)
  - [`@backstage/plugin-org` (0.8.2 → 0.8.3-next.1)](#backstageplugin-org-082--083-next1)
  - [`@backstage/plugin-permission-node` (0.11.7 → 0.11.8-next.1)](#backstageplugin-permission-node-0117--0118-next1)
  - [`@backstage/plugin-scaffolder-backend-module-bitbucket-server` (0.2.29 → 0.2.30-next.1)](#backstageplugin-scaffolder-backend-module-bitbucket-server-0229--0230-next1)
  - [`@backstage/plugin-signals-backend` (0.3.22 → 0.3.23-next.1)](#backstageplugin-signals-backend-0322--0323-next1)
  - [`@backstage/plugin-user-settings` (0.9.10 → 0.9.11-next.1)](#backstageplugin-user-settings-0910--0911-next1)
  - [`@backstage/ui` (0.20.1 → 0.20.2-next.1)](#backstageui-0201--0202-next1)
- [Minor version bumps](#minor-version-bumps)
  - [`@backstage/types` (1.2.3 → 1.3.0-next.0)](#backstagetypes-123--130-next0)
- [Other patch version bumps](#other-patch-version-bumps)
  - [`@backstage/backend-app-api` (1.9.1 → 1.9.2-next.1)](#backstagebackend-app-api-191--192-next1)
  - [`@backstage/catalog-model` (1.10.4 → 1.10.5-next.0)](#backstagecatalog-model-1104--1105-next0)
  - [`@backstage/config-loader` (1.11.6 → 1.11.7-next.1)](#backstageconfig-loader-1116--1117-next1)
  - [`@backstage/core-app-api` (1.20.9 → 1.20.10-next.1)](#backstagecore-app-api-1209--12010-next1)
  - [`@backstage/frontend-app-api` (1.0.2 → 1.0.3-next.1)](#backstagefrontend-app-api-102--103-next1)
  - [`@backstage/frontend-plugin-api` (1.1.0 → 1.1.1-next.0)](#backstagefrontend-plugin-api-110--111-next0)
  - [`@backstage/frontend-test-utils` (1.0.1 → 1.0.2-next.1)](#backstagefrontend-test-utils-101--102-next1)
  - [`@backstage/plugin-catalog` (2.2.0 → 2.2.1-next.1)](#backstageplugin-catalog-220--221-next1)
  - [`@backstage/plugin-catalog-backend` (4.1.0 → 4.1.1-next.1)](#backstageplugin-catalog-backend-410--411-next1)
  - [`@backstage/plugin-catalog-react` (4.1.0 → 4.1.1-next.1)](#backstageplugin-catalog-react-410--411-next1)
  - [`@backstage/plugin-scaffolder` (1.41.1 → 1.41.2-next.1)](#backstageplugin-scaffolder-1411--1412-next1)
  - [`@backstage/plugin-scaffolder-react` (3.1.0 → 3.1.1-next.1)](#backstageplugin-scaffolder-react-310--311-next1)
  - [`@backstage/plugin-search` (1.8.1 → 1.8.2-next.1)](#backstageplugin-search-181--182-next1)
  - [`@backstage/plugin-search-backend-module-elasticsearch` (2.0.3 → 2.0.4-next.1)](#backstageplugin-search-backend-module-elasticsearch-203--204-next1)
  - [`@backstage/plugin-search-react` (1.13.0 → 1.13.1-next.1)](#backstageplugin-search-react-1130--1131-next1)
  - [`@backstage/plugin-techdocs` (1.20.1 → 1.20.2-next.1)](#backstageplugin-techdocs-1201--1202-next1)
  - [`@backstage/plugin-techdocs-backend` (2.5.0 → 2.5.1-next.1)](#backstageplugin-techdocs-backend-250--251-next1)
- [Excluded dependency updates](#excluded-dependency-updates)

## Newly added packages

### `@backstage/cli-module-report-api` (new, [0.1.0-next.1](../../changelogs/@backstage/cli-module-report-api.md#010-next1))

#### 0.1.0-next.1

##### Minor Changes

- [`46a4c74`](https://github.com/backstage/backstage/commit/46a4c74): SQL reports now run migrations in parallel using PostgreSQL. If you use `--sql-reports`, install `embedded-postgres` as a dev dependency at the project root. Pin the dependency to choose the PostgreSQL version used for your reports.
- [`ea551c4`](https://github.com/backstage/backstage/commit/ea551c4): The `api-reports` command now reads source files directly using its own TypeScript 7.1 compiler. Regenerate and review your reports once to account for the new format, which includes referenced local types and inline imports.

  **BREAKING** The `api-reports` command now rejects `--docs` and `--omit-messages` (`-o`). The `--tsc` flag now prints a warning and no longer runs type checking.

  - Remove `--tsc` and run type checking separately.
  - Remove `--omit-messages` (`-o`). API Extractor message codes no longer apply. Use `--allow-warnings` to allow warnings for specific packages.
  - Replace `--docs` with a separate TypeDoc command.

##### Patch Changes

- [`6f7a494`](https://github.com/backstage/backstage/commit/6f7a494): CLI reports now load standalone CLI modules directly to collect help pages on a shared worker thread.
- [`834d041`](https://github.com/backstage/backstage/commit/834d041): Fixed an issue where `api-reports` could skip unrelated packages in workspaces containing inline packages or packages without a Backstage role.

#### 0.0.1-next.0

##### Patch Changes

- [`d0cd19e`](https://github.com/backstage/backstage/commit/d0cd19e): Added a CLI module that provides the `api-reports` command for generating API, CLI and SQL reports.

### `@backstage/repo-tools-defaults` (new, [0.0.1-next.1](../../changelogs/@backstage/repo-tools-defaults.md#001-next1))

#### 0.0.1-next.0

##### Patch Changes

- [`2114da9`](https://github.com/backstage/backstage/commit/2114da9): Added the default set of CLI modules for the `backstage-repo-tools` CLI.

### `@backstage/ui-devx` (new, [0.1.1-next.0](../../changelogs/@backstage/ui-devx.md#011-next0))

#### 0.1.1-next.0

##### Patch Changes

- [`e42c8c9`](https://github.com/backstage/backstage/commit/e42c8c9): Added `Status` for showing success, warning, danger, pending, running, and aborted states with an optional label.

  **Affected components:** Status

- [`8966d24`](https://github.com/backstage/backstage/commit/8966d24): Added `EmptyState` to explain why a view has no content and offer a next step with an optional action. It adapts to the available space, from a compact row in a card to centered content on a page.

  **Affected components:** EmptyState

## Breaking changes

### `@backstage/backend-defaults` (0.20.0 → [0.20.1-next.1](../../changelogs/@backstage/backend-defaults.md#0201-next1))

#### 0.20.1-next.1

##### Patch Changes

- [`99003e0`](https://github.com/backstage/backstage/commit/99003e0): Fixed scheduled tasks with `scope: 'local'` and `frequency: { trigger: 'manual' }`, which used to run once a second instead of waiting to be triggered.
- [`69de7df`](https://github.com/backstage/backstage/commit/69de7df): The root logger now also redacts secrets that contain characters that JSON escapes, such as the line breaks in a private key. Before, the JSON output printed them in clear text. A secret that starts with another secret is now also redacted whole, not only the part they share.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.
- [`e73a43c`](https://github.com/backstage/backstage/commit/e73a43c): WebSocket routes now support named path parameters such as `/rooms/:roomId`. Literal routes take precedence, including when a client uses percent encoding. To match a literal leading colon, register it as `%3A`.

#### 0.20.1-next.0

##### Patch Changes

- [`5d64e02`](https://github.com/backstage/backstage/commit/5d64e02): The alpha Actions Registry and its test utilities now accept schemas directly in `register` if they support Standard Schema validation and Standard JSON Schema conversion to draft-07. Upgrade the backend registry before deploying plugins that pass schemas directly. Zod v3 callbacks are deprecated.

  **BREAKING ALPHA**: If you supply explicit type arguments to `register`, remove them so TypeScript can infer the schema types. The types `ActionsRegistryActionOptions`, `ActionsRegistryActionContext`, and `ActionsRegistryActionExample` now take one type argument for the entire `schema` object. Existing calls with inferred Zod callbacks continue to work.

  The registry validates input and secrets before the handler runs and validates the handler's output before returning it. Each step applies any transformations defined by the schema. Discovery schemas and examples describe the values callers send and receive.

  **BREAKING PRODUCERS**: Custom implementations and mocks of `ActionsRegistryService` must support both forms of `register`. Check for `~standard` on the input schema before treating it as a callback. Some Standard Schema implementations are functions.

- [`fba12b4`](https://github.com/backstage/backstage/commit/fba12b4): Added a `backend.auth.pluginTokenAlgorithm` configuration option for the algorithm used when minting plugin-to-plugin tokens with the database key store. Defaults to ES256. Set it to ML-DSA-65 if your runtime supports that algorithm (Node 24+); the backend probes key generation at startup and rejects algorithms the runtime cannot use. Invalid algorithm names are also rejected at startup. Static `pluginKeyStore` keys continue to use each key's own `algorithm` setting for both key loading and token minting; values outside the supported allowlist (previously accepted as free-form strings) now stop the backend at startup.

### `@backstage/backend-plugin-api` (1.12.1 → [1.13.0-next.1](../../changelogs/@backstage/backend-plugin-api.md#1130-next1))

#### 1.13.0-next.1

##### Minor Changes

- [`767b60a`](https://github.com/backstage/backstage/commit/767b60a): WebSocket handlers now receive decoded path parameters. TypeScript infers the keys from the route, so a handler registered at `/rooms/:roomId` can read `params.roomId`.

  **BREAKING PRODUCERS**: Custom implementations and mocks of `HttpRouterService` and `RootHttpRouterService` must pass `params` when invoking WebSocket handlers. Supply the decoded values for named parameters or `{}` for literal routes.

#### 1.13.0-next.0

##### Minor Changes

- [`5d64e02`](https://github.com/backstage/backstage/commit/5d64e02): The alpha Actions Registry and its test utilities now accept schemas directly in `register` if they support Standard Schema validation and Standard JSON Schema conversion to draft-07. Upgrade the backend registry before deploying plugins that pass schemas directly. Zod v3 callbacks are deprecated.

  **BREAKING ALPHA**: If you supply explicit type arguments to `register`, remove them so TypeScript can infer the schema types. The types `ActionsRegistryActionOptions`, `ActionsRegistryActionContext`, and `ActionsRegistryActionExample` now take one type argument for the entire `schema` object. Existing calls with inferred Zod callbacks continue to work.

  The registry validates input and secrets before the handler runs and validates the handler's output before returning it. Each step applies any transformations defined by the schema. Discovery schemas and examples describe the values callers send and receive.

  **BREAKING PRODUCERS**: Custom implementations and mocks of `ActionsRegistryService` must support both forms of `register`. Check for `~standard` on the input schema before treating it as a callback. Some Standard Schema implementations are functions.

### `@backstage/backend-test-utils` (1.13.0 → [1.14.0-next.1](../../changelogs/@backstage/backend-test-utils.md#1140-next1))

#### 1.14.0-next.1

##### Patch Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

#### 1.14.0-next.0

##### Minor Changes

- [`5d64e02`](https://github.com/backstage/backstage/commit/5d64e02): The alpha Actions Registry and its test utilities now accept schemas directly in `register` if they support Standard Schema validation and Standard JSON Schema conversion to draft-07. Upgrade the backend registry before deploying plugins that pass schemas directly. Zod v3 callbacks are deprecated.

  **BREAKING ALPHA**: If you supply explicit type arguments to `register`, remove them so TypeScript can infer the schema types. The types `ActionsRegistryActionOptions`, `ActionsRegistryActionContext`, and `ActionsRegistryActionExample` now take one type argument for the entire `schema` object. Existing calls with inferred Zod callbacks continue to work.

  The registry validates input and secrets before the handler runs and validates the handler's output before returning it. Each step applies any transformations defined by the schema. Discovery schemas and examples describe the values callers send and receive.

  **BREAKING PRODUCERS**: Custom implementations and mocks of `ActionsRegistryService` must support both forms of `register`. Check for `~standard` on the input schema before treating it as a callback. Some Standard Schema implementations are functions.

### `@backstage/cli-module-migrate` (0.2.4 → [0.2.5-next.1](../../changelogs/@backstage/cli-module-migrate.md#025-next1))

#### 0.2.5-next.1

##### Patch Changes

- [`f6023e6`](https://github.com/backstage/backstage/commit/f6023e6): Added pnpm catalog support to `versions:bump` and `versions:migrate`. By default, `versions:bump` updates explicit version ranges and the default catalog. Use `--catalog <name>` to update a named catalog separately.

  Added `--dry-run` to preview version bumps and `--dry-run --json` to output the resolved versions as JSON.

#### 0.2.5-next.0

##### Patch Changes

- [`7cbf0ab`](https://github.com/backstage/backstage/commit/7cbf0ab): `versions:bump` no longer fails when the lockfile can't be read, for example when a build system manages the installs. It warns and skips the report of possibly breaking updates instead.
- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-node` (0.4.0 → [0.5.0-next.1](../../changelogs/@backstage/cli-node.md#050-next1))

#### 0.5.0-next.1

##### Patch Changes

- [`d98c371`](https://github.com/backstage/backstage/commit/d98c371): Deprecated the `Lockfile` class. Use `detectPackageManager` from `@backstage/cli-node/alpha` to read lockfiles instead. The `YarnLockfile` export from `1.59.0-next.0` is removed.
- [`8236237`](https://github.com/backstage/backstage/commit/8236237): The experimental package manager API in `@backstage/cli-node/alpha` can now read and update pnpm catalogs, and read pnpm overrides.
- [`d98c371`](https://github.com/backstage/backstage/commit/d98c371): Fixed `--since` missing packages in pnpm workspaces when a lockfile update only changes which versions their dependencies resolve to.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

#### 0.5.0-next.0

##### Minor Changes

- [`ebc4a7b`](https://github.com/backstage/backstage/commit/ebc4a7b): Added an experimental package manager API in the new `@backstage/cli-node/alpha` entry point. `detectPackageManager()` returns the `PackageManager` of a workspace, which installs dependencies, runs scripts, packs packages, fetches package information, and reads the lockfile. When a signal ends a command that it runs, it rejects with an error that has the name of the signal in its `signal` property. Yarn and pnpm are supported, and pnpm requires version 11.28 or a later 11.x release, or 12.7 or later. The pnpm version is checked the first time pnpm runs, so detecting the package manager and reading the lockfile work where pnpm is not installed. The package manager is picked from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, then from the lockfile, then from `pnpm-workspace.yaml` or the `workspaces` field. The API may change in any release while it is experimental.

  **BREAKING**: The package now has an `exports` field in its `package.json`, which comes with the new entry point. Imports of files inside the package, such as `@backstage/cli-node/dist/...`, no longer work.

- [`b260675`](https://github.com/backstage/backstage/commit/b260675): **BREAKING**: `GitUtils.listChangedFiles` now only lists files inside the workspace root, with paths relative to it, and `GitUtils.readFileAtRef` reads paths relative to the workspace root. Tracked changes and the files at a ref previously used paths relative to the root of the git repository, which made the `--since` option of `repo build`, `repo test`, and `repo lint` miss committed and uncommitted changes to tracked files when the workspace root is in a subdirectory of the repository. Paths with other characters than ASCII are also no longer quoted and escaped. Otherwise nothing changes when the workspace root is the root of the repository.

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): `isMonoRepo` now also recognizes a workspace that declares its packages in `pnpm-workspace.yaml`, as groundwork for pnpm support. `PackageGraph.listTargetPackages` reads the packages of such a workspace from that file also when the root `package.json` has a `workspaces` field, lists only the packages inside a Backstage installation that is in a subdirectory of the workspace, and lists a directory that is not the root of a workspace as a single package. `detectPackageManager` now reads the `packageManager` and `devEngines.packageManager` fields of the root `package.json` before the lockfiles, like the lookup of the workspace root does. Yarn is still the only supported package manager, and is also used for a project that names another one.
- [`ebc4a7b`](https://github.com/backstage/backstage/commit/ebc4a7b): The `Lockfile` class is now called `YarnLockfile`, since it only reads `yarn.lock` files. `Lockfile` is still exported as a deprecated alias, so existing imports keep working.
- [`ebc4a7b`](https://github.com/backstage/backstage/commit/ebc4a7b): `PackageGraph.listChangedPackages` with `analyzeLockfile` now treats every package as changed when the changed lockfile can't be compared with the one at the given ref. This includes a changed lockfile of another package manager, such as a `pnpm-lock.yaml` in a Yarn workspace, which was previously ignored. The `--since` option of `repo build`, `repo test`, and `repo lint` uses this.

### `@backstage/plugin-events-node` (0.5.1 → [0.5.2-next.1](../../changelogs/@backstage/plugin-events-node.md#052-next1))

#### 0.5.2-next.0

##### Patch Changes

- [`d908992`](https://github.com/backstage/backstage/commit/d908992): Set `instances: 'all'` when subscribing to deliver each event to every active instance of the subscriber. By default, instances with the same subscriber ID continue to share the work.

  **BREAKING PRODUCERS**: If you provide a custom `EventsService`, make sure it delivers each event to every subscribed instance when `instances: 'all'` is set. The Signals backend relies on this behavior to reach clients connected to different instances.

### `@backstage/plugin-scaffolder-backend-module-gitlab` (0.12.5 → [0.13.0-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitlab.md#0130-next1))

#### 0.13.0-next.1

##### Minor Changes

- [`2118a27`](https://github.com/backstage/backstage/commit/2118a27): **BREAKING**: The `gitlab:projectAccessToken:create` and `gitlab:projectDeployToken:create` actions now require the `variableKey` input and always store the generated token as a masked GitLab CI/CD variable. The raw `access_token` and `deploy_token` outputs have been removed. To migrate, add `variableKey` to these steps and replace any use of `steps.<id>.output.access_token` or `steps.<id>.output.deploy_token` (for example, a follow-up `gitlab:projectVariable:create` step) with the CI/CD variable. The actions return the variable name as `variableKey`, and the deploy token action still returns `user`.

  The CI/CD variable is always created in the same project as the token. Templates that passed the raw token to another project, a group variable, or an external secret store can no longer do so.

### `@backstage/repo-tools` (0.20.0 → [0.21.0-next.1](../../changelogs/@backstage/repo-tools.md#0210-next1))

#### 0.21.0-next.1

##### Minor Changes

- [`97c8d3c`](https://github.com/backstage/backstage/commit/97c8d3c): **BREAKING** The `backstage-repo-tools api-reports` command is now provided by `@backstage/cli-module-report-api`. If you use this command, see the [`@backstage/cli-module-report-api` changelog](https://github.com/backstage/backstage/blob/master/packages/cli-module-report-api/CHANGELOG.md) for breaking changes and migration instructions.

##### Patch Changes

- [`d98c371`](https://github.com/backstage/backstage/commit/d98c371): Internal update to how `package-docs` reads the lockfile.

#### 0.20.1-next.0

##### Patch Changes

- [`2114da9`](https://github.com/backstage/backstage/commit/2114da9): The `backstage-repo-tools` CLI now runs through the standard Backstage CLI module system. All commands and options are invoked in the same way as before, but the help output for the top-level command and command groups now uses the same format as the Backstage CLI. Commands that have moved to CLI modules may now exit with a code other than 1 for some failures, for example 74 for invalid input, so scripts that check for an exit code of exactly 1 should check for any non-zero code instead.
- [`6c3a20a`](https://github.com/backstage/backstage/commit/6c3a20a): `package-docs` no longer fails outside the Backstage repository, and it now finds the root `tsconfig.json` from a package at any depth below the root, where it used to assume two levels. The OpenAPI `diff` commands now find the specs at the base ref when the project is in a subdirectory of the git repository. Commands also find the root of a pnpm workspace. In a Backstage installation in a subdirectory of a larger workspace, they work on the packages and files of the installation, and find the tools that the package manager installed in a parent directory.
- [`0dbd6a4`](https://github.com/backstage/backstage/commit/0dbd6a4): The commands that need TypeScript, Prettier or TypeDoc now always use the versions installed in your project root. If a command needs TypeScript or TypeDoc and it isn't installed there, it now fails with an error that tells you to add it to your root `package.json`. Prettier is still optional, and formatting is skipped when it isn't installed. A warning is printed if the installed version is outside the supported range, which is `>=5.0.0` for TypeScript, `^2.8.1 || ^3.8.1` for Prettier and `^0.28.0` for TypeDoc. The `@microsoft/api-extractor-model`, `@microsoft/tsdoc` and `@microsoft/tsdoc-config` packages are no longer peer dependencies and are installed with the package.
- [`40f0884`](https://github.com/backstage/backstage/commit/40f0884): The OpenAPI schema commands and `generate-patch` now run external tools without going through a shell, so paths containing spaces or special characters are handled correctly, and a failing command now reports a proper error with its exit code.

## 0.0.x patch version bumps

### `@backstage/plugin-kubernetes-cluster` (0.0.44 → [0.0.45-next.1](../../changelogs/@backstage/plugin-kubernetes-cluster.md#0045-next1))

#### 0.0.45-next.1

##### Patch Changes

- [`1c664fe`](https://github.com/backstage/backstage/commit/1c664fe): The Kubernetes cluster page now uses Backstage UI components for its layout, headings and loading state. The package no longer depends on Material UI.

## 0.x patch version bumps

### `@backstage/backend-dynamic-feature-service` (0.9.0 → [0.9.1-next.1](../../changelogs/@backstage/backend-dynamic-feature-service.md#091-next1))

#### 0.9.1-next.1

##### Patch Changes

- [`db7306f`](https://github.com/backstage/backstage/commit/db7306f): Dynamic backend plugins now also resolve the modules they share with the host backend from the hidden `node_modules/.pnpm/node_modules` directory of pnpm, after the other places. Under the global virtual store of pnpm, a backend started with plain `node` could not load dynamic plugins that use packages the backend only depends on indirectly, such as `@backstage/backend-plugin-api`.

#### 0.9.1-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): The dynamic plugins root directory is now resolved from the root of the Backstage installation, while modules shared with the backend are still resolved from the root of the workspace. The two differ in a pnpm workspace with the Backstage installation in a subdirectory. In a Yarn workspace both are the same directory, so nothing changes.
- [`ef099c5`](https://github.com/backstage/backstage/commit/ef099c5): This package no longer depends on `@backstage/cli-node`, so that the libraries that the CLI uses to read pnpm lockfiles stay out of backend installs. The `BackstagePackageJson`, `PackageRole`, and `PackagePlatform` types that the API of this package refers to are now exported from it.

### `@backstage/cli` (0.37.0 → [0.37.1-next.1](../../changelogs/@backstage/cli.md#0371-next1))

#### 0.37.1-next.1

##### Patch Changes

- [`070fff8`](https://github.com/backstage/backstage/commit/070fff8): The `asset-types` declarations no longer reference the `react-dom` types, which they don't use and which the package doesn't depend on. The Jest and Node.js configuration files that load a CLI module, such as `config/nodeTransform.cjs`, now report the module as missing only when the module itself is missing. When one of its dependencies is missing, the original error is shown, which names that dependency.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

#### 0.37.1-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-common` (0.4.0 → [0.4.1-next.1](../../changelogs/@backstage/cli-common.md#041-next1))

#### 0.4.1-next.0

##### Patch Changes

- [`58649be`](https://github.com/backstage/backstage/commit/58649be): Added an alpha entry point, `@backstage/cli-common/alpha`, that exports `detectProjectPackageManager` and `detectProjectWorkspace`. They decide the package manager of a project, and the kind of workspace that a directory is the root of, from its `package.json` file, lockfiles, and `pnpm-workspace.yaml` file in the same way as the lookup of the workspace root in `targetPaths`.
- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): `targetPaths` now has two roots. `workspaceRootDir` is the root of the package manager workspace, and `installationRootDir` is the root of the Backstage installation. `targetPaths` finds the root of a pnpm workspace through its `pnpm-workspace.yaml` file, and inside a pnpm workspace the nearest directory with a `backstage.json` file is the root of a Backstage installation. In a Yarn workspace both roots are the workspace root, and a Yarn project inside a pnpm workspace is a workspace of its own. `backstageJsonPath` is the `backstage.json` file in the installation root, and `resolveWorkspaceRoot` and `resolveInstallationRoot` resolve paths relative to each root.

  The workspace root is now also found through a `pnpm-workspace.yaml` file with a `packages` field. Below such a file, a `workspaces` field in a directory that is not a Yarn project no longer starts a workspace of its own.

  `rootDir` and `resolveRoot` are deprecated. They keep returning the workspace root, as does the deprecated `findPaths`, so switch to whichever of the two roots you need. `overrideTargetPaths` accepts `workspaceRootDir`, `installationRootDir`, and `backstageJsonPath` options.

### `@backstage/cli-module-auth` (0.1.7 → [0.1.8-next.1](../../changelogs/@backstage/cli-module-auth.md#018-next1))

#### 0.1.8-next.1

##### Patch Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/cli-module-build` (0.2.0 → [0.2.1-next.1](../../changelogs/@backstage/cli-module-build.md#021-next1))

#### 0.2.1-next.1

##### Patch Changes

- [`037e8e5`](https://github.com/backstage/backstage/commit/037e8e5): Package builds now include the source maps of `.mjs` files, and imports of images and other assets always point to the copied file. Previously, assets could be missing or end up outside of `dist` when imported by an entry point in a subdirectory, such as `src/alpha/index.ts`, or re-exported from another directory.
- [`d98c371`](https://github.com/backstage/backstage/commit/d98c371): Patch files and pnpmfiles that are symbolic links are now copied into dist workspaces as the files they point to.

#### 0.2.1-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): `package start --link` now also accepts a linked workspace that declares its packages in `pnpm-workspace.yaml`, as groundwork for pnpm support. In a Yarn project that file is not read.
- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Frontend builds no longer fail under the pnpm `isolated` node linker when a default module federation shared dependency is only available through the packages that pnpm hoists for its own use. Such a dependency is now skipped, as when it is not installed, and is shared again once the app declares it. The large dependencies of the initial page load also get one chunk per package under the `isolated` linker, as with the other linkers, rather than a single chunk for all of them.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): In pnpm projects, the dist workspace that `build-workspace` and backend package builds create now has what `pnpm install --frozen-lockfile` needs: `pnpm-workspace.yaml`, the patch files and the pnpmfiles that the install reads, and a `pnpm-lock.yaml` without the dependencies of bundled packages such as the app, and without the workspace packages that the dist workspace doesn't contain. Packages that are repacked keep their `workspace:` and `catalog:` dependency ranges, so that workspace packages are linked rather than looked up in the registry. The backend `skeleton.tar.gz` also contains these files. A pnpmfile that loads other local files, or a patch file that is missing, fails the build with an error that names them, since only the pnpmfile itself is copied.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-module-config` (0.1.10 → [0.1.11-next.1](../../changelogs/@backstage/cli-module-config.md#0111-next1))

#### 0.1.11-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.

### `@backstage/cli-module-eslint` (0.1.1 → [0.1.2-next.1](../../changelogs/@backstage/cli-module-eslint.md#012-next1))

#### 0.1.2-next.1

##### Patch Changes

- [`7b95998`](https://github.com/backstage/backstage/commit/7b95998): Common libraries now get a lint error for `lodash/*` imports without a file extension, since they break ESM consumers.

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

### `@backstage/cli-module-maintenance` (0.1.8 → [0.1.9-next.1](../../changelogs/@backstage/cli-module-maintenance.md#019-next1))

#### 0.1.9-next.1

##### Patch Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

#### 0.1.9-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-module-new` (0.1.10 → [0.1.11-next.1](../../changelogs/@backstage/cli-module-new.md#0111-next1))

#### 0.1.11-next.1

##### Patch Changes

- [`f6023e6`](https://github.com/backstage/backstage/commit/f6023e6): In pnpm workspaces, `backstage-cli new` now writes `catalog:` for the dependencies of a new package that have an entry in the default catalog of `pnpm-workspace.yaml`, so that new packages work in repositories that require catalogs, for example through the `pnpm/json-enforce-catalog` lint rule. The peer dependencies of new plugins keep the ranges of the templates, so that they keep accepting every supported React version.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

#### 0.1.11-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): Commands now tell the package manager workspace apart from the Backstage installation inside it, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`714b7b0`](https://github.com/backstage/backstage/commit/714b7b0): The `new` command now adds the dependency on a new plugin to the app or backend also when it runs in a subdirectory of the project. It used to fail there, or write the `package.json` to a path below the current directory.
- [`ef3b09d`](https://github.com/backstage/backstage/commit/ef3b09d): `new` now stops, reports that it failed to create the package, and exits with a failing exit code when it gets a signal, for example from Ctrl+C, while it installs or lints, rather than carry on and report success.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): Added experimental support for pnpm workspaces. Commands detect pnpm from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, and then run pnpm and read `pnpm-lock.yaml` where they would run Yarn and read `yarn.lock`. pnpm 11.28 or a later 11.x release, or pnpm 12.7 or later, is required by the commands that run pnpm. Commands that only read the project files, such as `repo test`, also work where pnpm is not installed, for example in the sandbox of a build system. Yarn projects are detected and handled as before. A Backstage installation can also live in a subdirectory of a larger pnpm workspace, where its `backstage.json` file marks its root. Commands then read the configuration and the root `package.json` from there and work on the workspace packages inside it, while the lockfile and package manager settings are read from the root of the workspace.

### `@backstage/cli-module-test-jest` (0.1.9 → [0.1.10-next.1](../../changelogs/@backstage/cli-module-test-jest.md#0110-next1))

#### 0.1.10-next.1

##### Patch Changes

- [`7f3baec`](https://github.com/backstage/backstage/commit/7f3baec): With Jest 30, `package test --help` now displays help without starting the test runner.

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

### `@backstage/core-compat-api` (0.6.1 → [0.6.2-next.1](../../changelogs/@backstage/core-compat-api.md#062-next1))

#### 0.6.2-next.1

##### Patch Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/core-components` (0.18.17 → [0.18.18-next.1](../../changelogs/@backstage/core-components.md#01818-next1))

#### 0.18.18-next.1

##### Patch Changes

- [`90af2bd`](https://github.com/backstage/backstage/commit/90af2bd): Added `@backstage/frontend-plugin-api` to the dependencies. The type declarations of the package import its `TranslationRef` type, which package managers that don't hoist dependencies, such as pnpm, could not resolve.
- [`8966d24`](https://github.com/backstage/backstage/commit/8966d24): Deprecated `EmptyState`, `EmptyStateClassKey` and `EmptyStateImageClassKey`. Use `EmptyState` from `@backstage/ui-devx` and replace the `missing` illustration with an optional `icon` element.
- [`b3007ac`](https://github.com/backstage/backstage/commit/b3007ac): Deprecated `InfoCard`, `InfoCardVariants`, `InfoCardClassKey` and `CardActionsTopRightClassKey`. Use `Card`, `CardHeader`, `CardBody` and `CardFooter` from `@backstage/ui`. The new card does not provide an error boundary.
- [`e5d2409`](https://github.com/backstage/backstage/commit/e5d2409): Deprecated `Progress`. In the new frontend system, use `Progress` from `@backstage/frontend-plugin-api` for indeterminate loading. For determinate progress, use a native `<progress>` element with `value` and `max`.
- [`3464a50`](https://github.com/backstage/backstage/commit/3464a50): Fixed horizontal padding on the action buttons in `OAuthRequestDialog` so the `REJECT ALL` button is no longer flush against the right edge of the dialog.
- [`e42c8c9`](https://github.com/backstage/backstage/commit/e42c8c9): Deprecated `StatusOK`, `StatusWarning`, `StatusError`, `StatusPending`, `StatusRunning`, `StatusAborted`, and `StatusClassKey`. Use `Status` from `@backstage/ui-devx` with the corresponding `status` value of `success`, `warning`, `danger`, `pending`, `running`, or `aborted`.
- [`6d66ec5`](https://github.com/backstage/backstage/commit/6d66ec5): Fixed `LogViewer` dropping the browser's text selection whenever the surrounding component re-rendered with the same log text. The row component was recreated on every render, which made React remount the visible rows and replace their DOM nodes. It is now defined once, so re-rendering the viewer no longer replaces the rows.
- [`ef0d43e`](https://github.com/backstage/backstage/commit/ef0d43e): Deprecated `ProxiedSignInPage` and `ProxiedSignInPageProps`. For the new frontend system, import them from `@backstage/plugin-auth-react` instead.
- [`a9b5fb5`](https://github.com/backstage/backstage/commit/a9b5fb5): Deprecated `SignInPage`, `SignInProviderConfig`, `IdentityProviders`, and the sign-in page's Material UI class keys. For the new frontend system, import the component and provider types from `@backstage/plugin-auth-react` and use Backstage UI theming.

#### 0.18.18-next.0

##### Patch Changes

- [`d86adf0`](https://github.com/backstage/backstage/commit/d86adf0): Deprecated `HorizontalScrollGrid` and `HorizontalScrollGridClassKey`. Use a flex container with `overflow-x: auto` for native horizontal scrolling.
- [`52d2b56`](https://github.com/backstage/backstage/commit/52d2b56): Deprecated `OAuthRequestDialog` and `OAuthRequestDialogClassKey`. The new frontend system provides the dialog automatically, so you can remove it from your app root when migrating.
- [`71e3f01`](https://github.com/backstage/backstage/commit/71e3f01): Fixed `LogViewer` styles not being reset by ANSI reset codes such as `ESC[0m`, which made colors leak into the following text and lines. Combined codes such as `ESC[1;31m` are now applied as well.
- [`1351e00`](https://github.com/backstage/backstage/commit/1351e00): Updated dependency `@dagrejs/dagre` to `^3.0.0`.

### `@backstage/create-app` (0.9.5 → [0.9.6-next.1](../../changelogs/@backstage/create-app.md#096-next1))

#### 0.9.6-next.1

##### Patch Changes

- Bumped create-app version.

#### 0.9.6-next.0

##### Patch Changes

- Bumped create-app version.

### `@backstage/eslint-plugin` (0.4.0 → [0.4.1-next.0](../../changelogs/@backstage/eslint-plugin.md#041-next0))

#### 0.4.1-next.0

##### Patch Changes

- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): The fix for `no-undeclared-imports` now uses pnpm to add and remove dependencies in pnpm workspaces, which it recognizes from the `packageManager` or `devEngines.packageManager` field of the root `package.json`, from `pnpm-lock.yaml`, or from `pnpm-workspace.yaml`, also for a Backstage installation in a subdirectory of a pnpm workspace. Workspace packages are added with a `workspace:^` range.

### `@backstage/frontend-adapter-react-router-v6` (0.2.1 → [0.2.2-next.0](../../changelogs/@backstage/frontend-adapter-react-router-v6.md#022-next0))

#### 0.2.2-next.0

##### Patch Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/frontend-adapter-react-router-v7` (0.2.1 → [0.2.2-next.0](../../changelogs/@backstage/frontend-adapter-react-router-v7.md#022-next0))

#### 0.2.2-next.0

##### Patch Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/frontend-adapter-tanstack-router` (0.3.0 → [0.3.1-next.0](../../changelogs/@backstage/frontend-adapter-tanstack-router.md#031-next0))

#### 0.3.1-next.0

##### Patch Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/plugin-api-docs` (0.14.10 → [0.14.11-next.1](../../changelogs/@backstage/plugin-api-docs.md#01411-next1))

#### 0.14.11-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`be9f6d3`](https://github.com/backstage/backstage/commit/be9f6d3): Updated dependency `@asyncapi/react-component` to `^3.0.0`.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-app` (0.6.2 → [0.6.3-next.1](../../changelogs/@backstage/plugin-app.md#063-next1))

#### 0.6.3-next.1

##### Patch Changes

- [`e5d2409`](https://github.com/backstage/backstage/commit/e5d2409): The default loading indicator in the new frontend system now uses Backstage UI theme colors and respects reduced motion preferences.
- [`e6e2091`](https://github.com/backstage/backstage/commit/e6e2091): Added `lodash` to the dependencies. Both packages include code from other packages in their build output, and that code imports `lodash`, which package managers that don't hoist dependencies, such as pnpm with `hoist: false`, could not resolve.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.
- [`a9b5fb5`](https://github.com/backstage/backstage/commit/a9b5fb5): The default guest sign-in page now uses Backstage UI. Move any `signIn.*` translation overrides from the `core-components` namespace to `auth-react` using `authReactTranslationRef` from `@backstage/plugin-auth-react`.

#### 0.6.3-next.0

##### Patch Changes

- [`d0f35db`](https://github.com/backstage/backstage/commit/d0f35db): Fixed a bug where the first `dialog.update()` call on a dialog opened with JSX could reset form values and keyboard focus.
- [`6681a4c`](https://github.com/backstage/backstage/commit/6681a4c): The default 404 page now uses Backstage UI. Users can go back to the previous page or follow the support link configured in `app.support.url`.

  To customize the page text, use the `notFound.*` keys in the `app` translation namespace. Overrides for `errorPage.*` in `core-components` no longer apply to this page.

- [`155f36a`](https://github.com/backstage/backstage/commit/155f36a): The OAuth login dialog now uses Backstage UI and the Dialog API. Only the most recent dialog in the stack is rendered. The login dialog retains pending sign-ins and errors while another dialog is open, and disables login buttons during sign-in. After rejecting all requests, you can start a new login even if the previous sign-in popup is still open.
- [`e0e958c`](https://github.com/backstage/backstage/commit/e0e958c): Updated dependency `react-aria-components` to `~1.22.0`.

### `@backstage/plugin-app-visualizer` (0.2.11 → [0.2.12-next.1](../../changelogs/@backstage/plugin-app-visualizer.md#0212-next1))

#### 0.2.12-next.0

##### Patch Changes

- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): Added `appVisualizerTranslationRef`. The visualizer page title and its tab titles can now be translated.

### `@backstage/plugin-auth-backend` (0.32.0 → [0.32.1-next.1](../../changelogs/@backstage/plugin-auth-backend.md#0321-next1))

#### 0.32.1-next.1

##### Patch Changes

- [`6c71b4f`](https://github.com/backstage/backstage/commit/6c71b4f): Replaced the `connect-session-knex` dependency with a session store of its own, which uses the same `sessions` table, so existing sessions keep working. `connect-session-knex` is no longer maintained and imports `express-session` without declaring it, which fails when dependencies are not hoisted, for example under the global virtual store of pnpm. The periodic removal of expired sessions now also stops when the backend shuts down.

#### 0.32.1-next.0

##### Patch Changes

- [`1a68f60`](https://github.com/backstage/backstage/commit/1a68f60): Fixed a race condition in the OIDC server where concurrent token exchange or authorization session resolution requests could reuse a single-use authorization code or overwrite an already resolved authorization session.

### `@backstage/plugin-auth-backend-module-gitlab-provider` (0.4.10 → [0.4.11-next.0](../../changelogs/@backstage/plugin-auth-backend-module-gitlab-provider.md#0411-next0))

#### 0.4.11-next.0

##### Patch Changes

- [`eaeb51c`](https://github.com/backstage/backstage/commit/eaeb51c): Fixed additional GitLab scopes being lost on a page reload or in a new tab, which made the login popup appear again. The scopes granted to a session are now persisted and requested again on every token refresh.

### `@backstage/plugin-auth-react` (0.1.34 → [0.1.35-next.1](../../changelogs/@backstage/plugin-auth-react.md#0135-next1))

#### 0.1.35-next.1

##### Patch Changes

- [`ef0d43e`](https://github.com/backstage/backstage/commit/ef0d43e): Added `ProxiedSignInPage` and `ProxiedSignInPageProps` for apps behind an authenticating proxy. The page retrieves the existing session from the provider's `/refresh` endpoint without prompting the user to sign in again. It uses the app's loading indicator and shows a Backstage UI alert if sign-in fails. Use `authReactTranslationRef` to translate the alert title.
- [`a9b5fb5`](https://github.com/backstage/backstage/commit/a9b5fb5): Added a Backstage UI `SignInPage` for the new frontend system. Use `provider` for a single authentication provider with optional automatic sign-in or `providers` to offer a choice of providers, including guest access. Customize the built-in messages with `authReactTranslationRef`.

### `@backstage/plugin-catalog-backend-module-aws` (0.4.31 → [0.4.32-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-aws.md#0432-next1))

#### 0.4.32-next.0

##### Patch Changes

- [`ca1c69b`](https://github.com/backstage/backstage/commit/ca1c69b): The scheduled refreshes of the AWS S3 and GKE entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-azure` (0.3.26 → [0.3.27-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-azure.md#0327-next1))

#### 0.3.27-next.1

##### Patch Changes

- [`a640c1b`](https://github.com/backstage/backstage/commit/a640c1b): The scheduled refreshes of the Azure DevOps and Azure Blob Storage entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-gcp` (0.3.26 → [0.3.27-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-gcp.md#0327-next1))

#### 0.3.27-next.0

##### Patch Changes

- [`2aa3cca`](https://github.com/backstage/backstage/commit/2aa3cca): Updated dependency `@google-cloud/container` to `^7.0.0`.
- [`ca1c69b`](https://github.com/backstage/backstage/commit/ca1c69b): The scheduled refreshes of the AWS S3 and GKE entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-github` (0.14.4 → [0.14.5-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-github.md#0145-next1))

#### 0.14.5-next.1

##### Patch Changes

- [`c055295`](https://github.com/backstage/backstage/commit/c055295): The GitHub multi-org catalog provider now uses the shared GraphQL client with throttling and retries, matching the single-org provider. Large `githubOrg` syncs are less likely to fail on secondary rate limits or transient GitHub 5xx errors.

#### 0.14.5-next.0

##### Patch Changes

- [`97ba2b2`](https://github.com/backstage/backstage/commit/97ba2b2): Updated the `@octokit/auth-callback` dependency to `^6.0.0`.
- [`ce010ad`](https://github.com/backstage/backstage/commit/ce010ad): The scheduled refreshes of the GitHub entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-gitlab` (0.8.12 → [0.8.13-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab.md#0813-next1))

#### 0.8.13-next.1

##### Patch Changes

- [`150e6c1`](https://github.com/backstage/backstage/commit/150e6c1): Added glob pattern support for `catalog.providers.gitlab.<id>.entityFilename` in `GitlabDiscoveryEntityProvider`, including push event handling for matching added, removed, and modified files. This includes patterns such as `**/catalog-info.y?(a)ml` to discover both `.yaml` and `.yml` catalog files.

#### 0.8.13-next.0

##### Patch Changes

- [`2c476d5`](https://github.com/backstage/backstage/commit/2c476d5): Fixed `GitlabOrgDiscoveryEntityProvider` ingesting project and group access token bots from `gitlab.user_create` events on self-managed instances. The event now uses the same filtered user lookup as the full refresh.

### `@backstage/plugin-catalog-backend-module-ldap` (0.13.1 → [0.13.2-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-ldap.md#0132-next1))

#### 0.13.2-next.1

##### Patch Changes

- [`ba492fd`](https://github.com/backstage/backstage/commit/ba492fd): Fixed an issue where an LDAP server that stopped responding could block the scheduled refresh of the LDAP entity provider until the backend was restarted. The refresh now closes its LDAP connections when the task times out or the backend shuts down, so that the next refresh can run. `LdapClient.create` accepts an optional `signal` option for the same purpose.

### `@backstage/plugin-catalog-backend-module-msgraph` (0.10.9 → [0.10.10-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph.md#01010-next1))

#### 0.10.10-next.1

##### Patch Changes

- [`b2449e2`](https://github.com/backstage/backstage/commit/b2449e2): Added support for authenticating with a client certificate instead of a client secret. Configure `clientId` together with either `clientCertificate` (PEM including the private key) or `clientCertificatePath` to authenticate an App Registration with a certificate. Only one of `clientSecret`, `clientCertificate` and `clientCertificatePath` can be set.
- [`885e7ee`](https://github.com/backstage/backstage/commit/885e7ee): Fixed user and group photos exceeding the requested maximum height when Microsoft
  Graph returns larger photos first. Both size-limited photo APIs now omit the photo
  when no available size fits. This keeps imported user photos within their
  120-pixel height limit.

#### 0.10.10-next.0

##### Patch Changes

- [`bde8a30`](https://github.com/backstage/backstage/commit/bde8a30): Documented the required `Organization.Read.All` Microsoft Graph application permission.

### `@backstage/plugin-catalog-graph` (0.7.0 → [0.7.1-next.1](../../changelogs/@backstage/plugin-catalog-graph.md#071-next1))

#### 0.7.1-next.0

##### Patch Changes

- [`dbd136a`](https://github.com/backstage/backstage/commit/dbd136a): The `height` option of `CatalogGraphCard` and the `entity-card:catalog-graph/relations` extension is now a minimum height. The graph fills a card that is taller than this value, instead of leaving unused space below it, and a large graph still cannot stretch the card.
- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-catalog-import` (0.13.21 → [0.13.22-next.1](../../changelogs/@backstage/plugin-catalog-import.md#01322-next1))

#### 0.13.22-next.1

##### Patch Changes

- [`7415b9c`](https://github.com/backstage/backstage/commit/7415b9c): The import completion page now links to the registered `Location` even when its entity reference differs from the dry-run preview. Custom import integrations can supply `previewEntityRef` in `AnalyzeResult` and `PrepareResult` to identify the preview location.

#### 0.13.22-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-catalog-unprocessed-entities` (0.2.38 → [0.2.39-next.1](../../changelogs/@backstage/plugin-catalog-unprocessed-entities.md#0239-next1))

#### 0.2.39-next.0

##### Patch Changes

- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): Added `catalogUnprocessedEntitiesTranslationRef` to both the main and `/alpha` exports. The Unprocessed Entities page title and its DevTools tab title in the new frontend system can now be translated.
- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-config-schema` (0.1.87 → [0.1.88-next.1](../../changelogs/@backstage/plugin-config-schema.md#0188-next1))

#### 0.1.88-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-devtools` (0.1.46 → [0.1.47-next.1](../../changelogs/@backstage/plugin-devtools.md#0147-next1))

#### 0.1.47-next.1

##### Patch Changes

- [`e42c8c9`](https://github.com/backstage/backstage/commit/e42c8c9): Updated the external dependencies table to use Backstage UI status icons for dependency health.

#### 0.1.47-next.0

##### Patch Changes

- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): Added `devToolsTranslationRef` to both the main and `/alpha` exports. The DevTools page title and its tab titles in the new frontend system can now be translated.
- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-devtools-backend` (0.5.24 → [0.5.25-next.1](../../changelogs/@backstage/plugin-devtools-backend.md#0525-next1))

#### 0.5.25-next.1

##### Patch Changes

- [`5f995eb`](https://github.com/backstage/backstage/commit/5f995eb): Added read-only `get-config`, `get-info`, and `get-scheduled-tasks` actions to the actions registry, each requiring the same permission as its DevTools page. See the plugin README for details.

#### 0.5.25-next.0

##### Patch Changes

- [`c013c8c`](https://github.com/backstage/backstage/commit/c013c8c): The Info tab now reads `backstage.json` from the root of the Backstage installation and the lockfile from the root of the workspace, as groundwork for pnpm support. In a Yarn workspace both are the same directory, so nothing changes.
- [`f963dc7`](https://github.com/backstage/backstage/commit/f963dc7): The Info tab now reads the package versions from `pnpm-lock.yaml` in pnpm projects, and lists the packages of the workspace with the versions in their `package.json` files. For a Backstage installation in a subdirectory of a pnpm workspace, the `backstage.json` version is read from the installation. The Config tab now reads the configuration schema of each workspace package from the directory of the package, so that it also hides the secrets that those packages declare in pnpm workspaces, where the packages may not be resolvable by name.

### `@backstage/plugin-devtools-common` (0.1.29 → [0.1.30-next.0](../../changelogs/@backstage/plugin-devtools-common.md#0130-next0))

#### 0.1.30-next.0

##### Patch Changes

- [`5f995eb`](https://github.com/backstage/backstage/commit/5f995eb): The `TaskApiTasksResponse` type is now a type alias rather than an interface, so it can be used where a JSON object is expected.

### `@backstage/plugin-events-backend` (0.6.9 → [0.6.10-next.1](../../changelogs/@backstage/plugin-events-backend.md#0610-next1))

#### 0.6.10-next.1

##### Patch Changes

- [`5abf05a`](https://github.com/backstage/backstage/commit/5abf05a): The event bus cleanup now removes old events in larger batches and only checks for stale subscribers again when there may be more to remove, so large backlogs of old events are cleared several times faster.

### `@backstage/plugin-events-backend-module-aws-sqs` (0.4.29 → [0.4.30-next.1](../../changelogs/@backstage/plugin-events-backend-module-aws-sqs.md#0430-next1))

#### 0.4.30-next.0

##### Patch Changes

- [`91c82e7`](https://github.com/backstage/backstage/commit/91c82e7): The AWS SQS event consumer now stops polling when the scheduler aborts the task, for example when the backend shuts down, instead of waiting for the current receive call or idle wait to finish.

### `@backstage/plugin-events-backend-module-github` (0.5.1 → [0.5.2-next.1](../../changelogs/@backstage/plugin-events-backend-module-github.md#052-next1))

#### 0.5.2-next.0

##### Patch Changes

- [`97ba2b2`](https://github.com/backstage/backstage/commit/97ba2b2): Updated the `@octokit/auth-callback` dependency to `^6.0.0`.

### `@backstage/plugin-home` (0.9.13 → [0.9.14-next.1](../../changelogs/@backstage/plugin-home.md#0914-next1))

#### 0.9.14-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-kubernetes` (0.12.26 → [0.12.27-next.1](../../changelogs/@backstage/plugin-kubernetes.md#01227-next1))

#### 0.12.27-next.1

##### Patch Changes

- [`5db56f1`](https://github.com/backstage/backstage/commit/5db56f1): The Kubernetes entity content and its missing annotation state now use Backstage UI components for layout, headings and buttons. The package no longer depends on Material UI.

### `@backstage/plugin-kubernetes-backend` (0.22.0 → [0.22.1-next.1](../../changelogs/@backstage/plugin-kubernetes-backend.md#0221-next1))

#### 0.22.1-next.0

##### Patch Changes

- [`2aa3cca`](https://github.com/backstage/backstage/commit/2aa3cca): Updated dependency `@google-cloud/container` to `^7.0.0`.

### `@backstage/plugin-mcp-actions-backend` (0.2.5 → [0.2.6-next.1](../../changelogs/@backstage/plugin-mcp-actions-backend.md#026-next1))

#### 0.2.6-next.0

##### Patch Changes

- [`1499958`](https://github.com/backstage/backstage/commit/1499958): Authentication and permission failures on the MCP endpoints now return `401` and `403` responses instead of `500`

### `@backstage/plugin-mui-to-bui` (0.2.14 → [0.2.15-next.1](../../changelogs/@backstage/plugin-mui-to-bui.md#0215-next1))

#### 0.2.15-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-notifications` (0.6.3 → [0.6.4-next.1](../../changelogs/@backstage/plugin-notifications.md#064-next1))

#### 0.6.4-next.1

##### Patch Changes

- [`9cb35c1`](https://github.com/backstage/backstage/commit/9cb35c1): Fixed colors in the unread notifications card and the notifications table that were only meant for light themes. In a dark theme, the column header, the lines between notifications and the icon of the empty state in the card are now visible, and so is the highlight of a linked notification.

#### 0.6.4-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-org` (0.8.2 → [0.8.3-next.1](../../changelogs/@backstage/plugin-org.md#083-next1))

#### 0.8.3-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-permission-node` (0.11.7 → [0.11.8-next.1](../../changelogs/@backstage/plugin-permission-node.md#0118-next1))

#### 0.11.8-next.1

##### Patch Changes

- [`eb8e7d9`](https://github.com/backstage/backstage/commit/eb8e7d9): Kept the check for asynchronous permission rule validators local to the permission package. Rules still require synchronous validation.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/plugin-scaffolder-backend-module-bitbucket-server` (0.2.29 → [0.2.30-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-server.md#0230-next1))

#### 0.2.30-next.0

##### Patch Changes

- [`ded64e9`](https://github.com/backstage/backstage/commit/ded64e9): Preserve the context path configured in `apiBaseUrl` when building the git remote URL in `publish:bitbucketServer:pull-request`.

### `@backstage/plugin-signals-backend` (0.3.22 → [0.3.23-next.1](../../changelogs/@backstage/plugin-signals-backend.md#0323-next1))

#### 0.3.23-next.0

##### Patch Changes

- [`d908992`](https://github.com/backstage/backstage/commit/d908992): Signals now requests fan-out from the events service. If you provide a custom events service, support `instances: 'all'` so clients connected to any backend instance receive signals.

### `@backstage/plugin-user-settings` (0.9.10 → [0.9.11-next.1](../../changelogs/@backstage/plugin-user-settings.md#0911-next1))

#### 0.9.11-next.1

##### Patch Changes

- [`b3007ac`](https://github.com/backstage/backstage/commit/b3007ac): The profile, appearance and identity cards now use Backstage UI. Errors in these cards propagate to the nearest enclosing error boundary.
- [`70f72c0`](https://github.com/backstage/backstage/commit/70f72c0): Fixed the example shown when no feature flags are registered so that the line declaring the feature flag is highlighted.

#### 0.9.11-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/ui` (0.20.1 → [0.20.2-next.1](../../changelogs/@backstage/ui.md#0202-next1))

#### 0.20.2-next.1

##### Patch Changes

- [`9cb35c1`](https://github.com/backstage/backstage/commit/9cb35c1): Fixed design tokens that no longer exist. The track of a `Slider` has rounded ends again, a disabled `Slider` thumb no longer gets a border in the text color, and disabled radios have a background again.

  **Affected components:** Slider, RadioGroup

- [`742703d`](https://github.com/backstage/backstage/commit/742703d): Fixed the button that shows or hides the value of a `PasswordField`, so that it refers to the input it controls for assistive technologies.

  **Affected components:** PasswordField

- [`b1439d7`](https://github.com/backstage/backstage/commit/b1439d7): Disabled menu and list box items now use the disabled text color and show a `not-allowed` cursor. Checkmarks on disabled items match the text color.

  **Affected components:** MenuItem, MenuListBoxItem

#### 0.20.2-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`e756329`](https://github.com/backstage/backstage/commit/e756329): Fixed the bottom fade of a scrollable `Card` body so that it shows while the content is scrolled to the top, instead of only appearing after scrolling down.

  **Affected components:** Card

- [`4b87611`](https://github.com/backstage/backstage/commit/4b87611): Added optional First and Last page controls for tables using complete or offset pagination. Enable them with `paginationOptions.showFirstLastButtons: true` in `useTable`, or set `showFirstLastButtons` and provide navigation handlers when controlling pagination directly. The controls are hidden by default.

  In offset and cursor modes, pending reloads are preserved when navigation changes, and pagination is temporarily disabled while changed search, sort, filter, or page-size inputs wait to reload to not serve stale content.

  **Affected components:** Table, TablePagination, `useTable`

## Minor version bumps

### `@backstage/types` (1.2.3 → [1.3.0-next.0](../../changelogs/@backstage/types.md#130-next0))

#### 1.3.0-next.0

##### Minor Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Added `createOpaqueType` and the `OpaqueType` interface to create opaque values and read their versioned internal representations across package boundaries.

## Other patch version bumps

### `@backstage/backend-app-api` (1.9.1 → [1.9.2-next.1](../../changelogs/@backstage/backend-app-api.md#192-next1))

#### 1.9.2-next.1

##### Patch Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/catalog-model` (1.10.4 → [1.10.5-next.0](../../changelogs/@backstage/catalog-model.md#1105-next0))

#### 1.10.5-next.0

##### Patch Changes

- [`7b95998`](https://github.com/backstage/backstage/commit/7b95998): Fixed importing `@backstage/catalog-model/alpha` from ESM projects in Node, which failed with an error saying that the module `lodash/isEqual` could not be found.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/config-loader` (1.11.6 → [1.11.7-next.1](../../changelogs/@backstage/config-loader.md#1117-next1))

#### 1.11.7-next.0

##### Patch Changes

- [`10ba906`](https://github.com/backstage/backstage/commit/10ba906): When no root directory is given, the default configuration sources now read the configuration files from the root of the Backstage installation rather than the root of the workspace. The two differ in a pnpm workspace with the Backstage installation in a subdirectory. In a Yarn workspace both are the same directory, so nothing changes.
- [`f700742`](https://github.com/backstage/backstage/commit/f700742): Fixed a potential mismatch between the TypeScript version used to create the compiler program and the one used by `ts-json-schema-generator` when collecting config schemas. Both now always use the same TypeScript instance, the one provided by `ts-json-schema-generator`, and the direct `typescript` dependency of `@backstage/config-loader` was removed.

### `@backstage/core-app-api` (1.20.9 → [1.20.10-next.1](../../changelogs/@backstage/core-app-api.md#12010-next1))

#### 1.20.10-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`1bf7bc3`](https://github.com/backstage/backstage/commit/1bf7bc3): Fixed an issue where completing a previously rejected OAuth popup could sign in a later request for the same provider and scopes.
- [`e0e958c`](https://github.com/backstage/backstage/commit/e0e958c): Updated dependency `react-aria-components` to `~1.22.0`.

### `@backstage/frontend-app-api` (1.0.2 → [1.0.3-next.1](../../changelogs/@backstage/frontend-app-api.md#103-next1))

#### 1.0.3-next.1

##### Patch Changes

- [`48d3ce5`](https://github.com/backstage/backstage/commit/48d3ce5): Plugin owner references are now normalized without importing catalog model source files. Short owner names still default to groups in the manifest namespace or `default`.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/frontend-plugin-api` (1.1.0 → [1.1.1-next.0](../../changelogs/@backstage/frontend-plugin-api.md#111-next0))

#### 1.1.1-next.0

##### Patch Changes

- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/frontend-test-utils` (1.0.1 → [1.0.2-next.1](../../changelogs/@backstage/frontend-test-utils.md#102-next1))

#### 1.0.2-next.1

##### Patch Changes

- [`e6e2091`](https://github.com/backstage/backstage/commit/e6e2091): Added `lodash` to the dependencies. Both packages include code from other packages in their build output, and that code imports `lodash`, which package managers that don't hoist dependencies, such as pnpm with `hoist: false`, could not resolve.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

### `@backstage/plugin-catalog` (2.2.0 → [2.2.1-next.1](../../changelogs/@backstage/plugin-catalog.md#221-next1))

#### 2.2.1-next.1

##### Patch Changes

- [`3f245fb`](https://github.com/backstage/backstage/commit/3f245fb): Use the Catalog Presentation API for `EntityHeader` titles and breadcrumbs, ensuring entity display names and titles are consistently resolved.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

#### 2.2.1-next.0

##### Patch Changes

- [`83be4bf`](https://github.com/backstage/backstage/commit/83be4bf): Added the `entity-card:catalog/dependency-of-components` entity card to the new frontend system, so component entity pages can show which components depend on them.
- [`d86adf0`](https://github.com/backstage/backstage/commit/d86adf0): The default entity page layout now displays legacy `summary` cards alongside regular content cards in their original order, without a separate horizontal row or console warning.
- [`a8b47e0`](https://github.com/backstage/backstage/commit/a8b47e0): Fixed entity pages that repeated the same catalog requests several times while loading. Asynchronous `EntitySwitch` conditions, such as the check for processing errors, now run once per page load.
- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-catalog-backend` (4.1.0 → [4.1.1-next.1](../../changelogs/@backstage/plugin-catalog-backend.md#411-next1))

#### 4.1.1-next.1

##### Patch Changes

- [`7a9d5bc`](https://github.com/backstage/backstage/commit/7a9d5bc): Deleting an entity by UID now rolls back if the catalog cannot schedule updates to related entities, instead of leaving stale relations behind.
- [`cc685b9`](https://github.com/backstage/backstage/commit/cc685b9): Fixed stale relations after provider removal or orphan cleanup when the deleted entity emitted a relation between two other entities.
- [`820cd5c`](https://github.com/backstage/backstage/commit/820cd5c): Providers using delta mutations and parents emitting children during processing can now change or clear the location keys of entities they exclusively own without recreating them. Updating a registered location's target keeps the `Location` and its exclusively owned children available and preserves their `metadata.uid` when their references and parent stay the same. When a provider includes the same entity reference in both `added` and `removed` in a delta, the addition takes precedence.

  For duplicate child entities or locations emitted in one parent processing run, the catalog now uses the **first non-empty location key and the last definition with that key**. If no emission has a key, the last definition wins. Only the selected definition is checked for ownership, so discarded duplicates no longer trigger separate `experimental.catalog.conflict` events.

- [`83b1f85`](https://github.com/backstage/backstage/commit/83b1f85): Reduced database round trips when looking up parent entities during catalog processing.
- [`5f47118`](https://github.com/backstage/backstage/commit/5f47118): The catalog now discards processing results if the entity input changes or a refresh is requested during processing. Repeated refresh requests can delay updates until a run finishes without interruption. Overlapping periodic runs alone do not invalidate each other. The protection takes full effect once all catalog backend instances have been upgraded.

  The migration adds a `processing_revision BIGINT NOT NULL DEFAULT 0` column to `refresh_state`. On MySQL, it requires `ALGORITHM=INSTANT` to avoid copying the table at startup. If your table does not support instant column additions, add the column during a maintenance window before upgrading. The migration skips an existing column.

- [`dfc18ed`](https://github.com/backstage/backstage/commit/dfc18ed): Newly registered locations now get a random name for their generated `Location` entity, instead of one derived from the target URL. A location keeps its name when its target is updated, so a new location registered at the old target no longer collides with it. Existing locations keep their current names.
- [`02b4401`](https://github.com/backstage/backstage/commit/02b4401): Fixed a bug that could leave entities missing from the catalog after a move between locations. Once orphan cleanup removes the old entry, the next refresh of the new location imports the entity even if the file is unchanged.
- [`30a3f71`](https://github.com/backstage/backstage/commit/30a3f71): Fixed a race that could leave stale catalog data visible when another worker reclaimed a stitch before the original worker finished publishing it. During a rolling upgrade, older workers can still publish stale results until they finish or stop.
- [`47942ab`](https://github.com/backstage/backstage/commit/47942ab): Registered locations are now unique per type and target, enforced by the database. Concurrent registrations of the same target no longer create duplicate locations, and existing duplicates are removed when the database is migrated, keeping one of each. Location types and targets are also compared exactly on MySQL, where they used to be compared case-insensitively.
- [`61d74de`](https://github.com/backstage/backstage/commit/61d74de): On PostgreSQL, new stitch requests and entity deletions no longer have to wait for a previous failed stitch’s retry delay to expire.

  During a rolling upgrade, older catalog instances can still publish the result of an interrupted retry, leaving stale data visible until the next stitch request. To avoid this risk, stop older catalog instances before running the database migrations.

#### 4.1.1-next.0

##### Patch Changes

- [`c0ee448`](https://github.com/backstage/backstage/commit/c0ee448): Fixed catalog text searches that treated underscores and percent signs as wildcards. Searching for `payments_api` now excludes `payments-api` from results, counts, and exports.

### `@backstage/plugin-catalog-react` (4.1.0 → [4.1.1-next.1](../../changelogs/@backstage/plugin-catalog-react.md#411-next1))

#### 4.1.1-next.1

##### Patch Changes

- [`6fcf5b3`](https://github.com/backstage/backstage/commit/6fcf5b3): Fixed the "Owned" and "Starred" filter labels in the catalog's personal filter being cut off when the filter column is narrow, for example in a 1280px wide window.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

#### 4.1.1-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-scaffolder` (1.41.1 → [1.41.2-next.1](../../changelogs/@backstage/plugin-scaffolder.md#1412-next1))

#### 1.41.2-next.1

##### Patch Changes

- [`7f8f920`](https://github.com/backstage/backstage/commit/7f8f920): Fixed a bug in the BUI `EntityPicker` where blurring the field replaced the selected entity ref with its display label when `allowArbitraryValues` was enabled.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

#### 1.41.2-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-scaffolder-react` (3.1.0 → [3.1.1-next.1](../../changelogs/@backstage/plugin-scaffolder-react.md#311-next1))

#### 3.1.1-next.1

##### Patch Changes

- [`9cb35c1`](https://github.com/backstage/backstage/commit/9cb35c1): Disabled date and multi-line text fields in Backstage UI forms now have a dimmed border.
- [`1020006`](https://github.com/backstage/backstage/commit/1020006): Updated to use the shared opaque type helper in `@backstage/types`. Existing type identifiers and supported versions are unchanged.

#### 3.1.1-next.0

##### Patch Changes

- [`9df70e4`](https://github.com/backstage/backstage/commit/9df70e4): `Stepper` now honors `formProps.omitExtraData` and `formProps.liveOmit` so inactive conditional schema branch values (such as `dependencies` / `oneOf` branches) are omitted from the review step and submitted values while preserving values from other steps. `Stepper` also disables form edits and step navigation (`Back` and step labels) while async validation is pending.

  With `omitExtraData` enabled, steps that share an object or array key replace that key's entire value when submitted or live-omitted; nested values from another step are not merged. Custom fields that store a plain object without declared properties need `additionalProperties: true` in their schema to preserve those values.

### `@backstage/plugin-search` (1.8.1 → [1.8.2-next.1](../../changelogs/@backstage/plugin-search.md#182-next1))

#### 1.8.2-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-search-backend-module-elasticsearch` (2.0.3 → [2.0.4-next.1](../../changelogs/@backstage/plugin-search-backend-module-elasticsearch.md#204-next1))

#### 2.0.4-next.1

##### Patch Changes

- [`6ec2797`](https://github.com/backstage/backstage/commit/6ec2797): Fixed Elasticsearch translator to set `minimum_should_match: 1` on the generated bool query, so that search filters narrow down term results instead of making the term optional and returning every document matching the filter.

### `@backstage/plugin-search-react` (1.13.0 → [1.13.1-next.1](../../changelogs/@backstage/plugin-search-react.md#1131-next1))

#### 1.13.1-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.

### `@backstage/plugin-techdocs` (1.20.1 → [1.20.2-next.1](../../changelogs/@backstage/plugin-techdocs.md#1202-next1))

#### 1.20.2-next.1

##### Patch Changes

- [`e5acff3`](https://github.com/backstage/backstage/commit/e5acff3): Tightened the spacing at the top of the TechDocs reader page in the new frontend system. The entity card, settings toolbar and docs content are now laid out with a single flex gap instead of each adding its own margin and padding, which previously stacked into a large empty gap above the docs. The settings button is also now the small size.

#### 1.20.2-next.0

##### Patch Changes

- [`078968f`](https://github.com/backstage/backstage/commit/078968f): Declared the types of exported components explicitly, so that their published type declarations stay the same across TypeScript versions, including TypeScript 7. This has no effect on how the components are used.
- [`af08e22`](https://github.com/backstage/backstage/commit/af08e22): In the new frontend system, page titles and sub-page tab titles can now be translated through the plugin's translation ref. Titles set in app configuration still take precedence in the default language.

### `@backstage/plugin-techdocs-backend` (2.5.0 → [2.5.1-next.1](../../changelogs/@backstage/plugin-techdocs-backend.md#251-next1))

#### 2.5.1-next.0

##### Patch Changes

- [`4018b1e`](https://github.com/backstage/backstage/commit/4018b1e): Fixed a memory leak when TechDocs builds docs locally. A failed build kept a timer running forever that logged a progress message every 10 seconds. With a custom build log transport, every build request also left a reference behind. On instances where builds fail often, memory kept growing until the backend ran out of heap.

## Excluded dependency updates

- `@backstage/app-defaults` (1.8.1 → [1.8.2-next.1](../../changelogs/@backstage/app-defaults.md#182-next1))
- `@backstage/backend-openapi-test-utils` (0.0.1 → [0.0.2-next.0](../../changelogs/@backstage/backend-openapi-test-utils.md#002-next0))
- `@backstage/backend-openapi-utils` (0.8.0 → [0.8.1-next.1](../../changelogs/@backstage/backend-openapi-utils.md#081-next1))
- `@backstage/catalog-client` (1.16.5 → [1.16.6-next.0](../../changelogs/@backstage/catalog-client.md#1166-next0))
- `@backstage/cli-defaults` (0.1.9 → [0.1.10-next.0](../../changelogs/@backstage/cli-defaults.md#0110-next0))
- `@backstage/cli-module-actions` (0.1.6 → [0.1.7-next.1](../../changelogs/@backstage/cli-module-actions.md#017-next1))
- `@backstage/cli-module-ai` (0.1.1 → [0.1.2-next.1](../../changelogs/@backstage/cli-module-ai.md#012-next1))
- `@backstage/cli-module-catalog` (0.2.2 → [0.2.3-next.1](../../changelogs/@backstage/cli-module-catalog.md#023-next1))
- `@backstage/cli-module-lint` (0.2.0 → [0.2.1-next.0](../../changelogs/@backstage/cli-module-lint.md#021-next0))
- `@backstage/cli-module-oxlint` (0.1.1 → [0.1.2-next.0](../../changelogs/@backstage/cli-module-oxlint.md#012-next0))
- `@backstage/cli-module-package-manager-yarn` (0.1.6 → [0.1.7-next.0](../../changelogs/@backstage/cli-module-package-manager-yarn.md#017-next0))
- `@backstage/cli-module-plugin-analyzer` (0.1.0 → [0.1.1-next.1](../../changelogs/@backstage/cli-module-plugin-analyzer.md#011-next1))
- `@backstage/cli-module-scaffolder` (0.2.2 → [0.2.3-next.1](../../changelogs/@backstage/cli-module-scaffolder.md#023-next1))
- `@backstage/cli-module-search` (0.2.2 → [0.2.3-next.1](../../changelogs/@backstage/cli-module-search.md#023-next1))
- `@backstage/config` (1.3.12 → [1.3.13-next.0](../../changelogs/@backstage/config.md#1313-next0))
- `@backstage/connections` (0.5.0 → [0.5.1-next.0](../../changelogs/@backstage/connections.md#051-next0))
- `@backstage/core-plugin-api` (1.13.1 → [1.13.2-next.0](../../changelogs/@backstage/core-plugin-api.md#1132-next0))
- `@backstage/dev-utils` (1.2.1 → [1.2.2-next.1](../../changelogs/@backstage/dev-utils.md#122-next1))
- `@backstage/errors` (1.4.1 → [1.4.2-next.0](../../changelogs/@backstage/errors.md#142-next0))
- `@backstage/filter-predicates` (0.2.2 → [0.2.3-next.0](../../changelogs/@backstage/filter-predicates.md#023-next0))
- `@backstage/frontend-defaults` (0.5.9 → [0.5.10-next.1](../../changelogs/@backstage/frontend-defaults.md#0510-next1))
- `@backstage/frontend-dev-utils` (1.0.1 → [1.0.2-next.1](../../changelogs/@backstage/frontend-dev-utils.md#102-next1))
- `@backstage/frontend-dynamic-feature-loader` (0.1.19 → [0.1.20-next.0](../../changelogs/@backstage/frontend-dynamic-feature-loader.md#0120-next0))
- `@backstage/integration` (2.4.0 → [2.4.1-next.0](../../changelogs/@backstage/integration.md#241-next0))
- `@backstage/integration-aws-node` (0.2.5 → [0.2.6-next.0](../../changelogs/@backstage/integration-aws-node.md#026-next0))
- `@backstage/integration-react` (1.3.1 → [1.3.2-next.0](../../changelogs/@backstage/integration-react.md#132-next0))
- `@backstage/module-federation-common` (0.1.8 → [0.1.9-next.0](../../changelogs/@backstage/module-federation-common.md#019-next0))
- `@backstage/plugin-app-backend` (0.5.21 → [0.5.22-next.1](../../changelogs/@backstage/plugin-app-backend.md#0522-next1))
- `@backstage/plugin-app-module-user-settings` (0.1.5 → [0.1.6-next.1](../../changelogs/@backstage/plugin-app-module-user-settings.md#016-next1))
- `@backstage/plugin-app-node` (0.1.52 → [0.1.53-next.0](../../changelogs/@backstage/plugin-app-node.md#0153-next0))
- `@backstage/plugin-app-react` (0.3.1 → [0.3.2-next.0](../../changelogs/@backstage/plugin-app-react.md#032-next0))
- `@backstage/plugin-auth` (0.1.15 → [0.1.16-next.1](../../changelogs/@backstage/plugin-auth.md#0116-next1))
- `@backstage/plugin-auth-backend-module-atlassian-provider` (0.5.2 → [0.5.3-next.0](../../changelogs/@backstage/plugin-auth-backend-module-atlassian-provider.md#053-next0))
- `@backstage/plugin-auth-backend-module-auth0-provider` (0.4.9 → [0.4.10-next.1](../../changelogs/@backstage/plugin-auth-backend-module-auth0-provider.md#0410-next1))
- `@backstage/plugin-auth-backend-module-aws-alb-provider` (0.5.0 → [0.5.1-next.1](../../changelogs/@backstage/plugin-auth-backend-module-aws-alb-provider.md#051-next1))
- `@backstage/plugin-auth-backend-module-azure-easyauth-provider` (0.2.27 → [0.2.28-next.1](../../changelogs/@backstage/plugin-auth-backend-module-azure-easyauth-provider.md#0228-next1))
- `@backstage/plugin-auth-backend-module-bitbucket-provider` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-provider.md#0323-next0))
- `@backstage/plugin-auth-backend-module-bitbucket-server-provider` (0.2.22 → [0.2.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-server-provider.md#0223-next0))
- `@backstage/plugin-auth-backend-module-cloudflare-access-provider` (0.5.4 → [0.5.5-next.1](../../changelogs/@backstage/plugin-auth-backend-module-cloudflare-access-provider.md#055-next1))
- `@backstage/plugin-auth-backend-module-gcp-iap-provider` (0.4.22 → [0.4.23-next.1](../../changelogs/@backstage/plugin-auth-backend-module-gcp-iap-provider.md#0423-next1))
- `@backstage/plugin-auth-backend-module-github-provider` (0.5.10 → [0.5.11-next.1](../../changelogs/@backstage/plugin-auth-backend-module-github-provider.md#0511-next1))
- `@backstage/plugin-auth-backend-module-google-provider` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-google-provider.md#0323-next0))
- `@backstage/plugin-auth-backend-module-guest-provider` (0.2.26 → [0.2.27-next.1](../../changelogs/@backstage/plugin-auth-backend-module-guest-provider.md#0227-next1))
- `@backstage/plugin-auth-backend-module-microsoft-provider` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-microsoft-provider.md#0323-next0))
- `@backstage/plugin-auth-backend-module-oauth2-provider` (0.4.22 → [0.4.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-provider.md#0423-next0))
- `@backstage/plugin-auth-backend-module-oauth2-proxy-provider` (0.3.6 → [0.3.7-next.1](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-proxy-provider.md#037-next1))
- `@backstage/plugin-auth-backend-module-oidc-provider` (0.4.24 → [0.4.25-next.1](../../changelogs/@backstage/plugin-auth-backend-module-oidc-provider.md#0425-next1))
- `@backstage/plugin-auth-backend-module-okta-provider` (0.2.22 → [0.2.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-okta-provider.md#0223-next0))
- `@backstage/plugin-auth-backend-module-onelogin-provider` (0.3.22 → [0.3.23-next.0](../../changelogs/@backstage/plugin-auth-backend-module-onelogin-provider.md#0323-next0))
- `@backstage/plugin-auth-backend-module-openshift-provider` (0.1.14 → [0.1.15-next.1](../../changelogs/@backstage/plugin-auth-backend-module-openshift-provider.md#0115-next1))
- `@backstage/plugin-auth-backend-module-pinniped-provider` (0.3.21 → [0.3.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-pinniped-provider.md#0322-next1))
- `@backstage/plugin-auth-backend-module-vmware-cloud-provider` (0.5.21 → [0.5.22-next.1](../../changelogs/@backstage/plugin-auth-backend-module-vmware-cloud-provider.md#0522-next1))
- `@backstage/plugin-auth-node` (0.8.0 → [0.8.1-next.1](../../changelogs/@backstage/plugin-auth-node.md#081-next1))
- `@backstage/plugin-bitbucket-cloud-common` (0.3.16 → [0.3.17-next.0](../../changelogs/@backstage/plugin-bitbucket-cloud-common.md#0317-next0))
- `@backstage/plugin-catalog-backend-module-ai-model` (0.1.7 → [0.1.8-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-ai-model.md#018-next1))
- `@backstage/plugin-catalog-backend-module-backstage-openapi` (0.5.21 → [0.5.22-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-backstage-openapi.md#0522-next1))
- `@backstage/plugin-catalog-backend-module-bitbucket-cloud` (0.5.18 → [0.5.19-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-cloud.md#0519-next1))
- `@backstage/plugin-catalog-backend-module-bitbucket-server` (0.5.18 → [0.5.19-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-server.md#0519-next1))
- `@backstage/plugin-catalog-backend-module-gerrit` (0.3.21 → [0.3.22-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-gerrit.md#0322-next1))
- `@backstage/plugin-catalog-backend-module-gitea` (0.1.19 → [0.1.20-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-gitea.md#0120-next1))
- `@backstage/plugin-catalog-backend-module-github-org` (0.3.29 → [0.3.30-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-github-org.md#0330-next1))
- `@backstage/plugin-catalog-backend-module-gitlab-org` (0.2.28 → [0.2.29-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab-org.md#0229-next0))
- `@backstage/plugin-catalog-backend-module-incremental-ingestion` (0.9.2 → [0.9.3-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-incremental-ingestion.md#093-next1))
- `@backstage/plugin-catalog-backend-module-logs` (0.1.29 → [0.1.30-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-logs.md#0130-next0))
- `@backstage/plugin-catalog-backend-module-msgraph-incremental` (0.1.7 → [0.1.8-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph-incremental.md#018-next1))
- `@backstage/plugin-catalog-backend-module-openapi` (0.2.29 → [0.2.30-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-openapi.md#0230-next1))
- `@backstage/plugin-catalog-backend-module-puppetdb` (0.2.29 → [0.2.30-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-puppetdb.md#0230-next1))
- `@backstage/plugin-catalog-backend-module-scaffolder-entity-model` (0.2.27 → [0.2.28-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-scaffolder-entity-model.md#0228-next1))
- `@backstage/plugin-catalog-backend-module-unprocessed` (0.6.19 → [0.6.20-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-unprocessed.md#0620-next1))
- `@backstage/plugin-catalog-common` (1.2.3 → [1.2.4-next.0](../../changelogs/@backstage/plugin-catalog-common.md#124-next0))
- `@backstage/plugin-catalog-node` (4.0.0 → [5.0.0-next.1](../../changelogs/@backstage/plugin-catalog-node.md#500-next1))
- `@backstage/plugin-catalog-unprocessed-entities-common` (0.0.20 → [0.0.21-next.0](../../changelogs/@backstage/plugin-catalog-unprocessed-entities-common.md#0021-next0))
- `@backstage/plugin-devtools-react` (0.2.9 → [0.2.10-next.0](../../changelogs/@backstage/plugin-devtools-react.md#0210-next0))
- `@backstage/plugin-events-backend-module-azure` (0.3.1 → [0.3.2-next.1](../../changelogs/@backstage/plugin-events-backend-module-azure.md#032-next1))
- `@backstage/plugin-events-backend-module-bitbucket-cloud` (0.2.38 → [0.2.39-next.0](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-cloud.md#0239-next0))
- `@backstage/plugin-events-backend-module-bitbucket-server` (0.1.19 → [0.1.20-next.0](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-server.md#0120-next0))
- `@backstage/plugin-events-backend-module-gerrit` (0.2.38 → [0.2.39-next.0](../../changelogs/@backstage/plugin-events-backend-module-gerrit.md#0239-next0))
- `@backstage/plugin-events-backend-module-gitlab` (0.4.1 → [0.4.2-next.1](../../changelogs/@backstage/plugin-events-backend-module-gitlab.md#042-next1))
- `@backstage/plugin-events-backend-module-google-pubsub` (0.2.10 → [0.2.11-next.1](../../changelogs/@backstage/plugin-events-backend-module-google-pubsub.md#0211-next1))
- `@backstage/plugin-events-backend-module-kafka` (0.3.11 → [0.3.12-next.1](../../changelogs/@backstage/plugin-events-backend-module-kafka.md#0312-next1))
- `@backstage/plugin-events-backend-test-utils` (0.1.62 → [0.1.63-next.0](../../changelogs/@backstage/plugin-events-backend-test-utils.md#0163-next0))
- `@backstage/plugin-gateway-backend` (1.1.12 → [1.1.13-next.0](../../changelogs/@backstage/plugin-gateway-backend.md#1113-next0))
- `@backstage/plugin-home-react` (0.1.45 → [0.1.46-next.1](../../changelogs/@backstage/plugin-home-react.md#0146-next1))
- `@backstage/plugin-kubernetes-common` (0.10.0 → [0.10.1-next.0](../../changelogs/@backstage/plugin-kubernetes-common.md#0101-next0))
- `@backstage/plugin-kubernetes-node` (0.4.11 → [0.4.12-next.1](../../changelogs/@backstage/plugin-kubernetes-node.md#0412-next1))
- `@backstage/plugin-kubernetes-react` (0.7.0 → [0.7.1-next.1](../../changelogs/@backstage/plugin-kubernetes-react.md#071-next1))
- `@backstage/plugin-notifications-backend` (0.6.12 → [0.6.13-next.1](../../changelogs/@backstage/plugin-notifications-backend.md#0613-next1))
- `@backstage/plugin-notifications-backend-module-email` (0.3.28 → [0.3.29-next.1](../../changelogs/@backstage/plugin-notifications-backend-module-email.md#0329-next1))
- `@backstage/plugin-notifications-backend-module-slack` (0.4.9 → [0.4.10-next.1](../../changelogs/@backstage/plugin-notifications-backend-module-slack.md#0410-next1))
- `@backstage/plugin-notifications-common` (0.2.7 → [0.2.8-next.0](../../changelogs/@backstage/plugin-notifications-common.md#028-next0))
- `@backstage/plugin-notifications-node` (0.2.33 → [0.2.34-next.1](../../changelogs/@backstage/plugin-notifications-node.md#0234-next1))
- `@backstage/plugin-org-react` (0.1.57 → [0.1.58-next.1](../../changelogs/@backstage/plugin-org-react.md#0158-next1))
- `@backstage/plugin-permission-backend` (0.7.19 → [0.7.20-next.1](../../changelogs/@backstage/plugin-permission-backend.md#0720-next1))
- `@backstage/plugin-permission-backend-module-allow-all-policy` (0.2.26 → [0.2.27-next.1](../../changelogs/@backstage/plugin-permission-backend-module-allow-all-policy.md#0227-next1))
- `@backstage/plugin-permission-common` (0.9.14 → [0.9.15-next.0](../../changelogs/@backstage/plugin-permission-common.md#0915-next0))
- `@backstage/plugin-permission-react` (0.5.8 → [0.5.9-next.0](../../changelogs/@backstage/plugin-permission-react.md#059-next0))
- `@backstage/plugin-proxy-backend` (0.6.21 → [0.6.22-next.1](../../changelogs/@backstage/plugin-proxy-backend.md#0622-next1))
- `@backstage/plugin-proxy-node` (0.1.22 → [0.1.23-next.0](../../changelogs/@backstage/plugin-proxy-node.md#0123-next0))
- `@backstage/plugin-scaffolder-backend` (4.3.2 → [4.3.3-next.1](../../changelogs/@backstage/plugin-scaffolder-backend.md#433-next1))
- `@backstage/plugin-scaffolder-backend-module-azure` (0.2.29 → [0.2.30-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-azure.md#0230-next1))
- `@backstage/plugin-scaffolder-backend-module-bitbucket-cloud` (0.3.14 → [0.3.15-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-cloud.md#0315-next1))
- `@backstage/plugin-scaffolder-backend-module-confluence-to-markdown` (0.3.29 → [0.3.30-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-confluence-to-markdown.md#0330-next1))
- `@backstage/plugin-scaffolder-backend-module-cookiecutter` (0.3.30 → [0.3.31-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-cookiecutter.md#0331-next1))
- `@backstage/plugin-scaffolder-backend-module-gcp` (0.3.1 → [0.3.2-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-gcp.md#032-next1))
- `@backstage/plugin-scaffolder-backend-module-gerrit` (0.2.28 → [0.2.29-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-gerrit.md#0229-next1))
- `@backstage/plugin-scaffolder-backend-module-gitea` (0.2.28 → [0.2.29-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitea.md#0229-next1))
- `@backstage/plugin-scaffolder-backend-module-github` (0.10.5 → [0.10.6-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-github.md#0106-next1))
- `@backstage/plugin-scaffolder-backend-module-notifications` (0.1.29 → [0.1.30-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-notifications.md#0130-next1))
- `@backstage/plugin-scaffolder-backend-module-rails` (0.5.28 → [0.5.29-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-rails.md#0529-next1))
- `@backstage/plugin-scaffolder-backend-module-sentry` (0.4.3 → [0.4.4-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-sentry.md#044-next1))
- `@backstage/plugin-scaffolder-backend-module-workspace-database` (0.1.3 → [0.1.4-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-workspace-database.md#014-next0))
- `@backstage/plugin-scaffolder-backend-module-yeoman` (0.4.29 → [0.4.30-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-yeoman.md#0430-next1))
- `@backstage/plugin-scaffolder-common` (2.4.1 → [2.4.2-next.0](../../changelogs/@backstage/plugin-scaffolder-common.md#242-next0))
- `@backstage/plugin-scaffolder-node` (2.0.0 → [3.0.0-next.1](../../changelogs/@backstage/plugin-scaffolder-node.md#300-next1))
- `@backstage/plugin-scaffolder-node-test-utils` (0.3.18 → [0.3.19-next.1](../../changelogs/@backstage/plugin-scaffolder-node-test-utils.md#0319-next1))
- `@backstage/plugin-search-backend` (2.1.10 → [2.1.11-next.1](../../changelogs/@backstage/plugin-search-backend.md#2111-next1))
- `@backstage/plugin-search-backend-module-catalog` (0.3.22 → [0.3.23-next.1](../../changelogs/@backstage/plugin-search-backend-module-catalog.md#0323-next1))
- `@backstage/plugin-search-backend-module-explore` (0.3.21 → [0.3.22-next.1](../../changelogs/@backstage/plugin-search-backend-module-explore.md#0322-next1))
- `@backstage/plugin-search-backend-module-pg` (0.5.62 → [0.5.63-next.1](../../changelogs/@backstage/plugin-search-backend-module-pg.md#0563-next1))
- `@backstage/plugin-search-backend-module-stack-overflow-collator` (0.3.27 → [0.3.28-next.1](../../changelogs/@backstage/plugin-search-backend-module-stack-overflow-collator.md#0328-next1))
- `@backstage/plugin-search-backend-module-techdocs` (0.4.21 → [0.4.22-next.1](../../changelogs/@backstage/plugin-search-backend-module-techdocs.md#0422-next1))
- `@backstage/plugin-search-backend-node` (1.4.11 → [1.4.12-next.1](../../changelogs/@backstage/plugin-search-backend-node.md#1412-next1))
- `@backstage/plugin-search-common` (1.2.28 → [1.2.29-next.0](../../changelogs/@backstage/plugin-search-common.md#1229-next0))
- `@backstage/plugin-signals` (0.0.38 → [0.0.39-next.1](../../changelogs/@backstage/plugin-signals.md#0039-next1))
- `@backstage/plugin-signals-node` (0.2.8 → [0.2.9-next.1](../../changelogs/@backstage/plugin-signals-node.md#029-next1))
- `@backstage/plugin-signals-react` (0.0.29 → [0.0.30-next.0](../../changelogs/@backstage/plugin-signals-react.md#0030-next0))
- `@backstage/plugin-techdocs-addons-test-utils` (2.1.1 → [2.1.2-next.1](../../changelogs/@backstage/plugin-techdocs-addons-test-utils.md#212-next1))
- `@backstage/plugin-techdocs-backend-module-zensical` (0.1.3 → [0.1.4-next.1](../../changelogs/@backstage/plugin-techdocs-backend-module-zensical.md#014-next1))
- `@backstage/plugin-techdocs-common` (0.1.4 → [0.1.5-next.0](../../changelogs/@backstage/plugin-techdocs-common.md#015-next0))
- `@backstage/plugin-techdocs-module-addons-contrib` (1.2.1 → [1.2.2-next.1](../../changelogs/@backstage/plugin-techdocs-module-addons-contrib.md#122-next1))
- `@backstage/plugin-techdocs-node` (2.4.0 → [2.4.1-next.1](../../changelogs/@backstage/plugin-techdocs-node.md#241-next1))
- `@backstage/plugin-techdocs-react` (1.5.1 → [1.5.2-next.1](../../changelogs/@backstage/plugin-techdocs-react.md#152-next1))
- `@backstage/plugin-user-settings-backend` (0.4.10 → [0.4.11-next.1](../../changelogs/@backstage/plugin-user-settings-backend.md#0411-next1))
- `@backstage/plugin-user-settings-common` (0.1.1 → [0.1.2-next.0](../../changelogs/@backstage/plugin-user-settings-common.md#012-next0))
- `@backstage/test-utils` (1.8.1 → [1.8.2-next.1](../../changelogs/@backstage/test-utils.md#182-next1))
- `@techdocs/cli` (1.15.1 → [1.15.2-next.1](../../changelogs/@techdocs/cli.md#1152-next1))
