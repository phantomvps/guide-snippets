# No-KYC domain: what to know before you register

What a no-KYC domain really means, what a registrar still knows about you, how to check a domain's public records, and how to point it at a VPS.

Full guide: [No-KYC domain: what to know before you register](https://phantomvps.com/blog/no-kyc-domain-what-to-know?ref=github)

## Check a domain's public records from your VPS

```
sudo apt update
sudo apt install whois bind9-dnsutils
```

```
whois example.com
whois example.com | grep -i -E 'registrar|status|expir|name server'
```

```
dig +short NS example.com
```

## Point the domain at your server and verify

```
Type: A    Name: @      Value: 203.0.113.10
Type: A    Name: www    Value: 203.0.113.10
```

```
dig +short example.com A
dig +short www.example.com A
```

---

Taken from the guide above (published 2026-12-12). The guide explains each step; read it before running these.
