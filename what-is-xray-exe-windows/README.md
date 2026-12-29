# What is xray.exe and is it safe on Windows?

xray.exe is the Windows build of Xray-core, an open-source proxy tool. Learn how to check that your copy is genuine, what it does and how to remove it.

Full guide: [What is xray.exe and is it safe on Windows?](https://phantomvps.com/blog/what-is-xray-exe-windows?ref=github)

## Check whether your copy is genuine

```
Get-CimInstance Win32_Process -Filter "Name='xray.exe'" | Select-Object ProcessId, ExecutablePath, CommandLine | Format-List
```

```
Get-FileHash "C:\Tools\xray\xray.exe" -Algorithm SHA256
```

```
C:\Tools\xray\xray.exe version
```

## See what it does on the network

```
Get-NetTCPConnection -State Listen -OwningProcess (Get-Process xray).Id
```

## If you did not install it: stop and remove it

```
Stop-Process -Name xray
```

```
Get-ScheduledTask | Where-Object { $_.Actions.Execute -like "*xray*" }
Get-CimInstance Win32_Service | Where-Object PathName -like "*xray*"
```

```
Start-MpScan -ScanType FullScan
```

---

Taken from the guide above (published 2026-12-29). The guide explains each step; read it before running these.
