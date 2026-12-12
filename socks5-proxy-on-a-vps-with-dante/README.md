# SOCKS5 proxy on a VPS with Dante: setup and test

Install Dante (danted) on Ubuntu 24.04 or Debian 12, require a login, limit it to your IP, open the firewall and test with curl --socks5-hostname.

Full guide: [SOCKS5 proxy on a VPS with Dante: setup and test](https://phantomvps.com/blog/socks5-proxy-on-a-vps-with-dante?ref=github)

## Install Dante and create a login user

```
sudo apt update
sudo apt install dante-server
ip -br addr
```

```
sudo useradd -r -s /usr/sbin/nologin proxyuser
sudo passwd proxyuser
```

## Configure /etc/danted.conf

```
logoutput: syslog
internal: eth0 port = 1080
external: eth0

socksmethod: username
clientmethod: none

user.privileged: root
user.unprivileged: nobody

client pass {
    from: 203.0.113.7/32 to: 0.0.0.0/0
    log: error
}

socks pass {
    from: 203.0.113.7/32 to: 0.0.0.0/0
    command: connect
    log: error
}
```

## Start it, open the firewall, and check that it works

```
sudo systemctl enable --now danted
sudo systemctl status danted
sudo ss -ltnp | grep 1080
sudo journalctl -u danted -e
```

```
sudo ufw allow from 203.0.113.7 to any port 1080 proto tcp
sudo ufw status numbered
```

```
curl --socks5-hostname 198.51.100.10:1080 --proxy-user proxyuser:PASSWORD https://ifconfig.me
curl --socks5-hostname 198.51.100.10:1080 https://ifconfig.me
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
