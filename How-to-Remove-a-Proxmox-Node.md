## Remove from Configuration

1. Put into maintenance mode
2. Remove from HA affinity
3. Remove from Storage (ZFS, LVM, SMB, etc)
4. Remove from Replication
5. Remove from Ceph
6. Remove from Pools
7. Remove from Permissions
8. TODO: other stuff
9. Disconnect from network
10. `pvecm delnode <oldnode>`

## More Details

More info at https://pve.proxmox.com/wiki/Cluster_Manager

Steps for maintenance
- View and save `pvecm status`, `corosync-quorumtool -s`
- Lower quorum vote
- Attempt recovery boot
- Decide to recover or fail out
  - Lower quorum vote (again)
  - Delete from cluster
- Decide to repair or replace
  - Backup via tar --one-file-system
- Drive layout must match for replication (or prepare for manual hoopla)
- Network layout must match for SDN
  - DO NOT start any instances
  - Update SSH and hosts config
  - Update repos / licenses
  - Update & Upgrade
  - Reinstall `corosync-qdevice`, `cephfs`, etc.
- Rejoin cluster
- Update replication config

Relevant files

```text
/etc/hosts
/etc/pve/nodes/
/etc/pve/corosync.conf (generates /etc/corosync/corosync.conf)
/etc/ssh/ssh_host_*_key*
/etc/ssh/ssh_known_hosts -> /etc/pve/priv/known_hosts
/root/.ssh/authorized_keys -> /etc/pve/priv/authorized_keys
/root/.ssh/known_hosts
```

watchdog timeouts
- 60s - failed from cluster (by others)
- 120s - forced self reboot (failed by self)

0. Backup the Node
   ```sh
   # tar -cvf ./backup.tar.zst -I zstd --one-file-system --exclude="/tmp" /
   ```
   ```sh
   tar -cvf /mnt/backups/"pveX-(date '+%F').tar.zst" -I zstd --one-file-system --exclude="/tmp" --exclude="/var/cache" /

   ssh 'pveX' 'tar -cvf - -I zstd --one-file-system --exclude="/tmp" --exclude="/var/cache" /' > /mnt/backups/"pveX-(date '+%F').tar.zst"
   ```
2. Check the number of expected votes vs online votes
   ```sh
   pvecm status

   pvecm status | grep 'Expected votes:' | cut -d ':' -f2 | tr -d ' '
   pvecm status | grep 'Total votes:' | cut -d ':' -f2 | tr -d ' '
   ```
2. Decrement the expected vote count (temporary)
   this **only works if** a node is down, the **minimum** is the **number of active nodes**
   ```sh
   pvecm expected 2
   ```
3. Wait for failover processes to complete
4. Remove the failed node
   ```sh
   pvecm delnode 'pve99'
   # todo list offline nodes
   Killing node 1
   Not actually an error: Could not kill node (error = CS_ERR_NOT_EXIST)
   ```

## On the failed node

DO NOT run on ACTIVE NODES!

```sh
systemctl stop pve-cluster
systemctl stop corosync

rm -f /etc/pve/corosync.conf
rm -rf /etc/pve/nodes/*
```

## Reusing the same Hostname / IP

The `~/.ssh/known_hosts` may need to be edited on _each_ node in the cluster, or the `/etc/ssh/ssh_host_*_key*` files may need to be restored.

```text
/root/.ssh/known_hosts
/etc/ssh/ssh_known_hosts -> /etc/pve/priv/known_hosts
```

```sh
ssh-keygen -R 'pveX'
ssh-keygen -R 'pveX.example.com'
ssh-keygen -R '192.168.1.21'
```

## Other issues

You may need to re-add the `known_hosts` on the rebuilt node.

```sh
ssh-keyscan -H pveX.m.bnna.net >> ~/.ssh/known_hosts
```

## Troubleshooting

Remove the node config

```sh
vi /etc/hosts
vi /etc/pve/priv/authorized_keys
vi /etc/pve/priv/known_hosts
cp -RPp /etc/pve/nodes/'pve99' /tmp/'pve99'.bak
rm -rf /etc/pve/nodes/'pve99'
```

Emergency edit of `/etc/corosync/corosync.conf` on all systems, followed by an update of `/etc/pve/corosync.conf` - otherwise the cluster will FAIL AGAIN.

Remove replication from failed node.

```
/etc/pve/replication.cfg
```

A pool must be created on the replacement node with the same name as the previous, then the ID at the datacenter layer will automatically apply. New replication must be set up.

Erase the disks after:
- https://www.schneier.com/blog/archives/2025/01/shredos.html
   ```sh
   # unmount (not eject) with diskutil or Disk Utility first
   sudo dd bs=1m if=/Users/aj/Downloads/shredos-2024.11_27_x86-64_0.38_20250123.img of=/dev/rdisk4
   ```