# Monitor contracts in CI

`status` and `blame` exit with code `2` when they find a problem, so a scheduled job can alert you. Neither needs a signing key.

The job needs the same deployment history you deploy with, so use a shared Postgres database rather than a local SQLite file.

```yaml
name: Contract check
on:
  schedule:
    - cron: "0 6 * * *"   # daily
  workflow_dispatch:

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    env:
      DATABASE_URL: ${{ secrets.DATABASE_URL }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: "1.26"
      - run: go install github.com/soroworks/soroforge/cmd/soroforge@main
      - name: Check that the live code matches the record
        run: soroforge status --all --network mainnet
      - name: Check who changed the code
        if: always()
        run: soroforge blame counter --network mainnet
```

- Run it from the repository that holds your `soroforge.yaml`.
- `status --all` covers every tracked contract. `blame` takes one contract, so add a line for each.
- Run it at least weekly. RPC endpoints typically keep events for seven days, and `blame` can't see further back.
- Once `blame` finds an unrecorded change, it keeps failing until that change is older than the endpoint's events.
- For production, replace `@main` with a commit you have reviewed.
