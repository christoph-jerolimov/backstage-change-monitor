# Backstage Release 1.58.0 changelog

Changes between 1.57.4 and 1.58.0 — 5 added, 0 removed, 217 upgraded, 2 unchanged packages.

## Summary

- [Newly added packages](#newly-added-packages): 5 packages
- [Breaking changes](#breaking-changes): 17 packages
- [Major version bumps](#major-version-bumps): 2 packages
- [0.x minor version bumps](#0x-minor-version-bumps): 5 packages
- [0.0.x patch version bumps](#00x-patch-version-bumps): 5 packages
- [0.x patch version bumps](#0x-patch-version-bumps): 136 packages
- [Other minor version bumps](#other-minor-version-bumps): 8 packages
- [Other patch version bumps](#other-patch-version-bumps): 25 packages
- [Excluded dependency updates](#excluded-dependency-updates): 19 packages

## Table of contents

- [Newly added packages](#newly-added-packages)
  - [`@backstage/backend-openapi-test-utils` (new, 0.0.1)](#backstagebackend-openapi-test-utils-new-001)
  - [`@backstage/cli-module-ai` (new, 0.1.1)](#backstagecli-module-ai-new-011)
  - [`@backstage/cli-module-eslint` (new, 0.1.1)](#backstagecli-module-eslint-new-011)
  - [`@backstage/cli-module-oxlint` (new, 0.1.1)](#backstagecli-module-oxlint-new-011)
  - [`@backstage/cli-module-plugin-analyzer` (new, 0.1.0)](#backstagecli-module-plugin-analyzer-new-010)
- [Breaking changes](#breaking-changes)
  - [`@backstage/backend-defaults` (0.19.1 → 0.20.0)](#backstagebackend-defaults-0191--0200)
  - [`@backstage/backend-dynamic-feature-service` (0.8.9 → 0.9.0)](#backstagebackend-dynamic-feature-service-089--090)
  - [`@backstage/backend-openapi-utils` (0.7.4 → 0.8.0)](#backstagebackend-openapi-utils-074--080)
  - [`@backstage/cli` (0.36.8 → 0.37.0)](#backstagecli-0368--0370)
  - [`@backstage/cli-common` (0.3.3 → 0.4.0)](#backstagecli-common-033--040)
  - [`@backstage/cli-module-build` (0.1.10 → 0.2.0)](#backstagecli-module-build-0110--020)
  - [`@backstage/cli-node` (0.3.6 → 0.4.0)](#backstagecli-node-036--040)
  - [`@backstage/eslint-plugin` (0.3.4 → 0.4.0)](#backstageeslint-plugin-034--040)
  - [`@backstage/frontend-adapter-tanstack-router` (0.2.0 → 0.3.0)](#backstagefrontend-adapter-tanstack-router-020--030)
  - [`@backstage/plugin-auth-backend` (0.31.1 → 0.32.0)](#backstageplugin-auth-backend-0311--0320)
  - [`@backstage/plugin-auth-backend-module-aws-alb-provider` (0.4.22 → 0.5.0)](#backstageplugin-auth-backend-module-aws-alb-provider-0422--050)
  - [`@backstage/plugin-auth-node` (0.7.8 → 0.8.0)](#backstageplugin-auth-node-078--080)
  - [`@backstage/plugin-catalog` (2.1.0 → 2.2.0)](#backstageplugin-catalog-210--220)
  - [`@backstage/plugin-catalog-react` (4.0.0 → 4.1.0)](#backstageplugin-catalog-react-400--410)
  - [`@backstage/plugin-kubernetes-backend` (0.21.15 → 0.22.0)](#backstageplugin-kubernetes-backend-02115--0220)
  - [`@backstage/plugin-kubernetes-node` (0.4.10 → 0.4.11)](#backstageplugin-kubernetes-node-0410--0411)
  - [`@backstage/repo-tools` (0.19.3 → 0.20.0)](#backstagerepo-tools-0193--0200)
- [Major version bumps](#major-version-bumps)
  - [`@backstage/plugin-catalog-node` (3.0.0 → 4.0.0)](#backstageplugin-catalog-node-300--400)
  - [`@backstage/plugin-scaffolder-node` (1.0.1 → 2.0.0)](#backstageplugin-scaffolder-node-101--200)
- [0.x minor version bumps](#0x-minor-version-bumps)
  - [`@backstage/cli-module-lint` (0.1.7 → 0.2.0)](#backstagecli-module-lint-017--020)
  - [`@backstage/connections` (0.4.2 → 0.5.0)](#backstageconnections-042--050)
  - [`@backstage/plugin-catalog-graph` (0.6.10 → 0.7.0)](#backstageplugin-catalog-graph-0610--070)
  - [`@backstage/plugin-kubernetes-common` (0.9.15 → 0.10.0)](#backstageplugin-kubernetes-common-0915--0100)
  - [`@backstage/plugin-kubernetes-react` (0.6.2 → 0.7.0)](#backstageplugin-kubernetes-react-062--070)
- [0.0.x patch version bumps](#00x-patch-version-bumps)
  - [`@backstage/plugin-catalog-unprocessed-entities-common` (0.0.19 → 0.0.20)](#backstageplugin-catalog-unprocessed-entities-common-0019--0020)
  - [`@backstage/plugin-kubernetes-cluster` (0.0.43 → 0.0.44)](#backstageplugin-kubernetes-cluster-0043--0044)
  - [`@backstage/plugin-signals` (0.0.37 → 0.0.38)](#backstageplugin-signals-0037--0038)
  - [`@backstage/plugin-signals-react` (0.0.28 → 0.0.29)](#backstageplugin-signals-react-0028--0029)
  - [`@backstage/release-manifests` (0.0.16 → 0.0.17)](#backstagerelease-manifests-0016--0017)
- [0.x patch version bumps](#0x-patch-version-bumps)
  - [`@backstage/backend-dev-utils` (0.1.7 → 0.1.8)](#backstagebackend-dev-utils-017--018)
  - [`@backstage/cli-defaults` (0.1.8 → 0.1.9)](#backstagecli-defaults-018--019)
  - [`@backstage/cli-module-actions` (0.1.5 → 0.1.6)](#backstagecli-module-actions-015--016)
  - [`@backstage/cli-module-auth` (0.1.6 → 0.1.7)](#backstagecli-module-auth-016--017)
  - [`@backstage/cli-module-catalog` (0.2.1 → 0.2.2)](#backstagecli-module-catalog-021--022)
  - [`@backstage/cli-module-config` (0.1.9 → 0.1.10)](#backstagecli-module-config-019--0110)
  - [`@backstage/cli-module-github` (0.1.6 → 0.1.7)](#backstagecli-module-github-016--017)
  - [`@backstage/cli-module-info` (0.1.6 → 0.1.7)](#backstagecli-module-info-016--017)
  - [`@backstage/cli-module-maintenance` (0.1.7 → 0.1.8)](#backstagecli-module-maintenance-017--018)
  - [`@backstage/cli-module-migrate` (0.2.3 → 0.2.4)](#backstagecli-module-migrate-023--024)
  - [`@backstage/cli-module-new` (0.1.9 → 0.1.10)](#backstagecli-module-new-019--0110)
  - [`@backstage/cli-module-package-manager-yarn` (0.1.5 → 0.1.6)](#backstagecli-module-package-manager-yarn-015--016)
  - [`@backstage/cli-module-scaffolder` (0.2.1 → 0.2.2)](#backstagecli-module-scaffolder-021--022)
  - [`@backstage/cli-module-search` (0.2.1 → 0.2.2)](#backstagecli-module-search-021--022)
  - [`@backstage/cli-module-test-jest` (0.1.8 → 0.1.9)](#backstagecli-module-test-jest-018--019)
  - [`@backstage/cli-module-translations` (0.1.6 → 0.1.7)](#backstagecli-module-translations-016--017)
  - [`@backstage/core-components` (0.18.16 → 0.18.17)](#backstagecore-components-01816--01817)
  - [`@backstage/create-app` (0.9.4 → 0.9.5)](#backstagecreate-app-094--095)
  - [`@backstage/e2e-test-utils` (0.1.2 → 0.1.3)](#backstagee2e-test-utils-012--013)
  - [`@backstage/filter-predicates` (0.2.1 → 0.2.2)](#backstagefilter-predicates-021--022)
  - [`@backstage/frontend-dynamic-feature-loader` (0.1.18 → 0.1.19)](#backstagefrontend-dynamic-feature-loader-0118--0119)
  - [`@backstage/integration-aws-node` (0.2.4 → 0.2.5)](#backstageintegration-aws-node-024--025)
  - [`@backstage/module-federation-common` (0.1.7 → 0.1.8)](#backstagemodule-federation-common-017--018)
  - [`@backstage/plugin-api-docs` (0.14.9 → 0.14.10)](#backstageplugin-api-docs-0149--01410)
  - [`@backstage/plugin-app` (0.6.1 → 0.6.2)](#backstageplugin-app-061--062)
  - [`@backstage/plugin-app-backend` (0.5.20 → 0.5.21)](#backstageplugin-app-backend-0520--0521)
  - [`@backstage/plugin-app-module-user-settings` (0.1.4 → 0.1.5)](#backstageplugin-app-module-user-settings-014--015)
  - [`@backstage/plugin-app-node` (0.1.51 → 0.1.52)](#backstageplugin-app-node-0151--0152)
  - [`@backstage/plugin-auth-backend-module-atlassian-provider` (0.5.1 → 0.5.2)](#backstageplugin-auth-backend-module-atlassian-provider-051--052)
  - [`@backstage/plugin-auth-backend-module-auth0-provider` (0.4.8 → 0.4.9)](#backstageplugin-auth-backend-module-auth0-provider-048--049)
  - [`@backstage/plugin-auth-backend-module-azure-easyauth-provider` (0.2.26 → 0.2.27)](#backstageplugin-auth-backend-module-azure-easyauth-provider-0226--0227)
  - [`@backstage/plugin-auth-backend-module-bitbucket-provider` (0.3.21 → 0.3.22)](#backstageplugin-auth-backend-module-bitbucket-provider-0321--0322)
  - [`@backstage/plugin-auth-backend-module-bitbucket-server-provider` (0.2.21 → 0.2.22)](#backstageplugin-auth-backend-module-bitbucket-server-provider-0221--0222)
  - [`@backstage/plugin-auth-backend-module-cloudflare-access-provider` (0.5.3 → 0.5.4)](#backstageplugin-auth-backend-module-cloudflare-access-provider-053--054)
  - [`@backstage/plugin-auth-backend-module-gcp-iap-provider` (0.4.21 → 0.4.22)](#backstageplugin-auth-backend-module-gcp-iap-provider-0421--0422)
  - [`@backstage/plugin-auth-backend-module-github-provider` (0.5.9 → 0.5.10)](#backstageplugin-auth-backend-module-github-provider-059--0510)
  - [`@backstage/plugin-auth-backend-module-gitlab-provider` (0.4.9 → 0.4.10)](#backstageplugin-auth-backend-module-gitlab-provider-049--0410)
  - [`@backstage/plugin-auth-backend-module-google-provider` (0.3.21 → 0.3.22)](#backstageplugin-auth-backend-module-google-provider-0321--0322)
  - [`@backstage/plugin-auth-backend-module-guest-provider` (0.2.25 → 0.2.26)](#backstageplugin-auth-backend-module-guest-provider-0225--0226)
  - [`@backstage/plugin-auth-backend-module-microsoft-provider` (0.3.21 → 0.3.22)](#backstageplugin-auth-backend-module-microsoft-provider-0321--0322)
  - [`@backstage/plugin-auth-backend-module-oauth2-provider` (0.4.21 → 0.4.22)](#backstageplugin-auth-backend-module-oauth2-provider-0421--0422)
  - [`@backstage/plugin-auth-backend-module-oauth2-proxy-provider` (0.3.5 → 0.3.6)](#backstageplugin-auth-backend-module-oauth2-proxy-provider-035--036)
  - [`@backstage/plugin-auth-backend-module-oidc-provider` (0.4.23 → 0.4.24)](#backstageplugin-auth-backend-module-oidc-provider-0423--0424)
  - [`@backstage/plugin-auth-backend-module-okta-provider` (0.2.21 → 0.2.22)](#backstageplugin-auth-backend-module-okta-provider-0221--0222)
  - [`@backstage/plugin-auth-backend-module-onelogin-provider` (0.3.21 → 0.3.22)](#backstageplugin-auth-backend-module-onelogin-provider-0321--0322)
  - [`@backstage/plugin-auth-backend-module-openshift-provider` (0.1.13 → 0.1.14)](#backstageplugin-auth-backend-module-openshift-provider-0113--0114)
  - [`@backstage/plugin-auth-backend-module-pinniped-provider` (0.3.20 → 0.3.21)](#backstageplugin-auth-backend-module-pinniped-provider-0320--0321)
  - [`@backstage/plugin-auth-backend-module-vmware-cloud-provider` (0.5.20 → 0.5.21)](#backstageplugin-auth-backend-module-vmware-cloud-provider-0520--0521)
  - [`@backstage/plugin-auth-react` (0.1.33 → 0.1.34)](#backstageplugin-auth-react-0133--0134)
  - [`@backstage/plugin-bitbucket-cloud-common` (0.3.15 → 0.3.16)](#backstageplugin-bitbucket-cloud-common-0315--0316)
  - [`@backstage/plugin-catalog-backend-module-ai-model` (0.1.6 → 0.1.7)](#backstageplugin-catalog-backend-module-ai-model-016--017)
  - [`@backstage/plugin-catalog-backend-module-aws` (0.4.30 → 0.4.31)](#backstageplugin-catalog-backend-module-aws-0430--0431)
  - [`@backstage/plugin-catalog-backend-module-azure` (0.3.25 → 0.3.26)](#backstageplugin-catalog-backend-module-azure-0325--0326)
  - [`@backstage/plugin-catalog-backend-module-backstage-openapi` (0.5.20 → 0.5.21)](#backstageplugin-catalog-backend-module-backstage-openapi-0520--0521)
  - [`@backstage/plugin-catalog-backend-module-bitbucket-cloud` (0.5.17 → 0.5.18)](#backstageplugin-catalog-backend-module-bitbucket-cloud-0517--0518)
  - [`@backstage/plugin-catalog-backend-module-bitbucket-server` (0.5.17 → 0.5.18)](#backstageplugin-catalog-backend-module-bitbucket-server-0517--0518)
  - [`@backstage/plugin-catalog-backend-module-gcp` (0.3.25 → 0.3.26)](#backstageplugin-catalog-backend-module-gcp-0325--0326)
  - [`@backstage/plugin-catalog-backend-module-gerrit` (0.3.20 → 0.3.21)](#backstageplugin-catalog-backend-module-gerrit-0320--0321)
  - [`@backstage/plugin-catalog-backend-module-gitea` (0.1.18 → 0.1.19)](#backstageplugin-catalog-backend-module-gitea-0118--0119)
  - [`@backstage/plugin-catalog-backend-module-github` (0.14.3 → 0.14.4)](#backstageplugin-catalog-backend-module-github-0143--0144)
  - [`@backstage/plugin-catalog-backend-module-github-org` (0.3.28 → 0.3.29)](#backstageplugin-catalog-backend-module-github-org-0328--0329)
  - [`@backstage/plugin-catalog-backend-module-gitlab` (0.8.11 → 0.8.12)](#backstageplugin-catalog-backend-module-gitlab-0811--0812)
  - [`@backstage/plugin-catalog-backend-module-gitlab-org` (0.2.27 → 0.2.28)](#backstageplugin-catalog-backend-module-gitlab-org-0227--0228)
  - [`@backstage/plugin-catalog-backend-module-incremental-ingestion` (0.9.1 → 0.9.2)](#backstageplugin-catalog-backend-module-incremental-ingestion-091--092)
  - [`@backstage/plugin-catalog-backend-module-ldap` (0.13.0 → 0.13.1)](#backstageplugin-catalog-backend-module-ldap-0130--0131)
  - [`@backstage/plugin-catalog-backend-module-logs` (0.1.28 → 0.1.29)](#backstageplugin-catalog-backend-module-logs-0128--0129)
  - [`@backstage/plugin-catalog-backend-module-msgraph` (0.10.8 → 0.10.9)](#backstageplugin-catalog-backend-module-msgraph-0108--0109)
  - [`@backstage/plugin-catalog-backend-module-msgraph-incremental` (0.1.6 → 0.1.7)](#backstageplugin-catalog-backend-module-msgraph-incremental-016--017)
  - [`@backstage/plugin-catalog-backend-module-openapi` (0.2.28 → 0.2.29)](#backstageplugin-catalog-backend-module-openapi-0228--0229)
  - [`@backstage/plugin-catalog-backend-module-puppetdb` (0.2.28 → 0.2.29)](#backstageplugin-catalog-backend-module-puppetdb-0228--0229)
  - [`@backstage/plugin-catalog-backend-module-scaffolder-entity-model` (0.2.26 → 0.2.27)](#backstageplugin-catalog-backend-module-scaffolder-entity-model-0226--0227)
  - [`@backstage/plugin-catalog-backend-module-unprocessed` (0.6.18 → 0.6.19)](#backstageplugin-catalog-backend-module-unprocessed-0618--0619)
  - [`@backstage/plugin-catalog-import` (0.13.20 → 0.13.21)](#backstageplugin-catalog-import-01320--01321)
  - [`@backstage/plugin-catalog-unprocessed-entities` (0.2.37 → 0.2.38)](#backstageplugin-catalog-unprocessed-entities-0237--0238)
  - [`@backstage/plugin-config-schema` (0.1.86 → 0.1.87)](#backstageplugin-config-schema-0186--0187)
  - [`@backstage/plugin-devtools` (0.1.45 → 0.1.46)](#backstageplugin-devtools-0145--0146)
  - [`@backstage/plugin-devtools-backend` (0.5.23 → 0.5.24)](#backstageplugin-devtools-backend-0523--0524)
  - [`@backstage/plugin-devtools-common` (0.1.28 → 0.1.29)](#backstageplugin-devtools-common-0128--0129)
  - [`@backstage/plugin-events-backend` (0.6.8 → 0.6.9)](#backstageplugin-events-backend-068--069)
  - [`@backstage/plugin-events-backend-module-aws-sqs` (0.4.28 → 0.4.29)](#backstageplugin-events-backend-module-aws-sqs-0428--0429)
  - [`@backstage/plugin-events-backend-module-azure` (0.3.0 → 0.3.1)](#backstageplugin-events-backend-module-azure-030--031)
  - [`@backstage/plugin-events-backend-module-bitbucket-cloud` (0.2.37 → 0.2.38)](#backstageplugin-events-backend-module-bitbucket-cloud-0237--0238)
  - [`@backstage/plugin-events-backend-module-bitbucket-server` (0.1.18 → 0.1.19)](#backstageplugin-events-backend-module-bitbucket-server-0118--0119)
  - [`@backstage/plugin-events-backend-module-gerrit` (0.2.37 → 0.2.38)](#backstageplugin-events-backend-module-gerrit-0237--0238)
  - [`@backstage/plugin-events-backend-module-github` (0.5.0 → 0.5.1)](#backstageplugin-events-backend-module-github-050--051)
  - [`@backstage/plugin-events-backend-module-gitlab` (0.4.0 → 0.4.1)](#backstageplugin-events-backend-module-gitlab-040--041)
  - [`@backstage/plugin-events-backend-module-google-pubsub` (0.2.9 → 0.2.10)](#backstageplugin-events-backend-module-google-pubsub-029--0210)
  - [`@backstage/plugin-events-backend-module-kafka` (0.3.10 → 0.3.11)](#backstageplugin-events-backend-module-kafka-0310--0311)
  - [`@backstage/plugin-events-backend-test-utils` (0.1.61 → 0.1.62)](#backstageplugin-events-backend-test-utils-0161--0162)
  - [`@backstage/plugin-events-node` (0.5.0 → 0.5.1)](#backstageplugin-events-node-050--051)
  - [`@backstage/plugin-home` (0.9.12 → 0.9.13)](#backstageplugin-home-0912--0913)
  - [`@backstage/plugin-home-react` (0.1.44 → 0.1.45)](#backstageplugin-home-react-0144--0145)
  - [`@backstage/plugin-kubernetes` (0.12.25 → 0.12.26)](#backstageplugin-kubernetes-01225--01226)
  - [`@backstage/plugin-mcp-actions-backend` (0.2.4 → 0.2.5)](#backstageplugin-mcp-actions-backend-024--025)
  - [`@backstage/plugin-notifications-backend` (0.6.11 → 0.6.12)](#backstageplugin-notifications-backend-0611--0612)
  - [`@backstage/plugin-notifications-backend-module-email` (0.3.27 → 0.3.28)](#backstageplugin-notifications-backend-module-email-0327--0328)
  - [`@backstage/plugin-notifications-backend-module-slack` (0.4.8 → 0.4.9)](#backstageplugin-notifications-backend-module-slack-048--049)
  - [`@backstage/plugin-notifications-common` (0.2.6 → 0.2.7)](#backstageplugin-notifications-common-026--027)
  - [`@backstage/plugin-notifications-node` (0.2.32 → 0.2.33)](#backstageplugin-notifications-node-0232--0233)
  - [`@backstage/plugin-org` (0.8.1 → 0.8.2)](#backstageplugin-org-081--082)
  - [`@backstage/plugin-permission-backend` (0.7.18 → 0.7.19)](#backstageplugin-permission-backend-0718--0719)
  - [`@backstage/plugin-permission-backend-module-allow-all-policy` (0.2.25 → 0.2.26)](#backstageplugin-permission-backend-module-allow-all-policy-0225--0226)
  - [`@backstage/plugin-permission-common` (0.9.13 → 0.9.14)](#backstageplugin-permission-common-0913--0914)
  - [`@backstage/plugin-permission-node` (0.11.6 → 0.11.7)](#backstageplugin-permission-node-0116--0117)
  - [`@backstage/plugin-permission-react` (0.5.7 → 0.5.8)](#backstageplugin-permission-react-057--058)
  - [`@backstage/plugin-proxy-backend` (0.6.20 → 0.6.21)](#backstageplugin-proxy-backend-0620--0621)
  - [`@backstage/plugin-proxy-node` (0.1.21 → 0.1.22)](#backstageplugin-proxy-node-0121--0122)
  - [`@backstage/plugin-scaffolder-backend-module-azure` (0.2.28 → 0.2.29)](#backstageplugin-scaffolder-backend-module-azure-0228--0229)
  - [`@backstage/plugin-scaffolder-backend-module-bitbucket-cloud` (0.3.13 → 0.3.14)](#backstageplugin-scaffolder-backend-module-bitbucket-cloud-0313--0314)
  - [`@backstage/plugin-scaffolder-backend-module-bitbucket-server` (0.2.28 → 0.2.29)](#backstageplugin-scaffolder-backend-module-bitbucket-server-0228--0229)
  - [`@backstage/plugin-scaffolder-backend-module-confluence-to-markdown` (0.3.28 → 0.3.29)](#backstageplugin-scaffolder-backend-module-confluence-to-markdown-0328--0329)
  - [`@backstage/plugin-scaffolder-backend-module-cookiecutter` (0.3.29 → 0.3.30)](#backstageplugin-scaffolder-backend-module-cookiecutter-0329--0330)
  - [`@backstage/plugin-scaffolder-backend-module-gcp` (0.3.0 → 0.3.1)](#backstageplugin-scaffolder-backend-module-gcp-030--031)
  - [`@backstage/plugin-scaffolder-backend-module-gerrit` (0.2.27 → 0.2.28)](#backstageplugin-scaffolder-backend-module-gerrit-0227--0228)
  - [`@backstage/plugin-scaffolder-backend-module-gitea` (0.2.27 → 0.2.28)](#backstageplugin-scaffolder-backend-module-gitea-0227--0228)
  - [`@backstage/plugin-scaffolder-backend-module-github` (0.10.4 → 0.10.5)](#backstageplugin-scaffolder-backend-module-github-0104--0105)
  - [`@backstage/plugin-scaffolder-backend-module-gitlab` (0.12.4 → 0.12.5)](#backstageplugin-scaffolder-backend-module-gitlab-0124--0125)
  - [`@backstage/plugin-scaffolder-backend-module-notifications` (0.1.28 → 0.1.29)](#backstageplugin-scaffolder-backend-module-notifications-0128--0129)
  - [`@backstage/plugin-scaffolder-backend-module-rails` (0.5.27 → 0.5.28)](#backstageplugin-scaffolder-backend-module-rails-0527--0528)
  - [`@backstage/plugin-scaffolder-backend-module-sentry` (0.4.2 → 0.4.3)](#backstageplugin-scaffolder-backend-module-sentry-042--043)
  - [`@backstage/plugin-scaffolder-backend-module-workspace-database` (0.1.2 → 0.1.3)](#backstageplugin-scaffolder-backend-module-workspace-database-012--013)
  - [`@backstage/plugin-scaffolder-backend-module-yeoman` (0.4.28 → 0.4.29)](#backstageplugin-scaffolder-backend-module-yeoman-0428--0429)
  - [`@backstage/plugin-scaffolder-node-test-utils` (0.3.17 → 0.3.18)](#backstageplugin-scaffolder-node-test-utils-0317--0318)
  - [`@backstage/plugin-search-backend-module-catalog` (0.3.21 → 0.3.22)](#backstageplugin-search-backend-module-catalog-0321--0322)
  - [`@backstage/plugin-search-backend-module-explore` (0.3.20 → 0.3.21)](#backstageplugin-search-backend-module-explore-0320--0321)
  - [`@backstage/plugin-search-backend-module-pg` (0.5.61 → 0.5.62)](#backstageplugin-search-backend-module-pg-0561--0562)
  - [`@backstage/plugin-search-backend-module-stack-overflow-collator` (0.3.26 → 0.3.27)](#backstageplugin-search-backend-module-stack-overflow-collator-0326--0327)
  - [`@backstage/plugin-search-backend-module-techdocs` (0.4.20 → 0.4.21)](#backstageplugin-search-backend-module-techdocs-0420--0421)
  - [`@backstage/plugin-signals-backend` (0.3.21 → 0.3.22)](#backstageplugin-signals-backend-0321--0322)
  - [`@backstage/plugin-signals-node` (0.2.7 → 0.2.8)](#backstageplugin-signals-node-027--028)
  - [`@backstage/plugin-techdocs-backend-module-zensical` (0.1.2 → 0.1.3)](#backstageplugin-techdocs-backend-module-zensical-012--013)
  - [`@backstage/plugin-techdocs-common` (0.1.3 → 0.1.4)](#backstageplugin-techdocs-common-013--014)
  - [`@backstage/plugin-user-settings-backend` (0.4.9 → 0.4.10)](#backstageplugin-user-settings-backend-049--0410)
  - [`@backstage/plugin-user-settings-common` (0.1.0 → 0.1.1)](#backstageplugin-user-settings-common-010--011)
  - [`@backstage/theme` (0.7.4 → 0.7.5)](#backstagetheme-074--075)
  - [`@backstage/ui` (0.20.0 → 0.20.1)](#backstageui-0200--0201)
- [Other minor version bumps](#other-minor-version-bumps)
  - [`@backstage/backend-test-utils` (1.12.0 → 1.13.0)](#backstagebackend-test-utils-1120--1130)
  - [`@backstage/frontend-plugin-api` (1.0.0 → 1.1.0)](#backstagefrontend-plugin-api-100--110)
  - [`@backstage/integration` (2.3.0 → 2.4.0)](#backstageintegration-230--240)
  - [`@backstage/plugin-catalog-backend` (4.0.6 → 4.1.0)](#backstageplugin-catalog-backend-406--410)
  - [`@backstage/plugin-scaffolder-react` (3.0.0 → 3.1.0)](#backstageplugin-scaffolder-react-300--310)
  - [`@backstage/plugin-search-react` (1.12.0 → 1.13.0)](#backstageplugin-search-react-1120--1130)
  - [`@backstage/plugin-techdocs-backend` (2.4.3 → 2.5.0)](#backstageplugin-techdocs-backend-243--250)
  - [`@backstage/plugin-techdocs-node` (2.3.0 → 2.4.0)](#backstageplugin-techdocs-node-230--240)
- [Other patch version bumps](#other-patch-version-bumps)
  - [`@backstage/backend-app-api` (1.9.0 → 1.9.1)](#backstagebackend-app-api-190--191)
  - [`@backstage/backend-plugin-api` (1.12.0 → 1.12.1)](#backstagebackend-plugin-api-1120--1121)
  - [`@backstage/catalog-client` (1.16.4 → 1.16.5)](#backstagecatalog-client-1164--1165)
  - [`@backstage/catalog-model` (1.10.3 → 1.10.4)](#backstagecatalog-model-1103--1104)
  - [`@backstage/config` (1.3.11 → 1.3.12)](#backstageconfig-1311--1312)
  - [`@backstage/config-loader` (1.11.5 → 1.11.6)](#backstageconfig-loader-1115--1116)
  - [`@backstage/core-app-api` (1.20.8 → 1.20.9)](#backstagecore-app-api-1208--1209)
  - [`@backstage/errors` (1.4.0 → 1.4.1)](#backstageerrors-140--141)
  - [`@backstage/frontend-app-api` (1.0.1 → 1.0.2)](#backstagefrontend-app-api-101--102)
  - [`@backstage/frontend-test-utils` (1.0.0 → 1.0.1)](#backstagefrontend-test-utils-100--101)
  - [`@backstage/integration-react` (1.3.0 → 1.3.1)](#backstageintegration-react-130--131)
  - [`@backstage/plugin-catalog-common` (1.2.2 → 1.2.3)](#backstageplugin-catalog-common-122--123)
  - [`@backstage/plugin-gateway-backend` (1.1.11 → 1.1.12)](#backstageplugin-gateway-backend-1111--1112)
  - [`@backstage/plugin-scaffolder` (1.41.0 → 1.41.1)](#backstageplugin-scaffolder-1410--1411)
  - [`@backstage/plugin-scaffolder-backend` (4.3.1 → 4.3.2)](#backstageplugin-scaffolder-backend-431--432)
  - [`@backstage/plugin-scaffolder-common` (2.4.0 → 2.4.1)](#backstageplugin-scaffolder-common-240--241)
  - [`@backstage/plugin-search` (1.8.0 → 1.8.1)](#backstageplugin-search-180--181)
  - [`@backstage/plugin-search-backend` (2.1.9 → 2.1.10)](#backstageplugin-search-backend-219--2110)
  - [`@backstage/plugin-search-backend-module-elasticsearch` (2.0.2 → 2.0.3)](#backstageplugin-search-backend-module-elasticsearch-202--203)
  - [`@backstage/plugin-search-backend-node` (1.4.10 → 1.4.11)](#backstageplugin-search-backend-node-1410--1411)
  - [`@backstage/plugin-search-common` (1.2.27 → 1.2.28)](#backstageplugin-search-common-1227--1228)
  - [`@backstage/plugin-techdocs` (1.20.0 → 1.20.1)](#backstageplugin-techdocs-1200--1201)
  - [`@backstage/test-utils` (1.8.0 → 1.8.1)](#backstagetest-utils-180--181)
  - [`@backstage/types` (1.2.2 → 1.2.3)](#backstagetypes-122--123)
  - [`@techdocs/cli` (1.15.0 → 1.15.1)](#techdocscli-1150--1151)
- [Excluded dependency updates](#excluded-dependency-updates)

## Newly added packages

### `@backstage/backend-openapi-test-utils` (new, [0.0.1](../../changelogs/@backstage/backend-openapi-test-utils.md#001))

#### 0.0.1

##### Patch Changes

- [`2f5ae92`](https://github.com/backstage/backstage/commit/2f5ae92): Added a new package that provides `wrapServer`, which validates the requests and responses of your backend router tests against its OpenAPI spec. It was previously available as `@backstage/backend-openapi-utils/testUtils`, and is now a separate package so that its test-only dependencies are not installed in production.

### `@backstage/cli-module-ai` (new, [0.1.1](../../changelogs/@backstage/cli-module-ai.md#011))

#### 0.1.1

##### Patch Changes

- [`e767196`](https://github.com/backstage/backstage/commit/e767196): Added a new CLI module, `@backstage/cli-module-ai`, that installs AI skills from your Backstage catalog into your coding agents. It is not part of the default CLI modules, so add it to your root `package.json` to use it.

  - `backstage-cli ai resolve` shows which `AiResource` skills apply to the component you are working on, and why each was or was not selected.
  - `backstage-cli ai skills sync` installs the applicable skills into agents such as Claude Code, Codex, and Cursor, using skills.sh. It requires Node.js 22.20 or later, and turns skills.sh telemetry off unless you set `DISABLE_TELEMETRY`. Skills are copied into the skills directory of each agent, and a failed installation makes the command exit with an error. It trusts `skills-lock.json` and installs only into the agents whose skills directory does not have a skill that the lock file records from the same source. Skills that are not yet installed are fetched first, to check that each source is a single skill with a name and description in its `SKILL.md`, and are installed from the commit that was checked. In a project, it refuses to install through a symlinked skills directory or `skills-lock.json`.
  - `backstage-cli ai skills status` shows which of those skills are installed, and `--check` fails when any of them is not installed for every target agent.
  - `backstage-cli ai hooks install` adds a session start hook for Claude Code or Codex that keeps your skills in sync without interrupting your session.
  - Source locations on GitHub Enterprise and GitLab hosts are told apart using `GH_HOST` and the `integrations` in your `app-config.yaml`.
  - A skill can point at a directory on your machine with a `file:` source location, to develop and test it before publishing. These are only used with `--allow-file-sources`.

### `@backstage/cli-module-eslint` (new, [0.1.1](../../changelogs/@backstage/cli-module-eslint.md#011))

#### 0.1.1

##### Patch Changes

- [`cf5ab8e`](https://github.com/backstage/backstage/commit/cf5ab8e): Split the ESLint implementation of the lint commands out of `@backstage/cli-module-lint` and into a new `@backstage/cli-module-eslint` package, which registers the `package lint` and `repo lint` commands. `@backstage/cli-module-lint` now registers the shared `repo run lint` target instead, so that the modules providing `package lint` implementations no longer need to keep their own copies of the target definition in sync. No action is needed if you rely on `@backstage/cli-defaults`, which now wires the ESLint module; if you install CLI modules individually, depend on `@backstage/cli-module-eslint` for the lint commands alongside `@backstage/cli-module-lint` for the run target.
- [`3b1a6ec`](https://github.com/backstage/backstage/commit/3b1a6ec): Fixed `repo lint` failing with strict `node_modules` layouts such as pnpm's isolated linker. The lint workers now receive the `eslint` and `globby` module paths resolved from `@backstage/cli-module-eslint` itself, instead of resolving them from the current working directory inside the worker.

  Fixed `package lint` and `repo lint` failing to load the default formatter with strict `node_modules` layouts. The default formatter, including when it is selected with the `friendly` shorthand, is now resolved from `@backstage/cli-module-eslint`, while custom formatter names and paths are left unchanged.

- [`6f5b4ca`](https://github.com/backstage/backstage/commit/6f5b4ca): Replaced the direct dependency on `fs-extra` with built-in Node.js file system APIs.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/cli-module-oxlint` (new, [0.1.1](../../changelogs/@backstage/cli-module-oxlint.md#011))

#### 0.1.1

##### Patch Changes

- [`27c6086`](https://github.com/backstage/backstage/commit/27c6086): Added `@backstage/cli-module-oxlint` as an opt-in alternative to ESLint for the Backstage CLI's `package lint` command. Installing the module toggles `package lint` per package: packages with an Oxlint configuration lint with Oxlint, and packages without one keep using the bundled ESLint lint. The module includes native Oxlint configuration for Backstage package roles and Backstage-specific import checks, without changing the ESLint plugin or translating ESLint configuration.

  The default `backstage` preset mirrors the ESLint factory shipped with the Backstage CLI, so a package switching lint engines keeps the same enforcement; the known differences are listed in the package README. Every preset lints type-aware and reports TypeScript diagnostics through `oxlint-tsgolint`. The factory deliberately does not enable a test framework such as Jest or Vitest; consumers add the runner's plugin and rules with an override. The Backstage import checks are consumed directly from `@backstage/eslint-plugin` as an Oxlint JavaScript plugin, so ESLint itself is never loaded; the JavaScript plugin host is in alpha. The optional `strict` preset goes beyond the ESLint factory: it enables nearly every Oxlint rule that the Backstage monorepo already follows or that solves real bugs, adds `jsdoc` tag-hygiene checks that keep TSDoc and API reports well-formed, and restricts React and Winston default or namespace imports and non-locale case conversion. Generated TypeScript files under `src/**/generated/` must have a blank line after imports; plain lint reports the lint error and `--fix` also removes their unused imports. The factory loads `eslint-plugin-notice` as the `notice` plugin so packages can opt into a copyright header check with `notice/notice`; the rule is off by default. Reports stream straight from Oxlint in its default format; use `repo run lint` to lint every package in its own process.

  Requires Node.js ^24.15 or ^26.13. See the package README for configuration and adoption guidance.

- [`23be6d3`](https://github.com/backstage/backstage/commit/23be6d3): CLI modules can register a `backstage-cli repo run` target directly, separately from any command, which makes it possible to share one target between several implementations of the same command. The `lint` target is registered once by `@backstage/cli-module-lint` this way, instead of being duplicated in every module that provides a `package lint` command, so its definition no longer needs to be kept in sync by hand. The command graph also treats re-registration of a command by the same module as a no-op rather than an error, which makes module aliasing and duplicated module copies from dependency resolution safe.

### `@backstage/cli-module-plugin-analyzer` (new, [0.1.0](../../changelogs/@backstage/cli-module-plugin-analyzer.md#010))

#### 0.1.0

##### Minor Changes

- [`7c64d87`](https://github.com/backstage/backstage/commit/7c64d87): Added an opt-in CLI module to measure the eager size of frontend feature entry points and check a repository-wide compressed byte budget with per-package overrides in CI. Over-budget entries show the feature's own size and its largest dependencies, with a representative import path for each traceable dependency. Use `--output json` for a machine-readable report.

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

## Breaking changes

### `@backstage/backend-defaults` (0.19.1 → [0.20.0](../../changelogs/@backstage/backend-defaults.md#0200))

#### 0.20.0

##### Minor Changes

- [`f2ceaeb`](https://github.com/backstage/backstage/commit/f2ceaeb): The default backend logger no longer depends on Winston. Added `DefaultRootLoggerService` and `DefaultRootAuditorService`, which continue to accept Winston 3 formats and transports. The existing Winston-named classes are deprecated aliases for the new implementations, and their option types remain available for existing custom implementations.

  **BREAKING**: Printf-style interpolation using the logger's second argument is no longer supported, including when a custom `format.splat()` is supplied. The separate auditor's default formatter also no longer performs this interpolation. Interpolate values into the message before logging, and pass structured metadata separately.

  **BREAKING**: The `handleExceptions` and `handleRejections` flags on custom Winston transports no longer install process handlers. Backstage still logs these errors through its root logger. Attach transports there to receive those logs; configure any separate crash reporting, flushing, and process exit behavior explicitly.

##### Patch Changes

- [`29cc4de`](https://github.com/backstage/backstage/commit/29cc4de): Azure Blob Storage URLs are now matched against integrations by exact account host, so an integration no longer claims URLs of a storage account whose name merely ends with the configured account name.
- [`9c800c1`](https://github.com/backstage/backstage/commit/9c800c1): The auth key store and the scheduler now find their database migrations when dependencies are not hoisted, so a backend installed with pnpm without hoisting or with its global virtual store starts again.
- [`fc36815`](https://github.com/backstage/backstage/commit/fc36815): Upgrade requests to paths without a registered WebSocket route reach the regular HTTP routes again, as they did before Backstage 1.57. Upgrade handlers in Express routes, such as the Kubernetes proxy, work again when a plugin such as signals registers a WebSocket route.
- [`a4782e5`](https://github.com/backstage/backstage/commit/a4782e5): The optional `better-sqlite3` peer dependency now accepts version 13 as well. That line ships prebuilt binaries for each platform and no longer uses `prebuild-install`, so the SQLite database support installs without downloading or building anything.
- [`e540019`](https://github.com/backstage/backstage/commit/e540019): Plugin-to-plugin tokens now include an `iss` (issuer) claim set to the external base URL of the issuing plugin. Backends on older versions ignore the claim.
- [`411a942`](https://github.com/backstage/backstage/commit/411a942): Added an experimental `auth.experimentalUserIdentityProofIssuer` configuration option to the auth backend. When enabled, the limited user tokens that backends send along with on-behalf-of requests include an `iss` (issuer) claim set to the external base URL of the auth backend. Only enable the option once every backend in your deployment has been upgraded to a version of `@backstage/backend-defaults` that supports it, otherwise on-behalf-of requests from backends running older versions will fail.

  User tokens issued by the auth backend also include a `uipc` claim, which lists the claims that make up the limited user token. Backends use it to create limited user tokens for on-behalf-of requests, and fall back to the previous set of claims for user tokens from older auth backends.

- [`84bf4e5`](https://github.com/backstage/backstage/commit/84bf4e5): The Gerrit and Bitbucket Cloud URL readers now derive the base of their request URLs from the parsed URL rather than from the raw URL string.
- [`1f44c7e`](https://github.com/backstage/backstage/commit/1f44c7e): The GitHub and Bitbucket URL readers now reject URLs whose repository, owner, or reference parts contain path traversal or URL query and fragment delimiter sequences, including in their default branch and commit lookups.
- [`1f6a2df`](https://github.com/backstage/backstage/commit/1f6a2df): The S3 and CodeCommit URL readers now use the built-in `AbortController`, removing the direct dependency on `@aws-sdk/abort-controller`.
- [`e79d2b0`](https://github.com/backstage/backstage/commit/e79d2b0): Updated the `@octokit/rest` dependency to `^20.1.2`.
- [`d5c26bd`](https://github.com/backstage/backstage/commit/d5c26bd): The `jwks` external access method now supports an optional `claims` config option, letting you restrict which callers are accepted based on the claims in their JWT using a filter predicate expression. Claims are matched strictly: string comparisons are case-sensitive, and a number only matches a number.
- [`8278df9`](https://github.com/backstage/backstage/commit/8278df9): The `issueToken` method of `PluginTokenHandler` now accepts optional `additionalClaims` to include in the issued plugin token. A decorator installed through `pluginTokenHandlerDecoratorServiceRef` can use this to add custom claims to every plugin token. Custom claims can't replace the standard claims of the token.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`8ba64d8`](https://github.com/backstage/backstage/commit/8ba64d8): Tightened how backends fetch signing keys for plugin-to-plugin tokens. The check that a calling plugin publishes signing keys no longer follows redirects, requires a `200` response, and times out after 5 seconds, matching the rules used when fetching the keys themselves. The limit on how often unknown signing keys can trigger a key refresh now applies separately to each key set location, so that tokens from one issuer can't exhaust it for others.
- [`de7d93e`](https://github.com/backstage/backstage/commit/de7d93e): The scheduler now reports task runs that it aborted according to why it aborted them, instead of treating every error thrown after an abort as a task failure:

  - Runs stopped by a shutdown or a cancellation are no longer logged as errors. Errors that a task throws after being stopped this way are only logged at debug level. Runs stopped by a shutdown are no longer recorded as failed, and cancelled runs are recorded with a cancellation error, for both local and distributed tasks.
  - Runs that time out are logged as a warning and recorded with a timeout error. This now also applies to tasks that ignore the abort signal and finish after their timeout, which were previously reported as successful.
  - Task metrics use a new `aborted` result for runs stopped by a shutdown or a cancellation.
  - Task timeouts longer than about 24 days no longer abort the task almost immediately.

- [`e9e1371`](https://github.com/backstage/backstage/commit/e9e1371): You can now provide a custom `fetch` implementation when constructing a `GithubUrlReader` or using `GithubUrlReader.createFactory`.
- [`6bd5ba7`](https://github.com/backstage/backstage/commit/6bd5ba7): Fixed the Redis cache store hanging forever after a dropped connection. Connection errors are now reported through the cache error handler, and the store reconnects instead of leaving all later cache calls waiting.
- [`139e63b`](https://github.com/backstage/backstage/commit/139e63b): Updated dependency `iovalkey` to `^0.4.0`.
- [`881c84a`](https://github.com/backstage/backstage/commit/881c84a): Embedded PostgreSQL is now supported for local development. Set `backend.database.client` to `embedded-postgres` to use the default connection settings.
- [`b7df711`](https://github.com/backstage/backstage/commit/b7df711): Added a `backend.auth.strictIssuerValidation` configuration option. When enabled, backends reject user and plugin tokens unless their issuer exactly matches the external base URL of the issuing plugin, as returned by the discovery service. Enable `auth.experimentalUserIdentityProofIssuer` in the auth backend before enabling this option, since limited user tokens without an issuer are rejected.
- [`cf9583d`](https://github.com/backstage/backstage/commit/cf9583d): Updated the `tar` dependency to version 8, which fixes a number of security issues in reading and extracting archives. The produced archives are unchanged.
- [`a93c0fa`](https://github.com/backstage/backstage/commit/a93c0fa): User and plugin token verification warnings now report diagnostics such as verification error codes without logging token contents, including custom claims and delegated user tokens.

### `@backstage/backend-dynamic-feature-service` (0.8.9 → [0.9.0](../../changelogs/@backstage/backend-dynamic-feature-service.md#090))

#### 0.9.0

##### Minor Changes

- [`f2ceaeb`](https://github.com/backstage/backstage/commit/f2ceaeb): Dynamic plugin logging now uses the default backend logger without a direct Winston dependency. Custom Winston 3 formats and transports remain supported. The dynamic-plugin logger's default production JSON output now includes timestamps, matching the regular backend logger, which already included them. Development logs already included timestamps.

  **BREAKING**: Printf-style interpolation using the logger's second argument is no longer supported, including when a custom `format.splat()` is supplied. Interpolate values into the message before logging, and pass structured metadata separately.

  **BREAKING**: The `handleExceptions` and `handleRejections` flags on custom Winston transports no longer install process handlers. Backstage still logs these errors through its root logger. Attach transports there to receive those logs; configure any separate crash reporting, flushing, and process exit behavior explicitly.

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`c9dc2f4`](https://github.com/backstage/backstage/commit/c9dc2f4): Stopping the dynamic plugin scanner's change tracking now waits for its file watcher to close, and cancels a pending notification of root directory changes, so that subscribers are no longer called after tracking has stopped.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/backend-openapi-utils` (0.7.4 → [0.8.0](../../changelogs/@backstage/backend-openapi-utils.md#080))

#### 0.8.0

##### Minor Changes

- [`2f5ae92`](https://github.com/backstage/backstage/commit/2f5ae92): **BREAKING**: The `@backstage/backend-openapi-utils/testUtils` entry point has been removed, together with the `mockttp` and `get-port` dependencies that came with it. Install `@backstage/backend-openapi-test-utils` as a development dependency and import `wrapServer` from there instead. Its usage is unchanged.

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli` (0.36.8 → [0.37.0](../../changelogs/@backstage/cli.md#0370))

#### 0.37.0

##### Minor Changes

- [`925e21f`](https://github.com/backstage/backstage/commit/925e21f): **BREAKING**: Removed `@backstage/cli/config/nodeTransformHooks.mjs`. Load `@backstage/cli/config/nodeTransform.cjs` with `--require` instead of registering that file with `module.register()`.
- [`cf5ab8e`](https://github.com/backstage/backstage/commit/cf5ab8e): Moved the ESLint config factory from `@backstage/cli` to `@backstage/cli-module-eslint`, so that `@backstage/cli` no longer depends on ESLint and its plugins. The `.eslintrc.js` files of a project reference the factory through `@backstage/cli-module-eslint/config/factory`; the old `@backstage/cli/config/eslint-factory` path keeps working as a deprecated re-export, so existing projects keep linting until they are moved to the new path, and it will be removed after at least one minor release. `backstage-cli repo fix` rewrites the old require path in the `.eslintrc.js` files of all packages, so `yarn fix` moves a project to the new path in one step.

##### Patch Changes

- [`593d627`](https://github.com/backstage/backstage/commit/593d627): The ESLint configuration created by `@backstage/cli/config/eslint-factory` now loads its shared configs and parser from the dependencies of `@backstage/cli`, and its plugins too when ESLint can't find them from the package being linted, so they no longer need to be hoisted to the root of the repository. ESLint can now load the configuration with strict `node_modules` layouts, such as pnpm without public hoisting, including when it runs outside of `backstage-cli`, for example in an editor.
- [`aadb5af`](https://github.com/backstage/backstage/commit/aadb5af): The ESLint configuration created by `@backstage/cli/config/eslint-factory` no longer depends on `@spotify/eslint-config-base`, `@spotify/eslint-config-typescript` and `@spotify/eslint-config-react`, which are no longer maintained. Their rules are now part of `@backstage/cli`, with the same configuration. Six rules that no longer exist in ESLint 9, typescript-eslint 8 or eslint-plugin-react are left out; the resulting configuration already turned all of them off. If a config of your own extends one of these packages directly, add the package to your own dependencies.
- [`20dc8d3`](https://github.com/backstage/backstage/commit/20dc8d3): Updated the ESLint plugins and configs used by the lint configuration to versions that also support ESLint 10: `eslint-plugin-jest` to `^29.17.1`, `eslint-plugin-react-hooks` to `^7.1.1`, and `eslint-config-prettier` to `^10.1.8`. The set of enabled rules is unchanged, and the React Compiler rules from `eslint-plugin-react-hooks` are not turned on, but the newer versions report a few more cases in existing rules, so you may see new lint errors after upgrading. For example, `react-hooks/rules-of-hooks` now reports `use` inside a `try`/`catch` block, and `jest/no-export` now also reports `export *`, `export =`, and files that only contain a `describe`.
- [`ad91d65`](https://github.com/backstage/backstage/commit/ad91d65): Removed the unused `glob` dependency.
- [`928c181`](https://github.com/backstage/backstage/commit/928c181): Added support for CLI modules that register package commands with an `if` condition through `addPackageCommand`.
- [`17c05fa`](https://github.com/backstage/backstage/commit/17c05fa): Updated dependency `eslint` to `^8.57.1`.
- [`6f5b4ca`](https://github.com/backstage/backstage/commit/6f5b4ca): Replaced the direct dependency on `fs-extra` with built-in Node.js file system APIs.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/cli-common` (0.3.3 → [0.4.0](../../changelogs/@backstage/cli-common.md#040))

#### 0.4.0

##### Minor Changes

- [`c5b3487`](https://github.com/backstage/backstage/commit/c5b3487): **BREAKING**: `waitForExit()` now rejects when a child process is terminated by a signal.

  The `run` helper rejects with a `SignalError` instead of resolving successfully. `runOutput` attaches `stdout` and `stderr` to the error, and `runCheck` returns `false`.

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-build` (0.1.10 → [0.2.0](../../changelogs/@backstage/cli-module-build.md#020))

#### 0.2.0

##### Minor Changes

- [`da09930`](https://github.com/backstage/backstage/commit/da09930): **BREAKING**: Library and plugin builds without `exports` now build from `module` if present, otherwise from `main`. They default to `src/index.ts` only when both fields are absent. Backend applications and CLI packages still use `src/index.ts` without an exports map.

  Use a source path ending in `.js`, `.jsx`, `.ts`, or `.tsx`. The build clears `dist/` before reading its inputs. Move any `dist/` paths from `module` and `main` to `publishConfig` and point `main` at your source file, for example `"main": "src/index.tsx"`.

  Repository builds now honor `--role` in package build scripts when selecting entry points and output formats.

- [`a6a72ab`](https://github.com/backstage/backstage/commit/a6a72ab): **BREAKING**: Updated the frontend bundler to Rspack 2. The `LEGACY_WEBPACK_BUILD` fallback is unchanged. Production bundles are smaller, as Rspack 2 removes more unused code by default.

  Production CSS is now minified for the browsers in the app's `browserslist` configuration, rather than for all browsers that fully support ES6, which usually means fewer vendor prefixes and fallbacks. Production builds now always use the `production` environment of that configuration, or the one that `BROWSERSLIST_ENV` names, instead of picking it by `NODE_ENV`. Apps without a `browserslist` configuration are unaffected.

  The new Rspack dev server dropped the `path` and `logLevel` options of the `proxy` configuration in `package.json`. Rename `path` to `context`, and remove `logLevel`, which no longer has an effect. Both are still accepted for now and log a warning.

  The `EXPERIMENTAL_LAZY_COMPILATION` environment variable now enables lazy compilation in the frontend dev server. With Rspack it had no effect before. It still has no effect on module federation remotes.

  The error overlay of the frontend dev server is now rendered in an element with the ID `rspack-dev-server-client-overlay` instead of `webpack-dev-server-client-overlay`. Update any end-to-end tests that look for the overlay by its ID.

##### Patch Changes

- [`6cf146d`](https://github.com/backstage/backstage/commit/6cf146d): Added dependencies that these packages used without declaring them, so that they also work with package managers that don't hoist dependencies, such as pnpm: `esbuild` and `eslint` in `@backstage/cli-module-build`, `@typescript-eslint/parser` in `@backstage/cli-module-maintenance`, and `yaml` in `@backstage/cli-module-test-jest`.
- [`5ccf8f4`](https://github.com/backstage/backstage/commit/5ccf8f4): Fixed `backstage-cli package build` so it compiles TypeScript in `.mts` and `.cts` source files. Previously, TypeScript syntax in these files failed the build.
- [`69e66db`](https://github.com/backstage/backstage/commit/69e66db): `repo build` no longer treats scripts such as `backstage-cli package build-something` as `package build` scripts. The word-boundary check lives in `@backstage/cli-node` and is shared with `repo lint`.
- [`5c55a6c`](https://github.com/backstage/backstage/commit/5c55a6c): The frontend dev server of the legacy webpack build, enabled with `LEGACY_WEBPACK_BUILD`, starts again. It failed on startup because the React Refresh plugin no longer accepts the overlay socket options it was given.
- [`5c55a6c`](https://github.com/backstage/backstage/commit/5c55a6c): Fixed module federation remote builds with the legacy webpack build, enabled with `LEGACY_WEBPACK_BUILD`, which failed with `Path variable [contenthash:12] not implemented in this context`.
- [`5c55a6c`](https://github.com/backstage/backstage/commit/5c55a6c): The legacy webpack build, enabled with `LEGACY_WEBPACK_BUILD`, no longer rejects imports of files outside the package's `src` directory, such as a plugin manifest loaded with `import('../catalog-info.yaml')`. This matches the default Rspack build.
- [`2770fb1`](https://github.com/backstage/backstage/commit/2770fb1): When packing a package for publishing, packages that run on Node.js and don't declare an `engines` field now inherit it from the workspace root `package.json`, if the root has one. Frontend packages don't inherit it, and a package can opt out by setting `engines` to an empty object. If the range with the highest major version in the `node` engine is a caret range, it's widened to an open-ended range, so that published packages accept future Node.js releases while still enforcing the minimum version of each supported release line.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`88ccd6c`](https://github.com/backstage/backstage/commit/88ccd6c): Updated dependency `webpack` to `~5.113.0`.
- [`881c84a`](https://github.com/backstage/backstage/commit/881c84a): Embedded PostgreSQL is now supported for local development. Set `backend.database.client` to `embedded-postgres` to use the default connection settings.
- [`cf9583d`](https://github.com/backstage/backstage/commit/cf9583d): Updated the `tar` dependency to version 8, which fixes a number of security issues in reading and extracting archives. The produced archives are unchanged.
- [`a495c40`](https://github.com/backstage/backstage/commit/a495c40): Development backends using embedded PostgreSQL or SQLite exit immediately on Ctrl-C. Backends configured with an external database wait for shutdown hooks. Source changes and Enter request graceful restarts. Embedded PostgreSQL remains available across restarts and shuts down in the background after the development CLI exits or crashes. Its temporary directory is removed once PostgreSQL has stopped. Each development process cleans up only its own temporary database. On macOS and Linux, the CLI also cleans up the backend process group after the backend exits.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/cli-node` (0.3.6 → [0.4.0](../../changelogs/@backstage/cli-node.md#040))

#### 0.4.0

##### Minor Changes

- [`925e21f`](https://github.com/backstage/backstage/commit/925e21f): **BREAKING**: `@backstage/cli-node/config/nodeTransformHooks.mjs` no longer exports `resolve` and `load`. The Node.js module transform registers its hooks exclusively with `module.registerHooks()`, and loading it requires that Node.js can `require()` ES modules, which is the default. `--no-require-module` makes the transform fail to load.
- [`af8802b`](https://github.com/backstage/backstage/commit/af8802b): Exported `createScriptOptionsParser` so CLI modules other than the lint module can parse options from package.json scripts. It now also accepts an exact script prefix string, for commands that are not invoked through `backstage-cli`.

##### Patch Changes

- [`c97efda`](https://github.com/backstage/backstage/commit/c97efda): `backstage-cli auth` now keeps its tokens in the system credential store through `@napi-rs/keyring` instead of the archived `keytar` package. `@napi-rs/keyring` ships prebuilt binaries, so installs no longer build `keytar` or print its `fs.R_OK` deprecation warning on Node.js 24. Logins stored by earlier versions keep working on macOS. On Windows and Linux, logins that `keytar` stored aren't read, so run `backstage-cli auth login` again after upgrading. `backstage-cli auth logout` doesn't remove those earlier logins either, so log out before upgrading, or remove them afterwards with Windows Credential Manager or your Secret Service client. Tokens that earlier versions kept in files, because `keytar` couldn't be loaded, move to the credential store the first time they're read. On Linux, tokens go to the Secret Service (for example GNOME Keyring or KDE Wallet), or to files when no Secret Service is available. If `DBUS_SESSION_BUS_ADDRESS` points to a D-Bus session bus that accepts connections but never answers, such as a stale forwarded socket, `backstage-cli` commands that read, save or remove the stored login, including `auth login` and `auth logout`, hang, and neither Ctrl-C nor closing the terminal stops them. End them with `kill -9`, then unset the variable or point it to a working bus.
- [`79cefbd`](https://github.com/backstage/backstage/commit/79cefbd): The `createCliModule` init callback now returns `void | Promise<void>` instead of only `Promise<void>`, so a CLI module that registers its commands synchronously no longer needs an async init callback.
- [`c3be4cb`](https://github.com/backstage/backstage/commit/c3be4cb): Fixed a crash with `ERR_INVALID_URL_SCHEME` in the backend development server and other commands that load the Backstage Node.js module hooks, when a `data:` URL is imported, for example through `--import=data:text/javascript,...` in `NODE_OPTIONS`. pnpm sets such an option for the scripts it runs when its global virtual store is enabled.
- [`c5b3487`](https://github.com/backstage/backstage/commit/c5b3487): Added experimental `repo run` targets for package commands. CLI modules can set `repoRun` on `addPackageCommand` to run a command across workspace packages. Toggled variants share a target and keep their own settings. Targets can declare flags and divide worker capacity between packages. Package script arguments and environment assignments are passed to the command. The default concurrency is half the CPU count; use `--concurrency` or `BACKSTAGE_CLI_CONCURRENCY` to change it.

  Select packages by name, glob, or path, and use `--since` to limit the initial run to changes. A change to the root `package.json` or a target's shared files selects all packages in scope. `--watch` re-runs affected packages and refreshes the selection when manifests change. Changes to shared files, including the root `yarn.lock`, re-run the selection. A watch session exits with code 1 on interruption if any package failed.

  Use `--success-cache` to skip packages that passed and have not changed. The cache accounts for package files, deleted files, dependencies, worker counts, arguments, and environment. It excludes volatile inherited variables; targets can declare variables that affect results. In a terminal, the command shows progress and prints the output of failing packages. Use `--verbose` to stream all package output.

- [`928c181`](https://github.com/backstage/backstage/commit/928c181): CLI modules can now register `package` commands with `addPackageCommand` and an optional `if` condition, so that several modules can provide the same command and the right one is chosen for each package. At most one module can provide the command without `if`, which acts as the fallback for packages where no other module is enabled.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`7d03aaf`](https://github.com/backstage/backstage/commit/7d03aaf): `PackageGraph.listChangedPackages` with `analyzeLockfile` no longer marks packages as changed when a `yarn.lock` range is added or removed but resolves to a version that is present in both lockfiles, such as a new range that resolves to an already installed version.
- [`23be6d3`](https://github.com/backstage/backstage/commit/23be6d3): CLI modules can register a `backstage-cli repo run` target directly, separately from any command, which makes it possible to share one target between several implementations of the same command. The `lint` target is registered once by `@backstage/cli-module-lint` this way, instead of being duplicated in every module that provides a `package lint` command, so its definition no longer needs to be kept in sync by hand. The command graph also treats re-registration of a command by the same module as a no-op rather than an error, which makes module aliasing and duplicated module copies from dependency resolution safe.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/eslint-plugin` (0.3.4 → [0.4.0](../../changelogs/@backstage/eslint-plugin.md#040))

#### 0.4.0

##### Minor Changes

- [`17c05fa`](https://github.com/backstage/backstage/commit/17c05fa): **BREAKING**: The plugin now requires ESLint 8.57.1 or later.

  Added support for the ESLint flat config format, which also makes the plugin work with ESLint 9 and 10. Use the new `flat/recommended` config in your `eslint.config.js`:

  ```js
  const backstage = require('@backstage/eslint-plugin');

  module.exports = [backstage.configs['flat/recommended']];
  ```

  The `recommended` config for the legacy `.eslintrc` format is unchanged.

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/frontend-adapter-tanstack-router` (0.2.0 → [0.3.0](../../changelogs/@backstage/frontend-adapter-tanstack-router.md#030))

#### 0.3.0

##### Minor Changes

- [`b0e4cea`](https://github.com/backstage/backstage/commit/b0e4cea): **BREAKING** Removed `TanStackPageRouter`, `TanStackPageContent`, and the `children` prop on routers created with `createTanStackPageRouter`. Use `createTanStackPageRouter` and define the page content in your route components. Use React context to share extension inputs with those components.

  If your page previously displayed the same content at any deeper path, add a `$` child route under the page route.

### `@backstage/plugin-auth-backend` (0.31.1 → [0.32.0](../../changelogs/@backstage/plugin-auth-backend.md#0320))

#### 0.32.0

##### Minor Changes

- [`473953b`](https://github.com/backstage/backstage/commit/473953b): **BREAKING** An OpenID code exchange now returns a separate `id_token` with the client ID as its audience and the original nonce if supplied. If your client uses `id_token` to call Backstage APIs, use `access_token` instead. A code exchange with a scope that excludes `openid` now omits `id_token`. If you need an ID token, request the `openid` scope.

  **BREAKING** The auth backend now fails to start if a static client uses the ID `backstage`. Rename that client in both the Backstage configuration and the client application before upgrading.

##### Patch Changes

- [`67a6865`](https://github.com/backstage/backstage/commit/67a6865): Updated `connect-session-knex` to version 5, which drops its dependency on `bluebird`.
- [`411a942`](https://github.com/backstage/backstage/commit/411a942): Added an experimental `auth.experimentalUserIdentityProofIssuer` configuration option to the auth backend. When enabled, the limited user tokens that backends send along with on-behalf-of requests include an `iss` (issuer) claim set to the external base URL of the auth backend. Only enable the option once every backend in your deployment has been upgraded to a version of `@backstage/backend-defaults` that supports it, otherwise on-behalf-of requests from backends running older versions will fail.

  User tokens issued by the auth backend also include a `uipc` claim, which lists the claims that make up the limited user token. Backends use it to create limited user tokens for on-behalf-of requests, and fall back to the previous set of claims for user tokens from older auth backends.

- [`2dcc5be`](https://github.com/backstage/backstage/commit/2dcc5be): The auth backend now asks the discovery service for its external base URL each time it issues a token or serves its OpenID Connect metadata, instead of once at startup. Tokens and metadata therefore follow a discovery service whose URLs change over time. Setups with a fixed URL are unaffected.
- [`ecbec09`](https://github.com/backstage/backstage/commit/ecbec09): Made matching of the `allowedRedirectUriPatterns` and `allowedClientIdPatterns` configuration case-sensitive for URL paths, while the host part of a URL stays case-insensitive as required by URL semantics. Redirect URIs and client IDs that differ from a configured pattern only by path casing are now rejected. Wildcards keep working, including in the path, but the literal text of a pattern is matched case-sensitively too, so a pattern such as `https://app.example.com/oauth/*` no longer matches `https://app.example.com/OAUTH/...`.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`10f2b49`](https://github.com/backstage/backstage/commit/10f2b49): Access tokens issued through the OAuth authorization code flow now include a `client_id` claim identifying the OAuth client. Refreshed access tokens retain the original client ID.
- [`0e6d562`](https://github.com/backstage/backstage/commit/0e6d562): Fixed an issue where refreshing an OAuth access token did not re-resolve user ownership claims from the catalog, leaving stale ownership information in user info responses. Refreshed access tokens now also include updated ownership claims when `auth.omitIdentityTokenOwnershipClaim` is set to `false`, and token refresh requests will be rejected without revoking the refresh token if ownership resolution fails.
- [`c1c98f3`](https://github.com/backstage/backstage/commit/c1c98f3): Added support for the experimental `userTokenClaimsExtensionPoint` from `@backstage/plugin-auth-node/alpha`, which adds custom claims to issued user tokens. The claims are also included in the limited user tokens that backends send along with on-behalf-of requests, so only install user token claims providers once every backend in your deployment is running Backstage 1.58 or later.

### `@backstage/plugin-auth-backend-module-aws-alb-provider` (0.4.22 → [0.5.0](../../changelogs/@backstage/plugin-auth-backend-module-aws-alb-provider.md#050))

#### 0.5.0

##### Minor Changes

- [`9a7a088`](https://github.com/backstage/backstage/commit/9a7a088): **BREAKING**: The `awsalb` auth provider now requires the `signer` option to be set to the ARN of the ALB that signs the tokens. Configurations that use the provider without a `signer` are rejected at startup, and sign-in attempts are rejected if the token's signer does not match it.

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-node` (0.7.8 → [0.8.0](../../changelogs/@backstage/plugin-auth-node.md#080))

#### 0.8.0

##### Minor Changes

- [`1d25a94`](https://github.com/backstage/backstage/commit/1d25a94): **BREAKING**: Sign-in resolver factory option schemas must validate synchronously via Standard Schema and provide draft-07 metadata via Standard JSON Schema. If you author a resolver with Zod, use `zod@^4.2.0` and import `z` from `zod`. Existing sign-in resolver configuration in `app-config.yaml` stays the same.

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`c1c98f3`](https://github.com/backstage/backstage/commit/c1c98f3): Added an experimental `userTokenClaimsExtensionPoint` to the `alpha` entry point, which lets you add custom claims to user tokens as they are issued.

### `@backstage/plugin-catalog` (2.1.0 → [2.2.0](../../changelogs/@backstage/plugin-catalog.md#220))

#### 2.2.0

##### Minor Changes

- [`a96f5f1`](https://github.com/backstage/backstage/commit/a96f5f1): Custom Catalog exporters can now use the stable `CatalogExportConfigBlueprint` export from `@backstage/plugin-catalog`.

  **BREAKING ALPHA**: The Catalog page now accepts export configuration only from the Catalog plugin and its frontend modules. If your extension is registered under another plugin ID, move it into a frontend module with `pluginId: 'catalog'`.

##### Patch Changes

- [`4bb0d5f`](https://github.com/backstage/backstage/commit/4bb0d5f): Removed the unnecessary Material UI v5 utility dependency from legacy catalog table action labels, preserving their accessibility using Material UI v4.
- [`abac256`](https://github.com/backstage/backstage/commit/abac256): Fixed `CatalogTable` remounting every row on each re-render, which made the table flicker when starring an entity. Rows now get a stable `id` based on the entity ref.
- [`ac76a9a`](https://github.com/backstage/backstage/commit/ac76a9a): Fixed configured entity content titles being ignored when English (`en`) is selected. Other languages continue to use translations and their usual fallbacks.
- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.
- [`629e6fc`](https://github.com/backstage/backstage/commit/629e6fc): Fixed an issue where `<EntitySwitch>` with async conditions, such as `hasCatalogProcessingErrors`, could repeatedly call the catalog and leave the page stuck in a loading state. Conditions are now only evaluated again when the entity or the conditions themselves change, not on every re-render of the parent. When the entity is refreshed, the current content stays visible while async conditions are evaluated again, rather than being unmounted.

### `@backstage/plugin-catalog-react` (4.0.0 → [4.1.0](../../changelogs/@backstage/plugin-catalog-react.md#410))

#### 4.1.0

##### Minor Changes

- [`3ef9425`](https://github.com/backstage/backstage/commit/3ef9425): Use the stable `EntityContextMenuItemBlueprint` export from `@backstage/plugin-catalog-react` to add links and actions to the Catalog entity page context menu. Existing `/alpha` imports continue to work.

##### Patch Changes

- [`4bb0d5f`](https://github.com/backstage/backstage/commit/4bb0d5f): Migrated entity peek-ahead previews to Backstage UI, removing their Material UI v5 dependency. Previews retain delayed opening on hover and support keyboard navigation into their content. Email actions now link directly to the mail client.

  **BREAKING PRODUCERS**: Removed the unused `entityPeekAheadPopover.entityCardActionsAriaLabel` and `entityPeekAheadPopover.emailCardAction.subTitle` translation keys. Remove these entries from custom translations; the details action uses `entityPeekAheadPopover.entityCardActionsTitle`, and email link destinations are no longer translated.

- [`ac76a9a`](https://github.com/backstage/backstage/commit/ac76a9a): Fixed configured entity content titles being ignored when English (`en`) is selected. Other languages continue to use translations and their usual fallbacks.
- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

### `@backstage/plugin-kubernetes-backend` (0.21.15 → [0.22.0](../../changelogs/@backstage/plugin-kubernetes-backend.md#0220))

#### 0.22.0

##### Minor Changes

- [`ccf47c0`](https://github.com/backstage/backstage/commit/ccf47c0): **BREAKING**: The `catalogRelation` service locator now matches catalog-sourced clusters by the full entity ref of their `kubernetes-cluster` resource, instead of assuming the resource lives in the component's namespace. This fixes clusters in other namespaces not being found and same-named clusters being mixed up.

  This only affects components whose `dependsOn` relation points to a cluster in a different namespace using a short ref, for example `resource:prod` from a component in `team-a` for a cluster in `default`. Update these to the full ref, such as `resource:default/prod`. Setups where components and clusters share a namespace, including everything in `default`, and clusters not sourced from the catalog are unaffected.

  `ClusterDetails` gains an optional `entityRef` field.

- [`2a2922a`](https://github.com/backstage/backstage/commit/2a2922a): **BREAKING**: If you use the `catalog` cluster locator with clusters described in your own catalog files, or ingested by your own entity provider or processor, those clusters are now ignored until you list their locations in the new `trustedLocations` option. Clusters ingested by the GKE entity provider or the AWS EKS processor are not affected and need no configuration.

  The catalog cluster locator only uses clusters from trusted catalog locations; clusters from any other location are ignored, and a warning is logged that names their location.

  To keep using clusters from your own catalog files, list where they are read from:

  ```yaml
  kubernetes:
    clusterLocatorMethods:
      - type: catalog
        trustedLocations:
          - 'url:https://github.com/my-org/infra-catalog/*'
  ```

- [`cf03777`](https://github.com/backstage/backstage/commit/cf03777): The new Microsoft Entra ID provider reads its configuration from `kubernetes.auth.providers.microsoft.<env>`, where `<env>` is the value of `kubernetes.auth.environment` (default `development`). This backend-only block holds the Entra ID application's `tenantId`, `clientId`, and `clientSecret`, plus a default `scope`. You can reuse the application from the Microsoft sign-in provider, or register a dedicated one to keep user sign-in separate from Kubernetes backend authentication.

  The backend only requests a token when the scope and the cluster hostname match an entry in `allowedScopes`, a list that pairs each allowed scope with the cluster hostname patterns it may be sent to. This is a security measure. Anyone who can register a `kubernetes-cluster` catalog entity controls its URL and scope annotation, so without the list the backend would send the Entra ID application's token to a server they control, where it could be replayed against your clusters. The default `scope` must be listed too, and no token is issued if the list is missing. Scopes must be a single resource identifier ending in `/.default`, such as `api://<app-id>/.default`, as required by the Entra ID client credentials flow. Any other scope fails with a descriptive error before a token is requested.

- [`98a1dda`](https://github.com/backstage/backstage/commit/98a1dda): Add Microsoft Entra ID auth provider supporting custom Enterprise App scope

##### Patch Changes

- [`c60748e`](https://github.com/backstage/backstage/commit/c60748e): Resource types that return a 404 from the Kubernetes API (for example, custom resource definitions not installed on a cluster) are now silently skipped instead of surfacing as errors in the UI. Other error codes (401, 403, 5xx) continue to be reported normally.
- [`6f5b4ca`](https://github.com/backstage/backstage/commit/6f5b4ca): Replaced the direct dependency on `fs-extra` with built-in Node.js file system APIs.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/plugin-kubernetes-node` (0.4.10 → [0.4.11](../../changelogs/@backstage/plugin-kubernetes-node.md#0411))

#### 0.4.11

##### Patch Changes

- [`ccf47c0`](https://github.com/backstage/backstage/commit/ccf47c0): **BREAKING**: The `catalogRelation` service locator now matches catalog-sourced clusters by the full entity ref of their `kubernetes-cluster` resource, instead of assuming the resource lives in the component's namespace. This fixes clusters in other namespaces not being found and same-named clusters being mixed up.

  This only affects components whose `dependsOn` relation points to a cluster in a different namespace using a short ref, for example `resource:prod` from a component in `team-a` for a cluster in `default`. Update these to the full ref, such as `resource:default/prod`. Setups where components and clusters share a namespace, including everything in `default`, and clusters not sourced from the catalog are unaffected.

  `ClusterDetails` gains an optional `entityRef` field.

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/repo-tools` (0.19.3 → [0.20.0](../../changelogs/@backstage/repo-tools.md#0200))

#### 0.20.0

##### Minor Changes

- [`e68118c`](https://github.com/backstage/backstage/commit/e68118c): **BREAKING**: `repo schema openapi validate` now fails, instead of warning, when generated OpenAPI code was produced from older templates than the ones in the installed `@backstage/repo-tools`. After upgrading, you may need to run `generate` again for each package with generated OpenAPI code to fix the failure.

##### Patch Changes

- [`daa44a4`](https://github.com/backstage/backstage/commit/daa44a4): Generated OpenAPI clients now accept an optional `AbortSignal` in the request options for every method, allowing callers to cancel individual requests or set a timeout without replacing the client's transport.
- [`8c817ed`](https://github.com/backstage/backstage/commit/8c817ed): OpenAPI generation no longer fails on duplicate or unused imports in generated server and client code. Imports in generated files are now organized with TypeScript before ESLint fixes are applied.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`cc9871a`](https://github.com/backstage/backstage/commit/cc9871a): `package schema openapi generate` now writes an `.openapi-manifest.json` file into each generated directory, and `repo schema openapi validate` uses it to report generated server and client code that is out of date with its `openapi.yaml` or has been edited by hand, along with the command that fixes it. Directories without a manifest, or generated with a different generator version, only produce a warning.
- [`2fc3157`](https://github.com/backstage/backstage/commit/2fc3157): Updated dependency `@electric-sql/pglite` to `^0.6.0`.
- [`65904a4`](https://github.com/backstage/backstage/commit/65904a4): The type-deps check reported installed ESM-only dependencies as missing, because `require.resolve` cannot see packages whose exports expose no `require` or `default` condition. The check now falls back to TypeScript's own module resolution and accepts a dependency only when it resolves to type declarations inside the repository. Declarations are also collected through the TypeScript parser instead of line-based matching, so re-exports and `import()` type references are now checked; packages relying on those forms may see new errors for type dependencies that were previously missed. The `typescript` peer dependency range is now `>=5.0.0`.
- [`4eb8f95`](https://github.com/backstage/backstage/commit/4eb8f95): Fixed `--exclude` package filtering so passing multiple exclude patterns (for example comma-separated or repeated `--exclude` flags in `api-reports`) excludes packages matching any of the patterns instead of none.
- [`371c194`](https://github.com/backstage/backstage/commit/371c194): Fixed the `--limit` and `--debug` options of `package schema openapi fuzz` failing with Schemathesis 4. The command requires Schemathesis 4 or newer; upgrade an older install with `python -m pip install "schemathesis>=4"`.
- [`ee283d0`](https://github.com/backstage/backstage/commit/ee283d0): The `knip-reports` command no longer reports `@backstage/eslint-plugin`, `@typescript-eslint/eslint-plugin`, `eslint-plugin-import`, `eslint-plugin-jest`, `eslint-plugin-jsx-a11y`, `eslint-plugin-react`, `eslint-plugin-react-hooks` and `eslint-plugin-unused-imports` as unused dependencies. The ESLint configuration of `@backstage/cli` loads these plugins in a way that knip can't detect.
- [`a694f64`](https://github.com/backstage/backstage/commit/a694f64): Clarified the `repo schema openapi lint` error message for query parameters to state that `allowReserved: true` is required.
- [`33532db`](https://github.com/backstage/backstage/commit/33532db): The OpenAPI `generate` commands no longer run Prettier on generated code, so the output stays as emitted by the generator. Add `**/src/schema/openapi/generated/**` to your `.prettierignore` to keep your formatter from rewriting it.
- [`9c800c1`](https://github.com/backstage/backstage/commit/9c800c1): The OpenAPI schema commands now find their bundled templates and the OpenAPI generator when dependencies are not hoisted, for example when installed with pnpm without hoisting or with its global virtual store.
- [`63779d8`](https://github.com/backstage/backstage/commit/63779d8): SQL reports now include the triggers of each table and the functions that the migrations create, and the check that each migration can be reverted now also covers them.
- [`cf9583d`](https://github.com/backstage/backstage/commit/cf9583d): Updated the `tar` dependency to version 8, which fixes a number of security issues in reading and extracting archives. The produced archives are unchanged.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

## Major version bumps

### `@backstage/plugin-catalog-node` (3.0.0 → [4.0.0](../../changelogs/@backstage/plugin-catalog-node.md#400))

#### 4.0.0

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-node` (1.0.1 → [2.0.0](../../changelogs/@backstage/plugin-scaffolder-node.md#200))

#### 2.0.0

##### Patch Changes

- [`5123ab0`](https://github.com/backstage/backstage/commit/5123ab0): Replace the LGPL-3.0 licensed `@isomorphic-git/pgp-plugin` dependency used for git commit signing with the MIT-licensed `@isomorphic-pgp/sign-and-verify`. No behavior change.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`3c824a7`](https://github.com/backstage/backstage/commit/3c824a7): Updated dependency `@isomorphic-pgp/sign-and-verify` to `^0.0.12`.
- [`041f8bd`](https://github.com/backstage/backstage/commit/041f8bd): Saving a task workspace now fails with an error when the workspace directory is missing or contains files that can't be read. Previously this could hang indefinitely.
- [`5b78dd2`](https://github.com/backstage/backstage/commit/5b78dd2): The `fetchContents` helper used behind `fetch:plain` and `fetch:template` now rejects fetched trees that contain a `.git` directory, matched case-insensitively. The repository initialization used by scaffolder publish actions now replaces any pre-existing `.git` directory in the source path instead of reusing it.
- [`cf9583d`](https://github.com/backstage/backstage/commit/cf9583d): Updated the `tar` dependency to version 8, which fixes a number of security issues in reading and extracting archives. The produced archives are unchanged.

## 0.x minor version bumps

### `@backstage/cli-module-lint` (0.1.7 → [0.2.0](../../changelogs/@backstage/cli-module-lint.md#020))

#### 0.2.0

##### Minor Changes

- [`cf5ab8e`](https://github.com/backstage/backstage/commit/cf5ab8e): Split the ESLint implementation of the lint commands out of `@backstage/cli-module-lint` and into a new `@backstage/cli-module-eslint` package, which registers the `package lint` and `repo lint` commands. `@backstage/cli-module-lint` now registers the shared `repo run lint` target instead, so that the modules providing `package lint` implementations no longer need to keep their own copies of the target definition in sync. No action is needed if you rely on `@backstage/cli-defaults`, which now wires the ESLint module; if you install CLI modules individually, depend on `@backstage/cli-module-eslint` for the lint commands alongside `@backstage/cli-module-lint` for the run target.

##### Patch Changes

- [`2b55e02`](https://github.com/backstage/backstage/commit/2b55e02): `repo lint` no longer treats scripts such as `backstage-cli package lint-docs` as `package lint` scripts.
- [`17c05fa`](https://github.com/backstage/backstage/commit/17c05fa): Updated dependency `eslint` to `^8.57.1`.
- [`c3b785d`](https://github.com/backstage/backstage/commit/c3b785d): The lint module's `package lint` command can now be run across the repository with the new `backstage-cli repo run lint` target. Each package that lints through the Backstage CLI runs `package lint` in its own process, so a repository can adopt a per-package lint engine without changing its lint scripts. The existing `repo lint` and `package lint` commands are unchanged.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`23be6d3`](https://github.com/backstage/backstage/commit/23be6d3): CLI modules can register a `backstage-cli repo run` target directly, separately from any command, which makes it possible to share one target between several implementations of the same command. The `lint` target is registered once by `@backstage/cli-module-lint` this way, instead of being duplicated in every module that provides a `package lint` command, so its definition no longer needs to be kept in sync by hand. The command graph also treats re-registration of a command by the same module as a no-op rather than an error, which makes module aliasing and duplicated module copies from dependency resolution safe.

### `@backstage/connections` (0.4.2 → [0.5.0](../../changelogs/@backstage/connections.md#050))

#### 0.5.0

##### Minor Changes

- [`714153c`](https://github.com/backstage/backstage/commit/714153c): All URL-based connection types now require `baseUrl` instead of `host`. Base URLs must use HTTP(S), retain context paths, and receive a trailing slash for resolving relative paths. Lookup and duplicate validation use the host parsed from `baseUrl`, including non-default ports. Update explicit `connections` configuration to use a full base URL; legacy `integrations` configuration is converted automatically, preserving configured base URLs and endpoints.

  Returned URL-based connections expose `baseUrl` instead of `host`. The singleton `aws` connection type and its account-based lookup are unchanged. Provider-specific API URL fields remain optional and do not receive an automatic fallback.

  Replaced `lookupStrategy` and `ConnectionLookupStrategy` with `getLookupIdentity` on connection type definitions. The callback returns `{ key: 'host', value }` for host matching, or `undefined` for type-only selection. Host-based and AWS query shapes are unchanged.

##### Patch Changes

- [`7cd2942`](https://github.com/backstage/backstage/commit/7cd2942): Added Argo CD, Datadog, Jenkins, Jira, PagerDuty, Snyk and SonarQube connection types with provider-specific authentication and configuration/consumption guides.

  Connections use an explicit instance URL for lookup and preserve installation context paths when resolving relative API requests. Independent API destinations can be configured where needed, including PagerDuty regional endpoints and Jira scoped-token gateways.

- [`e843f6c`](https://github.com/backstage/backstage/commit/e843f6c): Added a Grafana connection type for authenticated instance APIs, with service-account tokens and self-hosted basic authentication. Connections support Grafana Cloud stacks and self-hosted base URLs, including subpaths.

  Connections are identified by the instance base URL and can use a separate API base URL for backend requests. Both URL roots preserve installation paths and receive a trailing slash for relative requests.

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-graph` (0.6.10 → [0.7.0](../../changelogs/@backstage/plugin-catalog-graph.md#070))

#### 0.7.0

##### Minor Changes

- [`b9c77f7`](https://github.com/backstage/backstage/commit/b9c77f7): The catalog graph page is migrated to Backstage UI. The filter panel now uses Backstage UI form controls, the kinds and relations filters are searchable multi-select dropdowns, and the maximum depth filter applies its value when the field loses focus or Enter is pressed. On the new frontend system the graph now fills the available height below the plugin header.

  Theme style overrides for the catalog graph page and its filters, through `PluginCatalogGraphCatalogGraphPage`, `PluginCatalogGraphMaxDepthFilter`, `PluginCatalogGraphSelectedKindsFilter`, `PluginCatalogGraphSelectedRelationsFilter` and `PluginCatalogGraphSwitchFilter`, no longer have an effect.

##### Patch Changes

- [`65ad345`](https://github.com/backstage/backstage/commit/65ad345): On the new frontend system, the catalog graph page now shows its root entities as a breadcrumb in the plugin header, and the entity crumb links to the first root entity. The page shows a warning when a root entity cannot be found in the catalog or the user does not have access to it, and shows only a short explanation, without the filters and graph, when no root entity is selected.
- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

### `@backstage/plugin-kubernetes-common` (0.9.15 → [0.10.0](../../changelogs/@backstage/plugin-kubernetes-common.md#0100))

#### 0.10.0

##### Minor Changes

- [`98a1dda`](https://github.com/backstage/backstage/commit/98a1dda): Add Microsoft Entra ID auth provider supporting custom Enterprise App scope

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-kubernetes-react` (0.6.2 → [0.7.0](../../changelogs/@backstage/plugin-kubernetes-react.md#070))

#### 0.7.0

##### Minor Changes

- [`98a1dda`](https://github.com/backstage/backstage/commit/98a1dda): Add Microsoft Entra ID auth provider supporting custom Enterprise App scope

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.
- [`58b73b1`](https://github.com/backstage/backstage/commit/58b73b1): Replaced the Material UI `Divider` with the Backstage UI `Separator` component. These packages now depend on `@backstage/ui`, so apps that render them need to load the Backstage UI stylesheet, which the default app templates already do.

## 0.0.x patch version bumps

### `@backstage/plugin-catalog-unprocessed-entities-common` (0.0.19 → [0.0.20](../../changelogs/@backstage/plugin-catalog-unprocessed-entities-common.md#0020))

#### 0.0.20

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-kubernetes-cluster` (0.0.43 → [0.0.44](../../changelogs/@backstage/plugin-kubernetes-cluster.md#0044))

#### 0.0.44

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

### `@backstage/plugin-signals` (0.0.37 → [0.0.38](../../changelogs/@backstage/plugin-signals.md#0038))

#### 0.0.38

##### Patch Changes

- [`75d2ebd`](https://github.com/backstage/backstage/commit/75d2ebd): Removed the unused dependency on `@material-ui/core`.

### `@backstage/plugin-signals-react` (0.0.28 → [0.0.29](../../changelogs/@backstage/plugin-signals-react.md#0029))

#### 0.0.29

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.
- [`75d2ebd`](https://github.com/backstage/backstage/commit/75d2ebd): Removed the unused dependency on `@material-ui/core`.

### `@backstage/release-manifests` (0.0.16 → [0.0.17](../../changelogs/@backstage/release-manifests.md#0017))

#### 0.0.17

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

## 0.x patch version bumps

### `@backstage/backend-dev-utils` (0.1.7 → [0.1.8](../../changelogs/@backstage/backend-dev-utils.md#018))

#### 0.1.8

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-defaults` (0.1.8 → [0.1.9](../../changelogs/@backstage/cli-defaults.md#019))

#### 0.1.9

##### Patch Changes

- [`8d864de`](https://github.com/backstage/backstage/commit/8d864de): Added the missing dependency on `@backstage/cli-node`, which the published types import.
- [`cf5ab8e`](https://github.com/backstage/backstage/commit/cf5ab8e): Split the ESLint implementation of the lint commands out of `@backstage/cli-module-lint` and into a new `@backstage/cli-module-eslint` package, which registers the `package lint` and `repo lint` commands. `@backstage/cli-module-lint` now registers the shared `repo run lint` target instead, so that the modules providing `package lint` implementations no longer need to keep their own copies of the target definition in sync. No action is needed if you rely on `@backstage/cli-defaults`, which now wires the ESLint module; if you install CLI modules individually, depend on `@backstage/cli-module-eslint` for the lint commands alongside `@backstage/cli-module-lint` for the run target.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-actions` (0.1.5 → [0.1.6](../../changelogs/@backstage/cli-module-actions.md#016))

#### 0.1.6

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`a20a677`](https://github.com/backstage/backstage/commit/a20a677): CLI action help now uses Node.js to strip ANSI formatting from descriptions, removing the dependency on `strip-ansi`.

### `@backstage/cli-module-auth` (0.1.6 → [0.1.7](../../changelogs/@backstage/cli-module-auth.md#017))

#### 0.1.7

##### Patch Changes

- [`c97efda`](https://github.com/backstage/backstage/commit/c97efda): `backstage-cli auth` now keeps its tokens in the system credential store through `@napi-rs/keyring` instead of the archived `keytar` package. `@napi-rs/keyring` ships prebuilt binaries, so installs no longer build `keytar` or print its `fs.R_OK` deprecation warning on Node.js 24. Logins stored by earlier versions keep working on macOS. On Windows and Linux, logins that `keytar` stored aren't read, so run `backstage-cli auth login` again after upgrading. `backstage-cli auth logout` doesn't remove those earlier logins either, so log out before upgrading, or remove them afterwards with Windows Credential Manager or your Secret Service client. Tokens that earlier versions kept in files, because `keytar` couldn't be loaded, move to the credential store the first time they're read. On Linux, tokens go to the Secret Service (for example GNOME Keyring or KDE Wallet), or to files when no Secret Service is available. If `DBUS_SESSION_BUS_ADDRESS` points to a D-Bus session bus that accepts connections but never answers, such as a stale forwarded socket, `backstage-cli` commands that read, save or remove the stored login, including `auth login` and `auth logout`, hang, and neither Ctrl-C nor closing the terminal stops them. End them with `kill -9`, then unset the variable or point it to a working bus.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-catalog` (0.2.1 → [0.2.2](../../changelogs/@backstage/cli-module-catalog.md#022))

#### 0.2.2

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-config` (0.1.9 → [0.1.10](../../changelogs/@backstage/cli-module-config.md#0110))

#### 0.1.10

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-github` (0.1.6 → [0.1.7](../../changelogs/@backstage/cli-module-github.md#017))

#### 0.1.7

##### Patch Changes

- [`6f5b4ca`](https://github.com/backstage/backstage/commit/6f5b4ca): Replaced the direct dependency on `fs-extra` with built-in Node.js file system APIs.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-info` (0.1.6 → [0.1.7](../../changelogs/@backstage/cli-module-info.md#017))

#### 0.1.7

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-maintenance` (0.1.7 → [0.1.8](../../changelogs/@backstage/cli-module-maintenance.md#018))

#### 0.1.8

##### Patch Changes

- [`6cf146d`](https://github.com/backstage/backstage/commit/6cf146d): Added dependencies that these packages used without declaring them, so that they also work with package managers that don't hoist dependencies, such as pnpm: `esbuild` and `eslint` in `@backstage/cli-module-build`, `@typescript-eslint/parser` in `@backstage/cli-module-maintenance`, and `yaml` in `@backstage/cli-module-test-jest`.
- [`17c05fa`](https://github.com/backstage/backstage/commit/17c05fa): Updated dependency `eslint` to `^8.57.1`.
- [`cf5ab8e`](https://github.com/backstage/backstage/commit/cf5ab8e): Moved the ESLint config factory from `@backstage/cli` to `@backstage/cli-module-eslint`, so that `@backstage/cli` no longer depends on ESLint and its plugins. The `.eslintrc.js` files of a project reference the factory through `@backstage/cli-module-eslint/config/factory`; the old `@backstage/cli/config/eslint-factory` path keeps working as a deprecated re-export, so existing projects keep linting until they are moved to the new path, and it will be removed after at least one minor release. `backstage-cli repo fix` rewrites the old require path in the `.eslintrc.js` files of all packages, so `yarn fix` moves a project to the new path in one step.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-migrate` (0.2.3 → [0.2.4](../../changelogs/@backstage/cli-module-migrate.md#024))

#### 0.2.4

##### Patch Changes

- [`6cf146d`](https://github.com/backstage/backstage/commit/6cf146d): The `migrate package-lint-configs` command now looks up the legacy ESLint configs in the project's own `@backstage/cli`, so it no longer fails when the package manager doesn't hoist `@backstage/cli`, such as with pnpm.
- [`cf5ab8e`](https://github.com/backstage/backstage/commit/cf5ab8e): Moved the ESLint config factory from `@backstage/cli` to `@backstage/cli-module-eslint`, so that `@backstage/cli` no longer depends on ESLint and its plugins. The `.eslintrc.js` files of a project reference the factory through `@backstage/cli-module-eslint/config/factory`; the old `@backstage/cli/config/eslint-factory` path keeps working as a deprecated re-export, so existing projects keep linting until they are moved to the new path, and it will be removed after at least one minor release. `backstage-cli repo fix` rewrites the old require path in the `.eslintrc.js` files of all packages, so `yarn fix` moves a project to the new path in one step.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-new` (0.1.9 → [0.1.10](../../changelogs/@backstage/cli-module-new.md#0110))

#### 0.1.10

##### Patch Changes

- [`cf5ab8e`](https://github.com/backstage/backstage/commit/cf5ab8e): Moved the ESLint config factory from `@backstage/cli` to `@backstage/cli-module-eslint`, so that `@backstage/cli` no longer depends on ESLint and its plugins. The `.eslintrc.js` files of a project reference the factory through `@backstage/cli-module-eslint/config/factory`; the old `@backstage/cli/config/eslint-factory` path keeps working as a deprecated re-export, so existing projects keep linting until they are moved to the new path, and it will be removed after at least one minor release. `backstage-cli repo fix` rewrites the old require path in the `.eslintrc.js` files of all packages, so `yarn fix` moves a project to the new path in one step.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-package-manager-yarn` (0.1.5 → [0.1.6](../../changelogs/@backstage/cli-module-package-manager-yarn.md#016))

#### 0.1.6

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`2277b95`](https://github.com/backstage/backstage/commit/2277b95): Updated `@yarnpkg/core` to `^4.9.3`, which fixes the broken `got` dependency published in `@yarnpkg/core@4.9.2`. The `pm verify-patches` command now works out of the box again, without adding any Yarn packages or resolutions to your project. If you added `@yarnpkg/cli`, `@yarnpkg/core`, `@yarnpkg/plugin-patch` or the `@yarnpkg/core/got` resolution to your root `package.json` for this command, you can remove them.
- [`a978fd2`](https://github.com/backstage/backstage/commit/a978fd2): `pm verify-patches --fix` now removes outdated `@backstage/*` patches whose changes are already included in the target release version. If an updated patch no longer applies, each patch is checked with `git apply --check -R` against the released package. A patch that reverse-applies in full is deleted along with its `resolutions` entry. Patches that only partly match are left for manual repair.

### `@backstage/cli-module-scaffolder` (0.2.1 → [0.2.2](../../changelogs/@backstage/cli-module-scaffolder.md#022))

#### 0.2.2

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-search` (0.2.1 → [0.2.2](../../changelogs/@backstage/cli-module-search.md#022))

#### 0.2.2

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-test-jest` (0.1.8 → [0.1.9](../../changelogs/@backstage/cli-module-test-jest.md#019))

#### 0.1.9

##### Patch Changes

- [`6cf146d`](https://github.com/backstage/backstage/commit/6cf146d): Added dependencies that these packages used without declaring them, so that they also work with package managers that don't hoist dependencies, such as pnpm: `esbuild` and `eslint` in `@backstage/cli-module-build`, `@typescript-eslint/parser` in `@backstage/cli-module-maintenance`, and `yaml` in `@backstage/cli-module-test-jest`.
- [`c5b3487`](https://github.com/backstage/backstage/commit/c5b3487): Added the `repo run test` command, which runs `package test` for each package separately.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/cli-module-translations` (0.1.6 → [0.1.7](../../changelogs/@backstage/cli-module-translations.md#017))

#### 0.1.7

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/core-components` (0.18.16 → [0.18.17](../../changelogs/@backstage/core-components.md#01817))

#### 0.18.17

##### Patch Changes

- [`a518f65`](https://github.com/backstage/backstage/commit/a518f65): Added support for the `preserveLocation` option in `IdentityApi.signOut`, allowing `AutoLogout` to preserve deep links upon disconnected session expiry. Note that when `preserveLocation` is enabled (including on idle auto-logout), the configured `signOutTargetUrl` is skipped, so apps pointing `signOutTargetUrl` at a proxy logout endpoint will no longer end the proxy session on idle auto-logout.
- [`113ef6e`](https://github.com/backstage/backstage/commit/113ef6e): Improved the rendering performance of sidebars with many items. Sidebar items now share their styles instead of each adding their own style sheets.
- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): The published type declarations no longer import `@material-ui/styles`, which isn't a dependency, so they resolve with package managers that don't hoist dependencies, such as pnpm.
- [`831ae9c`](https://github.com/backstage/backstage/commit/831ae9c): Updated dependency `linkify-react` to `4.4.0`.
  Updated dependency `linkifyjs` to `4.4.0`.
- [`393107a`](https://github.com/backstage/backstage/commit/393107a): Deprecated `Lifecycle`, `TrendLine`, `GaugeCard`, `FeatureCalloutCircular`, `SimpleStepper`, `SimpleStepperStep`, and their associated types. Existing behavior is unchanged.

  Use `Text` or `Badge` from `@backstage/ui` for lifecycle labels, a suitable charting library for trend visualizations, and compose a gauge with a card. Compose application-specific onboarding and workflows in place of the callout and stepper components.

- [`58b73b1`](https://github.com/backstage/backstage/commit/58b73b1): Replaced the Material UI `Divider` with the Backstage UI `Separator` component where it was used as a plain horizontal line, such as in `InfoCard`, `TabbedCard`, `BottomLink`, the scaffolder template cards and editor, and the search modal.

### `@backstage/create-app` (0.9.4 → [0.9.5](../../changelogs/@backstage/create-app.md#095))

#### 0.9.5

##### Patch Changes

- [`a3db6d2`](https://github.com/backstage/backstage/commit/a3db6d2): Bumped create-app version.
- [`a5076aa`](https://github.com/backstage/backstage/commit/a5076aa): Bumped create-app version.
- [`881c84a`](https://github.com/backstage/backstage/commit/881c84a): New apps now use ephemeral PostgreSQL instead of SQLite for local development.

  To switch an existing app, run `yarn add --dev embedded-postgres` at the workspace root. In your development config, set `backend.database.client` to `embedded-postgres` and remove the SQLite `connection` setting.

- [`cf5ab8e`](https://github.com/backstage/backstage/commit/cf5ab8e): Moved the ESLint config factory from `@backstage/cli` to `@backstage/cli-module-eslint`, so that `@backstage/cli` no longer depends on ESLint and its plugins. The `.eslintrc.js` files of a project reference the factory through `@backstage/cli-module-eslint/config/factory`; the old `@backstage/cli/config/eslint-factory` path keeps working as a deprecated re-export, so existing projects keep linting until they are moved to the new path, and it will be removed after at least one minor release. `backstage-cli repo fix` rewrites the old require path in the `.eslintrc.js` files of all packages, so `yarn fix` moves a project to the new path in one step.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`e1de555`](https://github.com/backstage/backstage/commit/e1de555): The default Search Lifecycle filter now loads options from catalog facets instead of hardcoding `experimental` and `production`, so only lifecycle values that exist in the catalog are offered.

### `@backstage/e2e-test-utils` (0.1.2 → [0.1.3](../../changelogs/@backstage/e2e-test-utils.md#013))

#### 0.1.3

##### Patch Changes

- [`6f5b4ca`](https://github.com/backstage/backstage/commit/6f5b4ca): Replaced the direct dependency on `fs-extra` with built-in Node.js file system APIs.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/filter-predicates` (0.2.1 → [0.2.2](../../changelogs/@backstage/filter-predicates.md#022))

#### 0.2.2

##### Patch Changes

- [`fe41687`](https://github.com/backstage/backstage/commit/fe41687): Added options to `evaluateFilterPredicate` and `filterPredicateToFilterFunction` for strict comparisons. Set `case: 'strict'` to match strings exactly instead of ignoring letter case, and `coercion: 'strict'` to only match numbers with numbers. The defaults are unchanged.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/frontend-dynamic-feature-loader` (0.1.18 → [0.1.19](../../changelogs/@backstage/frontend-dynamic-feature-loader.md#0119))

#### 0.1.19

##### Patch Changes

- [`e68118c`](https://github.com/backstage/backstage/commit/e68118c): The generated OpenAPI request methods now accept an optional `AbortSignal` in their request options.

### `@backstage/integration-aws-node` (0.2.4 → [0.2.5](../../changelogs/@backstage/integration-aws-node.md#025))

#### 0.2.5

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/module-federation-common` (0.1.7 → [0.1.8](../../changelogs/@backstage/module-federation-common.md#018))

#### 0.1.8

##### Patch Changes

- [`a7a15d5`](https://github.com/backstage/backstage/commit/a7a15d5): Removed the React, React Router, Material UI and Emotion peer dependencies. The package only lists these libraries by name; the shared modules are imported and resolved from the app being built. Package managers no longer install them, or warn that they are missing, for the Backstage CLI.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-api-docs` (0.14.9 → [0.14.10](../../changelogs/@backstage/plugin-api-docs.md#01410))

#### 0.14.10

##### Patch Changes

- [`6aa16db`](https://github.com/backstage/backstage/commit/6aa16db): The API definition card now shows its error message with Backstage UI, and the API type title no longer uses Material UI. The package no longer depends on `@material-ui/lab`.
- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

### `@backstage/plugin-app` (0.6.1 → [0.6.2](../../changelogs/@backstage/plugin-app.md#062))

#### 0.6.2

##### Patch Changes

- [`ac76a9a`](https://github.com/backstage/backstage/commit/ac76a9a): Fixed configured page and sub-page titles being ignored when English (`en`) is selected. Other languages continue to use translations and their usual fallbacks.
- [`96b9610`](https://github.com/backstage/backstage/commit/96b9610): Declared runtime dependencies that were only available through hoisting, so these packages work with package managers that don't hoist dependencies, such as pnpm: `@remix-run/router` in `@backstage/plugin-app`, and `@babel/runtime`, `@codemirror/state` and `@codemirror/theme-one-dark` in `@backstage/plugin-scaffolder`, which `@uiw/react-codemirror` needs.
- [`c046db6`](https://github.com/backstage/backstage/commit/c046db6): The legacy React Aria router bridge now leaves absolute and protocol-relative link URLs to the browser instead of passing them to React Router's `navigate`. React Aria client-navigates same-origin absolute URLs, and since React Router 6.30.5 those resolved to broken in-app paths such as `/https:/example.com/page`.
- [`3ab90f0`](https://github.com/backstage/backstage/commit/3ab90f0): The built-in default icons no longer trigger the warning about icons registered as `IconComponent`. The warning now only lists icons from icon bundles.
- [`093ceb5`](https://github.com/backstage/backstage/commit/093ceb5): Fixed the app remounting when it is finalized after sign-in. App root wrappers and everything below them mounted twice, so their effects, such as data fetching, ran twice during startup.
- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/plugin-app-backend` (0.5.20 → [0.5.21](../../changelogs/@backstage/plugin-app-backend.md#0521))

#### 0.5.21

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-app-module-user-settings` (0.1.4 → [0.1.5](../../changelogs/@backstage/plugin-app-module-user-settings.md#015))

#### 0.1.5

##### Patch Changes

- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): Added peer dependencies on `react`, `react-dom` and `react-router-dom`, and an optional peer dependency on `@types/react`. The package's dependencies already required them from the app.

### `@backstage/plugin-app-node` (0.1.51 → [0.1.52](../../changelogs/@backstage/plugin-app-node.md#0152))

#### 0.1.52

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-atlassian-provider` (0.5.1 → [0.5.2](../../changelogs/@backstage/plugin-auth-backend-module-atlassian-provider.md#052))

#### 0.5.2

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-auth0-provider` (0.4.8 → [0.4.9](../../changelogs/@backstage/plugin-auth-backend-module-auth0-provider.md#049))

#### 0.4.9

##### Patch Changes

- [`7637e40`](https://github.com/backstage/backstage/commit/7637e40): The Auth0 provider now includes the configured domain in the cache key used for profiles fetched during token refresh, so that environments pointing at different Auth0 tenants no longer share cached profile entries.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-azure-easyauth-provider` (0.2.26 → [0.2.27](../../changelogs/@backstage/plugin-auth-backend-module-azure-easyauth-provider.md#0227))

#### 0.2.27

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-bitbucket-provider` (0.3.21 → [0.3.22](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-provider.md#0322))

#### 0.3.22

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-bitbucket-server-provider` (0.2.21 → [0.2.22](../../changelogs/@backstage/plugin-auth-backend-module-bitbucket-server-provider.md#0222))

#### 0.2.22

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-cloudflare-access-provider` (0.5.3 → [0.5.4](../../changelogs/@backstage/plugin-auth-backend-module-cloudflare-access-provider.md#054))

#### 0.5.4

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`f779de5`](https://github.com/backstage/backstage/commit/f779de5): The Cloudflare Access auth provider now caches the user identity information fetched from Cloudflare per access token rather than per user, and no longer than one minute or until the token expires. This makes sure that changes to the identity, such as group membership, are reflected when users sign in again with a new token.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-gcp-iap-provider` (0.4.21 → [0.4.22](../../changelogs/@backstage/plugin-auth-backend-module-gcp-iap-provider.md#0422))

#### 0.4.22

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-github-provider` (0.5.9 → [0.5.10](../../changelogs/@backstage/plugin-auth-backend-module-github-provider.md#0510))

#### 0.5.10

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-gitlab-provider` (0.4.9 → [0.4.10](../../changelogs/@backstage/plugin-auth-backend-module-gitlab-provider.md#0410))

#### 0.4.10

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-google-provider` (0.3.21 → [0.3.22](../../changelogs/@backstage/plugin-auth-backend-module-google-provider.md#0322))

#### 0.3.22

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-guest-provider` (0.2.25 → [0.2.26](../../changelogs/@backstage/plugin-auth-backend-module-guest-provider.md#0226))

#### 0.2.26

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-microsoft-provider` (0.3.21 → [0.3.22](../../changelogs/@backstage/plugin-auth-backend-module-microsoft-provider.md#0322))

#### 0.3.22

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`7c7d7f9`](https://github.com/backstage/backstage/commit/7c7d7f9): Added support for authenticating the App Registration with a certificate instead of a client secret. Configure either `clientCertificate` (PEM including the private key) or `clientCertificatePath` in place of `clientSecret`; the provider then sends a certificate-signed client assertion (`private_key_jwt`) when exchanging authorization codes and refreshing tokens.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-oauth2-provider` (0.4.21 → [0.4.22](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-provider.md#0422))

#### 0.4.22

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-oauth2-proxy-provider` (0.3.5 → [0.3.6](../../changelogs/@backstage/plugin-auth-backend-module-oauth2-proxy-provider.md#036))

#### 0.3.6

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-oidc-provider` (0.4.23 → [0.4.24](../../changelogs/@backstage/plugin-auth-backend-module-oidc-provider.md#0424))

#### 0.4.24

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-okta-provider` (0.2.21 → [0.2.22](../../changelogs/@backstage/plugin-auth-backend-module-okta-provider.md#0222))

#### 0.2.22

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-onelogin-provider` (0.3.21 → [0.3.22](../../changelogs/@backstage/plugin-auth-backend-module-onelogin-provider.md#0322))

#### 0.3.22

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-openshift-provider` (0.1.13 → [0.1.14](../../changelogs/@backstage/plugin-auth-backend-module-openshift-provider.md#0114))

#### 0.1.14

##### Patch Changes

- This provider now requires Zod 4.2 or later for its sign-in resolver option schemas. Existing sign-in resolver configuration in `app-config.yaml` stays the same.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-pinniped-provider` (0.3.20 → [0.3.21](../../changelogs/@backstage/plugin-auth-backend-module-pinniped-provider.md#0321))

#### 0.3.21

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-backend-module-vmware-cloud-provider` (0.5.20 → [0.5.21](../../changelogs/@backstage/plugin-auth-backend-module-vmware-cloud-provider.md#0521))

#### 0.5.21

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-auth-react` (0.1.33 → [0.1.34](../../changelogs/@backstage/plugin-auth-react.md#0134))

#### 0.1.34

##### Patch Changes

- [`54bc2c7`](https://github.com/backstage/backstage/commit/54bc2c7): The retry button that `CookieAuthRefreshProvider` shows when a cookie refresh fails now uses Backstage UI. The package no longer depends on Material UI.

### `@backstage/plugin-bitbucket-cloud-common` (0.3.15 → [0.3.16](../../changelogs/@backstage/plugin-bitbucket-cloud-common.md#0316))

#### 0.3.16

##### Patch Changes

- [`28d1ddb`](https://github.com/backstage/backstage/commit/28d1ddb): Added `BitbucketCloudClient.withSignal`, which returns a client that aborts its requests when the given `AbortSignal` is aborted.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-ai-model` (0.1.6 → [0.1.7](../../changelogs/@backstage/plugin-catalog-backend-module-ai-model.md#017))

#### 0.1.7

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-aws` (0.4.30 → [0.4.31](../../changelogs/@backstage/plugin-catalog-backend-module-aws.md#0431))

#### 0.4.31

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-azure` (0.3.25 → [0.3.26](../../changelogs/@backstage/plugin-catalog-backend-module-azure.md#0326))

#### 0.3.26

##### Patch Changes

- [`38fefdd`](https://github.com/backstage/backstage/commit/38fefdd): Catalog locations constructed by the Azure DevOps catalog module — the entity provider, the `azure-discovery` location processor, and the webhook-driven SCM events — now encode the repository file path as a URL query parameter value. Previously, file names containing characters that are special in a URL query string (such as `&`, `#`, or `=`) could produce a location URL that points at a different file or branch than the one that was discovered. Because the `azure-discovery` processor emitted its locations without any encoding before, locations of that processor for files or branches whose names contain spaces, `+`, or non-ASCII characters change once on upgrade.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-backstage-openapi` (0.5.20 → [0.5.21](../../changelogs/@backstage/plugin-catalog-backend-module-backstage-openapi.md#0521))

#### 0.5.21

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`39115a9`](https://github.com/backstage/backstage/commit/39115a9): The scheduled refreshes of the Gerrit, Gitea, PuppetDB and Backstage OpenAPI entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-bitbucket-cloud` (0.5.17 → [0.5.18](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-cloud.md#0518))

#### 0.5.18

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`28d1ddb`](https://github.com/backstage/backstage/commit/28d1ddb): The scheduled refreshes of the Bitbucket Cloud and Bitbucket Server entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-bitbucket-server` (0.5.17 → [0.5.18](../../changelogs/@backstage/plugin-catalog-backend-module-bitbucket-server.md#0518))

#### 0.5.18

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`28d1ddb`](https://github.com/backstage/backstage/commit/28d1ddb): The scheduled refreshes of the Bitbucket Cloud and Bitbucket Server entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-gcp` (0.3.25 → [0.3.26](../../changelogs/@backstage/plugin-catalog-backend-module-gcp.md#0326))

#### 0.3.26

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-gerrit` (0.3.20 → [0.3.21](../../changelogs/@backstage/plugin-catalog-backend-module-gerrit.md#0321))

#### 0.3.21

##### Patch Changes

- [`6f5b4ca`](https://github.com/backstage/backstage/commit/6f5b4ca): Replaced the direct dependency on `fs-extra` with built-in Node.js file system APIs.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`39115a9`](https://github.com/backstage/backstage/commit/39115a9): The scheduled refreshes of the Gerrit, Gitea, PuppetDB and Backstage OpenAPI entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-gitea` (0.1.18 → [0.1.19](../../changelogs/@backstage/plugin-catalog-backend-module-gitea.md#0119))

#### 0.1.19

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`39115a9`](https://github.com/backstage/backstage/commit/39115a9): The scheduled refreshes of the Gerrit, Gitea, PuppetDB and Backstage OpenAPI entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-github` (0.14.3 → [0.14.4](../../changelogs/@backstage/plugin-catalog-backend-module-github.md#0144))

#### 0.14.4

##### Patch Changes

- [`2072cfb`](https://github.com/backstage/backstage/commit/2072cfb): The GitHub org users query now fetches each user's profile `location`. The default user transformer stores it in the `github.com/user-location` annotation when it is set.
- [`e79d2b0`](https://github.com/backstage/backstage/commit/e79d2b0): Updated the `@octokit/rest` dependency to `^20.1.2`.
- [`3cf98c0`](https://github.com/backstage/backstage/commit/3cf98c0): Catalog location URLs and refresh keys built by the GitHub entity provider now percent-encode the committed file paths and branch names, including the repository's default branch, that they are constructed from, and file paths or branch names that contain `.` or `..` segments are ignored.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-github-org` (0.3.28 → [0.3.29](../../changelogs/@backstage/plugin-catalog-backend-module-github-org.md#0329))

#### 0.3.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-gitlab` (0.8.11 → [0.8.12](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab.md#0812))

#### 0.8.12

##### Patch Changes

- [`3284233`](https://github.com/backstage/backstage/commit/3284233): Fixed the `GitlabDiscoveryEntityProvider` ignoring push events when `entityFilename` contains a directory, for example `.backstage/catalog-info.yaml`. When `entityFilename` contains a directory, files in pushed commits are now matched against the full path from the repository root, so nested copies such as `services/a/.backstage/catalog-info.yaml` are not picked up. Plain filenames like `catalog-info.yaml` behave as before.
- [`42d01b4`](https://github.com/backstage/backstage/commit/42d01b4): Added a `skipReposMarkedForDeletion` option to the GitLab discovery provider (and the legacy `GitLabDiscoveryProcessor`). When set to `true`, projects that GitLab has marked for deletion (i.e. that report a non-empty `marked_for_deletion_on` value) are skipped during discovery. Defaults to `false`, so existing catalogs are unaffected.

  Enabling this option causes the discovery API call to omit `simple=true`, since the deletion marker is not returned in the simple GitLab project response.

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`ed1470b`](https://github.com/backstage/backstage/commit/ed1470b): The scheduled refreshes of the GitLab entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-gitlab-org` (0.2.27 → [0.2.28](../../changelogs/@backstage/plugin-catalog-backend-module-gitlab-org.md#0228))

#### 0.2.28

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-incremental-ingestion` (0.9.1 → [0.9.2](../../changelogs/@backstage/plugin-catalog-backend-module-incremental-ingestion.md#092))

#### 0.9.2

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-ldap` (0.13.0 → [0.13.1](../../changelogs/@backstage/plugin-catalog-backend-module-ldap.md#0131))

#### 0.13.1

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`39115a9`](https://github.com/backstage/backstage/commit/39115a9): The scheduled refresh of the LDAP entity provider now stops when the scheduler aborts the task, for example when it times out or the backend shuts down, and an aborted refresh no longer applies a partial result to the catalog. The `read` method of `LdapOrgEntityProvider` accepts an optional `signal` option for the same purpose.

### `@backstage/plugin-catalog-backend-module-logs` (0.1.28 → [0.1.29](../../changelogs/@backstage/plugin-catalog-backend-module-logs.md#0129))

#### 0.1.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-msgraph` (0.10.8 → [0.10.9](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph.md#0109))

#### 0.10.9

##### Patch Changes

- [`c772b5a`](https://github.com/backstage/backstage/commit/c772b5a): The default user transformer now stores the user's `jobTitle` and `officeLocation` in the `graph.microsoft.com/job-title` and `graph.microsoft.com/office-location` annotations when they are set. Both fields are already part of the default user query.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-msgraph-incremental` (0.1.6 → [0.1.7](../../changelogs/@backstage/plugin-catalog-backend-module-msgraph-incremental.md#017))

#### 0.1.7

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-openapi` (0.2.28 → [0.2.29](../../changelogs/@backstage/plugin-catalog-backend-module-openapi.md#0229))

#### 0.2.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-puppetdb` (0.2.28 → [0.2.29](../../changelogs/@backstage/plugin-catalog-backend-module-puppetdb.md#0229))

#### 0.2.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`39115a9`](https://github.com/backstage/backstage/commit/39115a9): The scheduled refreshes of the Gerrit, Gitea, PuppetDB and Backstage OpenAPI entity providers now stop when the scheduler aborts the task, for example when it times out or the backend shuts down. An aborted refresh no longer applies a partial result to the catalog.

### `@backstage/plugin-catalog-backend-module-scaffolder-entity-model` (0.2.26 → [0.2.27](../../changelogs/@backstage/plugin-catalog-backend-module-scaffolder-entity-model.md#0227))

#### 0.2.27

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend-module-unprocessed` (0.6.18 → [0.6.19](../../changelogs/@backstage/plugin-catalog-backend-module-unprocessed.md#0619))

#### 0.6.19

##### Patch Changes

- [`bc0e08e`](https://github.com/backstage/backstage/commit/bc0e08e): Pending and failed entities are now listed correctly when an entity has been deleted and created again.
- [`0de89aa`](https://github.com/backstage/backstage/commit/0de89aa): Declared the peer dependencies that their dependencies require, so these packages work with package managers that don't hoist dependencies, such as pnpm.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`a8a15b3`](https://github.com/backstage/backstage/commit/a8a15b3): Moved setup, configuration, and usage documentation to backstage.io and trimmed package README.

### `@backstage/plugin-catalog-import` (0.13.20 → [0.13.21](../../changelogs/@backstage/plugin-catalog-import.md#01321))

#### 0.13.21

##### Patch Changes

- [`e79d2b0`](https://github.com/backstage/backstage/commit/e79d2b0): Updated the `@octokit/rest` dependency to `^20.1.2`.

### `@backstage/plugin-catalog-unprocessed-entities` (0.2.37 → [0.2.38](../../changelogs/@backstage/plugin-catalog-unprocessed-entities.md#0238))

#### 0.2.38

##### Patch Changes

- [`c06f381`](https://github.com/backstage/backstage/commit/c06f381): The Unprocessed Entities plugin for the new frontend system is now available as the default export from `@backstage/plugin-catalog-unprocessed-entities`. Existing `/alpha` imports continue to work.
- [`a8a15b3`](https://github.com/backstage/backstage/commit/a8a15b3): Moved setup, configuration, and usage documentation to backstage.io and trimmed package README.

### `@backstage/plugin-config-schema` (0.1.86 → [0.1.87](../../changelogs/@backstage/plugin-config-schema.md#0187))

#### 0.1.87

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.
- [`58b73b1`](https://github.com/backstage/backstage/commit/58b73b1): Replaced the Material UI `Divider` with the Backstage UI `Separator` component. These packages now depend on `@backstage/ui`, so apps that render them need to load the Backstage UI stylesheet, which the default app templates already do.

### `@backstage/plugin-devtools` (0.1.45 → [0.1.46](../../changelogs/@backstage/plugin-devtools.md#0146))

#### 0.1.46

##### Patch Changes

- [`4f96aa9`](https://github.com/backstage/backstage/commit/4f96aa9): Migrated the scheduled tasks page in DevTools from Material UI to Backstage UI. You can still type a plugin ID that isn't in the configured list. Permission-denied indicators are keyboard accessible, and empty plugin results are exposed as status updates.
- [`0ef6b91`](https://github.com/backstage/backstage/commit/0ef6b91): Fixed README example to add new devtools tab by using SubPageBlueprints where it incorrectly used DevToolsContentBlueprint
- [`578799a`](https://github.com/backstage/backstage/commit/578799a): Migrate ExternalDependenciesContent to use the Backstage UI (BUI) Table component
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/plugin-devtools-backend` (0.5.23 → [0.5.24](../../changelogs/@backstage/plugin-devtools-backend.md#0524))

#### 0.5.24

##### Patch Changes

- [`6f5b4ca`](https://github.com/backstage/backstage/commit/6f5b4ca): Replaced the direct dependency on `fs-extra` with built-in Node.js file system APIs.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-devtools-common` (0.1.28 → [0.1.29](../../changelogs/@backstage/plugin-devtools-common.md#0129))

#### 0.1.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend` (0.6.8 → [0.6.9](../../changelogs/@backstage/plugin-events-backend.md#069))

#### 0.6.9

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-module-aws-sqs` (0.4.28 → [0.4.29](../../changelogs/@backstage/plugin-events-backend-module-aws-sqs.md#0429))

#### 0.4.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-module-azure` (0.3.0 → [0.3.1](../../changelogs/@backstage/plugin-events-backend-module-azure.md#031))

#### 0.3.1

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-module-bitbucket-cloud` (0.2.37 → [0.2.38](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-cloud.md#0238))

#### 0.2.38

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-module-bitbucket-server` (0.1.18 → [0.1.19](../../changelogs/@backstage/plugin-events-backend-module-bitbucket-server.md#0119))

#### 0.1.19

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-module-gerrit` (0.2.37 → [0.2.38](../../changelogs/@backstage/plugin-events-backend-module-gerrit.md#0238))

#### 0.2.38

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-module-github` (0.5.0 → [0.5.1](../../changelogs/@backstage/plugin-events-backend-module-github.md#051))

#### 0.5.1

##### Patch Changes

- [`d208437`](https://github.com/backstage/backstage/commit/d208437): Updated the `@octokit/webhooks-methods` dependency to `^4.1.0`.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-module-gitlab` (0.4.0 → [0.4.1](../../changelogs/@backstage/plugin-events-backend-module-gitlab.md#041))

#### 0.4.1

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-module-google-pubsub` (0.2.9 → [0.2.10](../../changelogs/@backstage/plugin-events-backend-module-google-pubsub.md#0210))

#### 0.2.10

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-module-kafka` (0.3.10 → [0.3.11](../../changelogs/@backstage/plugin-events-backend-module-kafka.md#0311))

#### 0.3.11

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-backend-test-utils` (0.1.61 → [0.1.62](../../changelogs/@backstage/plugin-events-backend-test-utils.md#0162))

#### 0.1.62

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-events-node` (0.5.0 → [0.5.1](../../changelogs/@backstage/plugin-events-node.md#051))

#### 0.5.1

##### Patch Changes

- [`e68118c`](https://github.com/backstage/backstage/commit/e68118c): The generated OpenAPI request methods now accept an optional `AbortSignal` in their request options.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-home` (0.9.12 → [0.9.13](../../changelogs/@backstage/plugin-home.md#0913))

#### 0.9.13

##### Patch Changes

- [`c2e4bbd`](https://github.com/backstage/backstage/commit/c2e4bbd): Form validation now uses a JSON Schema validator that doesn't generate code at runtime, so these forms no longer need `'unsafe-eval'` in your Content Security Policy. Validation error messages may be worded differently than before, and the `params` of validation errors now only include `missingProperty`, for missing required fields. The `email`, `uri`, `date`, `time`, `date-time`, `hostname`, `ipv4`, `ipv6`, `uuid` and `regex` formats are still checked, along with `color` and `data-url`, but less common formats such as `idn-email`, `iri` or `int32` are now ignored. Custom messages that templates set with the `errorMessage` keyword still work, including values inserted with JSON pointers such as `${/path}`.

### `@backstage/plugin-home-react` (0.1.44 → [0.1.45](../../changelogs/@backstage/plugin-home-react.md#0145))

#### 0.1.45

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

### `@backstage/plugin-kubernetes` (0.12.25 → [0.12.26](../../changelogs/@backstage/plugin-kubernetes.md#01226))

#### 0.12.26

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

### `@backstage/plugin-mcp-actions-backend` (0.2.4 → [0.2.5](../../changelogs/@backstage/plugin-mcp-actions-backend.md#025))

#### 0.2.5

##### Patch Changes

- [`6f8ca35`](https://github.com/backstage/backstage/commit/6f8ca35): Work that waits in a shared concurrency queue, and cleanup that runs when a streaming connection closes, now runs in the async context of the request it belongs to rather than that of an unrelated request. This keeps tracing and other async context consistent.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-notifications-backend` (0.6.11 → [0.6.12](../../changelogs/@backstage/plugin-notifications-backend.md#0612))

#### 0.6.12

##### Patch Changes

- [`c5d9945`](https://github.com/backstage/backstage/commit/c5d9945): Fixed sending a scoped broadcast notification that replaces an existing one, so the response now returns the ID of the stored notification instead of an ID that does not exist.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`d4b57cb`](https://github.com/backstage/backstage/commit/d4b57cb): The notifications backend now emits a `notification-create` audit event when a service sends a notification, recording the sending service, recipient type, requested entity references, and counts.

### `@backstage/plugin-notifications-backend-module-email` (0.3.27 → [0.3.28](../../changelogs/@backstage/plugin-notifications-backend-module-email.md#0328))

#### 0.3.28

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`9a54851`](https://github.com/backstage/backstage/commit/9a54851): The default email template now HTML-escapes notification descriptions and links, so markup in a notification is shown as text instead of being rendered in the email body. Line breaks in descriptions are kept. Custom template renderers still receive the raw notification data and must escape values themselves.

### `@backstage/plugin-notifications-backend-module-slack` (0.4.8 → [0.4.9](../../changelogs/@backstage/plugin-notifications-backend-module-slack.md#049))

#### 0.4.9

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-notifications-common` (0.2.6 → [0.2.7](../../changelogs/@backstage/plugin-notifications-common.md#027))

#### 0.2.7

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-notifications-node` (0.2.32 → [0.2.33](../../changelogs/@backstage/plugin-notifications-node.md#0233))

#### 0.2.33

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-org` (0.8.1 → [0.8.2](../../changelogs/@backstage/plugin-org.md#082))

#### 0.8.2

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.
- [`58b73b1`](https://github.com/backstage/backstage/commit/58b73b1): Replaced the Material UI `Divider` with the Backstage UI `Separator` component where it was used as a plain horizontal line, such as in `InfoCard`, `TabbedCard`, `BottomLink`, the scaffolder template cards and editor, and the search modal.

### `@backstage/plugin-permission-backend` (0.7.18 → [0.7.19](../../changelogs/@backstage/plugin-permission-backend.md#0719))

#### 0.7.19

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-permission-backend-module-allow-all-policy` (0.2.25 → [0.2.26](../../changelogs/@backstage/plugin-permission-backend-module-allow-all-policy.md#0226))

#### 0.2.26

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-permission-common` (0.9.13 → [0.9.14](../../changelogs/@backstage/plugin-permission-common.md#0914))

#### 0.9.14

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-permission-node` (0.11.6 → [0.11.7](../../changelogs/@backstage/plugin-permission-node.md#0117))

#### 0.11.7

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-permission-react` (0.5.7 → [0.5.8](../../changelogs/@backstage/plugin-permission-react.md#058))

#### 0.5.8

##### Patch Changes

- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): Added `react-router-dom` (`^6.30.2`) as a peer dependency. Their dependencies already required it from the app, and declaring it lets package managers that don't hoist dependencies, such as pnpm, pass the app's copy on.

### `@backstage/plugin-proxy-backend` (0.6.20 → [0.6.21](../../changelogs/@backstage/plugin-proxy-backend.md#0621))

#### 0.6.21

##### Patch Changes

- [`0de89aa`](https://github.com/backstage/backstage/commit/0de89aa): Declared the peer dependencies that their dependencies require, so these packages work with package managers that don't hoist dependencies, such as pnpm.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-proxy-node` (0.1.21 → [0.1.22](../../changelogs/@backstage/plugin-proxy-node.md#0122))

#### 0.1.22

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-azure` (0.2.28 → [0.2.29](../../changelogs/@backstage/plugin-scaffolder-backend-module-azure.md#0229))

#### 0.2.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-bitbucket-cloud` (0.3.13 → [0.3.14](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-cloud.md#0314))

#### 0.3.14

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-bitbucket-server` (0.2.28 → [0.2.29](../../changelogs/@backstage/plugin-scaffolder-backend-module-bitbucket-server.md#0229))

#### 0.2.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-confluence-to-markdown` (0.3.28 → [0.3.29](../../changelogs/@backstage/plugin-scaffolder-backend-module-confluence-to-markdown.md#0329))

#### 0.3.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-cookiecutter` (0.3.29 → [0.3.30](../../changelogs/@backstage/plugin-scaffolder-backend-module-cookiecutter.md#0330))

#### 0.3.30

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-gcp` (0.3.0 → [0.3.1](../../changelogs/@backstage/plugin-scaffolder-backend-module-gcp.md#031))

#### 0.3.1

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-gerrit` (0.2.27 → [0.2.28](../../changelogs/@backstage/plugin-scaffolder-backend-module-gerrit.md#0228))

#### 0.2.28

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-gitea` (0.2.27 → [0.2.28](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitea.md#0228))

#### 0.2.28

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-github` (0.10.4 → [0.10.5](../../changelogs/@backstage/plugin-scaffolder-backend-module-github.md#0105))

#### 0.10.5

##### Patch Changes

- [`4f5271b`](https://github.com/backstage/backstage/commit/4f5271b): Updated `octokit-plugin-create-pull-request` to `^6.0.1`. The `publish:github:pull-request` action now uses a named GraphQL query when looking up existing pull requests.
- [`d208437`](https://github.com/backstage/backstage/commit/d208437): Updated `@octokit/webhooks` to `^12.3.2`. The `github:webhook` action now accepts six additional events: `branch_protection_configuration`, `custom_property`, `custom_property_values`, `deployment_protection_rule`, `deployment_review`, and `secret_scanning_alert_location`.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-gitlab` (0.12.4 → [0.12.5](../../changelogs/@backstage/plugin-scaffolder-backend-module-gitlab.md#0125))

#### 0.12.5

##### Patch Changes

- [`82bab42`](https://github.com/backstage/backstage/commit/82bab42): `gitlab:group:ensureExists`: allow owner to be an existing GitLab user namespace when no subgroups are requested (updating the `groupId` output description to clarify it can also hold the user namespace id), and fail with a descriptive error if subgroups are specified under a personal namespace.
- [`91f7410`](https://github.com/backstage/backstage/commit/91f7410): Fixed `publish:gitlab:merge-request` failing with `The branch creation failed because the branch already exists at: ...` when a scaffolder task is retried with experimental task recovery enabled. A retried task now reuses the branch and the merge request that its first attempt created, instead of failing at a step that had already done its job, and it no longer tries to create a branch that was deleted in between. The step keeps the outputs of the original run, so the following steps still see the original merge request. A task that is not being retried is unaffected, including the error you get for a branch that the task did not create itself.
- [`bd97c92`](https://github.com/backstage/backstage/commit/bd97c92): Added an optional `squash` input to the `publish:gitlab:merge-request` action to control whether commits are squashed when the merge request is merged. When omitted, the GitLab project's squash setting is respected.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-notifications` (0.1.28 → [0.1.29](../../changelogs/@backstage/plugin-scaffolder-backend-module-notifications.md#0129))

#### 0.1.29

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-rails` (0.5.27 → [0.5.28](../../changelogs/@backstage/plugin-scaffolder-backend-module-rails.md#0528))

#### 0.5.28

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-sentry` (0.4.2 → [0.4.3](../../changelogs/@backstage/plugin-scaffolder-backend-module-sentry.md#043))

#### 0.4.3

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-workspace-database` (0.1.2 → [0.1.3](../../changelogs/@backstage/plugin-scaffolder-backend-module-workspace-database.md#013))

#### 0.1.3

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-backend-module-yeoman` (0.4.28 → [0.4.29](../../changelogs/@backstage/plugin-scaffolder-backend-module-yeoman.md#0429))

#### 0.4.29

##### Patch Changes

- [`0de89aa`](https://github.com/backstage/backstage/commit/0de89aa): Declared the peer dependencies that their dependencies require, so these packages work with package managers that don't hoist dependencies, such as pnpm.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`0de89aa`](https://github.com/backstage/backstage/commit/0de89aa): Moved `@backstage/plugin-scaffolder-node-test-utils` to the development dependencies, since only the tests use it.

### `@backstage/plugin-scaffolder-node-test-utils` (0.3.17 → [0.3.18](../../changelogs/@backstage/plugin-scaffolder-node-test-utils.md#0318))

#### 0.3.18

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-search-backend-module-catalog` (0.3.21 → [0.3.22](../../changelogs/@backstage/plugin-search-backend-module-catalog.md#0322))

#### 0.3.22

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-search-backend-module-explore` (0.3.20 → [0.3.21](../../changelogs/@backstage/plugin-search-backend-module-explore.md#0321))

#### 0.3.21

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`3a28837`](https://github.com/backstage/backstage/commit/3a28837): Updated dependency `@backstage-community/plugin-explore-common` to `^0.16.0`.

### `@backstage/plugin-search-backend-module-pg` (0.5.61 → [0.5.62](../../changelogs/@backstage/plugin-search-backend-module-pg.md#0562))

#### 0.5.62

##### Patch Changes

- [`9ca2bb9`](https://github.com/backstage/backstage/commit/9ca2bb9): Removed the runtime dependency on `lodash`, which was only used in tests.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-search-backend-module-stack-overflow-collator` (0.3.26 → [0.3.27](../../changelogs/@backstage/plugin-search-backend-module-stack-overflow-collator.md#0327))

#### 0.3.27

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-search-backend-module-techdocs` (0.4.20 → [0.4.21](../../changelogs/@backstage/plugin-search-backend-module-techdocs.md#0421))

#### 0.4.21

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`e1b3b7e`](https://github.com/backstage/backstage/commit/e1b3b7e): TechDocs search results use `techdocs.entity.read` when `techdocs.experimentalTechdocsPermissions` is enabled.

### `@backstage/plugin-signals-backend` (0.3.21 → [0.3.22](../../changelogs/@backstage/plugin-signals-backend.md#0322))

#### 0.3.22

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-signals-node` (0.2.7 → [0.2.8](../../changelogs/@backstage/plugin-signals-node.md#028))

#### 0.2.8

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-techdocs-backend-module-zensical` (0.1.2 → [0.1.3](../../changelogs/@backstage/plugin-techdocs-backend-module-zensical.md#013))

#### 0.1.3

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-techdocs-common` (0.1.3 → [0.1.4](../../changelogs/@backstage/plugin-techdocs-common.md#014))

#### 0.1.4

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`e1b3b7e`](https://github.com/backstage/backstage/commit/e1b3b7e): Added a `techdocs.entity.read` permission, available from the `/alpha` entry point as `techdocsEntityReadPermission` and included in `techdocsPermissions`, which allows access to documentation to be restricted further than access to the catalog entity it belongs to.

  Also added a well-known `backstage.io/techdocs-visibility` annotation that can be used to mark an entity's documentation as restricted.

### `@backstage/plugin-user-settings-backend` (0.4.9 → [0.4.10](../../changelogs/@backstage/plugin-user-settings-backend.md#0410))

#### 0.4.10

##### Patch Changes

- [`6f8ca35`](https://github.com/backstage/backstage/commit/6f8ca35): Work that waits in a shared concurrency queue, and cleanup that runs when a streaming connection closes, now runs in the async context of the request it belongs to rather than that of an unrelated request. This keeps tracing and other async context consistent.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-user-settings-common` (0.1.0 → [0.1.1](../../changelogs/@backstage/plugin-user-settings-common.md#011))

#### 0.1.1

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/theme` (0.7.4 → [0.7.5](../../changelogs/@backstage/theme.md#075))

#### 0.7.5

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

### `@backstage/ui` (0.20.0 → [0.20.1](../../changelogs/@backstage/ui.md#0201))

#### 0.20.1

##### Patch Changes

- [`5ff6b8a`](https://github.com/backstage/backstage/commit/5ff6b8a): Fixed column titles in `Table` being truncated unnecessarily. The sort indicator of sortable columns now only takes up space while the column header is hovered, focused via keyboard, or actively sorted, so titles that fit the column stay fully visible.
- [`3e7b88d`](https://github.com/backstage/backstage/commit/3e7b88d): Added support for resizing BUI table columns with a pointer or keyboard through the new `isResizable` column option.

  When composing a table from primitives, wrap `TableRoot` in the exported `ResizableTableContainer` to use resizable columns.

  **Affected components:** Table

- [`e553e0b`](https://github.com/backstage/backstage/commit/e553e0b): Added `PreviewTrigger` for interactive popovers that open on hover, keyboard focus, or long press, with configurable opening and closing delays.

  **Affected components:** Popover, PreviewTrigger

- [`1c341a3`](https://github.com/backstage/backstage/commit/1c341a3): Added a `Separator` component that draws a thin line between content. Use it horizontally between stacked sections, or vertically between items placed side by side. It accepts margin utility props for spacing and is announced as a separator by assistive technologies.

  ```tsx
  import { Flex, Separator, Text } from '@backstage/ui';

  <Flex direction="column">
    <Text>Overview</Text>
    <Separator my="4" />
    <Text>Details</Text>
  </Flex>;
  ```

  **Affected components:** Separator

## Other minor version bumps

### `@backstage/backend-test-utils` (1.12.0 → [1.13.0](../../changelogs/@backstage/backend-test-utils.md#1130))

#### 1.13.0

##### Minor Changes

- [`4d72f49`](https://github.com/backstage/backstage/commit/4d72f49): PostgreSQL test IDs such as `POSTGRES_18` now use a matching installation of `embedded-postgres` or a versioned npm alias such as `embedded-postgres-18`. Configured connection strings take precedence, and Docker remains the fallback for other versions. When tests run as root, the embedded server runs as an existing unprivileged user. If an installed `embedded-postgres` has a different major version than a requested ID and Docker is disabled, that ID is skipped with a warning that explains how to install a matching version.

  Test teardown waits for embedded PostgreSQL to stop and for its temporary directory to be removed. If the test process exits unexpectedly, a detached helper finishes that cleanup in the background.

##### Patch Changes

- [`f7ba9b2`](https://github.com/backstage/backstage/commit/f7ba9b2): Updated dependency `better-sqlite3` to `^13.2.0`. That line ships prebuilt binaries for each platform, so test databases that use SQLite install without downloading or building anything.
- [`9a0f1af`](https://github.com/backstage/backstage/commit/9a0f1af): Test databases created by `TestDatabases` now close idle connections after a quarter of a second instead of five seconds. Test files that create many databases no longer keep large numbers of idle connections open, which could exceed the database server's connection limit and fail tests with errors such as `sorry, too many clients already`.
- [`128a636`](https://github.com/backstage/backstage/commit/128a636): MySQL test databases now allow the client to retrieve the server's public key, which is needed to authenticate against MySQL 8 without TLS since `mysql2` 3.26. The minimum supported `mysql2` version is now 3.26.0, the first version that supports this option.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/frontend-plugin-api` (1.0.0 → [1.1.0](../../changelogs/@backstage/frontend-plugin-api.md#110))

#### 1.1.0

##### Minor Changes

- [`8b7ece0`](https://github.com/backstage/backstage/commit/8b7ece0): Added an optional `preserveLocation` option to `IdentityApi.signOut` that requests that the app navigates back to the current location after signing out.

##### Patch Changes

- [`ac76a9a`](https://github.com/backstage/backstage/commit/ac76a9a): Fixed configured page and sub-page titles being ignored when English (`en`) is selected. Other languages continue to use translations and their usual fallbacks.
- [`1a0a67f`](https://github.com/backstage/backstage/commit/1a0a67f): Pages that declare a `loader` now display sub-pages attached to their `pages` input instead of silently ignoring them. The loader's content is shown at the page's index route and as the first tab, ahead of the attached sub-pages, and the index route no longer redirects to the first sub-page.

### `@backstage/integration` (2.3.0 → [2.4.0](../../changelogs/@backstage/integration.md#240))

#### 2.4.0

##### Minor Changes

- [`1f44c7e`](https://github.com/backstage/backstage/commit/1f44c7e): SCM URLs whose repository, owner, or reference parts contain path traversal or URL query and fragment delimiter sequences are now rejected by the SCM URL helpers, and the Bitbucket Cloud and Server default branch lookups now apply the same validation.

##### Patch Changes

- [`dda0106`](https://github.com/backstage/backstage/commit/dda0106): Fixed relative paths being resolved outside of the repository for Bitbucket Server URLs that point at the repository root without a `/browse/` path, such as `https://bitbucket.example.com/projects/PROJ/repos/repo`, or with a bare `/browse` path, such as `https://bitbucket.example.com/projects/PROJ/repos/repo/browse`. These are now resolved against the repository content, which fixes reading files relative to entity source locations in that format.
- [`b053d1b`](https://github.com/backstage/backstage/commit/b053d1b): Gitea location URLs are now rejected when their repository path contains traversal sequences or URL query and fragment delimiters.
- [`84bf4e5`](https://github.com/backstage/backstage/commit/84bf4e5): The Gerrit and Bitbucket Cloud URL readers now derive the base of their request URLs from the parsed URL rather than from the raw URL string.
- [`42de49e`](https://github.com/backstage/backstage/commit/42de49e): When `allowedInstallationOwners` is configured for a GitHub App, installations owned by other accounts are now left out when enumerating the app's installations. This makes the enumeration consistent with how the list is already enforced when installation tokens are issued, so that consumers deriving organizations from the app's installations, such as catalog providers, only see the allowed ones.
- [`0c3aaef`](https://github.com/backstage/backstage/commit/0c3aaef): Updated the `@octokit/auth-app` dependency to `^6.1.4`.
- [`c6ca344`](https://github.com/backstage/backstage/commit/c6ca344): When `allowedInstallationOwners` is configured for a GitHub App, the `publicAccess` token fallback now only mints its token from an installation owned by one of the allowed accounts, instead of using the first available installation. This makes the fallback consistent with how the list is already enforced when installation tokens are issued, so that the fallback is always served by an installation within the allow list.
- [`2152447`](https://github.com/backstage/backstage/commit/2152447): Fixed resolving root-relative URLs against a base URL that contains percent-encoded characters, such as `%20`.
- [`e79d2b0`](https://github.com/backstage/backstage/commit/e79d2b0): Updated the `@octokit/rest` dependency to `^20.1.2`.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-catalog-backend` (4.0.6 → [4.1.0](../../changelogs/@backstage/plugin-catalog-backend.md#410))

#### 4.1.0

##### Minor Changes

- [`1f41970`](https://github.com/backstage/backstage/commit/1f41970): The `get-catalog-model-description` action now includes the JSON schema of each entity kind, along with the relation fields that generate relations. The action also accepts an optional `query` predicate, using the same predicate syntax as the `query-catalog-entities` action, to narrow the output to specific kinds, relations, annotations, labels, or tags.

##### Patch Changes

- [`6f8ca35`](https://github.com/backstage/backstage/commit/6f8ca35): Work that waits in a shared concurrency queue, and cleanup that runs when a streaming connection closes, now runs in the async context of the request it belongs to rather than that of an unrelated request. This keeps tracing and other async context consistent.
- [`54f26f0`](https://github.com/backstage/backstage/commit/54f26f0): Entity validation errors, such as those reported during processing or by the validate entity endpoint, are now worded differently, since `@backstage/catalog-model` no longer uses `ajv`.
- [`e849f62`](https://github.com/backstage/backstage/commit/e849f62): Made the total item count of sorted `queryEntities` requests faster when sorting by `metadata.name`, `metadata.uid` or `kind`. Every entity has exactly one search row for these fields, so the count now only looks for the rare entities whose value was too long to index, instead of checking every matching entity for a value. In measurements on PostgreSQL, broad counts were 2 to 4 times faster, with the same totals.
- [`413604e`](https://github.com/backstage/backstage/commit/413604e): Made sorted `queryEntities` pages after the first much faster on PostgreSQL. The cursor condition now also bounds the sort value on its own, so the ordered scan starts at the cursor instead of at the first value and discarding everything before it. In the measured workloads, late pages of small and medium size were 3 to 150 times faster, and no longer got slower the further into the result set they were. Paging through a large group of entities that share the same sort value can still get slower with depth, since the bound skips earlier sort values but not earlier entities within a tie.
- [`bc0e08e`](https://github.com/backstage/backstage/commit/bc0e08e): Deleting an entity now leaves an internal tombstone in place of its published row, as groundwork for future catalog change tracking. Deleted entities still disappear from all catalog APIs, but only once the deletion has been processed in the background, usually within seconds, rather than immediately. An entity that is deleted and later created again still gets a new `metadata.uid`.
- [`c95b71c`](https://github.com/backstage/backstage/commit/c95b71c): Made stitching of entities with very many relations or search rows much faster on PostgreSQL. It no longer depends on sorts in the database collation, which could take tens of seconds per stitch for an entity with a hundred thousand relations or more.

  Relations in stitched entities are now ordered by plain code unit comparison on every database, instead of by the database collation. Where this changes the order of an entity's relations, that entity is written once more on its next stitch.

- [`ecde8cd`](https://github.com/backstage/backstage/commit/ecde8cd): The `PUT /locations/:id` endpoint now requires the `catalog.location.delete` permission in addition to `catalog.location.create`. Updating a location that changes its target replaces the location and re-registers the entities that it holds, so it requires the same permissions as the equivalent delete and create operations. Make sure that your permission policies grant `catalog.location.delete` to users who need to update locations.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder-react` (3.0.0 → [3.1.0](../../changelogs/@backstage/plugin-scaffolder-react.md#310))

#### 3.1.0

##### Minor Changes

- [`4595cd3`](https://github.com/backstage/backstage/commit/4595cd3): The review step now masks a field whenever any parameter step marks it as a password or secret, or sets a review mask for it. This includes steps hidden by a `when` condition, and no longer depends on which step declares the field first.

  Custom review step components now also receive the complete form state as `schemaFormState` and all parameter steps, including hidden ones, as `allSteps`. Forward these to `ReviewState` as `schemaFormState` and `maskSchemas` to keep the same masking behavior as the built-in review step. The steps passed to custom review step components are now typed with their `title`, so they can be passed to `ReviewState` as `schemas` without a type error. Code that builds these props by hand, for example in tests, now needs to include a `title` for each step.

##### Patch Changes

- [`60d4ce3`](https://github.com/backstage/backstage/commit/60d4ce3): Fixed the BUI ObjectFieldTemplate so that a description defined on a Scaffolder parameter step is rendered, matching MUI theme behavior.
- [`47b70fb`](https://github.com/backstage/backstage/commit/47b70fb): Fixed custom field validation for array fields with object items, where validators received the whole array instead of the individual item's field value. Validation errors, including those for fields added through `dependencies`, are now reported on the array item they belong to.

  If you have a custom field validator that worked around the old behavior by checking whether its input was an array, update it to expect the single field value instead. Otherwise it may start reporting errors for valid input.

- [`c2e4bbd`](https://github.com/backstage/backstage/commit/c2e4bbd): Form validation now uses a JSON Schema validator that doesn't generate code at runtime, so these forms no longer need `'unsafe-eval'` in your Content Security Policy. Validation error messages may be worded differently than before, and the `params` of validation errors now only include `missingProperty`, for missing required fields. The `email`, `uri`, `date`, `time`, `date-time`, `hostname`, `ipv4`, `ipv6`, `uuid` and `regex` formats are still checked, along with `color` and `data-url`, but less common formats such as `idn-email`, `iri` or `int32` are now ignored. Custom messages that templates set with the `errorMessage` keyword still work, including values inserted with JSON pointers such as `${/path}`.
- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): Removed the `react-router` peer dependency. The package now uses `react-router-dom` like the other Backstage plugins, so apps no longer need to provide `react-router` separately.
- [`58b73b1`](https://github.com/backstage/backstage/commit/58b73b1): Replaced the Material UI `Divider` with the Backstage UI `Separator` component where it was used as a plain horizontal line, such as in `InfoCard`, `TabbedCard`, `BottomLink`, the scaffolder template cards and editor, and the search modal.

### `@backstage/plugin-search-react` (1.12.0 → [1.13.0](../../changelogs/@backstage/plugin-search-react.md#1130))

#### 1.13.0

##### Minor Changes

- [`9ab70f5`](https://github.com/backstage/backstage/commit/9ab70f5): Search result types can now be registered using the stable `SearchFilterResultTypeBlueprint` export from `@backstage/plugin-search-react`. Existing `/alpha` imports continue to work.

### `@backstage/plugin-techdocs-backend` (2.4.3 → [2.5.0](../../changelogs/@backstage/plugin-techdocs-backend.md#250))

#### 2.5.0

##### Minor Changes

- [`e1b3b7e`](https://github.com/backstage/backstage/commit/e1b3b7e): Added opt-in support for restricting documentation access with the new `techdocs.entity.read` permission, enabled by `techdocs.experimentalTechdocsPermissions`. When enabled, documentation requires both `catalog.entity.read` and `techdocs.entity.read`. See the [TechDocs permissions guide](https://backstage.io/docs/features/techdocs/how-to-guides#how-to-restrict-access-to-techdocs-using-permissions).

##### Patch Changes

- [`6f8ca35`](https://github.com/backstage/backstage/commit/6f8ca35): Work that waits in a shared concurrency queue, and cleanup that runs when a streaming connection closes, now runs in the async context of the request it belongs to rather than that of an unrelated request. This keeps tracing and other async context consistent.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`cbf2058`](https://github.com/backstage/backstage/commit/cbf2058): TechDocs now removes the source it downloads for `dir:` references once a build finishes. Previously these were left behind in `backend.workingDirectory` after every build of an entity registered from a URL location. Preparers can now return `shouldCleanPreparedDirectory` on `PreparerResponse` to decide this per build; when it is not set, `PreparerBase.shouldCleanPreparedDirectory()` is used as before.
- [`e1b3b7e`](https://github.com/backstage/backstage/commit/e1b3b7e): Fixed the entity check on documentation asset requests being skipped for paths that do not contain a well-formed entity triplet, and for paths using encoded separators, either of which could let such a request reach another entity's documentation. Those requests are now rejected.

### `@backstage/plugin-techdocs-node` (2.3.0 → [2.4.0](../../changelogs/@backstage/plugin-techdocs-node.md#240))

#### 2.4.0

##### Minor Changes

- [`cbf2058`](https://github.com/backstage/backstage/commit/cbf2058): TechDocs now removes the source it downloads for `dir:` references once a build finishes. Previously these were left behind in `backend.workingDirectory` after every build of an entity registered from a URL location. Preparers can now return `shouldCleanPreparedDirectory` on `PreparerResponse` to decide this per build; when it is not set, `PreparerBase.shouldCleanPreparedDirectory()` is used as before.

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`b3b3459`](https://github.com/backstage/backstage/commit/b3b3459): The AWS S3, Google Cloud Storage, Azure Blob Storage and OpenStack Swift publishers now reject generated documentation containing symbolic links that resolve outside the output directory, matching the existing check in the local publisher.
- [`f3efb83`](https://github.com/backstage/backstage/commit/f3efb83): Updated the default TechDocs container image to `spotify/techdocs:v1.3.0`, which includes `mkdocs-techdocs-core` v2.
- [`001fc63`](https://github.com/backstage/backstage/commit/001fc63): TechDocs now keeps the `draft_docs` setting in `mkdocs.yml` instead of removing it during generation. Sites that already set `draft_docs` will stop publishing their draft pages, which matches how MkDocs and Zensical handle drafts. Drafts still show up when previewing locally with `techdocs-cli serve`.

## Other patch version bumps

### `@backstage/backend-app-api` (1.9.0 → [1.9.1](../../changelogs/@backstage/backend-app-api.md#191))

#### 1.9.1

##### Patch Changes

- [`057b255`](https://github.com/backstage/backstage/commit/057b255): Fixed repeated shutdown signals causing the backend to exit before cleanup finishes. Process shutdown also waits for an explicit `backend.stop()` that is already in progress.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/backend-plugin-api` (1.12.0 → [1.12.1](../../changelogs/@backstage/backend-plugin-api.md#1121))

#### 1.12.1

##### Patch Changes

- [`fc36815`](https://github.com/backstage/backstage/commit/fc36815): The `addWebSocketHandler` documentation no longer says that upgrade handlers in Express routes must migrate, since such handlers work again. New upgrade handlers should still use `addWebSocketHandler`.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`82a5c6f`](https://github.com/backstage/backstage/commit/82a5c6f): Simplified the `SchedulerServiceTaskFunction` type to a single signature that receives an abort signal. Task functions that ignore the signal are still accepted.

### `@backstage/catalog-client` (1.16.4 → [1.16.5](../../changelogs/@backstage/catalog-client.md#1165))

#### 1.16.5

##### Patch Changes

- [`e68118c`](https://github.com/backstage/backstage/commit/e68118c): The generated OpenAPI request methods now accept an optional `AbortSignal` in their request options.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/catalog-model` (1.10.3 → [1.10.4](../../changelogs/@backstage/catalog-model.md#1104))

#### 1.10.4

##### Patch Changes

- [`74d84a6`](https://github.com/backstage/backstage/commit/74d84a6): Entity schema validation no longer generates code at runtime, and this package no longer depends on `ajv`. Validators from this package now work under a Content Security Policy without `'unsafe-eval'`, and importing the package no longer does any upfront validation work. Validation error messages are worded differently than before, so don't rely on their exact text. Unknown keywords in custom schemas are now ignored rather than rejected.

  Catalog model layers created with `createCatalogModelLayer` now run their builder on first use rather than when created, so errors in a layer definition are reported when the catalog model is compiled.

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/config` (1.3.11 → [1.3.12](../../changelogs/@backstage/config.md#1312))

#### 1.3.12

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/config-loader` (1.11.5 → [1.11.6](../../changelogs/@backstage/config-loader.md#1116))

#### 1.11.6

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/core-app-api` (1.20.8 → [1.20.9](../../changelogs/@backstage/core-app-api.md#1209))

#### 1.20.9

##### Patch Changes

- [`a518f65`](https://github.com/backstage/backstage/commit/a518f65): Added support for the `preserveLocation` option in `IdentityApi.signOut`, allowing `AutoLogout` to preserve deep links upon disconnected session expiry. Note that when `preserveLocation` is enabled (including on idle auto-logout), the configured `signOutTargetUrl` is skipped, so apps pointing `signOutTargetUrl` at a proxy logout endpoint will no longer end the proxy session on idle auto-logout.
- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.
- [`c046db6`](https://github.com/backstage/backstage/commit/c046db6): The legacy React Aria router bridge now leaves absolute and protocol-relative link URLs to the browser instead of passing them to React Router's `navigate`. React Aria client-navigates same-origin absolute URLs, and since React Router 6.30.5 those resolved to broken in-app paths such as `/https:/example.com/page`.
- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.

### `@backstage/errors` (1.4.0 → [1.4.1](../../changelogs/@backstage/errors.md#141))

#### 1.4.1

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/frontend-app-api` (1.0.1 → [1.0.2](../../changelogs/@backstage/frontend-app-api.md#102))

#### 1.0.2

##### Patch Changes

- [`fcca1d0`](https://github.com/backstage/backstage/commit/fcca1d0): Fixed sub-pages with an empty path not rendering for paths below them, such as a detail route inside an index tab. The catch-all route that every page gets is now ranked after the page's own sub-pages.

### `@backstage/frontend-test-utils` (1.0.0 → [1.0.1](../../changelogs/@backstage/frontend-test-utils.md#101))

#### 1.0.1

##### Patch Changes

- [`1dd1e39`](https://github.com/backstage/backstage/commit/1dd1e39): Added `react-router-dom` (`^6.30.2`) as a peer dependency. Their dependencies already required it from the app, and declaring it lets package managers that don't hoist dependencies, such as pnpm, pass the app's copy on.
- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.
- [`3dd223d`](https://github.com/backstage/backstage/commit/3dd223d): Removed unused runtime dependencies.

### `@backstage/integration-react` (1.3.0 → [1.3.1](../../changelogs/@backstage/integration-react.md#131))

#### 1.3.1

##### Patch Changes

- [`bc202d5`](https://github.com/backstage/backstage/commit/bc202d5): Fixed published type declarations that imported packages not declared as dependencies, which could fail to resolve with package managers that don't hoist dependencies, such as pnpm.

### `@backstage/plugin-catalog-common` (1.2.2 → [1.2.3](../../changelogs/@backstage/plugin-catalog-common.md#123))

#### 1.2.3

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-gateway-backend` (1.1.11 → [1.1.12](../../changelogs/@backstage/plugin-gateway-backend.md#1112))

#### 1.1.12

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-scaffolder` (1.41.0 → [1.41.1](../../changelogs/@backstage/plugin-scaffolder.md#1411))

#### 1.41.1

##### Patch Changes

- [`96b9610`](https://github.com/backstage/backstage/commit/96b9610): Declared runtime dependencies that were only available through hoisting, so these packages work with package managers that don't hoist dependencies, such as pnpm: `@remix-run/router` in `@backstage/plugin-app`, and `@babel/runtime`, `@codemirror/state` and `@codemirror/theme-one-dark` in `@backstage/plugin-scaffolder`, which `@uiw/react-codemirror` needs.
- [`47b70fb`](https://github.com/backstage/backstage/commit/47b70fb): Fixed the `MultiEntityPicker` field not validating entity refs in the new frontend system.
- [`c2e4bbd`](https://github.com/backstage/backstage/commit/c2e4bbd): Form validation now uses a JSON Schema validator that doesn't generate code at runtime, so these forms no longer need `'unsafe-eval'` in your Content Security Policy. Validation error messages may be worded differently than before, and the `params` of validation errors now only include `missingProperty`, for missing required fields. The `email`, `uri`, `date`, `time`, `date-time`, `hostname`, `ipv4`, `ipv6`, `uuid` and `regex` formats are still checked, along with `color` and `data-url`, but less common formats such as `idn-email`, `iri` or `int32` are now ignored. Custom messages that templates set with the `errorMessage` keyword still work, including values inserted with JSON pointers such as `${/path}`.
- [`35af22e`](https://github.com/backstage/backstage/commit/35af22e): Breadcrumb labels for the template editor pages and the template wizard fallback title in the new frontend system are now translatable through the scaffolder translation messages.
- [`58b73b1`](https://github.com/backstage/backstage/commit/58b73b1): Replaced the Material UI `Divider` with the Backstage UI `Separator` component where it was used as a plain horizontal line, such as in `InfoCard`, `TabbedCard`, `BottomLink`, the scaffolder template cards and editor, and the search modal.

### `@backstage/plugin-scaffolder-backend` (4.3.1 → [4.3.2](../../changelogs/@backstage/plugin-scaffolder-backend.md#432))

#### 4.3.2

##### Patch Changes

- [`6f8ca35`](https://github.com/backstage/backstage/commit/6f8ca35): Work that waits in a shared concurrency queue, and cleanup that runs when a streaming connection closes, now runs in the async context of the request it belongs to rather than that of an unrelated request. This keeps tracing and other async context consistent.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`5bf43af`](https://github.com/backstage/backstage/commit/5bf43af): Fixed matching of action input values in scaffolder permission policies, including identifiers that are provided as arrays of values, such as the path of the `gitlab:group:ensureExists` action. Conditional policies now apply to every identifier that the array denotes, including the parent groups that `gitlab:group:ensureExists` ensures along the way, so allow-list policies for that action need to allow those parent groups as well. Inputs that denote no identifiers at all, such as an empty array, are now rejected.
- [`c85c174`](https://github.com/backstage/backstage/commit/c85c174): Fixed a memory leak in the task event stream endpoint. If a client disconnected before the stream was opened, the backend kept polling the task events and writing them to the closed connection. For tasks that use `EXPERIMENTAL_recovery`, this continued for the lifetime of the process and memory grew until the backend ran out of memory.
- [`5b78dd2`](https://github.com/backstage/backstage/commit/5b78dd2): Scaffolder template, fetch and rename actions no longer place their output inside a `.git` directory of the task workspace, matched case-insensitively, so repository metadata there is always provided by the scaffolder's own git operations.
- [`bc1cc91`](https://github.com/backstage/backstage/commit/bc1cc91): The `get-scaffolder-task-logs` action no longer fails its own output validation for a task that went through task recovery. The `recovered` event carries no `message`, so the field is now optional in the action's output schema.

### `@backstage/plugin-scaffolder-common` (2.4.0 → [2.4.1](../../changelogs/@backstage/plugin-scaffolder-common.md#241))

#### 2.4.1

##### Patch Changes

- [`74d84a6`](https://github.com/backstage/backstage/commit/74d84a6): The Template entity validator is now created on first use, so importing this package no longer validates any schemas, and it works under a Content Security Policy without `'unsafe-eval'`. Validation error messages are worded differently than before.
- [`e68118c`](https://github.com/backstage/backstage/commit/e68118c): The generated OpenAPI request methods now accept an optional `AbortSignal` in their request options.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`4595cd3`](https://github.com/backstage/backstage/commit/4595cd3): Improved the performance of resolving which parameter steps are visible in templates with many `when` conditions.

### `@backstage/plugin-search` (1.8.0 → [1.8.1](../../changelogs/@backstage/plugin-search.md#181))

#### 1.8.1

##### Patch Changes

- [`e1de555`](https://github.com/backstage/backstage/commit/e1de555): The default Search Lifecycle filter now loads options from catalog facets instead of hardcoding `experimental` and `production`, so only lifecycle values that exist in the catalog are offered.
- [`58b73b1`](https://github.com/backstage/backstage/commit/58b73b1): Replaced the Material UI `Divider` with the Backstage UI `Separator` component where it was used as a plain horizontal line, such as in `InfoCard`, `TabbedCard`, `BottomLink`, the scaffolder template cards and editor, and the search modal.

### `@backstage/plugin-search-backend` (2.1.9 → [2.1.10](../../changelogs/@backstage/plugin-search-backend.md#2110))

#### 2.1.10

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-search-backend-module-elasticsearch` (2.0.2 → [2.0.3](../../changelogs/@backstage/plugin-search-backend-module-elasticsearch.md#203))

#### 2.0.3

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-search-backend-node` (1.4.10 → [1.4.11](../../changelogs/@backstage/plugin-search-backend-node.md#1411))

#### 1.4.11

##### Patch Changes

- [`9ca2bb9`](https://github.com/backstage/backstage/commit/9ca2bb9): Removed the runtime dependency on `lodash`, which was only used in tests.
- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`7734292`](https://github.com/backstage/backstage/commit/7734292): Scheduled search indexing tasks now stop when the scheduler aborts the task, for example when it times out or the backend shuts down, instead of continuing to collate and index documents in the background.

### `@backstage/plugin-search-common` (1.2.27 → [1.2.28](../../changelogs/@backstage/plugin-search-common.md#1228))

#### 1.2.28

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@backstage/plugin-techdocs` (1.20.0 → [1.20.1](../../changelogs/@backstage/plugin-techdocs.md#1201))

#### 1.20.1

##### Patch Changes

- [`b63c8cb`](https://github.com/backstage/backstage/commit/b63c8cb): The `techdocsTranslationRef` is now exported from the main `@backstage/plugin-techdocs` entry point. The export from `@backstage/plugin-techdocs/alpha` is deprecated.

### `@backstage/test-utils` (1.8.0 → [1.8.1](../../changelogs/@backstage/test-utils.md#181))

#### 1.8.1

##### Patch Changes

- [`e2378df`](https://github.com/backstage/backstage/commit/e2378df): Updated dependency `i18next` to `^26.0.0`.

### `@backstage/types` (1.2.2 → [1.2.3](../../changelogs/@backstage/types.md#123))

#### 1.2.3

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.

### `@techdocs/cli` (1.15.0 → [1.15.1](../../changelogs/@techdocs/cli.md#1151))

#### 1.15.1

##### Patch Changes

- [`fe8fa4c`](https://github.com/backstage/backstage/commit/fe8fa4c): Published packages that run on Node.js now declare the Node.js versions they support in the `engines` field of their `package.json`. Package managers can use it to warn about installs on unsupported Node.js versions, or to reject them when engine checks are strict.
- [`c5b3487`](https://github.com/backstage/backstage/commit/c5b3487): `techdocs-cli serve` and `serve:mkdocs` no longer exit with an error when the docs engine is stopped by a signal, such as Ctrl+C or a CI teardown.

## Excluded dependency updates

- `@backstage/app-defaults` (1.8.0 → [1.8.1](../../changelogs/@backstage/app-defaults.md#181))
- `@backstage/core-compat-api` (0.6.0 → [0.6.1](../../changelogs/@backstage/core-compat-api.md#061))
- `@backstage/core-plugin-api` (1.13.0 → [1.13.1](../../changelogs/@backstage/core-plugin-api.md#1131))
- `@backstage/dev-utils` (1.2.0 → [1.2.1](../../changelogs/@backstage/dev-utils.md#121))
- `@backstage/frontend-adapter-react-router-v6` (0.2.0 → [0.2.1](../../changelogs/@backstage/frontend-adapter-react-router-v6.md#021))
- `@backstage/frontend-adapter-react-router-v7` (0.2.0 → [0.2.1](../../changelogs/@backstage/frontend-adapter-react-router-v7.md#021))
- `@backstage/frontend-defaults` (0.5.8 → [0.5.9](../../changelogs/@backstage/frontend-defaults.md#059))
- `@backstage/frontend-dev-utils` (1.0.0 → [1.0.1](../../changelogs/@backstage/frontend-dev-utils.md#101))
- `@backstage/plugin-app-react` (0.3.0 → [0.3.1](../../changelogs/@backstage/plugin-app-react.md#031))
- `@backstage/plugin-app-visualizer` (0.2.10 → [0.2.11](../../changelogs/@backstage/plugin-app-visualizer.md#0211))
- `@backstage/plugin-auth` (0.1.14 → [0.1.15](../../changelogs/@backstage/plugin-auth.md#0115))
- `@backstage/plugin-devtools-react` (0.2.8 → [0.2.9](../../changelogs/@backstage/plugin-devtools-react.md#029))
- `@backstage/plugin-mui-to-bui` (0.2.13 → [0.2.14](../../changelogs/@backstage/plugin-mui-to-bui.md#0214))
- `@backstage/plugin-notifications` (0.6.2 → [0.6.3](../../changelogs/@backstage/plugin-notifications.md#063))
- `@backstage/plugin-org-react` (0.1.56 → [0.1.57](../../changelogs/@backstage/plugin-org-react.md#0157))
- `@backstage/plugin-techdocs-addons-test-utils` (2.1.0 → [2.1.1](../../changelogs/@backstage/plugin-techdocs-addons-test-utils.md#211))
- `@backstage/plugin-techdocs-module-addons-contrib` (1.2.0 → [1.2.1](../../changelogs/@backstage/plugin-techdocs-module-addons-contrib.md#121))
- `@backstage/plugin-techdocs-react` (1.5.0 → [1.5.1](../../changelogs/@backstage/plugin-techdocs-react.md#151))
- `@backstage/plugin-user-settings` (0.9.9 → [0.9.10](../../changelogs/@backstage/plugin-user-settings.md#0910))
