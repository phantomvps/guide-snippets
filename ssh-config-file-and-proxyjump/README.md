# SSH config file and ProxyJump: aliases and jump hosts

Use ~/.ssh/config for short aliases, IdentityFile, IdentitiesOnly and ProxyJump to reach a server behind another one. Includes permissions, ssh -G and Windows paths.

Full guide: [SSH config file and ProxyJump: aliases and jump hosts](https://phantomvps.com/blog/ssh-config-file-and-proxyjump?ref=github)

## Write Host blocks with HostName, User, Port and IdentityFile

```
Host web1
    HostName 203.0.113.10
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes

Host db1
    HostName 10.0.0.5
    User deploy
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
    ProxyJump web1

Host *
    ServerAliveInterval 60
```

## Reach a server behind another server with ProxyJump

```
ssh web1
ssh db1
ssh -J deploy@203.0.113.10:2222 deploy@10.0.0.5
scp -J web1 backup.tar.gz db1:~/
```

## File permissions: what ssh insists on

```
mkdir -p ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config ~/.ssh/id_ed25519_work
chmod 644 ~/.ssh/id_ed25519_work.pub
```

## Debug it: ssh -G and ssh -v

```
ssh -G db1 | grep -i -E '^(hostname|user|port|identityfile|proxyjump) '
ssh -v db1
```

## Windows, domain accounts and a place to run it

```
ssh -i $env:USERPROFILE\.ssh\id_ed25519_work -p 2222 deploy@203.0.113.10
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
