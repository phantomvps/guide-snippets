# Anti-DDoS Basics for a VPS: What You Can Do Yourself

What a single Linux VPS can and cannot do against DDoS attacks: firewall limits, SYN cookies, nginx rate limits, fail2ban and how to spot a flood.

Full guide: [Anti-DDoS Basics for a VPS: What You Can Do Yourself](https://phantomvps.com/blog/anti-ddos-basics-vps-self-help?ref=github)

## Close everything you do not use

```
sudo ss -tulpn
```

```
sudo apt update
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

```
grep ^IPV6 /etc/default/ufw
```

## Check the TCP stack: SYN cookies

```
sysctl net.ipv4.tcp_syncookies
```

```
sudo tee /etc/sysctl.d/90-antiddos.conf >/dev/null <<'EOF'
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 4096
EOF
sudo sysctl --system
sysctl net.ipv4.tcp_max_syn_backlog
```

## Rate-limit your web server

```
sudo apt install nginx
```

```
sudo tee /etc/nginx/conf.d/ratelimit.conf >/dev/null <<'EOF'
limit_req_zone $binary_remote_addr zone=perip:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=connperip:10m;
limit_req_status 429;
limit_conn_status 429;
client_header_timeout 10s;
client_body_timeout 10s;
send_timeout 10s;
EOF
```

```
limit_req zone=perip burst=20 nodelay;
limit_conn connperip 20;
```

```
sudo nginx -t && sudo systemctl reload nginx
```

```
sudo tee /etc/nginx/conf.d/realip.conf >/dev/null <<'EOF'
set_real_ip_from 203.0.113.5;
real_ip_header X-Forwarded-For;
EOF
sudo nginx -t && sudo systemctl reload nginx
```

## Slow down SSH brute-force with fail2ban

```
sudo apt install fail2ban python3-systemd
sudo tee /etc/fail2ban/jail.d/sshd.local >/dev/null <<'EOF'
[sshd]
enabled = true
backend = systemd
maxretry = 5
findtime = 10m
bantime = 1h
ignoreip = 127.0.0.1/8 ::1 203.0.113.10
EOF
sudo systemctl enable fail2ban
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

## Spot an attack and react

```
ss -s
sudo ss -Htn state syn-recv | wc -l
ss -Htn state established '( sport = :80 or sport = :443 )' | tr -s ' ' | cut -d' ' -f4 | rev | cut -d: -f2- | rev | sort | uniq -c | sort -rn | head
```

```
sudo cut -d' ' -f1 /var/log/nginx/access.log | sort | uniq -c | sort -rn | head
```

```
echo "$SSH_CLIENT"
```

```
sudo ufw insert 1 deny from 198.51.100.23
```

```
sudo ufw delete deny from 198.51.100.23
```

---

Taken from the guide above (published 2026-12-20). The guide explains each step; read it before running these.
