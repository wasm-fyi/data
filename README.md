# wasm-fyi/data

Compact, publicly indexable JSON benchmark reports and gzipped raw per-launch timing samples for [wasm.fyi](https://wasm.fyi).

## Layout

```text
data/
├── schema.json                                  # Compact report schema (v2)
├── results/
│   └── <machine-id>/                            # e.g. darwin-arm64, linux-amd64
│       ├── latest/
│       │   └── <engine-id>.json                 # Compact per-engine summary (~15 KB)
│       └── history/
│           └── <YYYY-MM-DD>/
│               └── <engine-id>.json             # Dated snapshot for release/perf history
└── raw/
    └── <machine-id>/
        └── <engine-id>.json.gz                  # Downloadable raw per-launch samples (~12 KB)
```

## Shallow Sync

Fetch only the latest data without deep history:

```sh
wasmfyi sync --repo git@github.com:wasm-fyi/data.git
# or directly with git:
git clone --depth=1 git@github.com:wasm-fyi/data.git data
```
