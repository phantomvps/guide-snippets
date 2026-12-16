# Set up a Hysteria 2 client on Linux and Android

Connect to your own Hysteria 2 server from Linux and Android: install the client, write the config, test the SOCKS5 proxy and keep it running.

Full guide: [Set up a Hysteria 2 client on Linux and Android](https://phantomvps.com/blog/hysteria-2-client-linux-android?ref=github)

## Install the client on Linux

```
sudo apt update
sudo apt install -y curl
```

```
curl -fsSL https://get.hy2.sh/ -o hy2-install.sh
less hy2-install.sh
sudo bash hy2-install.sh
```

```
hysteria version
command -v hysteria
```

## Write the client config

```
mkdir -p ~/.config/hysteria
nano ~/.config/hysteria/client.yaml
chmod 600 ~/.config/hysteria/client.yaml
```

```
server: example.com:443
auth: your-long-random-password

tls:
  sni: example.com

socks5:
  listen: 127.0.0.1:1080

http:
  listen: 127.0.0.1:8080
```

```
openssl x509 -noout -fingerprint -sha256 -in /path/to/server.crt
```

```
tls:
  sni: example.com
  pinSHA256: "AA:BB:CC:...paste the full fingerprint here"
```

```
bandwidth:
  up: 20 mbps
  down: 100 mbps
```

## Run it and test it

```
hysteria client -c ~/.config/hysteria/client.yaml
```

```
curl -x socks5h://127.0.0.1:1080 https://ifconfig.me
```

## Keep the client running with systemd

```
mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/hysteria-client.service
```

```
[Unit]
Description=Hysteria 2 client

[Service]
ExecStart=/usr/local/bin/hysteria client -c %h/.config/hysteria/client.yaml
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

```
systemctl --user daemon-reload
systemctl --user enable --now hysteria-client
systemctl --user status hysteria-client
```

## Set up Android

```
hysteria2://your-long-random-password@example.com:443/?sni=example.com#my-server
```

---

Taken from the guide above (published 2026-12-16). The guide explains each step; read it before running these.
