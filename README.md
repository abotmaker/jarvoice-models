# Fluid Speech Pro (Clean Mode, Q4-b32) — Portable Android CPU + Qualcomm Hexagon NPU Bundle

**100×+ real-time offline speech recognition on Android — 39% smaller download, up to 9.6× faster transcription, and ~80% lower steady-state RAM than upstream, with 100% on-device privacy.**

Portable, shared-weight ONNX + ARMv8.2 NEON distribution of **Fluid Speech Pro (Clean Mode)** built for [Jarvoice](https://github.com/abotmaker/jarvoice-releases) on `arm64-v8a` Android devices. Transcribe **24.4 seconds of speech in ~208 ms (117.1× real-time)** on Qualcomm Snapdragon Hexagon NPU — or get an instant **2.3× CPU speedup** on Pixel Tensor, Exynos, and MediaTek phones with zero extra setup.

---

## Navigation

- [Why This Bundle? (At a Glance)](#why-this-bundle-at-a-glance)
- [Verified On-Device Benchmarks](#verified-on-device-benchmarks)
- [How We Hit 100×+ Real-Time (Key Findings)](#how-we-hit-100-real-time-key-findings)
- [Device Support & Automatic Fallback](#device-support--automatic-fallback)
- [Files & Checksums](#files--checksums)
- [Modifications Made from Upstream](#modifications-made-from-upstream)
- [License & Attribution](#license--attribution)

---

## Why This Bundle? (At a Glance)

Measured end-to-end (Fbank feature extraction + encoder + TDT decoding + detokenization) on a **OnePlus 13R (Snapdragon 8 Gen 3 / `SM8650`, 12 GB RAM)** comparing stock upstream Fluid Speech Pro Clean Mode against this portable bundle:

| Metric | Upstream Stock Clean Mode | This Bundle — CPU Fallback (All Phones) | This Bundle — Hexagon NPU (Snapdragon) | Improvement vs. Upstream |
|---|---:|---:|---:|---:|
| **Download Size** | 801.0 MB | **486.3 MB** | **486.3 MB** | **39% smaller** (−315 MB) |
| **4.0 s Speech (`short.wav`)** | 579 ms (6.9× RT) | **250 ms (15.9× RT)** | **60.3 ms (66.2× RT)** *(46 ms warm)* | **9.6× faster** |
| **10.9 s Speech (`medium_clean.wav`)** | 879 ms (12.4× RT) | **613 ms (17.8× RT)** | **104.7 ms (104.4× RT)** *(101 ms warm)* | **8.4× faster** |
| **24.4 s Speech (`long.wav`)** | 1,997 ms (12.2× RT) | **1,513 ms (16.1× RT)** | **208.6 ms (117.1× RT)** *(184 ms warm)* | **9.6× faster** |
| **Cold Load Time** | 4.5 s | **2.3 s** | **1.29–1.40 s** *(cached)* | **3.2× faster** |
| **Memory (RSS)** | 1,255 MB peak | **959 MB peak** | **~248 MB steady-state** | **~80% less steady RAM** |
| **Clean Mode Formatting** | `$25,000`, `3:30 p.m.` | **100% identical** | **Exact Clean Mode formatting** | Preserved |

> **Zero lock-in, works on every `arm64-v8a` phone:** One 486.3 MB download powers both the fast ARM64 KleidiAI CPU engine (works immediately on all Android devices) and on-device Qualcomm Hexagon HTP NPU compilation (runs once in the background on Snapdragon devices, then upgrades automatically).

---

## Verified On-Device Benchmarks

All benchmarks were collected directly on real hardware (**OnePlus 13R / `CPH2691`**, Snapdragon 8 Gen 3 `SM8650`, 6 performance + 2 efficiency cores, 12 GB RAM, Android 17) across the same three English speech recordings (`short.wav` 3.99 s, `medium_clean.wav` 10.93 s, `long.wav` 24.43 s).

### End-to-End Optimization Progression

| Stage / Backend | 3.99 s (`short.wav`) | 10.93 s (`medium_clean.wav`) | 24.43 s (`long.wav`) | Load Time | Peak / Steady RAM |
|---|---:|---:|---:|---:|---:|
| **Baseline** (`sherpa-onnx` stock Clean Q8, 4 threads) | 579 ms (6.9× RT) | 879 ms (12.4× RT)\* | 1,997 ms (12.2× RT)\* | 4.5 s | 1,255 MB |
| **Tier 1 App Tuning** (6 perf cores, VAD/audio) | 332 ms (12.0× RT) | 785 ms (13.9× RT) | — | 3.8–4.1 s | 956–960 MB |
| **Tier 2 CPU** (Merged Q4-b32 KleidiAI + INT8 dec, 6 cores) | 250 ms (15.9× RT) | 613 ms (17.8× RT) | 1,513 ms (16.1× RT) | 2.3 s | 959 MB |
| **Tier 3 GPU Prototype** (Adreno 750 FP16 raw encoder, `T=601`) | 110 ms enc (54.5× RT) | — | — | — | — |
| **Tier 4 Kotlin Prototype** (QNN HTP `T=601` + ORT CPU dec) | 89 ms (44.8× RT) | 257 ms (42.5× RT) | 464 ms (52.7× RT) | 0.9 s | 610 MB |
| **Tier 4 Native Single-Bucket** (QNN HTP `T=1001` + C++ NEON) | 77.3 ms (51.6× RT) | 144.1 ms (75.9× RT) | 239.4 ms (102.1× RT) | 0.95 s | 600 / 257 MB |
| **Tier 4 Native Dual-Bucket** (QNN HTP `T=1001+601`, pre-strip, 7-run median) | **57.6 ms (69.2× RT)** | 123.1 ms (88.8× RT) | 230.5 ms (106.0× RT) | 1.80 s | 956 / **248 MB** |
| **Final Portable Bundle (`fluid-speech-pro-q4-v1`)** *(auto-VTCM + stripped `Mul(x,1)`, 5-run median)* | **60.3 ms (66.2× RT)** | **104.7 ms (104.4× RT)** | **208.6 ms (117.1× RT)** | **1.40 s** | **~248 MB steady** |
| **Live App Reload (`LocalAsrManager` warm run)** | **46 ms (86.7× RT)** | **101 ms (108.2× RT)** | **184 ms (132.8× RT)** | **1.29 s** | — |

*\*Stock Clean Q8 + FP32 decoder 5-run stabilized median on 6 perf cores; raw encoder alone on Hexagon HTP v75 reaches **146.8× RT** (`68.1 ms` for 10.0 s of audio at `T=1001`).*

### Tier 2 CPU Variant Comparison (Why Q4-b32 KleidiAI Won for All Devices)

Before moving to NPU offload, we benchmarked four CPU model variants on 6 performance cores (5 stabilized runs each):

| CPU Variant (6 Perf Cores) | Disk | Peak RAM | Cold Load | 0.5 s Warmup | 4.0 s Speech | 10.9 s Speech | 24.4 s Speech | Clean Mode Parity |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Stock Clean Q8 + FP32 dec | 793 MB | 1,255 MB | 4.5 s | 293–411 ms | 364 ms (10.9× RT) | 879 ms (12.4× RT) | 1,997 ms (12.2× RT) | Baseline |
| Merged Clean Q8 + INT8 dec | 700 MB | 1,240 MB | 2.8 s | 126–142 ms | 270 ms (14.8× RT) | 693 ms (15.8× RT) | 1,622 ms (15.1× RT) | Slight (`3.30pm`) |
| **Merged Clean Q4-b32 KleidiAI + INT8 dec** | **453 MB** | **959 MB** | **2.3 s** | **55 ms** | **250 ms (15.9× RT)** | **613 ms (17.8× RT)** | **1,513 ms (16.1× RT)** | **100% identical** |
| Base Q4-b32 + BF16 LoRA + INT8 dec | 563 MB | 1,029 MB | 4.5 s | 63–116 ms | 241 ms (16.5× RT) | 736 ms (14.9× RT) | 1,912 ms (12.8× RT) | 100% identical |

---

## How We Hit 100×+ Real-Time (Key Findings)

1. **Eliminated 528 unmerged Clean Mode LoRA projections + identity graph bloat:**
   - Upstream Clean Mode runs 264 rank-32 LoRA pairs dynamically (`795 MatMulNBits` across `5,904` graph nodes), which made 0.5 s warmup **4.3× slower** and doubled cold load time (`2.0 s → 4.1 s`).
   - Algebraically folding all 264 LoRA pairs into the base weights, freezing shapes for static HTP execution, constant-folding, and stripping 72 all-`False` `Where` nodes collapsed the encoder to **1,455 nodes across 17 ops**.
   - Stripping 10 identity `Mul(x, 1.0)` conv-mask constants removed **97 MB** from `static1001` and **58 MB** from `static601` with **exact `0.00` max abs diff (`cosine = 1.00000000`)**, lifting `medium_clean.wav` from `88.8× → 104.4× RT` and `long.wav` from `106.0× → 117.1× RT`.

2. **Discovered the Hexagon 8 MB VTCM SRAM sweet-spot (`T=1001` + `T=601` Dual-Bucket):**
   Sweeping static encoder windows from 4 s to 15 s on Hexagon HTP v75 uncovered a sharp SRAM spill cliff past 12 s:

   | Static Window | Audio Length | HTP Encoder Time | Encoder Speed | Notes |
   |---|---:|---:|---:|---|
   | `T=401` | 4.0 s | 35.8 ms | 111.7× RT | Higher chunk overhead on long audio |
   | **`T=601`** | **6.0 s** | **45.0 ms** | **133.3× RT** | **Selected short bucket** (utterances & tails ≤ 6 s) |
   | **`T=1001`** | **10.0 s** | **68.1 ms** | **146.8× RT** | **Selected primary bucket** (peak VTCM efficiency) |
   | `T=1101` | 11.0 s | 86.5 ms | 127.2× RT | Efficiency drops |
   | `T=1201` | 12.0 s | 91.8 ms | 130.7× RT | Near SRAM limit |
   | `T=1501` | 15.0 s | 172.4 ms | 87.0× RT | VTCM SRAM spill cliff |

   Routing ≤ 6 s speech/tails to `T=601` and 6–10 s chunks to `T=1001` delivers both sub-60 ms short dictations and 117×+ RT long dictations.

3. **Replaced the slow CPU ORT decoder with pure C++ ARMv8.2 NEON (`vdotq_s32`):**
   - Once the encoder moved to the NPU, the CPU LSTM decoder and joiner became the bottleneck.
   - Our custom C++ NEON 2-layer INT8 LSTM decoder (`decoder.clean.i8.bin`, 17.1 MB, hardware FP16 embeddings via `vcvt_f32_f16`, dual-scale INT8 `vdotq_s32` GEMV, 4-wide NEON minimax `exp/sigmoid/tanh`) + NEON Split-Joiner (`joiner.clean.split_i8.bin`, 6.4 MB) dropped CPU decode+joiner time from **1,607 ms → ~7.8 ms** on `short.wav` and **~23 ms** on `medium_clean.wav`.
   - Real-FFT NeMo-128 Fbank runs in **1.1–3.3 ms**, overlapped concurrently with Hexagon HTP execution via a lock-free adaptive big-core `SpinPool` and a 120 ms pause-valley chunker.

4. **Single deduplicated weights file (saves 768.5 MB):**
   - All three encoder graphs (`dynamic`, `static1001`, `static601`) share one 4 KB-aligned `encoder.clean.q4b32.weights.bin` file (426.85 MB) via ONNX external-data byte offsets — shrinking the full dual-backend bundle to **486.3 MB** (vs. 801 MB upstream).

5. **Accuracy transparency:**
   - Verified verbatim Clean Mode formatting (`$25,000`, `3:30 p.m.`, `5 p.m.`, punctuation, capitalization) on `short.wav` and `medium_clean.wav`. On `long.wav`, Q4-b32 had one minor proper-noun spelling variation (`Adrino` vs. `Adreno`) while keeping the rest of the 24.4 s technical passage accurate.

---

## Device Support & Automatic Fallback

- **Qualcomm Snapdragon (Hexagon HTP `V68 / V69 / V73 / V75 / V79 / V81 / V85`):**
  - Covers Snapdragon 888 through Snapdragon 8 Gen 2 / 8 Gen 3 / 8 Elite / newer generations with auto-VTCM (`vtcm_mb="0"`).
  - Compiles device-specific Hexagon HTP context binaries once in the background via `WorkManager` (**~41 s** for `T=1001` + **~35 s** for `T=601` on Snapdragon 8 Gen 3), tagged by SoC + QNN runtime version (`<soc>_qnn252`) with atomic `.ready` markers.
  - Dictation works immediately on Tier 2 CPU while NPU caches compile, then seamlessly upgrades to Hexagon HTP once ready.
- **Google Pixel (Tensor), Samsung Exynos, MediaTek Dimensity & fallback:**
  - Skips QNN initialization in `<0.1 ms` and runs directly on `sherpa-onnx` CPU with the merged Q4-b32 KleidiAI encoder (`accuracy_level=4`) + INT8 decoder (**15.9×–17.8× RT**, **~300 MB less RAM**, and **315 MB smaller download** than upstream).
- **Android 15 / 16 / 17 16 KB page-size compliant:**
  - Verified with `zipalign -c -P 16` and Android 17 `dumpsys package` (`extractNativeLibs=false`, `pageSizeCompat=0`).

---

## Files & Checksums

| File | Size | SHA-256 (prefix) | Purpose |
|---|---:|---|---|
| `encoder.clean.q4b32.weights.bin` | 426.85 MB | `3ee3664ef3650d75...` | Shared 4-bit block-32 Clean Mode encoder weights (all 3 graphs) |
| `encoder-model.clean.int8.onnx` | 0.98 MB | `8499b74fa507b2a7...` | Dynamic-length Clean Mode encoder (`sherpa-onnx` CPU fallback) |
| `encoder.clean.q4b32.static1001.clean.onnx` | 0.41 MB | `defa01ce027bdc5b...` | Static `T=1001` Clean Mode encoder (Hexagon HTP primary bucket) |
| `encoder.clean.q4b32.static601.clean.onnx` | 0.41 MB | `1063f6f89105e512...` | Static `T=601` Clean Mode encoder (Hexagon HTP short bucket) |
| `decoder.clean.i8.bin` | 17.08 MB | `bcbf08f1a3a40a66...` | Pure C++ ARMv8.2 NEON INT8 LSTM decoder (Hexagon HTP path) |
| `joiner.clean.split_i8.bin` | 6.39 MB | `ad8e58542ba6f514...` | Pure C++ ARMv8.2 NEON INT8 Split-Joiner (Hexagon HTP path) |
| `decoder.clean.int8.onnx` | 27.58 MB | `b5573b1cd7e4f8cd...` | Self-contained INT8 LSTM decoder (`sherpa-onnx` CPU fallback) |
| `joiner.clean.int8.onnx` | 6.55 MB | `fc0bb9efae9100ae...` | Self-contained Clean Mode joiner (`sherpa-onnx` CPU fallback) |
| `vocab.txt` | 0.09 MB | `d58544679ea4bc6a...` | SentencePiece vocabulary (8,193 tokens) |

See [`SHA256SUMS.txt`](SHA256SUMS.txt) and [`MANIFEST.json`](MANIFEST.json) for full checksums and exact byte lengths.

---

## Modifications Made from Upstream

Derived from [FluidVoice-Labs/fluid-speech-pro-onnx](https://huggingface.co/FluidVoice-Labs/fluid-speech-pro-onnx) (which is built on [NVIDIA Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)):

1. Algebraically merged all 264 Clean Mode rank-32 LoRA adapters into the base encoder projections.
2. Quantized merged encoder linear projections to 4-bit block-32 (`MatMulNBits`, `block_size=32`) and enabled `accuracy_level=4` for ARM64 CPU KleidiAI kernels.
3. Exported two static-length encoder graphs (`T=1001` and `T=601`) with constant-folded shapes, stripped 72 all-`False` `Where` nodes, and stripped 10 identity `Mul(x, 1.0)` conv masks (`0.00` max abs diff) for Qualcomm Hexagon HTP compilation.
4. Deduplicated all encoder weights across `dynamic`, `static1001`, and `static601` into one shared `encoder.clean.q4b32.weights.bin` external data file.
5. Quantized the Clean Mode LSTM decoder to INT8 (`decoder.clean.int8.onnx` for `sherpa-onnx`, and `decoder.clean.i8.bin` `JVD1` for pure C++ NEON) and packed the Split-Joiner (`joiner.clean.split_i8.bin` `JVJ1`).

---

## License & Attribution

This derivative model bundle is distributed under the **Creative Commons Attribution 4.0 International (CC-BY-4.0)** license, preserving the upstream model license:

- **Upstream Fluid Speech Pro (ONNX):** [FluidVoice-Labs/fluid-speech-pro-onnx](https://huggingface.co/FluidVoice-Labs/fluid-speech-pro-onnx) (CC-BY-4.0)
- **Base model:** [NVIDIA Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) (CC-BY-4.0)
- **License text:** https://creativecommons.org/licenses/by/4.0/
