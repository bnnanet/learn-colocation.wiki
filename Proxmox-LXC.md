# Internals

The container URLs look like:

- http://download.proxmox.com/images/system/alpine-3.22-default_20250617_amd64.tar.xz
- http://download.proxmox.com/images/system/debian-13-standard_13.1-2_amd64.tar.zst
- http://download.proxmox.com/images/system/ubuntu-24.04-standard_24.04-2_amd64.tar.zst

Note: Browser are BLOCKED, but `curl`, `wget`, etc should work.

The list of Proxmox container template images is obtained from URLs such as:

- https://releases.turnkeylinux.org/pve/aplinfo.dat
- http://download.proxmox.com/images/aplinfo-pve-9.dat
- http://download.proxmox.com/images/aplinfo-pve-8.dat
- http://download.proxmox.com/images/aplinfo-pve-7.dat

These are simple text files in the following format:

```text
Package: pve-web-news
Description: News displayed on the admin interface
  <b>Welcome</b> to the Proxmox Virtual Environment!<br><br>
  For more information please visit our homepage at
  <a href='https://www.proxmox.com' target='_blank'>www.proxmox.com</a>

Package: alpine-3.22-default
Version: 20250617
Type: lxc
OS: alpine
Section: system
Maintainer: Proxmox Support Team <support@proxmox.com>
Architecture: amd64
Location: system/alpine-3.22-default_20250617_amd64.tar.xz
md5sum: 7876712da358f2536dc0baa18169aed4
sha512sum: 1900ccb1b092b5563c0430ff9d9ede63c23bf2fa4a872b8816d2b03d711c76c1d2ea2241796ebaa58292caee75a01e325b7a9c86f63e36d9f9425b45e0115469
Infopage: https://linuxcontainers.org
Description: LXC default image for alpine 3.22 (20250617)

Package: debian-13-standard
Version: 13.1-2
Type: lxc
OS: debian-13
Section: system
Maintainer: Proxmox Support Team <support@proxmox.com>
Architecture: amd64
Location: system/debian-13-standard_13.1-2_amd64.tar.zst
md5sum: 5ee736fbc37d2068ca6695d7686b7d62
sha512sum: 5aec4ab2ac5c16c7c8ecb87bfeeb10213abe96db6b85e2463585cea492fc861d7c390b3f9c95629bf690b95e9dfe1037207fc69c0912429605f208d5cb2621f8
Infopage: https://pve.proxmox.com/wiki/Linux_Container#pct_supported_distributions
Description: Debian 13 Trixie (standard)
 A small Debian Trixie system including all standard packages.

Package: ubuntu-24.04-standard
Version: 24.04-2
Type: lxc
OS: ubuntu-24.04
Section: system
Maintainer: Proxmox Support Team <support@proxmox.com>
Architecture: amd64
Location: system/ubuntu-24.04-standard_24.04-2_amd64.tar.zst
md5sum: 4030982618eeae70854e8f9711adbd09
sha512sum: 45c2978e6b97fe292ada95fe06834276015e5739a594db4de2fdfd830fa0c37942e8ae118fc1e32ffd9154b3f9378b592738b668ea3957db41f2907b86f219de
Infopage: https://pve.proxmox.com/wiki/Linux_Container#pct_supported_distributions
Description: Ubuntu 24.04 Noble (standard)
 A small Ubuntu 24.04 Noble Numbat system including all standard packages.

```

They are referenced in the PERL source code on each node:

`/usr/share/perl5/PVE/APLInfo.pm`:
```pl
sub get_apl_sources {
    my $sources = [
        {   
            host => "download.proxmox.com",
            url => "http://download.proxmox.com/images",
            file => 'aplinfo-pve-9.dat',
        },
        {   
            host => "releases.turnkeylinux.org",
            url => "https://releases.turnkeylinux.org/pve",
            file => 'aplinfo.dat',
        },
    ];
    
    return $sources;
}   
```