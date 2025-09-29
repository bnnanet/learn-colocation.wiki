# Install

```sh
curl -sS https://webi.sh/caddy | sh
source ~/.config/envman/PATH.env
```

# Localhost

`Caddyfile`:
```Caddyfile
foo.localhost {
	tls internal
	reverse_proxy localhost:3001
}

bar.localhost {
	tls internal
	reverse_proxy localhost:3002
}
```

# Multi-site

`~/srv/caddy/Caddyfile`:
```Caddyfile
import ./sites-enabled/*.Caddyfile
```

`~/srv/caddy/sites-enabled/example.Caddyfile`:
```Caddyfile
example.com {
	handle /api/* {
		reverse_proxy localhost:8080
	}

	handle /* {
		respond <<END
			OK
			
			END 200
	}
}
```