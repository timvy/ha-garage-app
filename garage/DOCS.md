# Home Assistant App: Garage

[Garage](https://garagehq.deuxfleurs.fr/) is a lightweight, S3-compatible
object store. It is built to run on modest hardware and can grow into a
multi-site cluster.

This app runs a Garage node on your Home Assistant host. On first start it:

1. Writes a `garage.toml` from the options below.
2. Generates an RPC secret, an admin token and a metrics token, and keeps
   them in the app's `/data` folder.
3. Assigns the node a role in the cluster layout and applies it, so that a
   single-node setup works without running any commands.
4. Creates the access keys and buckets listed in the options.

## Installation

1. Add this repository to Home Assistant: **Settings → Apps → App Store →
   ⋮ → Repositories**, then paste the repository URL.
2. Install the **Garage** app, set your options and start it.
3. Read the app log: it shows the access key ID and secret of each newly
   created key.

## Storage locations

| What | Where | Included in the app's backup |
| --- | --- | --- |
| Metadata database, node key, secrets | `/data` (app private folder) | Yes |
| Object data | `data_dir` option, `/share/garage/data` by default | Only if you back up the folder it is in |

To keep large object data on an external disk, mount the disk in Home
Assistant (**Settings → System → Storage**) and set `data_dir` to a path
below `/media`, for example `/media/usb-disk/garage`.

The app stops during a Home Assistant backup (`backup: cold`), so the
metadata database is always saved in a consistent state.

## Options

### `log_level`

Log level for Garage: `trace`, `debug`, `info`, `warn` or `error`.

### `data_dir`

Where object data is stored. Must be below `/share`, `/media` or `/data`.

### `manage_layout`, `zone`, `capacity`

With `manage_layout` on (the default), the app assigns this node to `zone`
with `capacity` and applies the new layout whenever these values change.
`capacity` uses suffixes such as `500G` or `2T`. Garage uses it to spread
data among nodes; it is not a quota.

Turn `manage_layout` off when the node is part of a cluster whose layout you
manage yourself.

### `replication_factor`, `consistency_mode`

Keep `replication_factor: 1` for a single node. See the
[Garage documentation](https://garagehq.deuxfleurs.fr/documentation/reference-manual/configuration/#replication_factor)
before changing these: the replication factor cannot be changed once a
cluster holds data.

### `db_engine`

The metadata database: `lmdb` (recommended), `sqlite` or `fjall`
(experimental). Changing it after the first start requires a manual
conversion with `garage convert-db`.

### `lmdb_map_size` (optional)

Maximum size of the `lmdb` metadata database, `64G` by default. LMDB reserves
this much virtual address space when it starts. Garage's own default of 1 TiB
fails on kernels with a small address space, such as Raspberry Pi kernels,
with an `OutOfMemory error while trying to open LMDB database`. 64 GiB of
metadata is enough for many millions of objects.

### `metadata_auto_snapshot_interval`

How often Garage takes a snapshot of its metadata database, for example
`6h`. Leave empty to disable snapshots.

### `compression_level`

zstd compression level for stored blocks (`1` by default).

### `s3_region`

The region name clients must use. Most clients need it set to the same
value (`garage` by default).

### `s3_root_domain`, `web_root_domain` (optional)

Enable virtual-host-style requests, for example `.s3.example.com` lets
clients address `mybucket.s3.example.com`. Without them, clients must use
path-style requests (`http://host:3900/mybucket/...`).

### `rpc_public_addr`, `rpc_secret`, `bootstrap_peers` (optional)

Only needed to join several Garage nodes into a cluster. Enable port 3901,
set `rpc_public_addr` to an address the other nodes can reach (for example
`192.168.1.10:3901`), and use the same `rpc_secret` (64 hex characters,
`openssl rand -hex 32`) on every node. `bootstrap_peers` entries have the
form `<node id>@<host>:3901`.

### `admin_token`, `metrics_token` (optional)

Bearer tokens for the admin API and the Prometheus `/metrics` endpoint on
port 3903. When empty, random tokens are generated and kept in
`/data/secrets`.

### `keys`

Access keys to create if they do not exist yet:

```yaml
keys:
  - name: homeassistant
  - name: restic
    access_key_id: GK0123456789abcdef01234567
    secret_access_key: 0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

Without `access_key_id` and `secret_access_key`, Garage generates the key and
the app prints it in the log. Imported keys must use Garage's format: `GK`
followed by 24 hex characters, and a 64-character hex secret.

Keys removed from this list are not deleted from Garage.

### `buckets`

Buckets to create if they do not exist yet, and the key that may use them:

```yaml
buckets:
  - name: homeassistant-backups
    key: homeassistant
  - name: my-website
    key: homeassistant
    owner: true
    website: true
```

`read` and `write` default to `true`, `owner` and `website` to `false`.
Permissions are only ever granted: setting an option to `false` later does
not revoke a permission. Use `garage bucket deny` for that.

## Ports

| Port | Use | Enabled by default |
| --- | --- | --- |
| 3900 | S3 API | Yes |
| 3901 | RPC between Garage nodes | No |
| 3902 | Static website hosting | Yes |
| 3903 | Admin API and metrics | No |

## Using Garage as a Home Assistant backup location

Home Assistant can store backups on S3-compatible storage. Create a key and a
bucket with the options above, then add the S3 integration with endpoint
`http://<home-assistant-ip>:3900`, region `garage`, and your key.

## Running `garage` commands

The `garage` CLI is in the container and reads `/etc/garage.toml` by default.
From the SSH & Web Terminal app (with protection mode off):

```sh
docker exec -it addon_<repository-id>_garage garage status
docker exec -it addon_<repository-id>_garage garage bucket list
```

## Support

For Garage itself, see the
[Garage documentation](https://garagehq.deuxfleurs.fr/documentation/).
For this app, open an issue in its repository.
