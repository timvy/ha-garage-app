# Changelog

## 2.6.0.1

- Fix Garage failing to start on Raspberry Pi and other ARM boards with
  `OutOfMemory error while trying to open LMDB database`: the LMDB map size
  now defaults to 64G instead of Garage's 1 TiB, and is configurable with the
  new `lmdb_map_size` option.

## 2.6.0

- First release, with Garage v2.6.0.
- Generates `garage.toml`, secrets and a single-node cluster layout automatically.
- Creates access keys and buckets from the app options.
