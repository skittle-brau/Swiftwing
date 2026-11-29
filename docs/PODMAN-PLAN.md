# Plan: Podman deployment with automatic updates

Not started. To be built when the user says Swiftwing is ready for production.
The organisation prefers Podman; the current production install is a Debian
container managed by `deploy/install-debian.sh`.

## Design

1. **GitHub Actions** builds the image from `Dockerfile` and publishes it to
   GitHub's container registry (`ghcr.io/skittle-brau/…`).
2. On the container host, a **Quadlet** file (`deploy/podman/swiftwing.container`,
   copied to `/etc/containers/systemd/`) runs it with `AutoUpdate=registry`;
   Podman's `podman-auto-update.timer` pulls new images and restarts.
3. A `HEALTHCHECK` in the image plus `Notify=healthy` in the Quadlet lets
   `podman auto-update` roll back if a new version doesn't come up.
4. Data stays in one volume at `/data` (`uploads/` and `swiftwing.db`), on the
   host's local disk (not NFS/SMB). **One container only** (SQLite).
5. Backups: a host-side systemd timer runs
   `podman exec swiftwing node server/cli.js backup` nightly (04:00 Australia/
   Perth) and before auto-updates, because a rollback after a database
   migration would leave the old image on a newer schema.
6. Caddy (separate host) proxies to the container's published port; images
   under `/uploads/` stay public, everything else needs a login.

## Changes needed in the repository

- `Dockerfile`: fully-qualified base image (`docker.io/library/node:22-alpine`,
  Podman refuses short names), `HEALTHCHECK` on `/api/health`, OCI labels
  linking to the repo, `/data` volume (already).
- `.github/workflows/container.yml`: build and push (tags per the choice below).
- `deploy/podman/`: Quadlet `.container`, backup `.service`/`.timer`, README
  section (setup, first admin via `podman exec -it swiftwing node server/cli.js
  user add NAME --admin`, forcing an update, rolling back, moving data over from
  the current install).

## Questions for the user (decide before building)

1. **When should production update?**
   - On a GitHub **release** (e.g. `v1.4.0` → `:stable`), with `:main` built on
     every merge for testing. *(Recommended: you control timing; rollback =
     previous tag.)*
   - On **every merge** to `main` (`:latest`).
2. **Public or private image?** Public needs no credentials on the host (the
   image has code only, no settings or data). Private needs a read-only GitHub
   token with `read:packages` on the host, which expires and must be renewed.
3. **Rootful or rootless Podman** on the host (rootless can't publish ports
   below 1024 without extra setup; Swiftwing uses 3000, so either works).
4. **Migration day:** copy `/var/lib/swiftwing/{swiftwing.db,uploads}` into the
   volume, point Caddy at the new port, then retire the old service.
