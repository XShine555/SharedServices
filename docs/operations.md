# Operations

## Backups

`sh scripts/backup.sh [target-dir]` dumps Postgres (which holds all of
Zitadel's state) and archives the SeaweedFS and RabbitMQ volumes. Keep the
Zitadel masterkey apart from the backup: without it the dump cannot be used.
Test a restore before relying on it.

## Credentials and tokens

- Each consumer's service-account PAT expires after one year. `provision`
  issues a new one on the next `up` once the old one stops working, so run `up`
  at least yearly.
- The instance-admin PAT Zitadel creates on first start (`admin-sa.pat`) is for
  `provision` only. Consumers get their own under `zitadel/.output/<id>/`.
- Set `ZITADEL_ADMIN_PASSWORD_CHANGE_REQUIRED=true` (the production template
  does) so the first admin chooses a new password; enable MFA afterwards.

## Images

Images are pinned to the versions that were running when this was reviewed.
Bump them on purpose and one major at a time: a volume written by a newer
version may refuse to start on an older one. Zitadel and its login UI share one
version and change in the same commit. `provision` runs an image of this
repository (`provision/Dockerfile`: PostgreSQL plus `curl` and `jq`). `up`
builds it the first time, which needs outbound network, and not again until its
tag in `services/provision.yml` changes.

## Object storage and its two networks

Only SeaweedFS's S3 API (`8333`) asks for credentials. Its filer (`8888`),
master, volume and gRPC ports do not, so the server (`infra-seaweedfs`) is only
on a second network, `infra-storage`. On `infra-net` the name `infra-seaweedfs`
belongs to `infra-s3`, a small nginx that passes the S3 port through and nothing
else: consumers use `infra-seaweedfs:8333` there.

A consumer that serves files straight from the filer joins `infra-storage` as
well and calls `http://infra-seaweedfs-filer:8888`. Whoever joins it can read
and write every bucket, so nothing else does.

In development the filer is also published on `127.0.0.1`, for apps that run
from the IDE. With Docker Desktop, containers reach that address through
`host.docker.internal`; with Docker Engine inside WSL they do not.

### Updating a stack from before `infra-storage`

Run the usual `up -d`, then update the consumers that read the filer: until then
they cannot. It recreates `infra-seaweedfs` on the same volume and adds
`infra-s3`. To go back, run `docker rm -f infra-s3` before the `up -d` of the
previous version: otherwise the leftover container keeps answering to
`infra-seaweedfs`.

## Layout

```
compose.yml        lists the service files
compose.dev.yml    development overlay: ports on 127.0.0.1, pgAdmin
services/          one file per service
projects/          <id>.env per registered consumer (not versioned)
provision/         scripts that create each consumer's credentials
edge/              public nginx and certbot (templates/, vhosts.d/, snippets/)
scripts/backup.sh  Postgres dump and volume archives
```

The Compose project name comes from the folder name and names the volumes:
renaming the folder of a running stack orphans its data.
