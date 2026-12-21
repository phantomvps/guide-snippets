# Let's Encrypt HTTPS on a VPS With Certbot

Get a free Let's Encrypt certificate on Ubuntu 24.04 or Debian 12 with Certbot and Nginx: DNS, firewall, renewal and fixes for common errors.

Full guide: [Let's Encrypt HTTPS on a VPS With Certbot](https://phantomvps.com/blog/https-letsencrypt-certbot-vps?ref=github)

## What you need before you start

```
getent hosts example.com
getent hosts www.example.com
```

## Open the firewall safely

```
sudo apt update
sudo apt install ufw
```

```
sudo ufw status
```

```
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

## Install Nginx and Certbot

```
sudo apt update
sudo apt install nginx certbot python3-certbot-nginx
```

```
certbot --version
```

```
sudo mkdir -p /var/www/example.com
echo '<h1>It works</h1>' | sudo tee /var/www/example.com/index.html
sudo tee /etc/nginx/sites-available/example.com > /dev/null <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;
    root /var/www/example.com;
    index index.html;
}
EOF
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

## Request the certificate

```
sudo certbot --nginx -d example.com -d www.example.com
```

```
curl -I https://example.com
sudo certbot certificates
```

## Check automatic renewal

```
systemctl list-timers certbot.timer
```

```
sudo certbot renew --dry-run
```

## Fix common errors

```
sudo ss -tlnp 'sport = :80'
```

---

Taken from the guide above (published 2026-12-21). The guide explains each step; read it before running these.
