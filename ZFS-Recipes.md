The top-level dataset has the same name as the pool (e.g. `tank1` or `pool1`).

# Manage

```sh
zfs create tank1/Foo
zfs snapshot tank1/Foo@daily-2020-12-31

zfs destroy tank1/Foo
zfs destroy -r tank1/Foo
```

- `-r` is recursive to snapshots and child datasets

```sh
ssh 'zfs send -w tank1/Foo@daily-2020-12-31' | zfs receive -F tank1/Foo
```

- `-w` decrypts on send
- `-F` recursively overwrites the dataset and its children

# View Dataset Stats

```sh
sudo zfs list
sudo zfs list -o compressratio,written,used,logicalused,available,quota,refquota -p

sudo zfs list -o name,compression,recordsize,casesensitivity,exec,acltype,aclmode | grep tank1/Foo/
```

```sh
sudo zfs get all tank1
sudo zfs get compressratio,written,used,logicalused,available,quota,refquota -p tank1
sudo zfs get compressratio,written,used,logicalused,available,quota,refquota -p tank1/Foo
```

- `-p` for raw values (bytes rather that GB, etc)

# With SMB / Windows

- Set "Snapshot Directory" to "Invisible" for use with "Shadow Copies"
  - <https://www.truenas.com/community/threads/shadow-copies-visibility-in-windows-and-dataset-settings.116205/>

# Compression Speed Tests

> Any block being compressed must be no larger than 7/8 of its original size after compression, otherwise the compression will not be considered worthwhile and the block saved uncompressed.
> 
> \- https://manpages.debian.org/unstable/zfsutils-linux/zfsprops.8.en.html#compression

- even `zle` will compress a few GB out of a few TB of mostly (already-compressed) media files \
  (presumably due to leading and trailing sparse metadata)
- `zstd` performs better (time and space) than `lz4` at moderate levels \
  (it also performs about 0.1% or 1/1000 better than `zle` alone for compressed media files)
- `zstd` beats out `lz4` for compression, across the board
- `zstd-4` (and lower) beat the speed of `lz4-4`
- `lz4-1` vastly beats* the speed of `zstd-1` (not sure about of `zstd-fast`)
  - \* the difference is less stark when multi-threaded

See <https://indico.fnal.gov/event/16264/contributions/36466/attachments/22610/28037/Zstd__LZ4.pdf>