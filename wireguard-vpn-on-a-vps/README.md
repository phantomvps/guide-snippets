# WireGuard VPN on your own VPS, step by step

Install and configure WireGuard on a Debian or Ubuntu VPS: keys, server and client configs, firewall and forwarding, in a few commands.

Full guide: [WireGuard VPN on your own VPS, step by step](https://phantomvps.com/blog/wireguard-vpn-on-a-vps?ref=github)

## 1. Install WireGuard and make keys

```
apt update && apt install -y wireguard
umask 077
wg genkey | tee /etc/wireguard/server.key | wg pubkey > /etc/wireguard/server.pub
wg genkey | tee /root/client1.key | wg pubkey > /root/client1.pub
```

## 2. Configure the server

```
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = (contents of server.key)
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
PublicKey = (contents of client1.pub)
AllowedIPs = 10.8.0.2/32
```

```
echo "net.ipv4.ip_forward=1" > /etc/sysctl.d/99-wg.conf && sysctl --system
systemctl enable --now wg-quick@wg0
```

## 3. Open the port

```
ufw allow 22/tcp
ufw allow 51820/udp
ufw enable
```

## 4. Configure your device

```
[Interface]
PrivateKey = (contents of client1.key)
Address = 10.8.0.2/24
DNS = 1.1.1.1

[Peer]
PublicKey = (contents of server.pub)
Endpoint = YOUR.SERVER.IP:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

## Lost SSH after starting WireGuard?

```
wg-quick down wg0
```

```
[Peer]
PublicKey = <client public key>
AllowedIPs = 10.8.0.2/32
```

---

Taken from the guide above (published 2026-11-10). The guide explains each step; read it before running these.
