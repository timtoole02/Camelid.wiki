# Current Status

This page is the fast read. For artifact-level details, use the repository's [STATUS.md](https://github.com/timtoole02/Camelid/blob/main/STATUS.md).

## Executive Summary

Camelid has one trusted small-model gate plus three bounded Llama exact-row lanes:

- **TinyLlama 1.1B Chat Q8_0** remains the full verified support gate.
- **Llama 3.2 1B Instruct Q8_0** is verified through checked 512/1024/2048/4096/8192 context packs.
- **Llama 3.2 3B Instruct Q8_0** is supported as exact-row smoke with API/WebUI evidence plus checked 512/1024/2048 context packs.
- **Llama 3 8B Instruct Q8_0** is verified within checked 512/1024/2048 packs.
- **Mistral 7B Instruct v0.3 Q8_0** is active validation only. It has a lot of green evidence, but support is not promoted yet.
- **Mixtral 8x7B Instruct v0.1 Q8_0** is partial backend runtime only and still blocked.

## What Works

Camelid can currently:

- load supported local GGUF model files
- generate through OpenAI-compatible completions and chat-completions APIs
- report exact-row model compatibility through `/api/capabilities`
- keep unsupported or unproven rows fail-closed
- expose runtime readiness through the WebUI
- validate supported rows against llama.cpp-backed parity evidence

## What Is Still Not Claimed

Camelid does not currently claim:

- broad Llama-family support
- support for neighboring GGUFs or adjacent model sizes
- broad arbitrary/Jinja-template behavior
- production throughput for supported rows
- default-on accelerated Q8 kernels
- portability beyond validated lanes
- support for Mistral, Mixtral, Qwen, Gemma, or Strand rows

## Active Workstreams

| Workstream | Current intent |
| --- | --- |
| Supported-row hardening | Keep TinyLlama, 1B, 3B, and 8B support surfaces aligned. |
| Mistral promotion | Convert strong validation evidence into explicit synchronized support only when the contract is ready. |
| Mixtral blockers | Fix later-generation divergence and continuation HTTP hang before any readiness claim. |
| Q8 performance | Keep Apple Silicon and Ubuntu x86 acceleration default-off until parity and whole-model impact are proven. |
| Frontend polish | Keep chat-first UX honest about model readiness and exact-row support. |

## Health Rule

If any public surface sounds broader than the support matrix, the surface is stale. The correct fix is to narrow it back to the exact evidence boundary, not to stretch the claim.
