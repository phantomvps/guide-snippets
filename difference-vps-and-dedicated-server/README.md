# VPS vs dedicated server: the real difference

A VPS is a slice of a shared machine; a dedicated server is the whole machine. See what changes for CPU, disk and control, and how to check which you have.

Full guide: [VPS vs dedicated server: the real difference](https://phantomvps.com/blog/difference-vps-and-dedicated-server?ref=github)

## Check what you are running on

```
systemd-detect-virt
lscpu | grep -i -E 'model name|hypervisor|virtualization'
nproc
free -h
lsblk -d -o NAME,SIZE,ROTA,TYPE
```

```
vmstat 5 3
```

---

Taken from the guide above (published 2026-12-13). The guide explains each step; read it before running these.
