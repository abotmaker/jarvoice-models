# Fluid Speech Pro (Clean Mode, Q4-b32) — Portable Android CPU + Qualcomm Hexagon NPU Bundle

Portable, shared-weight ONNX + ARMv8.2 NEON distribution of **Fluid Speech Pro (Clean Mode)** optimized for Jarvoice on Android (`arm64-v8a`):

- **Total download size:** 486.3 MB (vs. 801 MB upstream)
- **Qualcomm Snapdragon devices (Hexagon HTP v68–v85):** Compiles device-specific Hexagon HTP context binaries once on-device from the static `T=1001` and `T=601` graphs, then runs end-to-end at **~90–110× real-time** (measured **106.0× RT median** on Snapdragon 8 Gen 3).
- **All other Android devices (Pixel Tensor, Exynos, MediaTek) & CPU fallback:** Runs immediately on `sherpa-onnx` CPU using the merged Q4-b32 dynamic encoder (`accuracy_level=4` KleidiAI) + INT8 decoder at **~16–18× real-time** with ~300 MB less RAM than upstream.
- **Shared weights:** All three encoder graphs share a single 4 KB-aligned `encoder.clean.q4b32.weights.bin` file via ONNX external-data byte offsets.

## Files

| File | Size | SHA-256 (prefix) | Purpose |
|---|---:|---|---|
| `encoder.clean.q4b32.weights.bin` | 426.85 MB | `3ee3664ef3650d75...` | Shared 4-bit block-32 Clean Mode encoder weights (all 3 graphs) |
| `encoder-model.clean.int8.onnx` | 0.98 MB | `8499b74fa507b2a7...` | Dynamic-length Clean Mode encoder (sherpa-onnx CPU fallback) |
| `encoder.clean.q4b32.static1001.clean.onnx` | 0.41 MB | `defa01ce027bdc5b...` | Static T=1001 Clean Mode encoder (Hexagon HTP primary bucket) |
| `encoder.clean.q4b32.static601.clean.onnx` | 0.41 MB | `1063f6f89105e512...` | Static T=601 Clean Mode encoder (Hexagon HTP short bucket) |
| `decoder.clean.i8.bin` | 17.08 MB | `bcbf08f1a3a40a66...` | Pure C++ ARMv8.2 NEON INT8 LSTM decoder (Hexagon HTP path) |
| `joiner.clean.split_i8.bin` | 6.39 MB | `ad8e58542ba6f514...` | Pure C++ ARMv8.2 NEON INT8 Split-Joiner (Hexagon HTP path) |
| `decoder.clean.int8.onnx` | 27.58 MB | `b5573b1cd7e4f8cd...` | Self-contained INT8 LSTM decoder (sherpa-onnx CPU fallback) |
| `joiner.clean.int8.onnx` | 6.55 MB | `fc0bb9efae9100ae...` | Self-contained Clean Mode joiner (sherpa-onnx CPU fallback) |
| `vocab.txt` | 0.09 MB | `d58544679ea4bc6a...` | SentencePiece vocabulary (8,193 tokens) |

See `SHA256SUMS.txt` and `MANIFEST.json` for full checksums and exact byte lengths.

## Modifications Made from Upstream

Derived from [FluidVoice-Labs/fluid-speech-pro-onnx](https://huggingface.co/FluidVoice-Labs/fluid-speech-pro-onnx) (which is built on [NVIDIA Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)):

1. Algebraically merged all 264 Clean Mode rank-32 LoRA adapters into the base encoder projections.
2. Quantized merged encoder linear projections to 4-bit block-32 (`MatMulNBits`, `block_size=32`) and enabled `accuracy_level=4` for ARM64 CPU KleidiAI kernels.
3. Exported two static-length encoder graphs (`T=1001` and `T=601`) with constant-folded shapes, stripped all-`False` `Where` nodes, and stripped identity `Mul(x, 1.0)` conv masks for Qualcomm Hexagon HTP compilation.
4. Deduplicated all encoder weights across `dynamic`, `static1001`, and `static601` into one shared `encoder.clean.q4b32.weights.bin` external data file.
5. Quantized the Clean Mode LSTM decoder to INT8 (`decoder.clean.int8.onnx` for `sherpa-onnx`, and `decoder.clean.i8.bin` `JVD1` for pure C++ NEON) and packed the Split-Joiner (`joiner.clean.split_i8.bin` `JVJ1`).

## License & Attribution

This derivative model bundle is distributed under the **Creative Commons Attribution 4.0 International (CC-BY-4.0)** license, preserving the upstream model license:

- **Upstream Fluid Speech Pro (ONNX):** [FluidVoice-Labs/fluid-speech-pro-onnx](https://huggingface.co/FluidVoice-Labs/fluid-speech-pro-onnx) (CC-BY-4.0)
- **Base model:** [NVIDIA Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) (CC-BY-4.0)
- **License text:** https://creativecommons.org/licenses/by/4.0/
