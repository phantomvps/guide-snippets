# Docker on a VPS

Install Docker Engine and Compose on a fresh Ubuntu or Debian VPS from the official repository, run a first container and avoid the common mistakes.

Full guide: [Docker on a VPS](https://phantomvps.com/blog/docker-on-a-vps?ref=github)

## Install (Ubuntu)

```
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Test it

```
sudo docker run --rm hello-world
sudo docker compose version
```

---

Taken from the guide above (published 2026-11-15). The guide explains each step; read it before running these.
