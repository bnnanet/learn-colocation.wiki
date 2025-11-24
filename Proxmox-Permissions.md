As I discover important permissions that are necessary for multi-tenancy, I'll be adding them here.

# Template Users

- `Sys.NetworkAccess` must be allowed on `/nodes` in order for users to download Templates and ISOs to their storage. \
  See <https://github.com/proxmox/pve-access-control/commit/36c18144def351b0f1b60780dc841ea8970ca1c4>. \
  Caveats: Allows arbitrary downloads, not just pre-defined templates.

## Use with Caution

- `Sys.Audit` allows viewing stats & summaries. \
  Caveats: shows the Subscription key, other Users on the system, and Notes written by the Admin, which may contain Secrets.  