# DNS DDoS protection: what you can do for your own DNS

Practical DNS DDoS protection on a Linux VPS: close open resolvers, rate-limit answers, firewall port 53, and plan for the limits of a single server.

Full guide: [DNS DDoS protection: what you can do for your own DNS](https://phantomvps.com/blog/dns-ddos-protection-basics?ref=github)

## Check whether you are an open resolver

```
sudo ss -lntup 'sport = :53'
```

```
dig +time=3 +tries=1 example.com @203.0.113.10
```

## Lock down a recursive resolver (Unbound)

```
sudo tee /etc/unbound/unbound.conf.d/lockdown.conf >/dev/null <<'EOF'
server:
    interface: 127.0.0.1
    access-control: 127.0.0.0/8 allow
    access-control: 0.0.0.0/0 refuse
    access-control: ::/0 refuse
EOF
sudo unbound-checkconf
sudo systemctl restart unbound
```

## Rate-limit an authoritative server (BIND)

```
recursion no;
allow-transfer { none; };
rate-limit {
    responses-per-second 10;
    slip 2;
};
```

```
sudo named-checkconf
sudo systemctl restart named
```

## Filter port 53 with a firewall

```
sudo apt install ufw
sudo ufw allow 22/tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
# Authoritative server only: skip these two lines on a private resolver
sudo ufw allow 53/udp
sudo ufw allow 53/tcp
sudo ufw enable
sudo ufw status verbose
```

```
sudo ufw allow in on wg0 to any port 53
```

## Watch the traffic and know the limits

```
sudo apt install tcpdump
sudo tcpdump -ni any port 53 -c 20
```

---

Taken from the guide above (published 2026-12-22). The guide explains each step; read it before running these.
