# Benchmark Highlights

Camelid's first goal is correctness: match the trusted local-inference baseline for exact rows, prove generated-token parity where claimed, and only then promote faster paths.

## Retained Highlights

| Priority | Workload / envelope | Path | Reference | Camelid | Status |
| --- | --- | --- | ---: | ---: | --- |
| Verification first | Exact-row generation parity for Llama 3.2 1B, Llama 3.2 3B, and Llama 3 8B Q8_0 checked envelopes | Default supported path | llama.cpp token IDs and text | **Bit-perfect generated token IDs and text** | Promoted only where exact-row parity, API, WebUI, and evidence agree. |
| Headline win | Llama 3.2 3B Q8_0 guarded stream run | Confirmed experimental highlight | 5.60s total | **3.01s total** | **46.4% faster** with marker guards passing for both runtimes. |
| Current target | Llama 3.2 3B Q8_0 x86 route-map run | Default-off Rust Q8 optimization lane | **374.88ms total** | 413.42ms total | Camelid trails by **10.3%**; this is the current measured optimization target. |
| Direction probe | Llama 3.2 3B Q8_0 parallel Q8 first-token probe | Default-off parallel Q8 probe | Camelid baseline: 13.96s TTFT | **12.20s TTFT** | Rust-side Q8 work cut TTFT by **12.6%** in the retained direction probe. |

## Boundary

These are retained highlights, not broad production-throughput claims. Optimized paths are evidence-gated and default-off. Camelid promotes code to the default path only after exact-row parity, repeatability, portability, and support-contract checks all agree.

## Current Performance Posture

| Lane | Current read |
| --- | --- |
| Apple Silicon Q8 | A retained Llama 3.2 3B short-request candidate improved total wall time in a bounded run. First-token latency and decode-heavy runs still need work before production-throughput language is justified. |
| Ubuntu x86 Q8 | Packed storage, AVX2/VNNI-oriented kernels, route telemetry, and FFN decode-chain experiments exist behind gates. No broad default-on speed claim. |
| Default/reference path | Remains available and protected while accelerated paths prove parity and whole-model impact. |

## Evidence Links

- [Status performance notes](https://github.com/timtoole02/Camelid/blob/main/STATUS.md#ubuntu-x86-q8-acceleration-update)
- [Ubuntu x86 Q8 performance notes](https://github.com/timtoole02/Camelid/blob/main/docs/performance/ubuntu-x86-q8.md)
- [Llama 3.2 3B parallel Q8 first-token manifest](https://github.com/timtoole02/Camelid/blob/main/qa/evidence-bundles/llama32-3b-parallel-q8-first-token-20260505T140400Z-head-ffc22b85214f/manifest.json)
