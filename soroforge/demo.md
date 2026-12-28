# See it work in one command

The demo runs SoroForge against live Stellar testnet. You need [Go](https://go.dev/doc/install) 1.21 or newer and an internet connection. No wallet, Docker or configuration.

```bash
git clone https://github.com/soroworks/soroforge.git
cd soroforge
go run ./cmd/soroforge demo
```

The first run downloads and compiles dependencies, which can take several minutes. The demo itself takes about a minute.

## What it does

1. Creates a throwaway key and funds it from Friendbot.
2. Deploys a small contract and upgrades it from version 1 to version 2.
3. Replaces the contract's code directly, without telling SoroForge. This is what a leaked admin key or a manual hotfix looks like.
4. Runs `status`, which reports drift, and `blame`, which finds the transaction.
5. Restores version 2. `status` is clean again, but `blame` still reports the change.

Each step runs a real SoroForge command and prints its output. The key stays in memory, and the demo removes its config and database when it ends.

## Check it on-chain

The demo prints an explorer link for each transaction, so you can check your own run. This is one we ran earlier, on contract [`CDVC7D2M…HCXQI`](https://stellar.expert/explorer/testnet/contract/CDVC7D2MN63L5N45QISEN3QPZY73PFZX35UZRCYUPSQEN2TZ5BPHCXQI):

| Step | Transaction | Reported by `blame` |
|---|---|---|
| Deploy version 1 | [`538dee02…3f202d`](https://stellar.expert/explorer/testnet/tx/538dee0232c5c467352fa2bf9f8b77c5991cc180f0528b2711e95848bf3f202d) | Not a code change |
| Upgrade to version 2 | [`d7796101…70f039`](https://stellar.expert/explorer/testnet/tx/d7796101120e8894a52ea7afa65fc86fab37aa30ac8901b932b04b8d1070f039) | `recorded` |
| Code replaced without SoroForge | [`5f5b7786…46966e`](https://stellar.expert/explorer/testnet/tx/5f5b7786edde013feba98671884c59a6fc7019fa7f73bc640f5dfed9eb46966e) | `NOT RECORDED` |
| Version 2 restored | [`c0486812…5a4e74`](https://stellar.expert/explorer/testnet/tx/c0486812237252c81f0b8856ba6a203522306c644edd96459a83ce1b755a4e74) | `recorded` |

Testnet is reset periodically, which removes these. The demo creates new ones each time.

## Next

- [Find out who changed a contract](blame.md)
- [Quickstart](quickstart.md): deploy your own contract
