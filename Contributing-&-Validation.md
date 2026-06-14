# Contributing & Validation

> The validation gate every change must pass, the docs-only check, and the naming/credit rules that keep Camelid's claims honest. Source: [`CONTRIBUTING.md`](https://github.com/timtoole02/Camelid/blob/main/CONTRIBUTING.md) and [`docs/CONTRIBUTOR_QUICKSTART.md`](https://github.com/timtoole02/Camelid/blob/main/docs/CONTRIBUTOR_QUICKSTART.md).

**Contents**
- [First principles](#first-principles)
- [Setup](#setup)
- [The standard validation gate](#the-standard-validation-gate)
- [Docs-only changes](#docs-only-changes)
- [Naming rule](#naming-rule)
- [Credit rule](#credit-rule)
- [Pull requests](#pull-requests)

## First principles

Camelid is intentionally **evidence-gated** — optimize for correctness, explicit boundaries, and reproducible validation over optimistic claims:

- Keep the support contract honest; do not broaden support claims without fresh evidence.
- TinyLlama 1.1B Chat Q8_0 remains the supported current gate.
- No neighboring Llama sizes, base variants, quantizations, longer contexts, or broad chat-template behavior inherit support.
- Do not let UI copy, README, `/api/capabilities`, status docs — or this wiki — drift out of sync.

If your change affects model support, tokenizer behavior, generation semantics, or readiness wording, **update every source of truth in the same PR** and include concrete artifacts.

## Setup

```bash
git clone https://github.com/timtoole02/Camelid.git
cd Camelid
cargo build
cargo test --all-targets --all-features

# frontend
cd frontend && npm ci && npm run build
```

> [!NOTE]
> Camelid requires Rust/Cargo **1.87+**. On Ubuntu hosts exposing an older distro `cargo`, `source "$HOME/.cargo/env"` first, or use `scripts/with-rustup-cargo.sh build` / `... test --all-targets --all-features`.

## The standard validation gate

For substantial backend changes, run the full gate (these are what CI enforces):

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
cargo doc --no-deps --all-features
bash scripts/check-public-scrub.sh
```

For frontend changes:

```bash
cd frontend
npm ci
npm run build
```

Use [`docs/VALIDATION_MATRIX.md`](https://github.com/timtoole02/Camelid/blob/main/docs/VALIDATION_MATRIX.md) to map a change class to the smallest meaningful lane.

## Docs-only changes

Keep docs changes clean — no stray whitespace/conflict markers — with:

```bash
git diff --check
```

`bash scripts/check-public-scrub.sh` also runs on docs: it scans `docs/` and public text for forbidden legacy branding and private operator details. Keep public contributor docs to local/public workflows only — no private SSH details, maintainer workstation paths, or unpublished procedures.

## Naming rule

> [!IMPORTANT]
> The crate, binary, command, and env-var prefix are **`camelid` / `CAMELID_*`** (`Cargo.toml`, `src/api/mod.rs`). The legacy name **`backendinference` / `BACKENDINFERENCE_*` is forbidden** — `scripts/check-public-scrub.sh` rejects the branding pattern `backendinference|BackendInference|backend inference`. This is recorded as binding decision [D2](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/DECISIONS.md). Do not "restore" the old name in code, docs, or commits.

## Credit rule

> [!NOTE]
> Visible **llama.cpp / ggml** acknowledgement and the MIT notice are part of every parity-backed release claim. Camelid's tokenizer, reference compatibility layouts, and validation benchmarks are checked against [`llama.cpp`](https://github.com/ggml-org/llama.cpp) (© 2023–2026 The ggml authors, MIT). Keep that credit visible anywhere parity, tokenizer, or compatibility baselines are mentioned. See [`THIRD_PARTY_NOTICES.md`](https://github.com/timtoole02/Camelid/blob/main/THIRD_PARTY_NOTICES.md).

## Pull requests

Keep PRs focused and explain **what** changed, **why**, **what evidence** supports it, **what validation** you ran, and **whether any docs/compatibility rows changed**. A strong description makes it obvious whether the change is:

- implementation groundwork only,
- evidence-producing validation work, or
- a support-contract update justified by new evidence.

Commit style is short and descriptive, e.g. `docs: add CI badge and contributor guidance`, `inference: guard tied output projection reuse`, `qa: add llama3 tokenizer reference fixtures`.

---

Next: [[Reproducing Parity Audits]] · [[Compatibility & Evidence]]
