# VPS or dedicated server for Minecraft: how to decide

Work out whether a VPS or a dedicated server suits your Minecraft server. Learn what the game uses, how to measure your own load, and how to move later.

Full guide: [VPS or dedicated server for Minecraft: how to decide](https://phantomvps.com/blog/vps-or-dedicated-for-minecraft?ref=github)

## Measure your current server first

```
nproc
lscpu | grep 'Model name'
free -h
df -h /
```

## Start on a VPS and move later

```
tar -czf ~/minecraft-backup.tar.gz -C ~/minecraft .
```

```
scp ~/minecraft-backup.tar.gz user@203.0.113.10:~
```

```
mkdir -p ~/minecraft
tar -xzf ~/minecraft-backup.tar.gz -C ~/minecraft
```

## Open the game port without locking yourself out

```
sudo apt install ufw
sudo ufw allow OpenSSH
sudo ufw allow 25565/tcp
sudo ufw enable
sudo ufw status
```

---

Taken from the guide above (published 2026-12-24). The guide explains each step; read it before running these.
