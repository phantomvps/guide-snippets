# Pay for a VPS with crypto instead of Payeer

Payeer is not accepted, but you can pay for a VPS with crypto. Pick a coin, send the exact amount on the right network, then log in safely.

Full guide: [Pay for a VPS with crypto instead of Payeer](https://phantomvps.com/blog/vps-payment-alternatives-to-payeer?ref=github)

## First login: create a user in a safe order

```
ssh root@203.0.113.10
cat /etc/os-release
```

```
apt update && apt install -y sudo
adduser deploy
usermod -aG sudo deploy
```

```
mkdir -p /home/deploy/.ssh
cp /root/.ssh/authorized_keys /home/deploy/.ssh/authorized_keys
chown -R deploy:deploy /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys
```

```
ssh-copy-id deploy@203.0.113.10
```

```
ssh deploy@203.0.113.10
sudo whoami
```

## Lock down SSH, but only after the test

```
sudo tee /etc/ssh/sshd_config.d/01-hardening.conf >/dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
EOF
sudo sshd -t
sudo systemctl reload ssh
```

```
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication'
```

---

Taken from the guide above (published 2026-12-12). The guide explains each step; read it before running these.
