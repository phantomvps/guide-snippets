# What is Caddy? A web server with automatic HTTPS explained

Caddy is a web server and reverse proxy that gets and renews HTTPS certificates by itself. Learn how it works and set it up on Ubuntu 24.04 or Debian 12.

Full guide: [What is Caddy? A web server with automatic HTTPS explained](https://phantomvps.com/blog/what-is-caddy-web-server?ref=github)

## Install Caddy on Ubuntu 24.04 or Debian 12

```
sudo apt update
sudo apt install caddy
caddy version
systemctl status caddy --no-pager
```

```
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status
```

## Serve a static site with HTTPS

```
sudo mkdir -p /var/www/example.com
echo '<h1>Hello from Caddy</h1>' | sudo tee /var/www/example.com/index.html
```

```
sudo cp /etc/caddy/Caddyfile /etc/caddy/Caddyfile.bak
sudo tee /etc/caddy/Caddyfile > /dev/null <<'EOF'
example.com {
    root * /var/www/example.com
    file_server
}
EOF
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

```
curl -I https://example.com
```

## Use Caddy as a reverse proxy

```
sudo tee /etc/caddy/Caddyfile > /dev/null <<'EOF'
example.com {
    reverse_proxy 127.0.0.1:3000
}
EOF
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

```
sudo journalctl -u caddy --no-pager -n 50
```

---

Taken from the guide above (published 2026-12-27). The guide explains each step; read it before running these.
