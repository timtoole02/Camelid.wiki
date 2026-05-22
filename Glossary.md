# Glossary

## Exact Row

A specific model identity plus variant, quantization, tokenizer/template path, and validated support envelope. Example: `Llama 3.2 3B Instruct Q8_0`.

## Bounded Support

Support inside explicitly checked prompts, context buckets, API behavior, frontend readiness, and evidence artifacts. It does not imply broad family support.

## Fail-Closed

Camelid refuses to present an unsupported or unproven model as ready. This applies to API capability reporting and frontend chat unlock behavior.

## GGUF

The model file format Camelid currently targets for local model loading.

## Q8_0

A GGUF quantization format. Camelid's current supported rows are Q8_0 rows, and Q8_0 is also the active performance optimization lane.

## Parity

Agreement with a reference local runtime, typically at prompt-token, generated-token, and generated-text levels.

## Checked Context Pack

A bounded validation run at a specific context size. It proves that checked bucket for an exact row, not model-native context behavior in general.

## Production Throughput

A broad performance claim suitable for users to rely on. Camelid does not claim this yet for supported rows.

## Support Contract

The aligned truth across runtime behavior, validation artifacts, API readiness, frontend readiness, and public documentation.
