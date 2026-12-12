# Proton alternatives: self-host your own services on a VPS

Which Proton services you can replace with self-hosted tools on a Linux VPS, which you should not, and how to set up a safe base server first.

Full guide: [Proton alternatives: self-host your own services on a VPS](https://phantomvps.com/blog/proton-alternative-self-hosted?ref=github)

## Set up the base server in a safe order

```
adduser alice
usermod -aG sudo alice
```

```
ssh-copy-id alice@203.0.113.10
```

```
mkdir -p /home/alice/.ssh
cp /root/.ssh/authorized_keys /home/alice/.ssh/authorized_keys
chown -R alice:alice /home/alice/.ssh
chmod 700 /home/alice/.ssh
chmod 600 /home/alice/.ssh/authorized_keys
```

```
ssh -o PasswordAuthentication=no alice@203.0.113.10
```

```
sudo ss -tlnp | grep sshd
sudo apt update
sudo apt install -y ufw
sudo ufw limit 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

```
echo 'PasswordAuthentication no' | sudo tee /etc/ssh/sshd_config.d/00-hardening.conf
sudo sshd -t
sudo systemctl reload ssh
sudo sshd -T | grep -i passwordauthentication
```

```
sudo apt install -y unattended-upgrades
systemctl status unattended-upgrades --no-pager
```

## Keep services off the public internet

```
sudo ss -tlnp
```

```
-p 127.0.0.1:8080:80
```

---

Taken from the guide above (published 2026-12-12). The guide explains each step; read it before running these.
