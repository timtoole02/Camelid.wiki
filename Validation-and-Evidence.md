# Validation and Evidence

Camelid moves support language only when evidence is strong enough to defend. Validation is not a side process; it is part of the product contract.

## Evidence Ladder

| Stage | What it proves | What it does not prove |
| --- | --- | --- |
| Metadata parse | Camelid can identify and inspect the file. | Generation support. |
| Tokenizer/template proof | Prompt construction can match the target row. | Runtime correctness. |
| Prompt-token parity | Camelid and reference agree on prompt IDs. | Generated-token parity. |
| 1-token generation | First decode step works in the checked prompt. | Longer decode stability. |
| 50-token parity | A stronger generation envelope matches. | Broad arbitrary prompts or production throughput. |
| API smoke | HTTP surfaces work for the row. | Frontend readiness or broader support. |
| WebUI smoke | Product surface reflects the contract. | Neighboring rows or other quantizations. |
| RSS/perf envelope | Runtime behavior is bounded in checked runs. | Production throughput or portability unless explicitly measured. |

## Durable Evidence Anchors

The repo keeps evidence in `qa/evidence-bundles/` and validation notes in `qa/validation-notes/`.

High-value anchors include:

- Four-row public smoke boundary.
- Llama 3.2 1B checked 512/1024/2048/4096/8192 context packs.
- Llama 3.2 3B canonical API/WebUI support-gate refresh.
- Llama 3.2 3B checked 512/1024/2048 context packs.
- Llama 3 8B checked 512/1024/2048 context packs.
- Mistral 7B v0.3 validation evidence, still not promoted.
- Mixtral blocker bundles for later-generation divergence and continuation hang.
- Default-off Q8 performance evidence, retained/rejected notes, and route-specific manifests.

## Normal Validation Commands

For code changes, use the repository's validation matrix to pick the smallest correct lane. Common baseline checks are:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
cargo doc --no-deps --all-features
bash scripts/check-public-scrub.sh
```

For docs-only changes:

```bash
git diff --check
bash scripts/check-public-scrub.sh
```

For frontend changes:

```bash
cd frontend
npm ci
npm run build
```

## Privacy and Public Safety

Public docs must not include local operator paths, private validation-host details, secrets, personal environment notes, or maintainer-only instructions. The public scrub check is mandatory before public pushes.

Use [docs/VALIDATION_MATRIX.md](https://github.com/timtoole02/Camelid/blob/main/docs/VALIDATION_MATRIX.md) for change-specific validation.
