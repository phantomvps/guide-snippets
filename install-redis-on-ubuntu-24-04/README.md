# How to install Redis on Ubuntu 24.04 (tested)

Install Redis 7 on Ubuntu 24.04 from the Ubuntu archive, test it with redis-cli, add a password and a memory limit, keep it on localhost, and remove it.

Full guide: [How to install Redis on Ubuntu 24.04 (tested)](https://phantomvps.com/blog/install-redis-on-ubuntu-24-04?ref=github)

## Install

```
sudo apt update
sudo apt install -y redis-server
```

## Check that it works

```
redis-server --version
systemctl is-active redis-server
sudo ss -tlnp | grep 6379
redis-cli ping
redis-cli set greeting hello
redis-cli get greeting
```

```
Redis server v=7.0.15 ...
active
LISTEN 0  511  127.0.0.1:6379  0.0.0.0:*  users:(("redis-server",...))
LISTEN 0  511      [::1]:6379     [::]:*  users:(("redis-server",...))
PONG
OK
hello
```

## Basic configuration

```
grep -E '^(bind|protected-mode|supervised|port) ' /etc/redis/redis.conf
```

```
printf 'maxmemory 256mb\nmaxmemory-policy allkeys-lru\nrequirepass CHANGE_ME\n' | sudo tee -a /etc/redis/redis.conf
sudo systemctl restart redis-server
redis-cli ping
REDISCLI_AUTH='CHANGE_ME' redis-cli ping
REDISCLI_AUTH='CHANGE_ME' redis-cli config get maxmemory
```

## Update and remove

```
sudo apt update
sudo apt install --only-upgrade -y redis-server
```

```
sudo apt purge -y redis-server redis-tools
sudo apt autoremove -y --purge
sudo rm -rf /etc/redis /var/lib/redis /var/log/redis
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
