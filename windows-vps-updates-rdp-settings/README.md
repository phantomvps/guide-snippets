# Set up unattended Windows updates and RDP on a VPS

Turn on Remote Desktop, set Windows Update to install on a schedule, and reboot a Windows VPS without losing RDP. PowerShell steps plus checks from a Linux machine.

Full guide: [Set up unattended Windows updates and RDP on a VPS](https://phantomvps.com/blog/windows-vps-updates-rdp-settings?ref=github)

## Before you change anything

```
Get-ComputerInfo -Property WindowsProductName, OsVersion
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

## Check that RDP is on and stays on

```
Get-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections
```

```
Set-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup 'Remote Desktop'
```

```
Set-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name UserAuthentication -Value 1
```

```
Set-Service -Name TermService -StartupType Automatic
Get-Service TermService
```

## Set Windows Update to install on a schedule

```
$p = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU'
New-Item -Path $p -Force | Out-Null
New-ItemProperty -Path $p -Name NoAutoUpdate -Value 0 -PropertyType DWord -Force
New-ItemProperty -Path $p -Name AUOptions -Value 4 -PropertyType DWord -Force
New-ItemProperty -Path $p -Name ScheduledInstallDay -Value 0 -PropertyType DWord -Force
New-ItemProperty -Path $p -Name ScheduledInstallTime -Value 3 -PropertyType DWord -Force
```

```
Restart-Service wuauserv
```

```
New-ItemProperty -Path $p -Name NoAutoRebootWithLoggedOnUsers -Value 1 -PropertyType DWord -Force
```

## Install updates by hand when you want control

```
Install-Module -Name PSWindowsUpdate -Scope AllUsers
Get-WindowsUpdate
Install-WindowsUpdate -AcceptAll -IgnoreReboot
Get-WURebootStatus
```

```
Restart-Computer
```

## Verify that updates ran and RDP came back

```
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-WindowsUpdateClient'} -MaxEvents 10 | Format-Table TimeCreated, Id, Message -AutoSize
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

```
sudo apt update
sudo apt install netcat-openbsd remmina remmina-plugin-rdp
nc -vz 203.0.113.20 3389
```

## Limit who can reach RDP (optional, do this last)

```
Set-NetFirewallRule -DisplayGroup 'Remote Desktop' -RemoteAddress 203.0.113.10
```

```
Set-NetFirewallRule -DisplayGroup 'Remote Desktop' -RemoteAddress Any
```

---

Taken from the guide above (published 2026-12-25). The guide explains each step; read it before running these.
