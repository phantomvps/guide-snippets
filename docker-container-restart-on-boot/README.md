# Run a Docker container as a service that restarts on boot

Make a Docker container start on boot and come back after a crash on Ubuntu 24.04 or Debian 12, using a restart policy or a systemd unit.

Full guide: [Run a Docker container as a service that restarts on boot](https://phantomvps.com/blog/docker-container-restart-on-boot?ref=github)

## Check that the Docker daemon starts on boot

```
docker --version
systemctl is-enabled docker
systemctl is-active docker
```

```
sudo systemctl enable --now docker
```

## Method 1: a Docker restart policy

```
sudo docker run -d --name web-policy --restart unless-stopped -p 127.0.0.1:8081:80 nginx:stable
```

```
curl -I http://127.0.0.1:8081
```

```
sudo docker update --restart unless-stopped web-policy
```

## Keep your data in a volume

```
sudo docker rm -f web-policy
sudo docker volume create web-data
sudo docker run -d --name web-policy --restart unless-stopped -v web-data:/usr/share/nginx/html -p 127.0.0.1:8081:80 nginx:stable
```

## Method 2: a systemd unit

```
command -v docker
```

```
sudo docker pull nginx:stable
```

```
sudo nano /etc/systemd/system/web-container.service
```

```
[Unit]
Description=Web container (nginx)
After=docker.service network-online.target
Requires=docker.service
Wants=network-online.target

[Service]
Restart=always
RestartSec=5
TimeoutStartSec=300
ExecStartPre=-/usr/bin/docker rm -f web
ExecStart=/usr/bin/docker run --rm --name web -p 127.0.0.1:8080:80 nginx:stable
ExecStop=/usr/bin/docker stop web

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
sudo systemctl enable --now web-container.service
systemctl status web-container.service --no-pager
```

```
sudo journalctl -u web-container.service -n 50 --no-pager
```

## Test it with a reboot

```
systemctl list-unit-files 'ssh*'
```

```
sudo reboot
```

```
sudo docker ps
sudo docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' web-policy
curl -I http://127.0.0.1:8081
```

```
systemctl is-active web-container.service
curl -I http://127.0.0.1:8080
```

---

Taken from the guide above (published 2026-12-14). The guide explains each step; read it before running these.
