# Verify a Monero payment: tx key and tx proof

How to prove or check a Monero payment: transaction ID, tx key and tx proof in monero-wallet-cli, what each one proves, and what to send a recipient.

Full guide: [Verify a Monero payment: tx key and tx proof](https://phantomvps.com/blog/verify-a-monero-payment-with-tx-key-and-proof?ref=github)

## Get the transaction ID and tx key (sender)

```
show_transfers out
```

```
get_tx_key <txid>
```

## Check a payment with check_tx_key (recipient)

```
check_tx_key <txid> <txkey> <address>
```

## Prove a payment with get_tx_proof and check_tx_proof

```
get_tx_proof <txid> <address> [<message>]
```

```
check_tx_proof <txid> <address> <signature>
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
