# Backstage Release 1.58.0-next.1 changelog

Changes between 1.57.4 and 1.58.0-next.1 — 0 added, 0 removed, 194 upgraded, 25 unchanged packages.

## Summary

- [Breaking changes](#breaking-changes): 5 packages
- [0.x minor version bumps](#0x-minor-version-bumps): 1 package
- [0.x patch version bumps](#0x-patch-version-bumps): 21 packages
- [Other minor version bumps](#other-minor-version-bumps): 3 packages
- [Other patch version bumps](#other-patch-version-bumps): 11 packages
- [Excluded dependency updates](#excluded-dependency-updates): 153 packages

## Table of contents

- [Breaking changes](#breaking-changes)
  - [`@backstage/backend-defaults` (0.19.1 → 0.20.0-next.1)](#backstagebackend-defaults-0191--0200-next1)
  - [`@backstage/backend-dynamic-feature-service` (0.8.9 → 0.9.0-next.1)](#backstagebackend-dynamic-feature-service-089--090-next1)
  - [`@backstage/cli-module-build` (0.1.10 → 0.2.0-next.0)](#backstagecli-module-build-0110--020-next0)
  - [`@backstage/plugin-auth-backend-module-aws-alb-provider` (0.4.22 → 0.5.0-next.0)](#backstageplugin-auth-backend-module-aws-alb-provider-0422--050-next0)
  - [`@backstage/plugin-catalog-react` (4.0.0 → 4.0.1-next.1)](#backstageplugin-catalog-react-400--401-next1)
- [0.x minor version bumps](#0x-minor-version-bumps)
  - [`@backstage/connections` (0.4.2 → 0.5.0-next.0)](#backstageconnections-042--050-next0)
- [0.x patch version bumps](#0x-patch-version-bumps)
  - [`@backstage/cli` (0.36.8 → 0.36.9-next.0)](#backstagecli-0368--0369-next0)
  - [`@backstage/cli-module-package-manager-yarn` (0.1.5 → 0.1.6-next.0)](#backstagecli-module-package-manager-yarn-015--016-next0)
  - [`@backstage/cli-node` (0.3.6 → 0.3.7-next.0)](#backstagecli-node-036--037-next0)
  - [`@backstage/core-components` (0.18.16 → 0.18.17-next.1)](#backstagecore-components-01816--01817-next1)
  - [`@backstage/create-app` (0.9.4 → 0.9.5-next.1)](#backstagecreate-app-094--095-next1)
  - [`@backstage/plugin-api-docs` (0.14.9 → 0.14.10-next.1)](#backstageplugin-api-docs-0149--01410-next1)
  - [`@backstage/plugin-app` (0.6.1 → 0.6.2-next.1)](#backstageplugin-app-061--062-next1)
  - [`@backstage/plugin-auth-backend` (0.31.1 → 0.31.2-next.1)](#backstageplugin-auth-backend-0311--0312-next1)
  - [`@backstage/plugin-auth-backend-module-auth0-provider` (0.4.8 → 0.4.9-next.1)](#backstageplugin-auth-backend-module-auth0-provider-048--049-next1)
  - [`@backstage/plugin-auth-backend-module-cloudflare-access-provider` (0.5.3 → 0.5.4-next.1)](#backstageplugin-auth-backend-module-cloudflare-access-provider-053--054-next1)
  - [`@backstage/plugin-auth-react` (0.1.33 → 0.1.34-next.1)](#backstageplugin-auth-react-0133--0134-next1)
  - [`@backstage/plugin-catalog-backend-module-azure` (0.3.25 → 0.3.26-next.1)](#backstageplugin-catalog-backend-module-azure-0325--0326-next1)
  - [`@backstage/plugin-catalog-backend-module-github` (0.14.3 → 0.14.4-next.1)](#backstageplugin-catalog-backend-module-github-0143--0144-next1)
  - [`@backstage/plugin-catalog-backend-module-gitlab` (0.8.11 → 0.8.12-next.1)](#backstageplugin-catalog-backend-module-gitlab-0811--0812-next1)
  - [`@backstage/plugin-catalog-backend-module-unprocessed` (0.6.18 → 0.6.19-next.0)](#backstageplugin-catalog-backend-module-unprocessed-0618--0619-next0)
  - [`@backstage/plugin-catalog-unprocessed-entities` (0.2.37 → 0.2.38-next.1)](#backstageplugin-catalog-unprocessed-entities-0237--0238-next1)
  - [`@backstage/plugin-devtools` (0.1.45 → 0.1.46-next.1)](#backstageplugin-devtools-0145--0146-next1)
  - [`@backstage/plugin-kubernetes-backend` (0.21.15 → 0.21.16-next.0)](#backstageplugin-kubernetes-backend-02115--02116-next0)
  - [`@backstage/plugin-scaffolder-backend-module-gitlab` (0.12.4 → 0.12.5-next.1)](#backstageplugin-scaffolder-backend-module-gitlab-0124--0125-next1)
  - [`@backstage/repo-tools` (0.19.3 → 0.19.4-next.1)](#backstagerepo-tools-0193--0194-next1)
  - [`@backstage/ui` (0.20.0 → 0.20.1-next.0)](#backstageui-0200--0201-next0)
- [Other minor version bumps](#other-minor-version-bumps)
  - [`@backstage/frontend-plugin-api` (1.0.0 → 1.1.0-next.0)](#backstagefrontend-plugin-api-100--110-next0)
  - [`@backstage/integration` (2.3.0 → 2.4.0-next.1)](#backstageintegration-230--240-next1)
  - [`@backstage/plugin-scaffolder-react` (3.0.0 → 3.1.0-next.1)](#backstageplugin-scaffolder-react-300--310-next1)
- [Other patch version bumps](#other-patch-version-bumps)
  - [`@backstage/backend-app-api` (1.9.0 → 1.9.1-next.0)](#backstagebackend-app-api-190--191-next0)
  - [`@backstage/backend-plugin-api` (1.12.0 → 1.12.1-next.1)](#backstagebackend-plugin-api-1120--1121-next1)
  - [`@backstage/core-app-api` (1.20.8 → 1.20.9-next.1)](#backstagecore-app-api-1208--1209-next1)
  - [`@backstage/frontend-app-api` (1.0.1 → 1.0.2-next.1)](#backstagefrontend-app-api-101--102-next1)
  - [`@backstage/frontend-test-utils` (1.0.0 → 1.0.1-next.1)](#backstagefrontend-test-utils-100--101-next1)
  - [`@backstage/plugin-catalog` (2.1.0 → 2.1.1-next.1)](#backstageplugin-catalog-210--211-next1)
  - [`@backstage/plugin-catalog-backend` (4.0.6 → 4.0.7-next.1)](#backstageplugin-catalog-backend-406--407-next1)
  - [`@backstage/plugin-scaffolder-backend` (4.3.1 → 4.3.2-next.1)](#backstageplugin-scaffolder-backend-431--432-next1)
  - [`@backstage/plugin-scaffolder-common` (2.4.0 → 2.4.1-next.1)](#backstageplugin-scaffolder-common-240--241-next1)
  - [`@backstage/plugin-scaffolder-node` (1.0.1 → 1.0.2-next.1)](#backstageplugin-scaffolder-node-101--102-next1)
  - [`@backstage/test-utils` (1.8.0 → 1.8.1-next.1)](#backstagetest-utils-180--181-next1)
- [Excluded dependency updates](#excluded-dependency-updates)

## Breaking changes

### `@backstage/backend-defaults` (0.19.1 → [0.20.0-next.1](../../changelogs/@backstage/backend-defaults.md#0200-next1))

#### 0.20.0-next.1

##### Minor Changes

- [`f2ceaeb`](https://github.com/backstage/backstage/commit/f2ceaeb): The default backend logger no longer depends on Winston. Added `DefaultRootLoggerService` and `DefaultRootAuditorService`, which continue to accept Winston 3 formats and transports. The existing Winston-named classes are deprecated aliases for the new implementations, and their option types remain available for existing custom implementations.

  **BREAKING**: Printf-style interpolation using the logger's second argument is no longer supported, including when a custom `format.splat()` is supplied. The separate auditor's default formatter also no longer performs this interpolation. Interpolate values into the message before logging, and pass structured metadata separately.

  **BREAKING**: The `handleExceptions` and `handleRejections` flags on custom Winston transports no longer install process handlers. Backstage still logs these errors through its root logger. Attach transports there to receive those logs; configure any separate crash reporting, flushing, and process exit behavior explicitly.

##### Patch Changes

- [`29cc4de`](https://github.com/backstage/backstage/commit/29cc4de): Azure Blob Storage URLs are now matched against integrations by exact account host, so an integration no longer claims URLs of a storage account whose name merely ends with the configured account name.
- [`84bf4e5`](https://github.com/backstage/backstage/commit/84bf4e5): The Gerrit and Bitbucket Cloud URL readers now derive the base of their request URLs from the parsed URL rather than from the raw URL string.
- [`1f44c7e`](https://github.com/backstage/backstage/commit/1f44c7e): The GitHub and Bitbucket URL readers now reject URLs whose repository, owner, or reference parts contain path traversal or URL query and fragment delimiter sequences, including in their default branch and commit lookups.

#### 0.19.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/backend-dynamic-feature-service` (0.8.9 → [0.9.0-next.1](../../changelogs/@backstage/backend-dynamic-feature-service.md#090-next1))

#### 0.9.0-next.1

##### Minor Changes

- [`f2ceaeb`](https://github.com/backstage/backstage/commit/f2ceaeb): Dynamic plugin logging now uses the default backend logger without a direct Winston dependency. Custom Winston 3 formats and transports remain supported. The dynamic-plugin logger's default production JSON output now includes timestamps, matching the regular backend logger, which already included them. Development logs already included timestamps.

  **BREAKING**: Printf-style interpolation using the logger's second argument is no longer supported, including when a custom `format.splat()` is supplied. Interpolate values into the message before logging, and pass structured metadata separately.

  **BREAKING**: The `handleExceptions` and `handleRejections` flags on custom Winston transports no longer install process handlers. Backstage still logs these errors through its root logger. Attach transports there to receive those logs; configure any separate crash reporting, flushing, and process exit behavior explicitly.

### `@backstage/cli-module-build` (0.1.10 → [0.2.0-next.0](../../changelogs/@backstage/cli-module-build.md#020-next0))

#### 0.2.0-next.0

##### Minor Changes

- [`a6a72ab`](https://github.com/backstage/backstage/commit/a6a72ab): **BREAKING**: Updated the frontend bundler to Rspack 2. The `LEGACY_WEBPACK_BUILD` fallback is unchanged. Production bundles are smaller, as Rspack 2 removes more unused code by default.

  Production CSS is now minified for the browsers in the app's `browserslist` configuration, rather than for all browsers that fully support ES6, which usually means fewer vendor prefixes and fallbacks. Production builds now always use the `production` environment of that configuration, or the one that `BROWSERSLIST_ENV` names, instead of picking it by `NODE_ENV`. Apps without a `browserslist` configuration are unaffected.

  The new Rspack dev server dropped the `path` and `logLevel` options of the `proxy` configuration in `package.json`. Rename `path` to `context`, and remove `logLevel`, which no longer has an effect. Both are still accepted for now and log a warning.

  The `EXPERIMENTAL_LAZY_COMPILATION` environment variable now enables lazy compilation in the frontend dev server. With Rspack it had no effect before. It still has no effect on module federation remotes.

  The error overlay of the frontend dev server is now rendered in an element with the ID `rspack-dev-server-client-overlay` instead of `webpack-dev-server-client-overlay`. Update any end-to-end tests that look for the overlay by its ID.

### `@backstage/plugin-auth-backend-module-aws-alb-provider` (0.4.22 → [0.5.0-next.0](../../changelogs/@backstage/plugin-auth-backend-module-aws-alb-provider.md#050-next0))

#### 0.5.0-next.0

##### Minor Changes

- [`9a7a088`](https://github.com/backstage/backstage/commit/9a7a088): **BREAKING**: The `awsalb` auth provider now requires the `signer` option to be set to the ARN of the ALB that signs the tokens. Configurations that use the provider without a `signer` are rejected at startup, and sign-in attempts are rejected if the token's signer does not match it.

### `@backstage/plugin-catalog-react` (4.0.0 → [4.0.1-next.1](../../changelogs/@backstage/plugin-catalog-react.md#401-next1))

#### 4.0.1-next.1

##### Patch Changes

- [`4bb0d5f`](https://github.com/backstage/backstage/commit/4bb0d5f): Migrated entity peek-ahead previews to Backstage UI, removing their Material UI v5 dependency. Previews retain delayed opening on hover and support keyboard navigation into their content. Email actions now link directly to the mail client.

  **BREAKING PRODUCERS**: Removed the unused `entityPeekAheadPopover.entityCardActionsAriaLabel` and `entityPeekAheadPopover.emailCardAction.subTitle` translation keys. Remove these entries from custom translations; the details action uses `entityPeekAheadPopover.entityCardActionsTitle`, and email link destinations are no longer translated.

## 0.x minor version bumps

### `@backstage/connections` (0.4.2 → [0.5.0-next.0](../../changelogs/@backstage/connections.md#050-next0))

#### 0.5.0-next.0

##### Minor Changes

- [`714153c`](https://github.com/backstage/backstage/commit/714153c): All URL-based connection types now require `baseUrl` instead of `host`. Base URLs must use HTTP(S), retain context paths, and receive a trailing slash for resolving relative paths. Lookup and duplicate validation use the host parsed from `baseUrl`, including non-default ports. Update explicit `connections` configuration to use a full base URL; legacy `integrations` configuration is converted automatically, preserving configured base URLs and endpoints.

  Returned URL-based connections expose `baseUrl` instead of `host`. The singleton `aws` connection type and its account-based lookup are unchanged. Provider-specific API URL fields remain optional and do not receive an automatic fallback.

  Replaced `lookupStrategy` and `ConnectionLookupStrategy` with `getLookupIdentity` on connection type definitions. The callback returns `{ key: 'host', value }` for host matching, or `undefined` for type-only selection. Host-based and AWS query shapes are unchanged.

##### Patch Changes

- [`7cd2942`](https://github.com/backstage/backstage/commit/7cd2942): Added Argo CD, Datadog, Jenkins, Jira, PagerDuty, Snyk and SonarQube connection types with provider-specific authentication and configuration/consumption guides.

  Connections use an explicit instance URL for lookup and preserve installation context paths when resolving relative API requests. Independent API destinations can be configured where needed, including PagerDuty regional endpoints and Jira scoped-token gateways.

- [`e843f6c`](https://github.com/backstage/backstage/commit/e843f6c): Added a Grafana connection type for authenticated instance APIs, with service-account tokens and self-hosted basic authentication. Connections support Grafana Cloud stacks and self-hosted base URLs, including subpaths.

  Connections are identified by the instance base URL and can use a separate API base URL for backend requests. Both URL roots preserve installation paths and receive a trailing slash for relative requests.

## 0.x patch version bumps

### `@backstage/cli` (0.36.8 → [0.36.9-next.0](../../changelogs/@backstage/cli.md#0369-next0))

#### 0.36.9-next.0

##### Patch Changes

- [`928c181`](https://github.com/backstage/backstage/commit/928c181): Added support for CLI modules that register package commands with an `if` condition through `addPackageCommand`.

### `@backstage/cli-module-package-manager-yarn` (0.1.5 → [0.1.6-next.0](../../changelogs/@backstage/cli-module-package-manager-yarn.md#016-next0))

#### 0.1.6-next.0

##### Patch Changes

- [`2277b95`](https://github.com/backstage/backstage/commit/2277b95): Updated `@yarnpkg/core` to `^4.9.3`, which fixes the broken `got` dependency published in `@yarnpkg/core@4.9.2`. The `pm verify-patches` command now works out of the box again, without adding any Yarn packages or resolutions to your project. If you added `@yarnpkg/cli`, `@yarnpkg/core`, `@yarnpkg/plugin-patch` or the `@yarnpkg/core/got` resolution to your root `package.json` for this command, you can remove them.

### `@backstage/cli-node` (0.3.6 → [0.3.7-next.0](../../changelogs/@backstage/cli-node.md#037-next0))

#### 0.3.7-next.0

##### Patch Changes

- [`928c181`](https://github.com/backstage/backstage/commit/928c181): CLI modules can now register `package` commands with `addPackageCommand` and an optional `if` condition, so that several modules can provide the same command and the right one is chosen for each package. At most one module can provide the command without `if`, which acts as the fallback for packages where no other module is enabled.

### `@backstage/core-components` (0.18.16 → [0.18.17-next.1](../../changelogs/@backstage/core-components.md#01817-next1))

#### 0.18.17-next.1

##### Patch Changes

- [`a518f65`](https://github.com/backstage/backstage/commit/a518f65): Added support for the `preserveLocation` option in `IdentityApi.signOut`, allowing `AutoLogout` to preserve deep links upon disconnected session expiry. Note that when `preserveLocation` is enabled (including on idle auto-logout), the configured `signOutTargetUrl` is skipped, so apps pointing `signOutTargetUrl` at a proxy logout endpoint will no longer end the proxy session on idle auto-logout.
- [`113ef6e`](https://github.com/backstage/backstage/commit/113ef6e): Improved the rendering performance of sidebars with many items. Sidebar items now share their styles instead of each adding their own style sheets.
- [`393107a`](https://github.com/backstage/backstage/commit/393107a): Deprecated `Lifecycle`, `TrendLine`, `GaugeCard`, `FeatureCalloutCircular`, `SimpleStepper`, `SimpleStepperStep`, and their associated types. Existing behavior is unchanged.

  Use `Text` or `Badge` from `@backstage/ui` for lifecycle labels, a suitable charting library for trend visualizations, and compose a gauge with a card. Compose application-specific onboarding and workflows in place of the callout and stepper components.

#### 0.18.17-next.0

##### Patch Changes

- [`831ae9c`](https://github.com/backstage/backstage/commit/831ae9c): Updated dependency `linkify-react` to `4.4.0`.
  Updated dependency `linkifyjs` to `4.4.0`.

### `@backstage/create-app` (0.9.4 → [0.9.5-next.1](../../changelogs/@backstage/create-app.md#095-next1))

#### 0.9.5-next.1

##### Patch Changes

- Bumped create-app version.

#### 0.9.5-next.0

##### Patch Changes

- Bumped create-app version.

### `@backstage/plugin-api-docs` (0.14.9 → [0.14.10-next.1](../../changelogs/@backstage/plugin-api-docs.md#01410-next1))

#### 0.14.10-next.1

##### Patch Changes

- [`6aa16db`](https://github.com/backstage/backstage/commit/6aa16db): The API definition card now shows its error message with Backstage UI, and the API type title no longer uses Material UI. The package no longer depends on `@material-ui/lab`.

### `@backstage/plugin-app` (0.6.1 → [0.6.2-next.1](../../changelogs/@backstage/plugin-app.md#062-next1))

#### 0.6.2-next.1

##### Patch Changes

- [`c046db6`](https://github.com/backstage/backstage/commit/c046db6): The legacy React Aria router bridge now leaves absolute and protocol-relative link URLs to the browser instead of passing them to React Router's `navigate`. React Aria client-navigates same-origin absolute URLs, and since React Router 6.30.5 those resolved to broken in-app paths such as `/https:/example.com/page`.

#### 0.6.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/plugin-auth-backend` (0.31.1 → [0.31.2-next.1](../../changelogs/@backstage/plugin-auth-backend.md#0312-next1))

#### 0.31.2-next.1

##### Patch Changes

- [`ecbec09`](https://github.com/backstage/backstage/commit/ecbec09): Made matching of the `allowedRedirectUriPatterns` and `allowedClientIdPatterns` configuration case-sensitive for URL paths, while the host part of a URL stays case-insensitive as required by URL semantics. Redirect URIs and client IDs that differ from a configured pattern only by path casing are now rejected. Wildcards keep working, including in the path, but the literal text of a pattern is matched case-sensitively too, so a pattern such as `https://app.example.com/oauth/*` no longer matches `https://app.example.com/OAUTH/...`.

#### 0.31.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/plugin-auth-backend-module-auth0-provider` (0.4.8 → [0.4.9-next.1](../../changelogs/@backstage/plugin-auth-backend-module-auth0-provider.md#049-next1))

#### 0.4.9-next.1

##### Patch Changes

- [`7637e40`](https://github.com/backstage/backstage/commit/7637e40): The Auth0 provider now includes the configured domain in the cache key used for profiles fetched during token refresh, so that environments pointing at different Auth0 tenants no longer share cached profile entries.

#### 0.4.9-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/plugin-auth-backend-module-cloudflare-access-provider` (0.5.3 → [0.5.4-next.1](../../changelogs/@backstage/plugin-auth-backend-module-cloudflare-access-provider.md#054-next1))

#### 0.5.4-next.1

##### Patch Changes

- [`f779de5`](https://github.com/backstage/backstage/commit/f779de5): The Cloudflare Access auth provider now caches the user identity information fetched from Cloudflare per access token rather than per user, and no longer than one minute or until the token expires. This makes sure that changes to the identity, such as group membership, are reflected when users sign in again with a new token.

#### 0.5.4-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/plugin-auth-react` (0.1.33 → [0.1.34-next.1](../../changelogs/@backstage/plugin-auth-react.md#0134-next1))

#### 0.1.34-next.1

##### Patch Changes

- [`54bc2c7`](https://github.com/backstage/backstage/commit/54bc2c7): The retry button that `CookieAuthRefreshProvider` shows when a cookie refresh fails now uses Backstage UI. The package no longer depends on Material UI.

### `@backstage/plugin-catalog-backend-module-azure` (0.3.25 → [0.3.26-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-azure.md#0326-next1))

#### 0.3.26-next.1

##### Patch Changes

- [`38fefdd`](https://github.com/backstage/backstage/commit/38fefdd): Catalog locations constructed by the Azure DevOps catalog module — the entity provider, the `azure-discovery` location processor, and the webhook-driven SCM events — now encode the repository file path as a URL query parameter value. Previously, file names containing characters that are special in a URL query string (such as `&`, `#`, or `=`) could produce a location URL that points at a different file or branch than the one that was discovered. Because the `azure-discovery` processor emitted its locations without any encoding before, locations of that processor for files or branches whose names contain spaces, `+`, or non-ASCII characters change once on upgrade.

#### 0.3.26-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/plugin-catalog-backend-module-github` (0.14.3 → [0.14.4-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-github.md#0144-next1))

#### 0.14.4-next.1

##### Patch Changes

- [`3cf98c0`](https://github.com/backstage/backstage/commit/3cf98c0): Catalog location URLs and refresh keys built by the GitHub entity provider now percent-encode the committed file paths and branch names, including the repository's default branch, that they are constructed from, and file paths or branch names that contain `.` or `..` segments are ignored.

#### 0.14.4-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/plugin-catalog-backend-module-gitlab` (0.8.11 → [0.8.12-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab.md#0812-next1))

#### 0.8.12-next.1

##### Patch Changes

- [`42d01b4`](https://github.com/backstage/backstage/commit/42d01b4): Added a `skipReposMarkedForDeletion` option to the GitLab discovery provider (and the legacy `GitLabDiscoveryProcessor`). When set to `true`, projects that GitLab has marked for deletion (i.e. that report a non-empty `marked_for_deletion_on` value) are skipped during discovery. Defaults to `false`, so existing catalogs are unaffected.

  Enabling this option causes the discovery API call to omit `simple=true`, since the deletion marker is not returned in the simple GitLab project response.

### `@backstage/plugin-catalog-backend-module-unprocessed` (0.6.18 → [0.6.19-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-unprocessed.md#0619-next0))

#### 0.6.19-next.0

##### Patch Changes

- [`a8a15b3`](https://github.com/backstage/backstage/commit/a8a15b3): Moved setup, configuration, and usage documentation to backstage.io and trimmed package README.

### `@backstage/plugin-catalog-unprocessed-entities` (0.2.37 → [0.2.38-next.1](../../changelogs/@backstage/plugin-catalog-unprocessed-entities.md#0238-next1))

#### 0.2.38-next.0

##### Patch Changes

- [`a8a15b3`](https://github.com/backstage/backstage/commit/a8a15b3): Moved setup, configuration, and usage documentation to backstage.io and trimmed package README.

### `@backstage/plugin-devtools` (0.1.45 → [0.1.46-next.1](../../changelogs/@backstage/plugin-devtools.md#0146-next1))

#### 0.1.46-next.1

##### Patch Changes

- [`0ef6b91`](https://github.com/backstage/backstage/commit/0ef6b91): Fixed README example to add new devtools tab by using SubPageBlueprints where it incorrectly used DevToolsContentBlueprint

#### 0.1.46-next.0

##### Patch Changes

- [`4f96aa9`](https://github.com/backstage/backstage/commit/4f96aa9): Migrated the scheduled tasks page in DevTools from Material UI to Backstage UI. You can still type a plugin ID that isn't in the configured list. Permission-denied indicators are keyboard accessible, and empty plugin results are exposed as status updates.
- [`578799a`](https://github.com/backstage/backstage/commit/578799a): Migrate ExternalDependenciesContent to use the Backstage UI (BUI) Table component

### `@backstage/plugin-kubernetes-backend` (0.21.15 → [0.21.16-next.0](../../changelogs/@backstage/plugin-kubernetes-backend.md#02116-next0))

#### 0.21.16-next.0

##### Patch Changes

- [`c60748e`](https://github.com/backstage/backstage/commit/c60748e): Resource types that return a 404 from the Kubernetes API (for example, custom resource definitions not installed on a cluster) are now silently skipped instead of surfacing as errors in the UI. Other error codes (401, 403, 5xx) continue to be reported normally.

### `@backstage/plugin-scaffolder-backend-module-gitlab` (0.12.4 → [0.12.5-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitlab.md#0125-next1))

#### 0.12.5-next.1

##### Patch Changes

- [`91f7410`](https://github.com/backstage/backstage/commit/91f7410): Fixed `publish:gitlab:merge-request` failing with `The branch creation failed because the branch already exists at: ...` when a scaffolder task is retried with experimental task recovery enabled. A retried task now reuses the branch and the merge request that its first attempt created, instead of failing at a step that had already done its job, and it no longer tries to create a branch that was deleted in between. The step keeps the outputs of the original run, so the following steps still see the original merge request. A task that is not being retried is unaffected, including the error you get for a branch that the task did not create itself.

#### 0.12.5-next.0

##### Patch Changes

- [`bd97c92`](https://github.com/backstage/backstage/commit/bd97c92): Added an optional `squash` input to the `publish:gitlab:merge-request` action to control whether commits are squashed when the merge request is merged. When omitted, the GitLab project's squash setting is respected.

### `@backstage/repo-tools` (0.19.3 → [0.19.4-next.1](../../changelogs/@backstage/repo-tools.md#0194-next1))

#### 0.19.4-next.1

##### Patch Changes

- [`4eb8f95`](https://github.com/backstage/backstage/commit/4eb8f95): Fixed `--exclude` package filtering so passing multiple exclude patterns (for example comma-separated or repeated `--exclude` flags in `api-reports`) excludes packages matching any of the patterns instead of none.
- [`a694f64`](https://github.com/backstage/backstage/commit/a694f64): Clarified the `repo schema openapi lint` error message for query parameters to state that `allowReserved: true` is required.

#### 0.19.4-next.0

##### Patch Changes

- [`cc9871a`](https://github.com/backstage/backstage/commit/cc9871a): `package schema openapi generate` now writes an `.openapi-manifest.json` file into each generated directory, and `repo schema openapi validate` uses it to report generated server and client code that is out of date with its `openapi.yaml` or has been edited by hand, along with the command that fixes it. Directories without a manifest, or generated with a different generator version, only produce a warning.
- [`33532db`](https://github.com/backstage/backstage/commit/33532db): The OpenAPI `generate` commands no longer run Prettier on generated code, so the output stays as emitted by the generator. Add `**/src/schema/openapi/generated/**` to your `.prettierignore` to keep your formatter from rewriting it.

### `@backstage/ui` (0.20.0 → [0.20.1-next.0](../../changelogs/@backstage/ui.md#0201-next0))

#### 0.20.1-next.0

##### Patch Changes

- [`3e7b88d`](https://github.com/backstage/backstage/commit/3e7b88d): Added support for resizing BUI table columns with a pointer or keyboard through the new `isResizable` column option.

  When composing a table from primitives, wrap `TableRoot` in the exported `ResizableTableContainer` to use resizable columns.

  **Affected components:** Table

- [`e553e0b`](https://github.com/backstage/backstage/commit/e553e0b): Added `PreviewTrigger` for interactive popovers that open on hover, keyboard focus, or long press, with configurable opening and closing delays.

  **Affected components:** Popover, PreviewTrigger

## Other minor version bumps

### `@backstage/frontend-plugin-api` (1.0.0 → [1.1.0-next.0](../../changelogs/@backstage/frontend-plugin-api.md#110-next0))

#### 1.1.0-next.0

##### Minor Changes

- [`8b7ece0`](https://github.com/backstage/backstage/commit/8b7ece0): Added an optional `preserveLocation` option to `IdentityApi.signOut` that requests that the app navigates back to the current location after signing out.

### `@backstage/integration` (2.3.0 → [2.4.0-next.1](../../changelogs/@backstage/integration.md#240-next1))

#### 2.4.0-next.1

##### Minor Changes

- [`1f44c7e`](https://github.com/backstage/backstage/commit/1f44c7e): SCM URLs whose repository, owner, or reference parts contain path traversal or URL query and fragment delimiter sequences are now rejected by the SCM URL helpers, and the Bitbucket Cloud and Server default branch lookups now apply the same validation.

##### Patch Changes

- [`b053d1b`](https://github.com/backstage/backstage/commit/b053d1b): Gitea location URLs are now rejected when their repository path contains traversal sequences or URL query and fragment delimiters.
- [`84bf4e5`](https://github.com/backstage/backstage/commit/84bf4e5): The Gerrit and Bitbucket Cloud URL readers now derive the base of their request URLs from the parsed URL rather than from the raw URL string.
- [`42de49e`](https://github.com/backstage/backstage/commit/42de49e): When `allowedInstallationOwners` is configured for a GitHub App, installations owned by other accounts are now left out when enumerating the app's installations. This makes the enumeration consistent with how the list is already enforced when installation tokens are issued, so that consumers deriving organizations from the app's installations, such as catalog providers, only see the allowed ones.
- [`c6ca344`](https://github.com/backstage/backstage/commit/c6ca344): When `allowedInstallationOwners` is configured for a GitHub App, the `publicAccess` token fallback now only mints its token from an installation owned by one of the allowed accounts, instead of using the first available installation. This makes the fallback consistent with how the list is already enforced when installation tokens are issued, so that the fallback is always served by an installation within the allow list.

#### 2.3.1-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/plugin-scaffolder-react` (3.0.0 → [3.1.0-next.1](../../changelogs/@backstage/plugin-scaffolder-react.md#310-next1))

#### 3.1.0-next.1

##### Minor Changes

- [`4595cd3`](https://github.com/backstage/backstage/commit/4595cd3): The review step now masks a field whenever any parameter step marks it as a password or secret, or sets a review mask for it. This includes steps hidden by a `when` condition, and no longer depends on which step declares the field first.

  Custom review step components now also receive the complete form state as `schemaFormState` and all parameter steps, including hidden ones, as `allSteps`. Forward these to `ReviewState` as `schemaFormState` and `maskSchemas` to keep the same masking behavior as the built-in review step. The steps passed to custom review step components are now typed with their `title`, so they can be passed to `ReviewState` as `schemas` without a type error. Code that builds these props by hand, for example in tests, now needs to include a `title` for each step.

## Other patch version bumps

### `@backstage/backend-app-api` (1.9.0 → [1.9.1-next.0](../../changelogs/@backstage/backend-app-api.md#191-next0))

#### 1.9.1-next.0

##### Patch Changes

- [`057b255`](https://github.com/backstage/backstage/commit/057b255): Fixed repeated shutdown signals causing the backend to exit before cleanup finishes. Process shutdown also waits for an explicit `backend.stop()` that is already in progress.

### `@backstage/backend-plugin-api` (1.12.0 → [1.12.1-next.1](../../changelogs/@backstage/backend-plugin-api.md#1121-next1))

#### 1.12.1-next.1

##### Patch Changes

- [`82a5c6f`](https://github.com/backstage/backstage/commit/82a5c6f): Simplified the `SchedulerServiceTaskFunction` type to a single signature that receives an abort signal. Task functions that ignore the signal are still accepted.

### `@backstage/core-app-api` (1.20.8 → [1.20.9-next.1](../../changelogs/@backstage/core-app-api.md#1209-next1))

#### 1.20.9-next.1

##### Patch Changes

- [`a518f65`](https://github.com/backstage/backstage/commit/a518f65): Added support for the `preserveLocation` option in `IdentityApi.signOut`, allowing `AutoLogout` to preserve deep links upon disconnected session expiry. Note that when `preserveLocation` is enabled (including on idle auto-logout), the configured `signOutTargetUrl` is skipped, so apps pointing `signOutTargetUrl` at a proxy logout endpoint will no longer end the proxy session on idle auto-logout.
- [`c046db6`](https://github.com/backstage/backstage/commit/c046db6): The legacy React Aria router bridge now leaves absolute and protocol-relative link URLs to the browser instead of passing them to React Router's `navigate`. React Aria client-navigates same-origin absolute URLs, and since React Router 6.30.5 those resolved to broken in-app paths such as `/https:/example.com/page`.

#### 1.20.9-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/frontend-app-api` (1.0.1 → [1.0.2-next.1](../../changelogs/@backstage/frontend-app-api.md#102-next1))

#### 1.0.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/frontend-test-utils` (1.0.0 → [1.0.1-next.1](../../changelogs/@backstage/frontend-test-utils.md#101-next1))

#### 1.0.1-next.0

##### Patch Changes

- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.

### `@backstage/plugin-catalog` (2.1.0 → [2.1.1-next.1](../../changelogs/@backstage/plugin-catalog.md#211-next1))

#### 2.1.1-next.1

##### Patch Changes

- [`4bb0d5f`](https://github.com/backstage/backstage/commit/4bb0d5f): Removed the unnecessary Material UI v5 utility dependency from legacy catalog table action labels, preserving their accessibility using Material UI v4.

### `@backstage/plugin-catalog-backend` (4.0.6 → [4.0.7-next.1](../../changelogs/@backstage/plugin-catalog-backend.md#407-next1))

#### 4.0.7-next.1

##### Patch Changes

- [`e849f62`](https://github.com/backstage/backstage/commit/e849f62): Made the total item count of sorted `queryEntities` requests faster when sorting by `metadata.name`, `metadata.uid` or `kind`. Every entity has exactly one search row for these fields, so the count now only looks for the rare entities whose value was too long to index, instead of checking every matching entity for a value. In measurements on PostgreSQL, broad counts were 2 to 4 times faster, with the same totals.
- [`413604e`](https://github.com/backstage/backstage/commit/413604e): Made sorted `queryEntities` pages after the first much faster on PostgreSQL. The cursor condition now also bounds the sort value on its own, so the ordered scan starts at the cursor instead of at the first value and discarding everything before it. In the measured workloads, late pages of small and medium size were 3 to 150 times faster, and no longer got slower the further into the result set they were. Paging through a large group of entities that share the same sort value can still get slower with depth, since the bound skips earlier sort values but not earlier entities within a tie.
- [`ecde8cd`](https://github.com/backstage/backstage/commit/ecde8cd): The `PUT /locations/:id` endpoint now requires the `catalog.location.delete` permission in addition to `catalog.location.create`. Updating a location that changes its target replaces the location and re-registers the entities that it holds, so it requires the same permissions as the equivalent delete and create operations. Make sure that your permission policies grant `catalog.location.delete` to users who need to update locations.

#### 4.0.7-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/plugin-scaffolder-backend` (4.3.1 → [4.3.2-next.1](../../changelogs/@backstage/plugin-scaffolder-backend.md#432-next1))

#### 4.3.2-next.1

##### Patch Changes

- [`5bf43af`](https://github.com/backstage/backstage/commit/5bf43af): Fixed matching of action input values in scaffolder permission policies, including identifiers that are provided as arrays of values, such as the path of the `gitlab:group:ensureExists` action. Conditional policies now apply to every identifier that the array denotes, including the parent groups that `gitlab:group:ensureExists` ensures along the way, so allow-list policies for that action need to allow those parent groups as well. Inputs that denote no identifiers at all, such as an empty array, are now rejected.
- [`5b78dd2`](https://github.com/backstage/backstage/commit/5b78dd2): Scaffolder template, fetch and rename actions no longer place their output inside a `.git` directory of the task workspace, matched case-insensitively, so repository metadata there is always provided by the scaffolder's own git operations.
- [`bc1cc91`](https://github.com/backstage/backstage/commit/bc1cc91): The `get-scaffolder-task-logs` action no longer fails its own output validation for a task that went through task recovery. The `recovered` event carries no `message`, so the field is now optional in the action's output schema.

#### 4.3.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/plugin-scaffolder-common` (2.4.0 → [2.4.1-next.1](../../changelogs/@backstage/plugin-scaffolder-common.md#241-next1))

#### 2.4.1-next.1

##### Patch Changes

- [`4595cd3`](https://github.com/backstage/backstage/commit/4595cd3): Improved the performance of resolving which parameter steps are visible in templates with many `when` conditions.

### `@backstage/plugin-scaffolder-node` (1.0.1 → [1.0.2-next.1](../../changelogs/@backstage/plugin-scaffolder-node.md#102-next1))

#### 1.0.2-next.1

##### Patch Changes

- [`5b78dd2`](https://github.com/backstage/backstage/commit/5b78dd2): The `fetchContents` helper used behind `fetch:plain` and `fetch:template` now rejects fetched trees that contain a `.git` directory, matched case-insensitively. The repository initialization used by scaffolder publish actions now replaces any pre-existing `.git` directory in the source path instead of reusing it.

#### 1.0.2-next.0

##### Patch Changes

- Bumped version to account for a patch release.

### `@backstage/test-utils` (1.8.0 → [1.8.1-next.1](../../changelogs/@backstage/test-utils.md#181-next1))

#### 1.8.1-next.0

##### Patch Changes

- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.

## Excluded dependency updates

- `@backstage/app-defaults` (1.8.0 → [1.8.1-next.1](../../changelogs/@backstage/app-defaults.md#181-next1))
- `@backstage/backend-openapi-utils` (0.7.4 → [0.7.5-next.0](../../changelogs/@backstage/backend-openapi-utils.md#075-next0))
- `@backstage/backend-test-utils` (1.12.0 → [1.12.1-next.1](../../changelogs/@backstage/backend-test-utils.md#1121-next1))
- `@backstage/cli-defaults` (0.1.8 → [0.1.9-next.0](../../changelogs/@backstage/cli-defaults.md#019-next0))
- `@backstage/cli-module-actions` (0.1.5 → [0.1.6-next.0](../../changelogs/@backstage/cli-module-actions.md#016-next0))
- `@backstage/cli-module-auth` (0.1.6 → [0.1.7-next.0](../../changelogs/@backstage/cli-module-auth.md#017-next0))
- `@backstage/cli-module-catalog` (0.2.1 → [0.2.2-next.0](../../changelogs/@backstage/cli-module-catalog.md#022-next0))
- `@backstage/cli-module-config` (0.1.9 → [0.1.10-next.0](../../changelogs/@backstage/cli-module-config.md#0110-next0))
- `@backstage/cli-module-github` (0.1.6 → [0.1.7-next.0](../../changelogs/@backstage/cli-module-github.md#017-next0))
- `@backstage/cli-module-info` (0.1.6 → [0.1.7-next.0](../../changelogs/@backstage/cli-module-info.md#017-next0))
- `@backstage/cli-module-lint` (0.1.7 → [0.1.8-next.0](../../changelogs/@backstage/cli-module-lint.md#018-next0))
- `@backstage/cli-module-maintenance` (0.1.7 → [0.1.8-next.0](../../changelogs/@backstage/cli-module-maintenance.md#018-next0))
- `@backstage/cli-module-migrate` (0.2.3 → [0.2.4-next.0](../../changelogs/@backstage/cli-module-migrate.md#024-next0))
- `@backstage/cli-module-new` (0.1.9 → [0.1.10-next.0](../../changelogs/@backstage/cli-module-new.md#0110-next0))
- `@backstage/cli-module-scaffolder` (0.2.1 → [0.2.2-next.0](../../changelogs/@backstage/cli-module-scaffolder.md#022-next0))
- `@backstage/cli-module-search` (0.2.1 → [0.2.2-next.0](../../changelogs/@backstage/cli-module-search.md#022-next0))
- `@backstage/cli-module-test-jest` (0.1.8 → [0.1.9-next.0](../../changelogs/@backstage/cli-module-test-jest.md#019-next0))
- `@backstage/cli-module-translations` (0.1.6 → [0.1.7-next.0](../../changelogs/@backstage/cli-module-translations.md#017-next0))
- `@backstage/core-compat-api` (0.6.0 → [0.6.1-next.1](../../changelogs/@backstage/core-compat-api.md#061-next1))
- `@backstage/core-plugin-api` (1.13.0 → [1.13.1-next.0](../../changelogs/@backstage/core-plugin-api.md#1131-next0))
- `@backstage/dev-utils` (1.2.0 → [1.2.1-next.1](../../changelogs/@backstage/dev-utils.md#121-next1))
- `@backstage/frontend-adapter-react-router-v6` (0.2.0 → [0.2.1-next.0](../../changelogs/@backstage/frontend-adapter-react-router-v6.md#021-next0))
- `@backstage/frontend-adapter-react-router-v7` (0.2.0 → [0.2.1-next.0](../../changelogs/@backstage/frontend-adapter-react-router-v7.md#021-next0))
- `@backstage/frontend-adapter-tanstack-router` (0.2.0 → [0.2.1-next.0](../../changelogs/@backstage/frontend-adapter-tanstack-router.md#021-next0))
- `@backstage/frontend-defaults` (0.5.8 → [0.5.9-next.1](../../changelogs/@backstage/frontend-defaults.md#059-next1))
- `@backstage/frontend-dev-utils` (1.0.0 → [1.0.1-next.1](../../changelogs/@backstage/frontend-dev-utils.md#101-next1))
- `@backstage/frontend-dynamic-feature-loader` (0.1.18 → [0.1.19-next.0](../../changelogs/@backstage/frontend-dynamic-feature-loader.md#0119-next0))
- `@backstage/integration-aws-node` (0.2.4 → [0.2.5-next.0](../../changelogs/@backstage/integration-aws-node.md#025-next0))
- `@backstage/integration-react` (1.3.0 → [1.3.1-next.1](../../changelogs/@backstage/integration-react.md#131-next1))
- `@backstage/plugin-app-backend` (0.5.20 → [0.5.21-next.0](../../changelogs/@backstage/plugin-app-backend.md#0521-next0))
- `@backstage/plugin-app-module-user-settings` (0.1.4 → [0.1.5-next.1](../../changelogs/@backstage/plugin-app-module-user-settings.md#015-next1))
- `@backstage/plugin-app-node` (0.1.51 → [0.1.52-next.0](../../changelogs/@backstage/plugin-app-node.md#0152-next0))
- `@backstage/plugin-app-react` (0.3.0 → [0.3.1-next.0](../../changelogs/@backstage/plugin-app-react.md#031-next0))
- `@backstage/plugin-app-visualizer` (0.2.10 → [0.2.11-next.1](../../changelogs/@backstage/plugin-app-visualizer.md#0211-next1))
- `@backstage/plugin-auth` (0.1.14 → [0.1.15-next.0](../../changelogs/@backstage/plugin-auth.md#0115-next0))
- `@backstage/plugin-auth-backend-module-atlassian-provider` (0.5.1 → [0.5.2-next.0](../../changelogs/@backstage/plugin-auth-backend-module-atlassian-provider.md#052-next0))
- `@backstage/plugin-auth-backend-module-azure-easyauth-provider` (0.2.26 → [0.2.27-next.0](../../changelogs/@backstage/plugin-auth-backend-module-azure-easyauth-provider.md#0227-next0))
- `@backstage/plugin-auth-backend-module-bitbucket-provider` (0.3.21 → [0.3.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-provider.md#0322-next0))
- `@backstage/plugin-auth-backend-module-bitbucket-server-provider` (0.2.21 → [0.2.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-server-provider.md#0222-next0))
- `@backstage/plugin-auth-backend-module-gcp-iap-provider` (0.4.21 → [0.4.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-gcp-iap-provider.md#0422-next0))
- `@backstage/plugin-auth-backend-module-github-provider` (0.5.9 → [0.5.10-next.0](../../changelogs/@backstage/plugin-auth-backend-module-github-provider.md#0510-next0))
- `@backstage/plugin-auth-backend-module-gitlab-provider` (0.4.9 → [0.4.10-next.0](../../changelogs/@backstage/plugin-auth-backend-module-gitlab-provider.md#0410-next0))
- `@backstage/plugin-auth-backend-module-google-provider` (0.3.21 → [0.3.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-google-provider.md#0322-next0))
- `@backstage/plugin-auth-backend-module-guest-provider` (0.2.25 → [0.2.26-next.0](../../changelogs/@backstage/plugin-auth-backend-module-guest-provider.md#0226-next0))
- `@backstage/plugin-auth-backend-module-microsoft-provider` (0.3.21 → [0.3.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-microsoft-provider.md#0322-next0))
- `@backstage/plugin-auth-backend-module-oauth2-provider` (0.4.21 → [0.4.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-provider.md#0422-next0))
- `@backstage/plugin-auth-backend-module-oauth2-proxy-provider` (0.3.5 → [0.3.6-next.0](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-proxy-provider.md#036-next0))
- `@backstage/plugin-auth-backend-module-oidc-provider` (0.4.23 → [0.4.24-next.0](../../changelogs/@backstage/plugin-auth-backend-module-oidc-provider.md#0424-next0))
- `@backstage/plugin-auth-backend-module-okta-provider` (0.2.21 → [0.2.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-okta-provider.md#0222-next0))
- `@backstage/plugin-auth-backend-module-onelogin-provider` (0.3.21 → [0.3.22-next.0](../../changelogs/@backstage/plugin-auth-backend-module-onelogin-provider.md#0322-next0))
- `@backstage/plugin-auth-backend-module-openshift-provider` (0.1.13 → [0.1.14-next.0](../../changelogs/@backstage/plugin-auth-backend-module-openshift-provider.md#0114-next0))
- `@backstage/plugin-auth-backend-module-pinniped-provider` (0.3.20 → [0.3.21-next.0](../../changelogs/@backstage/plugin-auth-backend-module-pinniped-provider.md#0321-next0))
- `@backstage/plugin-auth-backend-module-vmware-cloud-provider` (0.5.20 → [0.5.21-next.0](../../changelogs/@backstage/plugin-auth-backend-module-vmware-cloud-provider.md#0521-next0))
- `@backstage/plugin-auth-node` (0.7.8 → [0.7.9-next.0](../../changelogs/@backstage/plugin-auth-node.md#079-next0))
- `@backstage/plugin-bitbucket-cloud-common` (0.3.15 → [0.3.16-next.1](../../changelogs/@backstage/plugin-bitbucket-cloud-common.md#0316-next1))
- `@backstage/plugin-catalog-backend-module-ai-model` (0.1.6 → [0.1.7-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-ai-model.md#017-next0))
- `@backstage/plugin-catalog-backend-module-aws` (0.4.30 → [0.4.31-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-aws.md#0431-next1))
- `@backstage/plugin-catalog-backend-module-backstage-openapi` (0.5.20 → [0.5.21-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-backstage-openapi.md#0521-next0))
- `@backstage/plugin-catalog-backend-module-bitbucket-cloud` (0.5.17 → [0.5.18-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-cloud.md#0518-next1))
- `@backstage/plugin-catalog-backend-module-bitbucket-server` (0.5.17 → [0.5.18-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-server.md#0518-next1))
- `@backstage/plugin-catalog-backend-module-gcp` (0.3.25 → [0.3.26-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-gcp.md#0326-next0))
- `@backstage/plugin-catalog-backend-module-gerrit` (0.3.20 → [0.3.21-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-gerrit.md#0321-next1))
- `@backstage/plugin-catalog-backend-module-gitea` (0.1.18 → [0.1.19-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-gitea.md#0119-next1))
- `@backstage/plugin-catalog-backend-module-github-org` (0.3.28 → [0.3.29-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-github-org.md#0329-next0))
- `@backstage/plugin-catalog-backend-module-gitlab-org` (0.2.27 → [0.2.28-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab-org.md#0228-next0))
- `@backstage/plugin-catalog-backend-module-incremental-ingestion` (0.9.1 → [0.9.2-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-incremental-ingestion.md#092-next1))
- `@backstage/plugin-catalog-backend-module-ldap` (0.13.0 → [0.13.1-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-ldap.md#0131-next0))
- `@backstage/plugin-catalog-backend-module-logs` (0.1.28 → [0.1.29-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-logs.md#0129-next0))
- `@backstage/plugin-catalog-backend-module-msgraph` (0.10.8 → [0.10.9-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph.md#0109-next0))
- `@backstage/plugin-catalog-backend-module-msgraph-incremental` (0.1.6 → [0.1.7-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph-incremental.md#017-next0))
- `@backstage/plugin-catalog-backend-module-openapi` (0.2.28 → [0.2.29-next.1](../../changelogs/@backstage/plugin-catalog-backend-module-openapi.md#0229-next1))
- `@backstage/plugin-catalog-backend-module-puppetdb` (0.2.28 → [0.2.29-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-puppetdb.md#0229-next0))
- `@backstage/plugin-catalog-backend-module-scaffolder-entity-model` (0.2.26 → [0.2.27-next.0](../../changelogs/@backstage/plugin-catalog-backend-module-scaffolder-entity-model.md#0227-next0))
- `@backstage/plugin-catalog-graph` (0.6.10 → [0.6.11-next.1](../../changelogs/@backstage/plugin-catalog-graph.md#0611-next1))
- `@backstage/plugin-catalog-import` (0.13.20 → [0.13.21-next.1](../../changelogs/@backstage/plugin-catalog-import.md#01321-next1))
- `@backstage/plugin-catalog-node` (3.0.0 → [3.0.1-next.0](../../changelogs/@backstage/plugin-catalog-node.md#301-next0))
- `@backstage/plugin-config-schema` (0.1.86 → [0.1.87-next.1](../../changelogs/@backstage/plugin-config-schema.md#0187-next1))
- `@backstage/plugin-devtools-backend` (0.5.23 → [0.5.24-next.0](../../changelogs/@backstage/plugin-devtools-backend.md#0524-next0))
- `@backstage/plugin-devtools-react` (0.2.8 → [0.2.9-next.0](../../changelogs/@backstage/plugin-devtools-react.md#029-next0))
- `@backstage/plugin-events-backend` (0.6.8 → [0.6.9-next.0](../../changelogs/@backstage/plugin-events-backend.md#069-next0))
- `@backstage/plugin-events-backend-module-aws-sqs` (0.4.28 → [0.4.29-next.0](../../changelogs/@backstage/plugin-events-backend-module-aws-sqs.md#0429-next0))
- `@backstage/plugin-events-backend-module-azure` (0.3.0 → [0.3.1-next.0](../../changelogs/@backstage/plugin-events-backend-module-azure.md#031-next0))
- `@backstage/plugin-events-backend-module-bitbucket-cloud` (0.2.37 → [0.2.38-next.0](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-cloud.md#0238-next0))
- `@backstage/plugin-events-backend-module-bitbucket-server` (0.1.18 → [0.1.19-next.0](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-server.md#0119-next0))
- `@backstage/plugin-events-backend-module-gerrit` (0.2.37 → [0.2.38-next.0](../../changelogs/@backstage/plugin-events-backend-module-gerrit.md#0238-next0))
- `@backstage/plugin-events-backend-module-github` (0.5.0 → [0.5.1-next.1](../../changelogs/@backstage/plugin-events-backend-module-github.md#051-next1))
- `@backstage/plugin-events-backend-module-gitlab` (0.4.0 → [0.4.1-next.0](../../changelogs/@backstage/plugin-events-backend-module-gitlab.md#041-next0))
- `@backstage/plugin-events-backend-module-google-pubsub` (0.2.9 → [0.2.10-next.0](../../changelogs/@backstage/plugin-events-backend-module-google-pubsub.md#0210-next0))
- `@backstage/plugin-events-backend-module-kafka` (0.3.10 → [0.3.11-next.0](../../changelogs/@backstage/plugin-events-backend-module-kafka.md#0311-next0))
- `@backstage/plugin-events-backend-test-utils` (0.1.61 → [0.1.62-next.0](../../changelogs/@backstage/plugin-events-backend-test-utils.md#0162-next0))
- `@backstage/plugin-events-node` (0.5.0 → [0.5.1-next.0](../../changelogs/@backstage/plugin-events-node.md#051-next0))
- `@backstage/plugin-gateway-backend` (1.1.11 → [1.1.12-next.0](../../changelogs/@backstage/plugin-gateway-backend.md#1112-next0))
- `@backstage/plugin-home` (0.9.12 → [0.9.13-next.1](../../changelogs/@backstage/plugin-home.md#0913-next1))
- `@backstage/plugin-home-react` (0.1.44 → [0.1.45-next.1](../../changelogs/@backstage/plugin-home-react.md#0145-next1))
- `@backstage/plugin-kubernetes` (0.12.25 → [0.12.26-next.1](../../changelogs/@backstage/plugin-kubernetes.md#01226-next1))
- `@backstage/plugin-kubernetes-cluster` (0.0.43 → [0.0.44-next.1](../../changelogs/@backstage/plugin-kubernetes-cluster.md#0044-next1))
- `@backstage/plugin-kubernetes-node` (0.4.10 → [0.4.11-next.0](../../changelogs/@backstage/plugin-kubernetes-node.md#0411-next0))
- `@backstage/plugin-kubernetes-react` (0.6.2 → [0.6.3-next.1](../../changelogs/@backstage/plugin-kubernetes-react.md#063-next1))
- `@backstage/plugin-mcp-actions-backend` (0.2.4 → [0.2.5-next.0](../../changelogs/@backstage/plugin-mcp-actions-backend.md#025-next0))
- `@backstage/plugin-mui-to-bui` (0.2.13 → [0.2.14-next.0](../../changelogs/@backstage/plugin-mui-to-bui.md#0214-next0))
- `@backstage/plugin-notifications` (0.6.2 → [0.6.3-next.1](../../changelogs/@backstage/plugin-notifications.md#063-next1))
- `@backstage/plugin-notifications-backend` (0.6.11 → [0.6.12-next.0](../../changelogs/@backstage/plugin-notifications-backend.md#0612-next0))
- `@backstage/plugin-notifications-backend-module-email` (0.3.27 → [0.3.28-next.0](../../changelogs/@backstage/plugin-notifications-backend-module-email.md#0328-next0))
- `@backstage/plugin-notifications-backend-module-slack` (0.4.8 → [0.4.9-next.0](../../changelogs/@backstage/plugin-notifications-backend-module-slack.md#049-next0))
- `@backstage/plugin-notifications-node` (0.2.32 → [0.2.33-next.0](../../changelogs/@backstage/plugin-notifications-node.md#0233-next0))
- `@backstage/plugin-org` (0.8.1 → [0.8.2-next.1](../../changelogs/@backstage/plugin-org.md#082-next1))
- `@backstage/plugin-org-react` (0.1.56 → [0.1.57-next.1](../../changelogs/@backstage/plugin-org-react.md#0157-next1))
- `@backstage/plugin-permission-backend` (0.7.18 → [0.7.19-next.0](../../changelogs/@backstage/plugin-permission-backend.md#0719-next0))
- `@backstage/plugin-permission-backend-module-allow-all-policy` (0.2.25 → [0.2.26-next.0](../../changelogs/@backstage/plugin-permission-backend-module-allow-all-policy.md#0226-next0))
- `@backstage/plugin-permission-node` (0.11.6 → [0.11.7-next.0](../../changelogs/@backstage/plugin-permission-node.md#0117-next0))
- `@backstage/plugin-permission-react` (0.5.7 → [0.5.8-next.0](../../changelogs/@backstage/plugin-permission-react.md#058-next0))
- `@backstage/plugin-proxy-backend` (0.6.20 → [0.6.21-next.0](../../changelogs/@backstage/plugin-proxy-backend.md#0621-next0))
- `@backstage/plugin-proxy-node` (0.1.21 → [0.1.22-next.0](../../changelogs/@backstage/plugin-proxy-node.md#0122-next0))
- `@backstage/plugin-scaffolder` (1.41.0 → [1.41.1-next.1](../../changelogs/@backstage/plugin-scaffolder.md#1411-next1))
- `@backstage/plugin-scaffolder-backend-module-azure` (0.2.28 → [0.2.29-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-azure.md#0229-next1))
- `@backstage/plugin-scaffolder-backend-module-bitbucket-cloud` (0.3.13 → [0.3.14-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-cloud.md#0314-next1))
- `@backstage/plugin-scaffolder-backend-module-bitbucket-server` (0.2.28 → [0.2.29-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-server.md#0229-next1))
- `@backstage/plugin-scaffolder-backend-module-confluence-to-markdown` (0.3.28 → [0.3.29-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-confluence-to-markdown.md#0329-next1))
- `@backstage/plugin-scaffolder-backend-module-cookiecutter` (0.3.29 → [0.3.30-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-cookiecutter.md#0330-next1))
- `@backstage/plugin-scaffolder-backend-module-gcp` (0.3.0 → [0.3.1-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-gcp.md#031-next1))
- `@backstage/plugin-scaffolder-backend-module-gerrit` (0.2.27 → [0.2.28-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-gerrit.md#0228-next1))
- `@backstage/plugin-scaffolder-backend-module-gitea` (0.2.27 → [0.2.28-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitea.md#0228-next1))
- `@backstage/plugin-scaffolder-backend-module-github` (0.10.4 → [0.10.5-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-github.md#0105-next1))
- `@backstage/plugin-scaffolder-backend-module-notifications` (0.1.28 → [0.1.29-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-notifications.md#0129-next0))
- `@backstage/plugin-scaffolder-backend-module-rails` (0.5.27 → [0.5.28-next.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-rails.md#0528-next1))
- `@backstage/plugin-scaffolder-backend-module-sentry` (0.4.2 → [0.4.3-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-sentry.md#043-next0))
- `@backstage/plugin-scaffolder-backend-module-workspace-database` (0.1.2 → [0.1.3-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-workspace-database.md#013-next0))
- `@backstage/plugin-scaffolder-backend-module-yeoman` (0.4.28 → [0.4.29-next.0](../../changelogs/@backstage/plugin-scaffolder-backend-module-yeoman.md#0429-next0))
- `@backstage/plugin-scaffolder-node-test-utils` (0.3.17 → [0.3.18-next.0](../../changelogs/@backstage/plugin-scaffolder-node-test-utils.md#0318-next0))
- `@backstage/plugin-search` (1.8.0 → [1.8.1-next.1](../../changelogs/@backstage/plugin-search.md#181-next1))
- `@backstage/plugin-search-backend` (2.1.9 → [2.1.10-next.0](../../changelogs/@backstage/plugin-search-backend.md#2110-next0))
- `@backstage/plugin-search-backend-module-catalog` (0.3.21 → [0.3.22-next.0](../../changelogs/@backstage/plugin-search-backend-module-catalog.md#0322-next0))
- `@backstage/plugin-search-backend-module-elasticsearch` (2.0.2 → [2.0.3-next.0](../../changelogs/@backstage/plugin-search-backend-module-elasticsearch.md#203-next0))
- `@backstage/plugin-search-backend-module-explore` (0.3.20 → [0.3.21-next.0](../../changelogs/@backstage/plugin-search-backend-module-explore.md#0321-next0))
- `@backstage/plugin-search-backend-module-pg` (0.5.61 → [0.5.62-next.0](../../changelogs/@backstage/plugin-search-backend-module-pg.md#0562-next0))
- `@backstage/plugin-search-backend-module-stack-overflow-collator` (0.3.26 → [0.3.27-next.0](../../changelogs/@backstage/plugin-search-backend-module-stack-overflow-collator.md#0327-next0))
- `@backstage/plugin-search-backend-module-techdocs` (0.4.20 → [0.4.21-next.0](../../changelogs/@backstage/plugin-search-backend-module-techdocs.md#0421-next0))
- `@backstage/plugin-search-backend-node` (1.4.10 → [1.4.11-next.0](../../changelogs/@backstage/plugin-search-backend-node.md#1411-next0))
- `@backstage/plugin-search-react` (1.12.0 → [1.12.1-next.1](../../changelogs/@backstage/plugin-search-react.md#1121-next1))
- `@backstage/plugin-signals` (0.0.37 → [0.0.38-next.1](../../changelogs/@backstage/plugin-signals.md#0038-next1))
- `@backstage/plugin-signals-backend` (0.3.21 → [0.3.22-next.0](../../changelogs/@backstage/plugin-signals-backend.md#0322-next0))
- `@backstage/plugin-signals-node` (0.2.7 → [0.2.8-next.0](../../changelogs/@backstage/plugin-signals-node.md#028-next0))
- `@backstage/plugin-signals-react` (0.0.28 → [0.0.29-next.0](../../changelogs/@backstage/plugin-signals-react.md#0029-next0))
- `@backstage/plugin-techdocs` (1.20.0 → [1.20.1-next.1](../../changelogs/@backstage/plugin-techdocs.md#1201-next1))
- `@backstage/plugin-techdocs-addons-test-utils` (2.1.0 → [2.1.1-next.1](../../changelogs/@backstage/plugin-techdocs-addons-test-utils.md#211-next1))
- `@backstage/plugin-techdocs-backend` (2.4.3 → [2.4.4-next.1](../../changelogs/@backstage/plugin-techdocs-backend.md#244-next1))
- `@backstage/plugin-techdocs-backend-module-zensical` (0.1.2 → [0.1.3-next.0](../../changelogs/@backstage/plugin-techdocs-backend-module-zensical.md#013-next0))
- `@backstage/plugin-techdocs-module-addons-contrib` (1.2.0 → [1.2.1-next.1](../../changelogs/@backstage/plugin-techdocs-module-addons-contrib.md#121-next1))
- `@backstage/plugin-techdocs-node` (2.3.0 → [2.3.1-next.1](../../changelogs/@backstage/plugin-techdocs-node.md#231-next1))
- `@backstage/plugin-techdocs-react` (1.5.0 → [1.5.1-next.1](../../changelogs/@backstage/plugin-techdocs-react.md#151-next1))
- `@backstage/plugin-user-settings` (0.9.9 → [0.9.10-next.1](../../changelogs/@backstage/plugin-user-settings.md#0910-next1))
- `@backstage/plugin-user-settings-backend` (0.4.9 → [0.4.10-next.0](../../changelogs/@backstage/plugin-user-settings-backend.md#0410-next0))
- `@techdocs/cli` (1.15.0 → [1.15.1-next.1](../../changelogs/@techdocs/cli.md#1151-next1))
