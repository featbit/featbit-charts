# FeatBit Chart v0.10.8 / App v6.1.5 Release Notes

Previous release: **Chart 0.10.7 / FeatBit 6.1.4**.

Application features, bug fixes and security changes are covered in the
[FeatBit v6.1.5 release notes](https://github.com/featbit/featbit/releases/tag/6.1.5).

## Chart changes

- Update the UI/API/ELS images to **6.1.5**.

## Important notes

- No configuration change, database migration or infrastructure upgrade is required when upgrading
  from Chart 0.10.7 / FeatBit 6.1.4.
- Explicit UI/API/ELS image overrides must also select `6.1.5`; `appVersion` alone does not select
  the images.
- If you upgrade with `--reuse-values`, also set the `ui`, `api` and `els` image tags to `6.1.5`;
  otherwise the pods stay on `6.1.4`.

## Upgrade

Before upgrading, retain the values you installed with, the previous chart package (chart
`0.10.7`) and verified database backups, so you can restore the release if the upgrade fails.
`helm rollback` restores the previous chart and values; no database migration is part of this
release.

From the repository root, restore the locked chart dependencies (they are not committed), then
upgrade using the source chart with the complete values file you installed with:

```bash
helm dependency build ./charts/featbit

helm upgrade featbit ./charts/featbit \
  --namespace featbit \
  -f your-values.yaml
```

For a published package, run `helm repo update featbit` and confirm
`helm show chart featbit/featbit --version 0.10.8` reports app version `6.1.5`.
Only after confirming availability, replace `./charts/featbit` in the command
above with `featbit/featbit --version 0.10.8`.

The upgrade from Chart 0.10.7 was tested on a local Kubernetes cluster (Standard tier with the bundled
PostgreSQL and Redis).
