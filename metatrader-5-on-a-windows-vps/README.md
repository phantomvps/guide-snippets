# MetaTrader 5 on a Windows VPS: install, RDP and open at sign-in

Install MetaTrader 5 on a 64-bit Windows VPS: official MetaQuotes requirements, mt5setup.exe, multiple terminals, opening MT5 when you sign in after a reboot, and VPS USA plans.

Full guide: [MetaTrader 5 on a Windows VPS: install, RDP and open at sign-in](https://phantomvps.com/blog/metatrader-5-on-a-windows-vps?ref=github)

## 4. Run several MT5 terminals

```
"C:\MT5-Account1\terminal64.exe" /portable
```

## 5. Open MT5 automatically when you sign in after a reboot

```
schtasks /Create /TN "MT5-Account1" /TR "\"C:\MT5-Account1\terminal64.exe\"" /SC ONLOGON /RU "Administrator"
```

---

Taken from the guide above (published 2026-12-14). The guide explains each step; read it before running these.
