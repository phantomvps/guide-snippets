# VPS snapshots vs backups: what each one protects

A snapshot undoes a change fast; a backup is a separate tested copy of your data. See what each protects on a Linux VPS and how to use both.

Full guide: [VPS snapshots vs backups: what each one protects](https://phantomvps.com/blog/vps-snapshot-vs-backup?ref=github)

## If your plan has no snapshots: snapshots inside the server

```
lsblk -f
sudo vgs
```

```
sudo lvcreate --size 5G --snapshot --name pre-change /dev/vg0/root
sudo lvs
sudo lvremove vg0/pre-change
```

## Before a risky change: snapshot plus a small copy

```
sudo sh -c 'umask 077; tar -czf /root/etc-before-change.tar.gz /etc'
sudo tar -tzf /root/etc-before-change.tar.gz | head
```

## Make databases safe to restore

```
sudo bash -c 'set -o pipefail; umask 077; cd /tmp && runuser -u postgres -- pg_dumpall | gzip > /var/backups/pg-all.sql.gz'
sudo gzip -t /var/backups/pg-all.sql.gz && echo gzip ok
sudo zcat /var/backups/pg-all.sql.gz | head -n 20
```

## Restoring safely and proving it works

```
sudo mkdir -p /tmp/restore-test
sudo tar -xzf /root/etc-before-change.tar.gz -C /tmp/restore-test
sudo ls /tmp/restore-test/etc | head
sudo rm -r /tmp/restore-test
```

---

Taken from the guide above (published 2026-12-23). The guide explains each step; read it before running these.
