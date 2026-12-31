# Firewall on a VPS with ufw

How to set up the ufw firewall on Debian or Ubuntu without locking yourself out, and the firewalld equivalent for AlmaLinux and Rocky.

Full guide: [Firewall on a VPS with ufw](https://phantomvps.com/blog/ufw-firewall-on-a-vps?ref=github)

## Debian and Ubuntu: ufw

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

```
sudo ufw allow 22/tcp
```

```
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

```
sudo ufw enable
sudo ufw status verbose
```

## AlmaLinux and Rocky: firewalld

```
sudo systemctl enable --now firewalld
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-service=http --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

---

Taken from the guide above (published 2026-11-15). The guide explains each step; read it before running these.
