1. Update `/etc/hosts` on all nodes
2. Create `zpool` and `zfs dataset`
3. Upgrate to the same version
4. Add via ssh
   ```sh
   # pvecm add <existing-node> --link0 <local-corosync> --use_ssh 1
   pvecm add 172.16.0.101 --link0 172.16.1.199 --use_ssh 1
   ```