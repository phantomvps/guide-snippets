# How to set up HAProxy load balancing for two backends

Set up HAProxy on Ubuntu 24.04 or Debian 12 to balance HTTP traffic between two backends, with health checks and a safe firewall order.

Full guide: [How to set up HAProxy load balancing for two backends](https://phantomvps.com/blog/haproxy-load-balancing-two-backends?ref=github)

## What you need before you start

```
sudo ss -tlnp | grep ':80 ' || echo 'port 80 is free'
curl -sI http://203.0.113.11/ | head -n 1
curl -sI http://203.0.113.12/ | head -n 1
```

## Install HAProxy

```
sudo apt update
sudo apt install haproxy
haproxy -v
```

## Add the frontend, backend and a local status page

```
sudo nano /etc/haproxy/haproxy.cfg
```

```
frontend web_in
    bind *:80
    default_backend web_servers

backend web_servers
    balance roundrobin
    option forwardfor
    option httpchk GET /
    server web1 203.0.113.11:80 check inter 5s fall 3 rise 2
    server web2 203.0.113.12:80 check inter 5s fall 3 rise 2

listen stats
    bind 127.0.0.1:8404
    stats enable
    stats uri /stats
```

```
    option httpchk
    http-check send meth GET uri / ver HTTP/1.1 hdr Host example.com
```

```
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
```

```
sudo systemctl reload haproxy
sudo systemctl status haproxy --no-pager
```

## Open port 80 without locking yourself out

```
sudo ufw status
```

```
sudo ufw allow 80/tcp
sudo ufw status
```

## Test the balancing and the health check

```
echo 'backend 1' | sudo tee /var/www/html/index.html
echo 'backend 2' | sudo tee /var/www/html/index.html
```

```
for i in 1 2 3 4; do curl -s http://203.0.113.10/; done
```

```
curl -s 'http://127.0.0.1:8404/stats;csv' | cut -d, -f1,2,18
```

```
sudo systemctl stop nginx
```

## Common adjustments

```
sudo ufw allow from 203.0.113.10 to any port 80 proto tcp
sudo ufw delete allow 80/tcp
sudo ufw status
```

---

Taken from the guide above (published 2026-12-26). The guide explains each step; read it before running these.
