# SSH keys from Windows PowerShell: ssh -i and icacls fix

Use an SSH private key from Windows PowerShell: ssh-keygen, ssh -i, icacls fix for UNPROTECTED PRIVATE KEY FILE, ssh-agent, copying the public key and PuTTY .ppk.

Full guide: [SSH keys from Windows PowerShell: ssh -i and icacls fix](https://phantomvps.com/blog/ssh-keys-from-windows-powershell?ref=github)

## How do I use an SSH private key on Windows?

```
ssh -V
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Client*'
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

## Create a key with ssh-keygen

```
ssh-keygen -t ed25519 -C "my-windows-pc"
dir $env:USERPROFILE\.ssh
```

## Copy the public key to the server

```
scp $env:USERPROFILE\.ssh\id_ed25519.pub user@203.0.113.10:key.pub
ssh user@203.0.113.10
```

```
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat ~/key.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
rm ~/key.pub
```

## Connect with ssh -i and fix 'UNPROTECTED PRIVATE KEY FILE'

```
ssh -i $env:USERPROFILE\.ssh\id_ed25519 user@203.0.113.10
ssh -i $env:USERPROFILE\.ssh\id_ed25519 -p 2222 user@203.0.113.10
```

```
icacls $env:USERPROFILE\.ssh\id_ed25519 /inheritance:r
icacls $env:USERPROFILE\.ssh\id_ed25519 /grant:r "$($env:USERNAME):(R)"
icacls $env:USERPROFILE\.ssh\id_ed25519
```

## Use ssh-agent so you type the passphrase once

```
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
Get-Service ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519
ssh-add -l
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
