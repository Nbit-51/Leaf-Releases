<p align="center">
  <img src="assets/leaf-logo.png" alt="Leaf" width="240">
</p>

<h1 align="center">Leaf</h1>

<p align="center">
  <strong>Fast, private CPU inference for local coding, chat, and automation models.</strong><br>
  No GPU. No Python. Single standalone binary.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#features">Features</a> ·
  <a href="#supported-formats">Formats</a> ·
  <a href="#license">License</a>
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/badge/release-v0.2.0-1f6feb">
  <img alt="Platform" src="https://img.shields.io/badge/Windows-x86--64-0078D4">
  <img alt="ISA" src="https://img.shields.io/badge/ISA-AVX2%20%7C%20FMA%20%7C%20F16C%20%7C%20AVX--VNNI-444">
  <img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-lightgrey">
</p>

---

## Install

### Scoop (recommended)

```powershell
scoop bucket add leaf https://github.com/Nbit-51/Leaf-Releases
scoop install leaf
```

To update later: `scoop update leaf`.

### Manual download

Grab the latest standalone zip from [**Releases**](https://github.com/Nbit-51/Leaf-Releases/releases), extract it, and run `leaf.exe`:

| Version | Platform | Archive | Contents |
| --- | --- | --- | --- |
| `v0.2.0` | Windows x86-64 | [`leaf-v0.2.0-win-x64.zip`](https://github.com/Nbit-51/Leaf-Releases/releases/download/v0.2.0/leaf-v0.2.0-win-x64.zip) | Static `leaf.exe` (~2.1 MiB), `LICENSE`, `README.md` |

Verify against [`SHA256SUMS.txt`](SHA256SUMS.txt): `Get-FileHash leaf-v0.2.0-win-x64.zip -Algorithm SHA256`.

Requires **Windows 10/11 (x86-64)**; AVX2 + FMA recommended. Use ASCII file paths on Windows.

## Quick Start

Go from zero to your first generated token in three steps (PowerShell):

```powershell
# 1. Download a small public model (Qwen2.5-0.5B-Instruct Q4_K_M, ~469 MiB)
curl.exe -L -o qwen2.5-0.5b.gguf "https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF/resolve/main/qwen2.5-0.5b-instruct-q4_k_m.gguf"

# 2. Import GGUF -> .leaf and emit tokenizer.json (no Python required)
leaf import qwen2.5-0.5b.gguf -o model.leaf --emit-tokenizer=tokenizer.json

# 3. Run (4 unpinned threads, spin=0 — stays responsive beside your apps)
leaf run model.leaf --tokenizer=tokenizer.json `
  --prompt="Write a Python function to merge overlapping intervals." `
  --chat-template --max-tokens=128 --threads=4 --abits=8 --kv-bits=8 --worker-spin-us=0
```

*Want stronger coding output? Swap the URL in step 1 for [`qwen2.5-coder-3b-instruct-q4_k_m.gguf`](https://huggingface.co/Qwen/Qwen2.5-Coder-3B-Instruct-GGUF/resolve/main/qwen2.5-coder-3b-instruct-q4_k_m.gguf) (~2.0 GiB).*

### Chat, Serve & Automation

```powershell
# Interactive chat
leaf chat model.leaf --tokenizer=tokenizer.json --threads=4 --abits=8 --kv-bits=8 --worker-spin-us=0

# Local OpenAI-compatible HTTP/SSE server
leaf serve model.leaf --tokenizer=tokenizer.json --host=127.0.0.1 --port=8080 --threads=4 --abits=8 --kv-bits=8

# Structured JSON Schema extraction
leaf run model.leaf --tokenizer=tokenizer.json --prompt-file=note.txt `
  --json-schema=schema.json --chat-template --max-tokens=96 --threads=4 --abits=8 --worker-spin-us=0

# Reusable KV prefix snapshot (save once, reload across runs)
leaf run model.leaf --tokenizer=tokenizer.json --prompt-file=context.txt --save-prefix=context.lkv --max-tokens=64
leaf run model.leaf --tokenizer=tokenizer.json --prompt-file=context.txt --load-prefix=context.lkv --max-tokens=64

# Resumable background JSONL batch job (Windows EcoQoS + adaptive thread throttling)
leaf batch model.leaf --tokenizer=tokenizer.json --input=jobs.jsonl --out=results.jsonl `
  --bg --bg-min-threads=1 --threads=4 --abits=8 --kv-bits=8 --chat-template
```

Run `leaf --help` for all commands (`import`, `run`, `chat`, `batch`, `serve`, `embed`, `info`) and flags.

## Features

- **Single zero-dependency binary:** Built-in GGUF importer, ByteLevel BPE tokenizer, CLI, batch runner, and OpenAI-compatible HTTP/SSE server (`GET /health`, `GET /v1/models`, `POST /v1/chat/completions`).
- **Laptop-friendly execution:** Defaults to `4` unpinned threads (`--worker-spin-us=0`); `leaf batch --bg` uses Windows EcoQoS and sheds threads automatically under foreground CPU load.
- **Structured output:** Native `--json-mode` and `--json-schema` decoding for reliable scripts and pipelines.
- **Long-context efficiency:** Block-quantized `Q8_0` KV cache (`--kv-bits=8`), memory-efficient causal attention, and disk-backed `.lkv` prefix snapshots.
- **Prompt-lookup acceleration:** Zero-extra-RAM drafting via `--prompt-lookup` for editing, extraction, and coding tasks.
- **Bounded-RAM MoE & portable ISA:** Streaming cache for supported sparse MoE models (`--moe-cache-mb`) and runtime SIMD dispatch (`--max-isa=avx2` optional).

## Supported Formats

- **GGUF import (`leaf import`):** Dense **Llama**, **Mistral**, **Qwen2**, and **Qwen3** (GGUF v2/v3) with `Q4_0`, `Q4_1`, `Q4_K`, `Q5_0`, `Q5_1`, `Q5_K`, `Q6_K`, `Q8_0`, `F16`, `BF16`, and `F32` tensors.
- **Not yet supported:** GGUF MoE checkpoints, `IQ*` / `Q2_K`–`Q3_K` formats, GPU offload, vision/audio, encoder-decoder models, and training.

## License

Licensed under the [Apache License 2.0](LICENSE).
