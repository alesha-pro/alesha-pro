<div align="center">
  <img src="assets/hero-banner.svg" alt="Alexey Fateev (@alesha-pro) - Local LLM Inference and Hardware Rig" width="100%">
</div>

<p align="center">
  <a href="https://x.com/superalesha"><img src="https://img.shields.io/badge/X-@superalesha-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
  <a href="https://huggingface.co/alesha-pro"><img src="https://img.shields.io/badge/Hugging%20Face-989K%2B%20DLs%2Fmo-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
  <a href="https://alesha.pro"><img src="https://img.shields.io/badge/Blog-alesha.pro-0ea5e9?style=for-the-badge&logo=safari&logoColor=white" alt="alesha.pro"></a>
  <a href="https://t.me/fuckup_files"><img src="https://img.shields.io/badge/Telegram-@fuckup__files-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

## Who I Am

Inference engineer at a cloud platform by day. By night I tear open MoE inference engines, write CUDA kernels and pure x86-64 assembly, abliterate and quantize frontier open-weight models, and benchmark everything on a hand-built **4x RTX 3090 (96 GB VRAM) + 512 GB 8-channel EPYC rig**.

Most local-AI advice online is written by people guessing from vibes or assuming everyone owns an H100. I run it on 2020 consumer cards, keep the raw JSON traces and exact launch flags, and ship whatever actually moves the needle.

---

## Top Repositories

### 1. Inference & Optimization

