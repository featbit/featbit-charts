# FeatBit Chart v0.10.7 / App v6.1.4 Release Notes

Previous release: **Chart 0.10.6 / FeatBit 6.1.3**.

Application features, bug fixes and security changes are covered in the
[FeatBit v6.1.4 release notes](https://github.com/featbit/featbit/releases/tag/6.1.4).

## Chart changes

- Update UI/API/ELS images and the AKS, Front Door and Marketplace example pins to **6.1.4**.
- Update the default image assertions in `tests/helm/marketplace-images.sh`.
- Infrastructure dependencies, configuration fields, templates and initialization scripts remain unchanged.

## Important notes

- No configuration change or database migration is required when upgrading from
  Chart 0.10.6 / FeatBit 6.1.3. The upstream 6.1.3...6.1.4 comparison contains no changes under
  `infra/` (PostgreSQL, MongoDB and ClickHouse initialization scripts) and no API or Evaluation
  Server `appsettings.json` changes.
- **MongoDB 4.4 or later is required.** Before upgrading, upgrade an older external MongoDB, or an
  Azure Cosmos DB for MongoDB account running in 4.2 compatibility mode, configured through
  `externalMongodb`. The bundled MongoDB (`mongodb.enabled`, chart `0.6.3`) runs MongoDB 7.0.5 and
  is not affected. PostgreSQL installations are not affected.
- **JSON Patch on flags and segments is restricted to supported fields**
  ([featbit/featbit#1132](https://github.com/featbit/featbit/pull/1132)). Scripts that archive or
  restore flags or segments through JSON Patch must call the dedicated archive and restore API
  endpoints instead.
- **MCP access requires current membership** in the organization and workspace, and MCP tokens are
  limited to the organization and workspace they were issued for
  ([featbit/featbit#1131](https://github.com/featbit/featbit/pull/1131)).
- **Webhooks**: if a webhook destination relies on an outbound proxy, make sure FeatBit can reach it
  directly before upgrading ([featbit/featbit#1113](https://github.com/featbit/featbit/pull/1113#issuecomment-7365379802)).
- **Semantic version targeting** (`IsOneOf`, `NotOneOf`, `>`, `>=`, `<`, `<=`) needs a supported
  server-side SDK version; see
  [Semantic version comparisons](https://docs.featbit.co/feature-flags/targeting-users-with-flags/targeting-rules#semantic-version-comparisons).
- The Workspace/Usage dashboard shows **Client-Side Users** (End Users reported by Client SDKs only)
  instead of **Unique Users** ([featbit/featbit#1107](https://github.com/featbit/featbit/pull/1107)).
- Explicit UI/API/ELS image overrides (including `global.azure.images.<ui|api|els>.tag`) must also
  select `6.1.4`; `appVersion` alone does not select the images.
- Do not upgrade with `--reuse-values` alone: it keeps chart 0.10.6's default image tags, so the
  UI/API/ELS pods stay on `6.1.3`. Pass all the values you installed with instead, or add
  `--set ui.image.tag=6.1.4 --set api.image.tag=6.1.4 --set els.image.tag=6.1.4`.

## Upstream changes that do not affect this chart

- The Control Plane `ControlPlane__CacheReconcile__PruneDeleted__Mode` setting
  ([featbit/featbit#1083](https://github.com/featbit/featbit/pull/1083)) applies to the Control Plane
  service, which this chart does not deploy.
- The Traefik `spec.ingressClassName` change ([featbit/featbit#1133](https://github.com/featbit/featbit/pull/1133))
  updates the upstream `kubernetes/` manifests. This chart already sets `spec.ingressClassName` from
  `global.ingressClassName` on Kubernetes 1.18 and later.

Validation includes offline Helm checks and the existing PostgreSQL/ClickHouse rendering and
image/BusyBox rendering tests. Target-version runtime deployment remains unverified.
