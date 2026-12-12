# V2Ray vs Xray: what is the difference and which to run

Xray-core is a fork of V2Ray with VLESS, XTLS Vision and Reality. Learn how they differ, what clients support, and which one to run on a VPS today.

Full guide: [V2Ray vs Xray: what is the difference and which to run](https://phantomvps.com/blog/v2ray-vs-xray-whats-the-difference?ref=github)

## Which should I run on a VPS in 2026, and what does the server look like?

```
xray uuid
xray x25519
```

```
{
  "inbounds": [
    {
      "port": 443,
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "UUID-FROM-xray-uuid", "flow": "xtls-rprx-vision" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "dest": "example.com:443",
          "serverNames": ["example.com"],
          "privateKey": "PRIVATE-KEY-FROM-xray-x25519",
          "shortIds": ["0123456789abcdef"]
        }
      }
    }
  ],
  "outbounds": [
    { "protocol": "freedom", "tag": "direct" }
  ]
}
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
