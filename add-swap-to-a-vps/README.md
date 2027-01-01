# Add a swap file to a small VPS

How to create a swap file on a Linux VPS, make it permanent, tune swappiness and recognise when you simply need more RAM.

Full guide: [Add a swap file to a small VPS](https://phantomvps.com/blog/add-swap-to-a-vps?ref=github)

## Check first

```
free -h
swapon --show
```

## Create a 2 GB swap file

```
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## Tune it

```
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swap.conf
sudo sysctl --system
```

---

Taken from the guide above (published 2026-11-16). The guide explains each step; read it before running these.
