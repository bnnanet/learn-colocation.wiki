# Goals

Focus on professionals gaining expertise over hobbyists just exploring.

- for us (internally), so that we can fearlessly move forward without the burden of remembering... _everything_
- for customers, so that they can have peace of mind that we're not shooting from the hip
- for clients, get SEO to drive consulting sales
- for community, so that there's just more colocation goodness

# Book Outline

- https://docs.google.com/document/d/1MELgkb-wq0hsn-lJUMI8UzfnGDm2115x_PLCSIW1lRQ/edit?tab=t.0#heading=h.in4bminrdc6r

# Outline

Starting with Proxmox... 
- <https://pve.proxmox.com/pve-docs/>
- <https://pve.proxmox.com/pve-docs/api-viewer/>
- <https://shop.proxmox.com/>

- Note: first few pages need to give valuable information for book previews
- Anatomy of Proxmox #5 
- Direction?
  - 5 to 6
  - 6 to 7
  - 7 to 8
- Single Server Install
  - Keyboard setup (dvorak) console, ssh
  - Subscription: 
    - https://forum.proxmox.com/threads/proxmox-ve-support-subscriptions-and-why-everybody-should-buy-one.9244/
    - https://www.proxmox.com/images/download/pve/agreements/Proxmox_VE-Subscription-Agreement_V4.4.pdf
- Host Backup & Recovery
  - Documentation is your primary backup
  - https://forum.proxmox.com/threads/official-way-to-backup-proxmox-ve-itself.126469/
- Guest Backup & Recovery
- Establish Quorum w/ QDevice (RPi, Dell Microplex)
- Enable IOMMU for GPU passthrough #6

Cookbook
- Hardware for HomeLab
  - Stability (Dell) vs features-per-price (Beelink)
  - https://www.reddit.com/r/MiniPCs/comments/17vclzw/looking_for_something_under_200/
  - https://www.youtube.com/watch?v=Z-3ZjMSEEc8
  - https://www.printables.com/model/775243-dell-micro-pc-1u-rack-mount
  - https://racknex.com/dell-optiplex-mff-micro-form-factor-kit-um-del-202/
  - pveport for ARM
- Hardware for Colocation
  - https://www.cpu-monkey.com/en/cpu_family-intel_xeon_e5
- Automate Proxmox Installer
  - https://pve.proxmox.com/wiki/Automated_Installation
  - https://github.com/natankeddem/autopve
- Proxmox on Dell PowerEdge
- Proxmox on Dell Optiplex
- Proxmox in VirtualBox
- Proxmox in VMWare
- Proxmox in Proxmox
- Proxmox on Debian
  - https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_12_Bookworm
  - https://phoenixnap.com/kb/install-proxmox
- Proxmox on Raspberry Pi
- QDevice on Dell Optiplex Micro 7050
  - a "voting machine" to prevent the "split brain" problem
- Installing Windows 10
- Installing Windows 11 https://github.com/bnnanet/To-Dos/issues/51
- Installing Ubuntu 24.04 LTS
  - Cloud: https://cloud-images.ubuntu.com/noble/current/
  - Mini: https://cdimage.ubuntu.com/ubuntu-mini-iso/noble/daily-live/current/
  - Server: https://cdimage.ubuntu.com/ubuntu-server/noble/daily-live/current/
  - RPi: https://cdimage.ubuntu.com/releases/24.10/release/ubuntu-24.10-preinstalled-server-arm64+raspi.img.xz
  - ARM, RISC, etc: https://cdimage.ubuntu.com/ubuntu-base/releases/24.04.2/release/
- Installing Alpine 3.21
  - https://alpinelinux.org/cloud/
- Installing TrueNAS
- Installing Plex
- Which OS?
  - Ubuntu for VMs
  - Alpine, Devuan for Applications
  - Debian for Containers
- Changing UI colors
  - https://forum.proxmox.com/threads/changing-color-of-proxmox-gui.22013/
