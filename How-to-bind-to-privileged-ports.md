## For a single Binary

https://webinstall.dev/setcap-netbind/

```sh
setcap-netbind node
```

```sh
sudo setcap 'cap_net_bind_service=+ep' "$(readlink -f "$(command -v node)")"
```

## For all Users

```sh
sudo sysctl -w net.ipv4.ip_unprivileged_port_start=0
```

`/etc/sysctl.d/99-low-ports.conf`:
```text
net.ipv4.ip_unprivileged_port_start = 0
```