| Repository | Stars | What It Does |
|---|---:|---|
| [**Tundra**](https://github.com/alesha-pro/Tundra) | ![stars](https://img.shields.io/github/stars/alesha-pro/Tundra?style=flat-square&color=facc15) | **Ampere-first LLM inference engine (`sm_86` / `sm_80`, MIT):** prebuilt Linux & Windows CUDA 12.8 binaries, Native TP / EP / 2x2 Hybrid over plain PCIe with zero NVLink, 3-tier MoE offloading, 1-flag `--cvec` runtime abliteration, and 7 model families out of the box. |
| [**llm.asm**](https://github.com/alesha-pro/llm.asm) | ![stars](https://img.shields.io/github/stars/alesha-pro/llm.asm?style=flat-square&color=facc15) | **Beyond Linux, CUDA, and the OS:** bare-metal UEFI Ring-0 self-evolving AI OS running Qwen4-35B-A3B on a single RTX 3090 in pure x86-64 NASM & SM86 SASS (64K ctx in 22 GB VRAM), plus the 12 KB Qwen3-0.6B inference binary and 32 KB Braille TUI trainer. |
| [**inference-optimization-playbook**](https://github.com/alesha-pro/inference-optimization-playbook) | ![stars](https://img.shields.io/github/stars/alesha-pro/inference-optimization-playbook?style=flat-square&color=facc15) | **148 tested hypotheses** across 8 model cases on making huge MoE models fast on consumer GPUs (1-4x RTX 3090 + experts in RAM): what worked, what failed, and why. Comes as a human playbook + coding-agent skill. |

### 2. Tools, Apps & Builders

| Repository | Stars | What It Does |
|---|---:|---|
| [**tools**](https://github.com/alesha-pro/tools) | ![stars](https://img.shields.io/github/stars/alesha-pro/tools?style=flat-square&color=facc15) | My flagship toolbox from the 4x 3090 rig: production ComfyUI workflows, local-AI model setups, agent skills, and benchmark configs. |
| [**atlas**](https://github.com/alesha-pro/atlas) | ![stars](https://img.shields.io/github/stars/alesha-pro/atlas?style=flat-square&color=facc15) | Interactive canvas that dissects an LLM tensor by tensor: measured INT8 / INT4 / FP8 quantization error, weight distributions, spectra, and outlier channels across all 1,199 tensors. |
| [**redcast**](https://github.com/alesha-pro/redcast) | ![stars](https://img.shields.io/github/stars/alesha-pro/redcast?style=flat-square&color=facc15) | Open-source, agent-native Raycast replacement for macOS in SwiftUI: real Raycast extensions, local models, voice dictation, screen awareness, and ACP coding agents without paywalls. |
| [**bench-portal**](https://github.com/alesha-pro/bench-portal) | ![stars](https://img.shields.io/github/stars/alesha-pro/bench-portal?style=flat-square&color=facc15) | Playable browser-game benchmark portal: 3D scenes, shaders, and mini-games built autonomously by frontier LLMs, filterable by model. [Live](https://bench-portal.pages.dev) |
| [**claude-memory-bridge**](https://github.com/alesha-pro/claude-memory-bridge) | ![stars](https://img.shields.io/github/stars/alesha-pro/claude-memory-bridge?style=flat-square&color=facc15) | Share live per-project Claude Code memory across Antigravity CLI, Factory Droid, Codex, Cursor, OpenCode, and Windsurf via MCP, plus nightly Auto-Dream consolidation. |

### 3. Benchmarks & Experiments

| Repository | Stars | What It Does |
|---|---:|---|
| [**weird-silicon**](https://github.com/alesha-pro/weird-silicon) | ![stars](https://img.shields.io/github/stars/alesha-pro/weird-silicon?style=flat-square&color=facc15) | Weird-silicon AI experiments: neural nets inside H.264 decoders, Linux MMU page-table fine-tuning, 0-VRAM GPU SASS LOP3.LUT nets, GF(2) CRC32 code resurrection, and 7.4 kbps zero-client-AI talking heads. |
| [**4x3090-llm-benchmarks**](https://github.com/alesha-pro/4x3090-llm-benchmarks) | ![stars](https://img.shields.io/github/stars/alesha-pro/4x3090-llm-benchmarks?style=flat-square&color=facc15) | Public archive of local LLM speed measurements from the rig with exact launch commands and per-run provenance. |
| [**qwen38-flashnext-strata-4x3090**](https://github.com/alesha-pro/qwen38-flashnext-strata-4x3090) | ![stars](https://img.shields.io/github/stars/alesha-pro/qwen38-flashnext-strata-4x3090?style=flat-square&color=facc15) | Qwen3.8-Flash-Next on 2x RTX 3090: 150 tok/s on code, 262K context with DFlash2 + refusal vectors. |

---

## Hugging Face (989,000+ Downloads / 30d · 1.93M+ Total)

My quants, runtime refusal vectors, and Tundra-ready GGUF packs live at [**huggingface.co/alesha-pro**](https://huggingface.co/alesha-pro) (all 11 flagship packs migrated to **Tundra v0.1.0** with 1-flag `--cvec` runtime abliteration):

- [**Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF**](https://huggingface.co/alesha-pro/Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF): **439,000+ downloads (30d)** · Uncensored Qwen4-35B-A3B with DFlash-2, n-gram table, and 1-flag `--cvec` abliteration for Tundra.
- [**Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF**](https://huggingface.co/alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF): **206,000+ downloads (30d) · 891,000+ total** · Uncensored 180B Qwen3.8-Flash-Next with runtime control-vector projection and optional Looped adapter.
- [**Muse-Glimmer-1.5-30B-Uncensored-Strata**](https://huggingface.co/alesha-pro/Muse-Glimmer-1.5-30B-Uncensored-Strata): **130,000+ downloads (30d)** · Uncensored Meta Muse-Glimmer 1.5 30B with DFlash-2, vision, and 1-flag `--cvec` steering (420-455 tok/s on 1x RTX 3090).
- [**Hy4-flash-Uncensored-GGUF**](https://huggingface.co/alesha-pro/Hy4-flash-Uncensored-GGUF) & [**Hy4.1-Flash-Uncensored**](https://huggingface.co/alesha-pro/Hy4.1-Flash-Uncensored): **66,000+ downloads (30d) · 208,000+ total** · Uncensored Tencent Hy4 / Hy4.1-Flash 224B MoE packs with DFly2.1 and Native TP for Tundra.
- [**Inkling-2-Mini-GSQ-RCO-Uncensored-GGUF**](https://huggingface.co/alesha-pro/Inkling-2-Mini-GSQ-RCO-Uncensored-GGUF): **27,000+ downloads (30d)** · Uncensored Inkling 2 Mini with DSpark and runtime `--cvec` steering for Tundra.

---

## The Rig

<div align="center">
  <img src="assets/rig-stack.svg" alt="4x RTX 3090 + AMD EPYC 7642 + Engine Stack" width="100%">
</div>

---

## Selected Engineering & X Highlights

- [**Introducing Tundra v0.1.0: Ampere-First LLM Inference Engine**](https://x.com/superalesha/status/2137235127629676811): Unified MIT engine (`+44K` lines of C++/CUDA over Strata's foundation) with prebuilt Linux & Windows binaries, Native TP / EP / 2x2 Hybrid with zero NVLink, 1-flag `--cvec` abliteration, and 7 model families out of the box.
- [**NVIDIA sold millions of 3090s with half the tensor speed switched off**](https://x.com/superalesha/status/2113332444283691105) (`672K+ views`): One kernel module (`gpu-unlock`) lifted my BF16 tensor pipe from 64.4 to **99.1 TFLOPS** at 300 W with bit-exact outputs.
- [**Pure x86-64 Assembly & Bare-Metal UEFI AI OS (`llm.asm`)**](https://x.com/superalesha/status/2125563464424862044) (`9.7K+ GitHub stars`): From a 12 KB Qwen3-0.6B binary to a Ring-0 bare-metal AI OS running Qwen4-35B-A3B on a single RTX 3090 in pure x86-64 NASM & SM86 SASS.
- [**Open-sourced 148 tested MoE optimization hypotheses**](https://x.com/superalesha/status/2124128158072922512) (`61.2K+ views`): Empirical profiling across 8 model cases on 1-4x RTX 3090 + 512 GB 8-channel RAM.
- [**512K context in 0.8 GB of VRAM on DeepSeek V4.1-Flash 1017**](https://x.com/superalesha/status/2115845365446439273) (`40.1K+ views`): 500K prompt prefill at **1,804 tok/s**, 39.7 tok/s decode on 4x RTX 3090.
- [**Introducing Redcast: Free, Open-Source Raycast for macOS**](https://x.com/superalesha/status/2122986286239580609) (`67.4K+ views`): Native SwiftUI launcher with local models, voice, and real extensions.

---

## Live GitHub Telemetry

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=alesha-pro&amp;hide_border=true&amp;background=090d14&amp;stroke=1e293b&amp;ring=34d399&amp;fire=22d3ee&amp;currStreakLabel=34d399&amp;sideLabels=94a3b8&amp;dates=64748b&amp;currStreakNum=f8fafc&amp;sideNums=f8fafc">
    <img height="170" alt="GitHub streak" src="https://streak-stats.demolab.com?user=alesha-pro&amp;hide_border=true">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=alesha-pro&amp;theme=github_dark">
    <img height="170" alt="GitHub stats" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=alesha-pro">
  </picture>
</p>

<p align="center">
  <sub>Every number on this page comes from a real run. If it is not in a repo with raw traces, I did not ship it.</sub>
</p>
