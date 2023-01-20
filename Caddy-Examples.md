## Cloudflare

### Jellyfin

```
sub.domain.com {
    reverse_proxy 127.0.0.1:8096
    tls {
        dns cloudflare cloudflare-api
    }
}
```

Save as
Caddyfile

### NextCloud

```
files.domain.com {
    reverse_proxy 127.0.0.1:8484
    tls {
        dns cloudflare cloudflare-api
    }
}
```

Save as
Caddyfile

## Duckdns


### Jellyfin

```
subdomain.duckdns.org {
    reverse_proxy 127.0.0.1:8096
    tls {
        dns duckdns access_token
    }
}
```

Save as 
Caddyfile

### NextCloud

```
subdomain.duckdns.org {
    reverse_proxy 127.0.0.1:8484
    tls {
        dns duckdns access_token
    }
}
```

Save as
Caddyfile

## Wordpress

```
sub.yourdomain.com {
    root C:\directory\wheres-your-wordpress-root-is\yourdomain
    php_fastcgi 127.0.0.1:9000
    file_server
    encode gzip
}
```

Save as 
Caddyfile