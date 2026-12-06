# Garage S3 for Home Assistant

A Home Assistant app (add-on) repository for [Garage](https://garagehq.deuxfleurs.fr/),
a lightweight, self-hosted, S3-compatible object store.

[![Open your Home Assistant instance and show the add app repository dialog.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FOWNER%2Fha-garage-app)

## Apps

### [Garage](./garage)

S3 API on port 3900 and static website hosting on port 3902, with
automatic single-node setup and declarative keys and buckets.
See [garage/DOCS.md](garage/DOCS.md).

## Installation

1. **Settings → Apps → App Store → ⋮ → Repositories**.
2. Add `https://github.com/OWNER/ha-garage-app`.
3. Install **Garage**.

The app is built on your Home Assistant host from its Dockerfile, which copies
the static `garage` binary from the official `dxflrs/garage` image.

## Updating Garage

Change `GARAGE_VERSION` in `garage/build.yaml` (and the default in
`garage/Dockerfile`), bump `version` in `garage/config.yaml`, and add a
`garage/CHANGELOG.md` entry. Read the
[Garage release notes](https://git.deuxfleurs.fr/Deuxfleurs/garage/releases)
first: major versions can need a migration.

## License

MIT. Garage itself is licensed under the AGPLv3.