- LXC from Scratch (`ln -s /sbin/init /app/my-app`)
- Ubuntu VM w/ Cloud Init
- VLANs on MikroTik Cloud Router Switch
- VLANs on OPNSense / PFSense
- Corporate DNS via OPNSense
  - https://www.reddit.com/r/opnsense/comments/13hfl9v/which_ip_block_lists_do_you_apply_to_your_opnsense/
  - https://developers.cloudflare.com/1.1.1.1/infrastructure/network-operators/
  - https://www.youtube.com/watch?v=C00L9ngsGsw
  - https://github.com/cnbatch/GeoIP-Update-for-OPNsense
  - https://mullvad.net/en/help/dns-over-https-and-dns-over-tls
  - https://one.one.one.one/dns/ (1.1.1.3, 1.0.0.3)
  - https://blog.cloudflare.com/introducing-1-1-1-1-for-families/

## Authorized Training Partner Outline

For reference:

<kbd><img width="1012" alt="Image" src="https://github.com/user-attachments/assets/a487b72a-cdc2-4c51-b966-2e2537136f71" /></kbd>

<https://www.proxmox.com/en/services/training-courses/training>

# Quorum "Tie-Breaker" QDevice

https://pve.proxmox.com/wiki/Cluster_Manager#_corosync_external_vote_support

Allow the Backup Server, Mail Server (if physical), or network jumpboxes to vote:

1. Install `qdevice` (the qdevice client) on _all_ cluster nodes
   ```sh
   # For CLUSTER nodes
   apt-get install -y corosync-qdevice
   ```
2. Install `qnetd` (the qdevice network daemon) ONLY the external (vote-only) devices
   ```sh
   # for VOTE-ONLY devices
   apt-get install -y corosync-qnetd
   ```
2. From a node in the cluster, register the new voting device
   ```sh
   pvecm qdevice setup 192.168.1.101
   pvecm status
   ```

## Raspberry Pi as QDevice

If you have fewer than 5 nodes on your network, it may be helpful to use a QDevice to act as a tie-breaker for quorum voting.

A Raspberry Pi, Dell Optiplex Micro, HP ???, or another kind of inexpensive Mini PC can work great for this.

Due to the stark differences in network management, I recommend using Debian on Raspberry Pi rather than the Raspberry Pi OS:
- https://raspi.debian.net/

```sh
apt-get update
apt-get upgrade -y
apt-get install -y curl locales sudo vim wget

# uncomment 'en_US.UTF-8 UTF-8'
vi /etc/locale.gen

locale-gen 'en_US.UTF-8'
update-locale 'LANG="en_US.UTF-8"'

apt-get install -y corosync-qnetd

# set password to cluster password
passwd

# enable root, password login by replacing '#PermitRootLogin prohibit-password'
# with '#PermitRootLogin yes', which is generally bad practice, but required here
vi /etc/ssh/sshd_config
systemctl restart ssh
```

How to test that password login works:

```sh
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password root@my-pi
```

## Proxmox Performance

- NUMA (should be enabled by default)
  - https://chatgpt.com/share/67c3d679-8c14-800e-83e7-4ded71eb5a2e
- Virtio Ballooning
  - https://www.youtube.com/watch?v=H65FDUDPu9s
  - https://youtube.com/watch?v=rFmlxpgvAas&t=64
- Writeback vs Writethrough
  - https://www.youtube.com/watch?v=Aqxb-uO2Z-Q
  - https://pve.proxmox.com/wiki/Performance_Tweaks#Disk_Cache
- VirtIO SCSI Single
  - https://forum.proxmox.com/threads/default-setting-of-scsi-controller-is-now-virtio-scsi-single.121491/
- i440fx (simpler), q35 (passthru)
  - https://www.reddit.com/r/VFIO/comments/5ireij/differencesbenefits_between_i440fx_and_q35/
  - https://www.qemu.org/docs/master/system/i386/pc.html
  - https://www.qemu.org/docs/master/system/qemu-manpage.html
  - https://forum.proxmox.com/threads/i440fx-still-the-default.137759/
  - https://forum.proxmox.com/threads/q35-vs-i440fx.112147/

