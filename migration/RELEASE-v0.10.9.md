# FeatBit Chart v0.10.9 / App v6.1.6 Release Notes

Previous release: **Chart 0.10.8 / FeatBit 6.1.5**.

Application features, bug fixes and security changes are covered in the
[FeatBit v6.1.6 release notes](https://github.com/featbit/featbit/releases/tag/6.1.6).

## Chart changes

- Update the UI/API/ELS images to **6.1.6**.

## Important notes

- No configuration change, database migration or infrastructure upgrade is required when upgrading
  from Chart 0.10.8 / FeatBit 6.1.5.
- If you provision members through the API, check your scripts. The initial password is now returned
  only once, as `data.initialPassword` in the `POST /api/v1/members/add` response, where `data` was
  previously a boolean. The member list and detail endpoints no longer return it. Avoid logging that
  response.
- Explicit UI/API/ELS image overrides must also select `6.1.6`; `appVersion` alone does not select
  the images.
- If you upgrade with `--reuse-values`, also set the `ui`, `api` and `els` image tags to `6.1.6`;
  otherwise the pods stay on `6.1.5`.

## Upgrade

Before upgrading, retain the values you installed with, the previous chart package (chart
`0.10.8`) and verified database backups, so you can restore the release if the upgrade fails.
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
`helm show chart featbit/featbit --version 0.10.9` reports app version `6.1.6`.
Only after confirming availability, replace `./charts/featbit` in the command
above with `featbit/featbit --version 0.10.9`.
