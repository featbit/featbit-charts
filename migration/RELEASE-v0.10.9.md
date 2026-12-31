# FeatBit Chart v0.10.9 / App v6.1.6 Release Notes

Previous release: **Chart 0.10.8 / FeatBit 6.1.5**.

> [!WARNING]
> **Breaking change for Redis Cluster deployments.** Values that worked with chart 0.10.7
> can leave new API and ELS pods unready and stall the upgrade. This behavior began in
> chart 0.10.8 (FeatBit 6.1.5) and continues in 0.10.9 (6.1.6).
> Review [Redis Cluster readiness](#redis-cluster-readiness) before upgrading.
> The bundled standalone Redis is unaffected.

Application features, bug fixes and security changes are covered in the
[FeatBit v6.1.6 release notes](https://github.com/featbit/featbit/releases/tag/6.1.6).

## Chart changes

- Update the UI/API/ELS images to **6.1.6**.

## Important notes

- Upgrading from Chart 0.10.8 / FeatBit 6.1.5 requires no database migration or infrastructure
  upgrade.
- If you provision members through the API, check your scripts. The initial password is now returned
  only once, as `data.initialPassword` in the `POST /api/v1/members/add` response, where `data` was
  previously a boolean. The member list and detail endpoints no longer return it. Avoid logging that
  response.
- If you pin images or use `--reuse-values`, set `ui.image.tag`, `api.image.tag` and `els.image.tag`
  to `6.1.6`. Changing `appVersion` alone leaves existing image overrides in place.

## Breaking changes

### Redis Cluster readiness

When the Redis client detects a cluster, even through a single endpoint, the API and ELS
readiness checks run `CLUSTER INFO`. Starting with FeatBit 6.1.5, the updated Redis client
blocks this command by default. New pods may stay `Running` but `0/1` ready, with HTTP 503 responses from
`/health/readiness`. Check the new pods' logs for the following exception.

```text
StackExchange.Redis.RedisCommandException: This operation is not available unless admin mode is enabled: CLUSTER
```

API and ELS use `PING` for standalone Redis. Leave `allowAdmin` disabled for this setup,
including the default local Docker Desktop Kubernetes deployment.

#### Temporary workaround for Chart 0.10.9

If you see this error and your Redis service permits `CLUSTER INFO`, append
`,allowAdmin=true` to the existing `host:port` **inside the same quoted string**.
This example uses a single external endpoint.

```yaml
externalRedis:
  hosts:
    - "redis.example.com:10000,allowAdmin=true"
```

Keep your actual hostname, port, TLS settings and Secret references. Chart 0.10.9 has no
separate `externalRedis.allowAdmin` value. It passes the option through to
`Redis__ConnectionString` for both API and ELS.

We verified this workaround on Azure Managed Redis with the OSS clustering policy.
[`allowAdmin`](https://github.com/seredis/StackExchange.Redis/blob/main/docs/Configuration.md#configuration-options)
also enables other administrative commands in the client. It cannot override Redis ACLs
or provider restrictions. For example, the [Azure Enterprise clustering policy](https://learn.microsoft.com/azure/redis/choose-clustering-policy)
blocks `CLUSTER INFO`.

After upgrading, verify that the new API and ELS pods become Ready and the error stops.
If the rollout stalls, keep the readiness probes enabled and roll back to the last working
revision before investigating further.

## Upgrade

Before upgrading, keep the current values, the installed chart package and verified database
backups. If the upgrade fails, `helm rollback` restores the previous chart and values.

From the repository root, restore the locked chart dependencies (they are not committed), then
upgrade using the source chart and your complete, reviewed values file.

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
