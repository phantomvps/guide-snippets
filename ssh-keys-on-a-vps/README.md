# SSH keys on a VPS

Step by step: create an SSH key, add it to your VPS, test it safely and turn off password login without locking yourself out.

Full guide: [SSH keys on a VPS](https://phantomvps.com/blog/ssh-keys-on-a-vps?ref=github)

## 1. Create a key on your own computer

```
ssh-keygen -t ed25519 -C "my-laptop"
```

## 2. Add the public key to the server

```
ssh-copy-id USER@YOUR-IP
```

```
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh USER@YOUR-IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

---

Taken from the guide above (published 2026-11-15). The guide explains each step; read it before running these.
