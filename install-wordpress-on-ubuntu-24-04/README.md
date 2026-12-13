# How to install WordPress (LEMP) on Ubuntu 24.04 (tested)

Install WordPress on Ubuntu 24.04 with Nginx, MariaDB and PHP-FPM (LEMP): verified download, WP-CLI setup, firewall and removal. Every step tested.

Full guide: [How to install WordPress (LEMP) on Ubuntu 24.04 (tested)](https://phantomvps.com/blog/install-wordpress-on-ubuntu-24-04?ref=github)

## Install

```
sudo apt update
sudo apt install -y nginx mariadb-server php8.3-fpm php8.3-cli php8.3-mysql php8.3-curl php8.3-gd php8.3-mbstring php8.3-xml php8.3-zip php8.3-intl
systemctl is-active nginx mariadb php8.3-fpm
```

```
sudo mariadb -e "CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci; CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'CHANGE_ME'; GRANT ALL ON wordpress.* TO 'wpuser'@'localhost'; FLUSH PRIVILEGES;"
```

```
cd /tmp
curl -fsSLO https://wordpress.org/latest.tar.gz
echo "$(curl -s https://wordpress.org/latest.tar.gz.sha1)  latest.tar.gz" | sha1sum -c
sudo mkdir -p /var/www/wordpress
sudo tar -xzf latest.tar.gz -C /var/www/wordpress --strip-components=1
sudo chown -R www-data:www-data /var/www/wordpress
rm latest.tar.gz
```

## Basic configuration

```
sudo tee /etc/nginx/sites-available/wordpress.conf >/dev/null <<'CONF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    root /var/www/wordpress;
    index index.php;
    client_max_body_size 64M;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
CONF
sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/wordpress.conf /etc/nginx/sites-enabled/wordpress.conf
sudo nginx -t
sudo systemctl reload nginx
```

```
curl -fsSLo /tmp/wp-cli.phar https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
php /tmp/wp-cli.phar --info | head -3
sudo install -m 755 /tmp/wp-cli.phar /usr/local/bin/wp
rm /tmp/wp-cli.phar
```

```
cd /var/www/wordpress
sudo -u www-data wp config create --dbname=wordpress --dbuser=wpuser --dbpass=CHANGE_ME --dbhost=localhost
sudo -u www-data wp db check
SERVER_IP=$(hostname -I | awk '{print $1}')
sudo -u www-data wp core install --url="http://$SERVER_IP" --title="My Site" --admin_user=siteadmin --admin_password=CHANGE_ME --admin_email=admin@example.com --skip-email
```

```
printf 'upload_max_filesize = 64M\npost_max_size = 64M\nmemory_limit = 256M\n' | sudo tee /etc/php/8.3/fpm/conf.d/99-wordpress.ini
sudo systemctl restart php8.3-fpm
```

## Check that it works

```
sudo -u www-data wp core version
curl -s "http://$SERVER_IP/" | grep -o '<title>[^<]*</title>'
curl -sI "http://$SERVER_IP/wp-login.php" | head -1
sudo -u www-data wp core check-update
```

```
7.2
<title>My Site</title>
HTTP/1.1 200 OK
Success: WordPress is at the latest version.
```

## Open the firewall port

```
sudo ufw allow 'Nginx Full'
sudo ufw status | head -2
```

## Update and remove

```
sudo -u www-data wp plugin update --all
sudo apt update
sudo apt install --only-upgrade -y nginx mariadb-server php8.3-fpm
```

```
cd ~
sudo rm -f /usr/local/bin/wp
sudo mariadb -e "DROP DATABASE wordpress; DROP USER 'wpuser'@'localhost';"
sudo rm -rf /var/www/wordpress
sudo systemctl stop nginx mariadb php8.3-fpm
sudo apt purge -y nginx nginx-common mariadb-server mariadb-client mariadb-common 'mariadb-*' 'php8.3*' php-common
sudo apt autoremove -y --purge
sudo rm -rf /etc/nginx /var/lib/mysql /etc/mysql /var/log/mysql /etc/php /var/lib/php /var/www/html
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
