# Contributing & Validation

> The validation gate every change must pass, the docs-only check, and the naming and credit rules that keep Camelid's claims honest. Source: [`CONTRIBUTING.md`](https://github.com/timtoole02/Camelid/blob/main/CONTRIBUTING.md) and [`docs/CONTRIBUTOR_QUICKSTART.md`](https://github.com/timtoole02/Camelid/blob/main/docs/CONTRIBUTOR_QUICKSTART.md).

**Contents**

- [First principles](#first-principles)
- [Before you start](#before-you-start)
- [Setup](#setup)
- [The standard validation gate](#the-standard-validation-gate)
- [Choosing the right lane](#choosing-the-right-lane)
- [Docs-only changes](#docs-only-changes)
- [Naming rule](#naming-rule)
- [Credit rule](#credit-rule)
- [Pull requests](#pull-requests)
- [Reporting bugs](#reporting-bugs)

## First principles

Camelid is intentionally **evidence-gated** — optimize for correctness, explicit boundaries, and reproducible validation over optimistic claims:

- Keep the support contract honest; do not broaden support claims without fresh evidence.
- TinyLlama 1.1B Chat Q8_0 remains the supported current gate.
- Llama 3.2 1B and Llama 3 8B Instruct Q8_0 have verified bounded support; Llama 3.2 3B Instruct Q8_0 remains supported exact-row smoke.
- No neighboring model sizes, base variants, quantizations, longer contexts, GPUs, or broad chat-template behavior inherit support.
- Full-support claims still require stronger longer-context, performance/portability, and broader behavior evidence on each exact row.
- Do not let UI copy, README language, `/api/capabilities`, status docs — or this wiki — drift out of sync.

If your change affects model support, tokenizer behavior, generation semantics, or readiness wording, **update every source of truth in the same PR** and include concrete artifacts.

## Before you start

1. Read [`README.md`](https://github.com/timtoole02/Camelid/blob/main/README.md) for the current public support contract.
2. Check [`COMPATIBILITY.md`](https://github.com/timtoole02/Camelid/blob/main/COMPATIBILITY.md) for the evidence-based support matrix.
3. Review [`ROADMAP.md`](https://github.com/timtoole02/Camelid/blob/main/ROADMAP.md) and [`STATUS.md`](https://github.com/timtoole02/Camelid/blob/main/docs/reference/STATUS.md) for current priorities and open work.
4. Read [`docs/CONTRIBUTOR_QUICKSTART.md`](https://github.com/timtoole02/Camelid/blob/main/docs/CONTRIBUTOR_QUICKSTART.md) for the shortest safe local setup path.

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
> Use the pinned **Rust 1.95.0** toolchain; the crate's 1.89 MSRV is a separate minimum (see [`rust-toolchain.toml`](https://github.com/timtoole02/Camelid/blob/main/rust-toolchain.toml)). On Ubuntu hosts exposing an older distro `cargo` on `/usr/bin`, `source "$HOME/.cargo/env"` first, or use `scripts/with-rustup-cargo.sh build` / `scripts/with-rustup-cargo.sh test --all-targets --all-features`.

Local toolchain, env-var, and path guidance: [`docs/CONFIGURATION.md`](https://github.com/timtoole02/Camelid/blob/main/docs/CONFIGURATION.md).

## The standard validation gate

For substantial backend changes, run the full gate — these are what CI enforces, on Linux, macOS, **and** `windows-latest`:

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

## Choosing the right lane

Run the smallest meaningful validation for your change. [`docs/VALIDATION_MATRIX.md`](https://github.com/timtoole02/Camelid/blob/main/docs/VALIDATION_MATRIX.md) maps a change class to the expected lane, so a docs tweak does not demand a full parity rerun and a kernel change does not skip one.

If you change model support behavior, tokenizer behavior, generation semantics, or readiness language, include concrete artifacts or references showing why the change is justified — see [[Reproducing Parity Audits]] for the harnesses that produce them, and [[Roadmap & Promotion Criteria]] for the promotion checklist.

## Docs-only changes

Keep docs changes clean — no stray whitespace or conflict markers:

```bash
git diff --check
node scripts/check-public-evidence-claims.mjs
bash scripts/check-public-scrub.sh
```

`bash scripts/check-public-scrub.sh` also runs on docs: it scans `docs/` and public text for forbidden legacy branding and private operator details. Keep public contributor docs to local and public workflows only — no private SSH details, maintainer workstation paths, or unpublished procedures.

## Naming rule

> [!IMPORTANT]
> The crate, binary, command, and env-var prefix are **`camelid` / `CAMELID_*`**. Use the current name throughout code and public docs; `scripts/check-public-scrub.sh` rejects legacy branding. This is recorded as binding decision [D2](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/DECISIONS.md). Do not "restore" the old name in code, docs, or commits.

## Credit rule

> [!NOTE]
> Visible **llama.cpp / ggml** acknowledgement and the MIT notice are part of every parity-backed release claim. Camelid's tokenizer, reference compatibility layouts, and validation benchmarks are checked against [`llama.cpp`](https://github.com/ggml-org/llama.cpp) (© 2023–2026 The ggml authors, MIT). Keep that credit visible anywhere parity, tokenizer, or compatibility baselines are mentioned. See [`THIRD_PARTY_NOTICES.md`](https://github.com/timtoole02/Camelid/blob/main/THIRD_PARTY_NOTICES.md).

## Pull requests

Keep PRs focused and explain **what** changed, **why**, **what evidence** supports it, **what validation** you ran, and **whether any docs or compatibility rows changed**. A strong description makes it obvious whether the change is:

- implementation groundwork only,
- evidence-producing validation work, or
- a support-contract update justified by new evidence.

Commit style is short and descriptive, e.g. `docs: add CI badge and contributor guidance`, `inference: guard tied output projection reuse`, `qa: add llama3 tokenizer reference fixtures`.

## Reporting bugs

Include what makes the report reproducible:

- OS and architecture (and GPU, driver, and CUDA version if a GPU lane is involved)
- the exact command or API request
- model path and quantization
- expected vs. actual behavior
- logs, traces, or parity artifacts

Security issues go through [`SECURITY.md`](https://github.com/timtoole02/Camelid/blob/main/SECURITY.md), not a public issue.

## Code of conduct

Be respectful, clear, and evidence-driven. Strong technical disagreement is welcome; hand-wavy support claims are not.

---

Next: [[Reproducing Parity Audits]] · [[Compatibility & Evidence]] · [[Architecture]]
