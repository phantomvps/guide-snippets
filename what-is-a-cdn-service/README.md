# What is a CDN service and when does a VPS site need one

A CDN caches files near visitors. Learn what it does, what it cannot fix, how to measure your site first and how to prepare a VPS origin.

Full guide: [What is a CDN service and when does a VPS site need one](https://phantomvps.com/blog/what-is-a-cdn-service?ref=github)

## Measure before you add one

```
curl -o /dev/null -s -w 'dns %{time_namelookup}s connect %{time_connect}s tls %{time_appconnect}s first-byte %{time_starttransfer}s total %{time_total}s\n' https://example.com/
```

```
curl -sI https://example.com/css/site.css | grep -i -E 'cache-control|etag|last-modified'
```

## Make your origin cache-friendly

```
example.com {
    root * /var/www/example.com
    encode zstd gzip
    @static path *.css *.js *.png *.jpg *.svg *.woff2
    header @static Cache-Control "public, max-age=86400"
    file_server
}
```

```
sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo systemctl reload caddy
```

---

Taken from the guide above (published 2026-12-27). The guide explains each step; read it before running these.
