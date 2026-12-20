# Run Caddy as a systemd Service on Ubuntu 24.04

Install Caddy from its apt repository, enable it with systemctl, open ports 80 and 443 safely, reload config and read logs with journalctl.

Full guide: [Run Caddy as a systemd Service on Ubuntu 24.04](https://phantomvps.com/blog/caddy-systemd-service-ubuntu?ref=github)

## Install Caddy from the official repository

```
sudo apt update
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo chmod o+r /usr/share/keyrings/caddy-stable-archive-keyring.gpg
sudo chmod o+r /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install -y caddy
```

```
caddy version
apt policy caddy
```

## Check that the service is running and enabled

```
systemctl status caddy --no-pager
systemctl is-enabled caddy
sudo ss -tulpn | grep caddy
```

```
sudo ss -tulpn | grep -E ':(80|443)\b'
```

```
sudo systemctl disable --now nginx
sudo systemctl disable --now apache2
```

```
sudo systemctl start caddy
systemctl status caddy --no-pager
```

## Open ports 80 and 443 without locking yourself out

```
sudo ufw status
```

```
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 443/udp
sudo ufw enable
sudo ufw status verbose
```

## Write a Caddyfile and reload safely

```
sudo tee /etc/caddy/Caddyfile > /dev/null <<'EOF'
example.com {
    reverse_proxy 127.0.0.1:3000
}
EOF
```

```
sudo -u caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
sudo systemctl reload caddy
```

```
curl -I https://example.com
```

## Read logs with journalctl

```
sudo journalctl -u caddy --no-pager -n 50
sudo journalctl -u caddy -f
```

```
sudo journalctl --list-boots
```

```
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\n' | sudo tee /etc/systemd/journald.conf.d/persistent.conf
sudo systemctl restart systemd-journald
ls -d /var/log/journal
```

## Change service settings with a drop-in

```
systemctl cat caddy
```

```
sudo systemctl edit caddy
```

```
[Service]
RestartSec=5s
```

---

Taken from the guide above (published 2026-12-20). The guide explains each step; read it before running these.
