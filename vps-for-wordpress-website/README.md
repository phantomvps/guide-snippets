# VPS for a WordPress website

Setting up a WordPress VPS: how much RAM and CPU you need, which stack to install, how to get HTTPS, and how to keep the site updated and backed up.

Full guide: [VPS for a WordPress website](https://phantomvps.com/blog/vps-for-wordpress-website?ref=github)

## Quick Ubuntu 24.04 commands (Nginx, PHP, MariaDB & HTTPS)

```
sudo apt update && sudo apt install -y nginx mariadb-server \
  php-fpm php-mysql php-curl php-gd php-mbstring php-xml php-zip \
  certbot python3-certbot-nginx
sudo mysql_secure_installation
sudo ufw allow 22/tcp && sudo ufw allow 80/tcp && sudo ufw allow 443/tcp && sudo ufw enable
sudo certbot --nginx -d example.com -d www.example.com
```

---

Taken from the guide above (published 2026-11-15). The guide explains each step; read it before running these.
