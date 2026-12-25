# Docker volumes and backups on a VPS

How to back up Docker volumes on a Linux VPS: archive named volumes, dump databases safely, schedule the job and test a restore.

Full guide: [Docker volumes and backups on a VPS](https://phantomvps.com/blog/docker-volumes-backup-vps?ref=github)

## Know what you need to back up

```
docker volume ls
docker volume inspect myapp_db-data
```

## Archive a named volume with a throwaway container

```
mkdir -p "$HOME/backups"
docker run --rm \
  -v myapp_db-data:/data:ro \
  -v "$HOME/backups":/backup \
  alpine tar czf "/backup/myapp_db-data-$(date +%F).tar.gz" -C /data .
```

```
tar tzf "$HOME/backups/myapp_db-data-$(date +%F).tar.gz" | head
```

## Dump databases instead of copying their files

```
docker compose exec -T db pg_dump -U appuser appdb | gzip > "$HOME/backups/appdb-$(date +%F).sql.gz"
```

```
gunzip -c "$HOME/backups/appdb-2026-12-25.sql.gz" | docker compose exec -T db psql -U appuser appdb
```

## Stop the container for a consistent copy

```
cd ~/myapp
docker compose stop app
docker run --rm -v myapp_app-data:/data:ro -v "$HOME/backups":/backup alpine tar czf "/backup/myapp_app-data-$(date +%F).tar.gz" -C /data .
docker compose start app
```

## Run it on a schedule

```
sudo tee /usr/local/sbin/backup-volume.sh >/dev/null <<'EOF'
#!/bin/sh
set -eu
VOL=myapp_db-data
DEST=/var/backups/docker
mkdir -p "$DEST"
docker run --rm -v "$VOL":/data:ro -v "$DEST":/backup alpine \
  tar czf "/backup/$VOL-$(date +%F).tar.gz" -C /data .
find "$DEST" -name "$VOL-*.tar.gz" -mtime +7 -delete
EOF
sudo chmod 750 /usr/local/sbin/backup-volume.sh
sudo /usr/local/sbin/backup-volume.sh
ls -l /var/backups/docker
```

```
echo '30 2 * * * root /usr/local/sbin/backup-volume.sh' | sudo tee /etc/cron.d/docker-volume-backup
sudo chmod 644 /etc/cron.d/docker-volume-backup
```

## Copy backups off the server and test a restore

```
docker volume create restore-test
docker run --rm \
  -v restore-test:/data \
  -v /var/backups/docker:/backup:ro \
  alpine tar xzf /backup/myapp_db-data-2026-12-25.tar.gz -C /data
docker run --rm -v restore-test:/data:ro alpine ls -la /data
docker volume rm restore-test
```

---

Taken from the guide above (published 2026-12-25). The guide explains each step; read it before running these.
