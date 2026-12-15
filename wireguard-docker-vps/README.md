# Run WireGuard in Docker on a VPS

Run a WireGuard VPN server in Docker on Ubuntu 24.04 or Debian 12 with Docker Compose. Covers the compose file, firewall order, client configs and checks.

Full guide: [Run WireGuard in Docker on a VPS](https://phantomvps.com/blog/wireguard-docker-vps?ref=github)

## What you need first

```
docker --version
docker compose version
```

```
sudo modprobe wireguard && echo "wireguard is available"
```

## Create the compose file

```
mkdir -p ~/wireguard
cd ~/wireguard
nano compose.yaml
```

```
services:
  wireguard:
    image: lscr.io/linuxserver/wireguard:latest
    container_name: wireguard
    cap_add:
      - NET_ADMIN
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - SERVERURL=203.0.113.10
      - SERVERPORT=51820
      - PEERS=laptop,phone
      - PEERDNS=auto
      - INTERNAL_SUBNET=10.13.13.0
    volumes:
      - ./config:/config
    ports:
      - 51820:51820/udp
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1
    restart: unless-stopped
```

## Open the UDP port without locking yourself out

```
sudo ss -tlnp | grep sshd
```

```
sudo ufw allow 22/tcp
sudo ufw allow 51820/udp
sudo ufw enable
sudo ufw status
```

```
sudo systemctl restart docker
```

## Start it and collect the client configs

```
docker compose up -d
docker compose logs wireguard
```

```
sudo ls config
sudo cat config/peer_laptop/peer_laptop.conf
```

```
docker exec -it wireguard /app/show-peer phone
```

## Check that the tunnel works

```
docker exec wireguard wg show
```

## Add peers, update and clean up

```
sudo cp -a config config.bak
```

```
docker compose up -d
docker exec -it wireguard /app/show-peer tablet
```

```
docker compose pull
docker compose up -d
```

---

Taken from the guide above (published 2026-12-15). The guide explains each step; read it before running these.
