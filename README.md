<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme-headers/header-01-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/readme-headers/header-01-light.svg">
    <img src=".github/readme-headers/header-01-light.svg" alt="wasm.fyi — data" width="100%">
  </picture>
</h1>

<p align="center">
  <a href="https://wasm.fyi">website</a> ·
  <a href="https://github.com/wasm-fyi/wasm.fyi">wasm.fyi</a> ·
  <a href="https://github.com/wasm-fyi/wasm.fyi/blob/main/GOVERNANCE.md">governance &amp; assumptions</a> ·
  <a href="schema.json">schema</a> ·
  <a href="https://github.com/sponsors/JairusSW">sponsor</a>
</p>

`wasm-fyi/data` stores the **publicly inspectable benchmark results, release history snapshots, and gzipped raw per-launch timing samples** for [wasm.fyi](https://wasm.fyi).

## Why a separate data repo?

- **Inspectable, auditable results.** Every capture retains exact artifact SHA-256 hashes, runtime versions, backend flags, host hardware profiles (`darwin-arm64`, `linux-amd64`), and raw per-launch timing samples.
- **Fast shallow syncs.** Keeping benchmark data decoupled from the `wasm.fyi` application repo lets `wasmfyi sync` pull the latest results in seconds without cloning deep git history.
- **Historical tracking.** Dated snapshots under `results/<machine-id>/history/<YYYY-MM-DD>/` power the History view on [wasm.fyi](https://wasm.fyi), making runtime regressions and speedups reproducible over time.

## Repository layout

```text
data/
├── schema.json                                  # Compact report schema (v2)
├── results/
│   └── <machine-id>/                            # e.g. darwin-arm64, linux-amd64
│       ├── latest/
│       │   └── <engine-id>.json                 # Compact per-engine summary (~15 KB)
│       └── history/
│           └── <YYYY-MM-DD>/
│               └── <engine-id>.json.gz          # Dated snapshot for release/perf history
└── raw/
    └── <machine-id>/
        └── <engine-id>.json.gz                  # Downloadable raw per-launch samples (~12 KB)
```

## Sync locally

Fetch only the latest benchmark data without deep history:

```sh
wasmfyi sync --data data --repo https://github.com/wasm-fyi/data.git
# or directly with git:
git clone --depth=1 https://github.com/wasm-fyi/data.git data
```

## Explore the results

[**Visit wasm.fyi →**](https://wasm.fyi) · [**Staging →**](https://stage.wasm.fyi)

Open any benchmark card on [wasm.fyi](https://wasm.fyi) to inspect its raw per-launch samples, Barrett warmup classification, and Kalibera & Jones hierarchical bootstrap 95% confidence intervals.
