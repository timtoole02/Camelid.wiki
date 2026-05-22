# Contributor Guide

This page is the public contributor-oriented path. It keeps normal setup separate from maintainer-only evidence operations.

## Quickstart

```bash
git clone https://github.com/timtoole02/Camelid.git
cd Camelid
cargo build --release --bin camelid
target/release/camelid serve --addr 127.0.0.1:8181
```

Then verify:

```bash
curl -s http://127.0.0.1:8181/api/capabilities
```

To run full local chat, pass a supported local GGUF model:

```bash
target/release/camelid serve --model /path/to/model.gguf
```

Camelid does not bundle model weights.

## Frontend

```bash
cd frontend
npm ci
npm run dev
```

The frontend expects the backend at `http://127.0.0.1:8181` by default.

## Validation

Baseline Rust checks:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
```

Docs safety checks:

```bash
git diff --check
bash scripts/check-public-scrub.sh
```

Frontend checks:

```bash
cd frontend
npm ci
npm run build
```

## How To Think About Support

Do not describe a row as supported because:

- metadata parses
- tokenizer support exists
- a nearby model works
- one prompt succeeded
- a default-off flag exists
- a benchmark looks promising

Support requires exact-row evidence plus synchronized runtime, API, frontend, and docs behavior.

## Start With These Repo Docs

- [Contributor quickstart](https://github.com/timtoole02/Camelid/blob/main/docs/CONTRIBUTOR_QUICKSTART.md)
- [Configuration](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md)
- [Validation matrix](https://github.com/timtoole02/Camelid/blob/main/docs/VALIDATION_MATRIX.md)
- [Contributing](https://github.com/timtoole02/Camelid/blob/main/CONTRIBUTING.md)
- [Full docs map](https://github.com/timtoole02/Camelid/blob/main/DOCS.md)
