1. ALL Nodes: Migrate any Disks, TPM, or EFI off of Ceph
  - note: shutdown the instance first if you get an error migrating EFI or TPM to a different storage type
2. Remove all `rdb` and `ceph` references from `/etc/pve/storage.cfg`
3. ALL Nodes: Unmount any and all CephFS instances on ALL nodes
  - ex: `/mnt/pve/cephfs0`
4. ALL Nodes: Stop and disable all Monitors, then Managers, then MDS, then OSDs
   ```sh
   # stop all
   systemctl stop ceph-mon.target
   systemctl stop ceph-mgr.target
   systemctl stop ceph-mds.target
   systemctl stop ceph-osd.target
   systemctl stop rbdmap
   # to be sure
   killall -9 ceph-mon ceph-mgr ceph-mds

   # disable all (won't start again on startup)
   systemctl disable ceph-mon.target
   systemctl disable ceph-mgr.target
   systemctl disable ceph-mds.target
   systemctl disable ceph-osd.target
   systemctl disable rbdmap
   # to be sure
   rm -rf /etc/systemd/system/multi-user.target.wants/ceph*
   rm -rf /etc/systemd/system/ceph*
   ```
5. Remove all config and packages
   ```sh
   # remove all data & config
   pveceph purge
   # to be sure
   rm -rf /var/lib/ceph/mon/  /var/lib/ceph/mgr/  /var/lib/ceph/mds/
   rm -rf /etc/pve/ceph.conf
   rm -rf /etc/pve/priv/ceph.*

   # uninstall all packages
   apt-get purge -y ceph-mon ceph-osd ceph-mgr ceph-mds
   apt-get purge -y ceph-base ceph-mgr-modules-core
   apt-get autoremove -y
   # to be sure
   rm -rf /etc/ceph/
   rm -f /etc/logrotate.d/ceph-common
   rm -f /etc/default/ceph
   rm -f /etc/bash_completion.d/ceph
   ```
6. Remove the ceph repositories
   ```sh
   rm -rf /etc/apt/sources.list.d/ceph.list
   ```
7. Wipe the Ceph disks
   ```sh
   lvm pvscan
   wipefs -a -f /dev/sdX # REPLACE with ceph results of `lvm pvescan`

   rm -rf /etc/lvm/*/ceph-*
   ```
8. Manually pick out any remainders
   ```sh
   grep -r ceph /etc/

   # remove from each of
   #/etc/passwd
   #/etc/shadow
   #/etc/group
   #/etc/gshadow

   rm /etc/ld.so.cache
   ldconfig
   ```

See also: https://forum.proxmox.com/threads/removing-ceph-completely.62818/post-604868