# WireGuard: add a second phone or laptop (peer) to your VPS

Add another device to a WireGuard VPN on your VPS without dropping the first: new key pair, unique 10.x address, [Peer] block, syncconf reload and QR code.

Full guide: [WireGuard: add a second phone or laptop (peer) to your VPS](https://phantomvps.com/blog/wireguard-add-more-devices-peers?ref=github)

## How do I generate keys for the new device?

```
umask 077
wg genkey | tee phone.key | wg pubkey > phone.pub
wg genpsk > phone.psk
cat phone.pub
```

## How do I add the [Peer] block to wg0.conf?

```
[Peer]
# phone
PublicKey = PHONE_PUBLIC_KEY
PresharedKey = PHONE_PRESHARED_KEY
AllowedIPs = 10.8.0.3/32
```

```
[Interface]
PrivateKey = PHONE_PRIVATE_KEY
Address = 10.8.0.3/32
DNS = 1.1.1.1

[Peer]
PublicKey = SERVER_PUBLIC_KEY
PresharedKey = PHONE_PRESHARED_KEY
Endpoint = YOUR_SERVER_IP:51820
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
```

## How do I reload without disconnecting the first device?

```
wg syncconf wg0 <(wg-quick strip wg0)
wg show wg0
```

## How do I get the config onto a phone with a QR code?

```
qrencode -t ansiutf8 < phone.conf
wg set wg0 peer PHONE_PUBLIC_KEY remove
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
