# Connect via SSH (or HTTPS)

User: root
Pass: calvin

- R620, R630: 192.168.0.120/24
- R640: DHCP

# Set the password

```sh
racadm get iDRAC.Users.2.UserName
# [Key=iDRAC.Embedded.1#Users.2]
# UserName=root

racadm set iDRAC.Users.2.Password "Super Secret"
```

# Disable the iDRAC Host Header Check

So that you can proxy it from alternate hostnames.

```sh
racadm set idrac.webserver.HostHeaderCheck 0
```