# Tailscale Serve and Funnel: share a private app from a VPS

Use tailscale serve to publish a local port to your tailnet over HTTPS, and tailscale funnel to expose it publicly, without opening firewall ports on a VPS.

Full guide: [Tailscale Serve and Funnel: share a private app from a VPS](https://phantomvps.com/blog/tailscale-serve-and-funnel-on-a-vps?ref=github)

## How do I install Tailscale and run sudo tailscale up?

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

## What is my Tailscale address (100.x and MagicDNS)?

```
tailscale ip
tailscale status
```

## How does tailscale serve publish a local port?

```
tailscale serve --bg 3000
tailscale serve status
tailscale serve reset
```

## What does tailscale funnel do, and why is it limited?

```
tailscale funnel --bg 3000
tailscale funnel status
tailscale funnel reset
```

## How do Tailscale ACLs control who can open it?

```
{
  "acls": [
    {
      "action": "accept",
      "src": ["autogroup:member"],
      "dst": ["tag:web:443"]
    }
  ]
}
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
