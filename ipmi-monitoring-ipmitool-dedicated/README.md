# IPMI Monitoring on a Dedicated Server with ipmitool

Read temperatures, fans and the event log with ipmitool on a dedicated server, plus a simple cron temperature check. Ubuntu 24.04 and Debian 12.

Full guide: [IPMI Monitoring on a Dedicated Server with ipmitool](https://phantomvps.com/blog/ipmi-monitoring-ipmitool-dedicated?ref=github)

## Check that your server has a BMC

```
sudo apt update
sudo apt install ipmitool
sudo modprobe ipmi_si
sudo modprobe ipmi_devintf
ls -l /dev/ipmi0
sudo dmesg | grep -i ipmi
```

```
printf 'ipmi_si\nipmi_devintf\n' | sudo tee /etc/modules-load.d/ipmi.conf
```

```
sudo ipmitool mc info
```

## Read sensors

```
sudo ipmitool sensor
sudo ipmitool sdr list
sudo ipmitool sdr type Temperature
sudo ipmitool sdr type Fan
sudo ipmitool sdr type "Power Supply"
```

```
sudo ipmitool -c sdr type Temperature
```

## Read the system event log

```
sudo ipmitool sel info
sudo ipmitool sel elist
```

```
sudo ipmitool sel elist > ~/sel-backup.txt
```

## Query a BMC over the network

```
read -rs IPMI_PASSWORD
export IPMI_PASSWORD
ipmitool -I lanplus -H 203.0.113.20 -U admin -E sdr type Temperature
```

```
umask 077
read -rs IPMI_PASSWORD
printf '%s' "$IPMI_PASSWORD" > ~/.ipmi-pass
umask 022
ipmitool -I lanplus -H 203.0.113.20 -U admin -f ~/.ipmi-pass sdr type Temperature
```

```
sudo ipmitool lan print 1
```

## A simple temperature check with cron

```
sudo tee /usr/local/sbin/ipmi-temp-check.sh >/dev/null <<'EOF'
#!/bin/sh
LIMIT=80
/usr/bin/ipmitool -c sdr type Temperature | while IFS=, read -r name value unit status rest; do
  if awk -v v="$value" -v l="$LIMIT" 'BEGIN { exit !(v+0 > l) }'; then
    logger -t ipmi-temp "High temperature: $name $value"
  fi
done
EOF
sudo chmod 750 /usr/local/sbin/ipmi-temp-check.sh
```

```
sudo /usr/local/sbin/ipmi-temp-check.sh
sudo journalctl -t ipmi-temp --no-pager
```

```
echo '*/5 * * * * root /usr/local/sbin/ipmi-temp-check.sh' | sudo tee /etc/cron.d/ipmi-temp
```

```
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
sudo journalctl --flush
```

---

Taken from the guide above (published 2026-12-19). The guide explains each step; read it before running these.
