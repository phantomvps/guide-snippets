# Low-cost bare metal server: what to expect and check

What a cheap bare metal server really offers, what to ask before you order, and the commands to check CPU, RAM, disks and network on Ubuntu 24.04 or Debian 12.

Full guide: [Low-cost bare metal server: what to expect and check](https://phantomvps.com/blog/low-cost-bare-metal-server-guide?ref=github)

## First checks after delivery

```
sudo apt update
sudo apt install -y smartmontools nvme-cli dmidecode ethtool fio iperf3
```

```
systemd-detect-virt
```

```
lscpu | grep -E 'Model name|^CPU\(s\)|Thread|Core|Socket'
free -h
sudo dmidecode -t memory | grep -E '^[[:space:]]+(Size|Type|Speed|Error Correction Type):'
lsblk -d -o NAME,SIZE,TYPE,ROTA,MODEL
```

## Check disk health and RAID

```
sudo smartctl --scan
sudo smartctl -a /dev/sda
sudo smartctl -a /dev/nvme0
```

```
sudo nvme smart-log /dev/nvme0
```

```
sudo smartctl -a -d megaraid,0 /dev/sda
```

```
cat /proc/mdstat
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
```

## Test disk speed and the network link

```
df -hT /var/tmp
```

```
fio --name=seqwrite --filename=/var/tmp/fio.test --rw=write --bs=1M --size=2G --direct=1 --end_fsync=1 --ioengine=libaio
rm /var/tmp/fio.test
```

```
ip -br link
sudo ethtool eth0 | grep -E 'Speed|Duplex|Link detected'
```

```
iperf3 -s
```

```
iperf3 -c 203.0.113.10
iperf3 -c 203.0.113.10 -R
```

## Lock down SSH without locking yourself out

```
adduser deploy
usermod -aG sudo deploy
```

```
ssh-copy-id deploy@203.0.113.10
```

```
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
cp /root/.ssh/authorized_keys /home/deploy/.ssh/authorized_keys
chown deploy:deploy /home/deploy/.ssh/authorized_keys
chmod 600 /home/deploy/.ssh/authorized_keys
```

```
printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\nPermitRootLogin prohibit-password\n' | sudo tee /etc/ssh/sshd_config.d/10-keys-only.conf
sudo sshd -t
sudo systemctl reload ssh
```

```
sudo sshd -T | grep -iE 'passwordauthentication|kbdinteractiveauthentication|permitrootlogin'
```

---

Taken from the guide above (published 2026-12-12). The guide explains each step; read it before running these.
