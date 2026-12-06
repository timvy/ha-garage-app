# Garage S3 for Home Assistant

A Home Assistant app (add-on) repository for [Garage](https://garagehq.deuxfleurs.fr/),
a lightweight, self-hosted, S3-compatible object store.

[![Open your Home Assistant instance and show the add app repository dialog.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ftimvy%2Fha-garage-app)

## Apps

### [Garage](./garage)

S3 API on port 3900 and static website hosting on port 3902, with
automatic single-node setup and declarative keys and buckets.
See [garage/DOCS.md](garage/DOCS.md).

## Installation

1. **Settings → Apps → App Store → ⋮ → Repositories**.
2. Add `https://github.com/timvy/ha-garage-app`.
3. Install **Garage**.

The app is built on your Home Assistant host from its Dockerfile, which copies
the static `garage` binary from the official `dxflrs/garage` image.

## Updating Garage

The **Update Garage** workflow runs daily. When a new stable `dxflrs/garage`
release appears, it opens a pull request that bumps `GARAGE_VERSION` in
`garage/build.yaml` and `garage/Dockerfile`, the app `version` in
`garage/config.yaml`, and adds a `garage/CHANGELOG.md` entry. CI builds both
architectures on that branch. Read the
[Garage release notes](https://git.deuxfleurs.fr/Deuxfleurs/garage/releases)
and merge; Home Assistant then offers the update to everyone who installed
the app. Major versions are marked in the pull request because they can need
a migration.

For changes to the app itself with the same Garage version, add a fourth
number to the app version (`2.6.0.1`, `2.6.0.2`, ...): Home Assistant sees
that as newer than `2.6.0` and older than the next Garage release.

You can also run the workflow by hand from the **Actions** tab. Dependabot
keeps the GitHub Actions used by CI up to date.

## License

MIT. Garage itself is licensed under the AGPLv3.
