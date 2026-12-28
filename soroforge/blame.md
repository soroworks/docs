# Find out who changed a contract

An upgradeable contract can have its code replaced at any time by whoever holds the admin key, and its address stays the same. `soroforge blame` lists every transaction that replaced a contract's code and marks the ones SoroForge did not make.

```bash
soroforge blame counter
```

```
counter on testnet was changed outside SoroForge once

  Contract ID   CDVC7D2MN63L5N45QISEN3QPZY73PFZX35UZRCYUPSQEN2TZ5BPHCXQI
  State         drift
  Searched      ledgers 6363722 to 6484679

NOT RECORDED  2026-12-28 08:37 UTC  ledger 6484679
  Code          ed31b8d79aba… -> 8924e507917d…
  Sent by       GDUIFJYY6OGZOICZ77XYFSPNYP7ZYEWXP7VNJRAQT62P7VUTZCG7CGTX
  Authorized by GDUIFJYY6OGZOICZ77XYFSPNYP7ZYEWXP7VNJRAQT62P7VUTZCG7CGTX
  Transaction   5f5b7786edde013feba98671884c59a6fc7019fa7f73bc640f5dfed9eb46966e
```

It needs no signing key. Add `--json` for scripts.

## Reading the result

| Label | Meaning |
|---|---|
| `recorded` | SoroForge made this change. Your note for it is shown. |
| `NOT RECORDED` | The code was replaced some other way. |
| `before tracking` | The change happened before you adopted the contract with `soroforge track`. |

**Sent by** is the account that submitted the transaction. **Authorized by** lists the addresses that approved the call. They differ when a relayer submits on an admin's behalf, and the authorizer is the one that approved the change.

## `status` or `blame`?

| | `status` | `blame` |
|---|---|---|
| Question | Is the right code live now? | Which transactions changed the code, and who sent them? |
| Finds code that was swapped and swapped back | No | Yes |
| How far back | Now | As far as your RPC endpoint keeps events |

## If you find a change you didn't make

1. Check with your team. It may be a manual hotfix.
2. If nobody recognises it, treat the admin key as compromised. Whoever holds it can replace the code again.
3. If your contract allows it, move the admin role to a new key first.
4. Put the recorded version back. Use a hash from `soroforge history counter`:

   ```bash
   soroforge upgrade counter --wasm-hash <hash> --notes "Restore after incident"
   ```

Restoring the code does not undo anything the replaced code did, such as moving funds or changing stored data.

## How it works

The Soroban host emits an `executable_update` system event whenever a contract's code is replaced. A contract can't forge or suppress it. SoroForge reads those events from Stellar RPC and matches their transactions against its history.

## Limits

- RPC endpoints keep events for a limited time, typically seven days. The output states the ledgers it searched. [Run it on a schedule](monitoring.md) to leave no gaps.
- It detects a change after it happens. It can't prevent one.
- It is newer than release v0.2.0, so [install from `main`](quickstart.md).

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Every change found is recorded, and the live code matches the record. |
| `1` | The check could not be completed. |
| `2` | A change was made outside SoroForge, or the contract is not in sync. |
