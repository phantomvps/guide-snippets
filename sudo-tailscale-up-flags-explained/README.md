# What is sudo tailscale up? Flags explained on a VPS

What sudo tailscale up does on a Linux VPS, which flags matter (--ssh, --advertise-exit-node, --auth-key, --accept-dns), and how to avoid locking yourself out.

Full guide: [What is sudo tailscale up? Flags explained on a VPS](https://phantomvps.com/blog/sudo-tailscale-up-flags-explained?ref=github)

## Install and first run

```
sudo apt update
sudo apt install -y curl
curl -fsSL https://tailscale.com/install.sh | sh
```

```
sudo systemctl enable --now tailscaled
sudo tailscale up
```

```
tailscale version
tailscale status
tailscale ip -4
```

## The flags you will actually use

```
sudo tailscale up --hostname=vps1 --ssh --auth-key=PASTE_KEY_HERE
```

## Use the VPS as an exit node

```
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

```
sudo tailscale up --advertise-exit-node
```

```
sudo tailscale set --exit-node=vps1
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