## Security

CPU Flags
- `lscpu | grep -E 'md_clear|pcid|spec|ssbd|ibpb|pdpe1gb|hv|evmcs|aes'`

Virtual machine escape
- https://en.wikipedia.org/wiki/Virtual_machine_escape

Container escape
- https://www.cybereason.com/blog/container-escape-all-you-need-is-cap-capabilities
- https://gist.github.com/FrankSpierings/5c79523ba693aaa38bc963083f48456c
- https://www.aquasec.com/cloud-native-academy/container-security/container-escape/
- https://www.panoptica.app/research/7-ways-to-escape-a-container

The effects of FUSE, nesting, etc
- https://chatgpt.com/c/67c74ff3-c7bc-800e-8633-b977d4ac38b2

Cluster Join happens via HTTPS API
- https://forum.proxmox.com/threads/cluster-fingerprint-join-information-and-ssh-keys.60576/

# Other

SDN
- https://www.youtube.com/watch?v=_lIk9p_SyvU
  - permissions (API users) are at the zone layer, VMs/LXCs are at the VNET layer
  - zones abstract (and aggregate) different bridge-layer technologies (vmbr, vlan, QinQ, vxlan)
  - VNETs abstract the instances of those techs - vmbr.10, vlan10, etc
- https://www.youtube.com/watch?v=EantX9Rfxls
  - firewall guests from host ??
- https://www.youtube.com/watch?v=PyJXRwqg494

About Networks (Ceph Public, Ceph Internal, Corosync)
- https://forum.proxmox.com/threads/how-do-i-limit-the-allocated-disk-space-for-cephfs.131915/post-580379

## Other

* Installation Video  
  * Setup Proxmox Hello World  
    * With a container  
    * With QMs  
* How to backup.  
* How to restore backups.  
* How to set up a cluster.  
* Recover cluster  
  * Recovering nodes  
    * Set the number of active nodes manually down. 4 \--\> 3\. Expected nodes down to 3\. In case recovery fails in a 2-4 node cluster.  
    * Active nodes need to vote above 51%  
    * If something happens to one of the other nodes, you only have 50%, which leads to a cascading catastrophic failure because it’s below the 51% threshold. The working nodes fail themselves.  
    * Share the story of nodes going down because 14 instead of 13\.  
* How to use network storage.  
* How to recover from failure of network storage.  
* Performance tuning.

I have a lot of short blog-style posts that could each turn into \< 5 minute videos.

- Why Proxmox?  
  - Affordability  
  - Reliability  
  - Flexibility  
  - Simplicity

\- What hardware to use for x use case?  
	AI \- latest hardware, once in a while \- pay per hour, use every day $80k \+ salary.  
	Lots of capacity \- older hardware,  containers, VMs, don’t have specific performance requirements. Add more RAM and CPU.  
		Nvme for drives \- faster, lower power expense isn’t too bad.  
		Storage \- rotational disks.  
	Privacy \- Maximum privacy and control. Need more control over, know other people can’t get into.

- What modes of failure are acceptable to you?  
  - Video transcoding (processing)  
  - Storage  
  - Uptime / availability

Redundancy

- High availability \- If you could just turn another server on, only have expense of 2 servers.  
- High reliability \- If having it go down for a couple hours is a big problem, just have four servers all the time, so that it stays up all the time and you can have it stay up while you’re working.

\- how to backup the host  
\- how to restore the host  
\- how to recover from a failed OS drive  
\- how to backup the guest VMs  
\- how to backup the guest LXCs  
\- how to restore guest VMs  
\- how to restore guest LXCs  
\- how to install Proxmox from iDRAC Remote Storage (NFS)  
\- How to replace a failed CephFS OSD and rebalance  
\- How to remove conflicting LVM volume names from a failed drive  
\- How create an NFS container

And I have a bunch of others.

The purpose of that would be more to draw in clients than students.