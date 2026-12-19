# tailscale status: Read the Output on a VPS

How to read sudo tailscale status on a Linux VPS: columns, direct vs relay, idle and offline peers, stopped and logged-out messages, and path checks.

Full guide: [tailscale status: Read the Output on a VPS](https://phantomvps.com/blog/tailscale-status-output-explained?ref=github)

## Run the command and read the columns

```
sudo tailscale status
```

```
100.x.y.z   my-vps   you@   linux
100.x.y.z   laptop   you@   windows  active; direct 198.51.100.7:41641
100.x.y.z   phone    you@   iOS      idle
```

## Stopped, logged out and daemon errors

```
sudo tailscale up
```

```
sudo systemctl status tailscaled
sudo systemctl enable --now tailscaled
```

```
sudo journalctl -u tailscaled -n 50 --no-pager
```

## Test a path with ping and netcheck

```
sudo tailscale ping laptop
```

```
pong from laptop (100.x.y.z) via DERP(fra) in 38ms
pong from laptop (100.x.y.z) via 198.51.100.7:41641 in 21ms
```

```
sudo tailscale netcheck
```

## Shorter output and JSON

```
sudo tailscale version
```

```
sudo tailscale status --peers=false
sudo tailscale status --active
sudo tailscale ip -4
```

## If the VPS is stuck on a relay

```
sudo ufw status
```

```
sudo ufw allow 22/tcp
```

```
sudo ufw allow 41641/udp
sudo ufw status
```

---

Taken from the guide above (published 2026-12-19). The guide explains each step; read it before running these.
