# Quickstart

Deploy your own contract to testnet and see it tracked. You need [Go](https://go.dev/doc/install) 1.21 or newer, the [Stellar CLI](https://developers.stellar.org/docs/tools/cli) and a contract project. To see SoroForge work without a contract, run the [demo](demo.md).

## 1. Install SoroForge

```bash
go install github.com/soroworks/soroforge/cmd/soroforge@main
```

This installs the current `main`. The [v0.2.0 release](https://github.com/soroworks/soroforge/releases/latest) is older and does not have SQLite, `fund`, `blame` or `verify`. If your shell can't find `soroforge`, add `$(go env GOPATH)/bin` to your `PATH`.

## 2. Describe your contracts

From your contract project:

```bash
stellar contract build
soroforge init
```

`init` writes a `soroforge.yaml` for testnet with one entry per contract it finds. If your contract has a constructor, add its arguments there. The steps below use a contract called `counter`.

## 3. Create the history database

```bash
export DATABASE_URL="sqlite://soroforge.db"
soroforge migrate up
```

This is a local file. For a team, use Postgres instead, so everyone shares one history. See [Configuration](configuration.md).

## 4. Create and fund a testnet key

```bash
stellar keys generate deployer
export SOROFORGE_SECRET_KEY="$(stellar keys secret deployer)"
soroforge fund
```

Read [Key handling](configuration.md#key-handling-read-this) before using a real key.

## 5. Dry-run, then deploy

```bash
soroforge deploy counter --dry-run       # simulates, submits nothing
soroforge deploy counter --notes "v1.0.0"
```

SoroForge uploads the WASM (skipped if it is already on-chain), creates the contract, and records the contract ID, WASM hash, deployer, transaction and ledger.

## 6. Check it

```bash
soroforge history counter
soroforge status counter     # is the recorded code live?
soroforge blame counter      # who changed the code?
```

## Next steps

- [Find out who changed a contract](blame.md)
- [Monitor contracts in CI](monitoring.md)
- [Configuration](configuration.md) — key handling and multi-network setup
- [Concepts](concepts.md) — upgrades and drift detection
- [CLI & API reference](reference.md)
- [Using the tools together](../workflow.md) — register deploys in SoroVault automatically
