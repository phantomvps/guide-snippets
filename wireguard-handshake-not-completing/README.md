# WireGuard on Ubuntu 24.04: fix handshake not completing

WireGuard shows no latest handshake? Check keys, the UDP port, the firewall, the endpoint and keepalive on Ubuntu 24.04 and Debian 12, in a safe order.

Full guide: [WireGuard on Ubuntu 24.04: fix handshake not completing](https://phantomvps.com/blog/wireguard-handshake-not-completing?ref=github)

## Read what wg show tells you

```
sudo wg show
```

```
ping -c 3 10.0.0.1
sudo wg show
```

## Check that the interface is up and listening

```
sudo systemctl status wg-quick@wg0
sudo ss -ulpn | grep 51820
```

```
sudo systemctl enable --now wg-quick@wg0
```

```
sudo systemctl restart wg-quick@wg0
```

```
sudo bash -c 'wg syncconf wg0 <(wg-quick strip wg0)'
```

## Open the UDP port without locking yourself out

```
sudo ufw status
```

```
sudo ufw allow 22/tcp
sudo ufw allow 51820/udp
sudo ufw enable
sudo ufw status
```

## Compare the keys and the endpoint

```
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY

[Peer]
PublicKey = CLIENT_PUBLIC_KEY
AllowedIPs = 10.0.0.2/32
```

```
[Interface]
Address = 10.0.0.2/24
PrivateKey = CLIENT_PRIVATE_KEY

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = 203.0.113.10:51820
AllowedIPs = 10.0.0.1/32
PersistentKeepalive = 25
```

```
sudo wg show wg0 public-key
```

```
sudo wg show wg0 peers
```

```
sudo chmod 600 /etc/wireguard/wg0.conf
```

## See whether packets arrive

```
sudo apt install tcpdump
sudo tcpdump -ni any udp port 51820
```

```
echo 'module wireguard +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
```

```
sudo journalctl -k -f
```

```
echo 'module wireguard -p' | sudo tee /sys/kernel/debug/dynamic_debug/control
```

---

Taken from the guide above (published 2026-12-14). The guide explains each step; read it before running these.
