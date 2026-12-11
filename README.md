# Roldychn

**Amplifying local & frontier agents on NVIDIA Blackwell — measured on shipping hardware, zero hype.**

Most AI agent setups break at one of two extremes: **stuffing 100k–1M tokens into context** (paying steep linear prefill/KV-cache taxes and locking out smaller local hardware) or **relying on lossy prose compaction** (silently erasing exact constraints, revision history, and exception clauses across sessions).

My projects form a modular, evidence-first stack exploring how a dedicated **calibrated memory plane (DGX Spark / CPU)**, **paired FP4 local inference evaluations**, **bounded local agents**, and **multi-node observability** work together to make agents *actually stronger* instead of misled by stale or noisy context.

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Agents: Claude Code · Codex · Antigravity · Local Qwen / Hermes    │
  └──────────────────────────┬───────────────────────┬──────────────────┘
                             │ MCP (stdio / SSH)     │ OpenAI-compatible
                             ▼                       ▼
  ┌────────────────────────────────────┐  ┌─────────────────────────────┐
  │  Memory & Anti-Compaction Plane    │  │  Local Inference & Eval     │
  │  elephas (CPU 0 GiB → Spark 4.2GiB)│  │  qwen-fp4-deployment-bench  │
  │  · Calibrated OOD abstention       │  │  · 309 paired FP4 cases     │
  │  · Verbatim quotes & revision chain│  │  · 7k–105k long-context     │
  │  · context_pack / checkpoint/resume│  │  · Vision & tok/s on        │
  │  · Original image bytes (NVFP4)    │  │    DGX Spark vs RTX PRO 6000│
  └────────────────────────────────────┘  └─────────────────────────────┘
                             ▲                       ▲
  ┌──────────────────────────┴───────────────────────┴──────────────────┐
  │  Observability & Bounded Local Agents in Action                     │
  │  · terminal-monitor — multi-node GPU, vLLM & agent telemetry TUI    │
  │  · nightjar         — bounded local-model home-network watchman     │
  │  · sparky-artificial-life — continuous embodied life on DGX Spark   │
  └─────────────────────────────────────────────────────────────────────┘
```

## Core Projects

| Layer | Repository | Focus & Measured Evidence |
| --- | --- | --- |
| **Memory & Anti-Compaction** | **[elephas](https://github.com/roldychn/elephas)** | Calibrated multimodal RAG over MCP (`0 GiB` CPU FTS5 → `~4.2 GiB` Nemotron NVFP4 + BF16 on DGX Spark). Rescues 3-cycle compaction drift (`13/20 → 20/20` on 104k history, `87×` fewer tokens than raw 104k context) with `12/12` clean OOD abstention and byte-identical image recall. |
| **Local Inference & Eval** | **[qwen-fp4-deployment-bench](https://github.com/roldychn/qwen-fp4-deployment-bench)** | Paired capability, 7k–105k long-context ledger, chart vision, and single-stream decode throughput benchmarks comparing local FP4 Qwen deployments on DGX Spark GB10 vs. RTX PRO 6000 Blackwell (`309` paired cases). |
| **Observability** | **[terminal-monitor](https://github.com/roldychn/terminal-monitor)** | Read-only Linux terminal dashboard for local AI infrastructure: workstation & remote GPU telemetry, vLLM serving metrics, and Codex/Hermes usage. |
| **Bounded Local Agent** | **[nightjar](https://github.com/roldychn/nightjar)** | Silent night watchman for home networks: BusyBox router observer + gated repair guard, bounded local-model agent, and owner escalation only when a human is the only actuator left. |
| **Embodied Experiment** | **[sparky-artificial-life](https://github.com/roldychn/sparky-artificial-life)** | Continuously running artificial-life experiment on NVIDIA DGX Spark. |

## Engineering Principles

- **Measured on real hardware, never relabeled**: every performance or accuracy claim ships with reproducible scripts, raw JSON readings, and explicit caveats.
- **Anti-misleading over recall-at-all-costs**: an agent that cleanly abstains when memory is absent beats one misled by noisy top-k chunks.
- **Scales down as well as up**: tools should help a 0-VRAM laptop or constrained small model just as cleanly as a 100k–1M-context frontier workflow on Blackwell.

## Upstream Contributions

- **[hermes-agent](https://github.com/roldychn/hermes-agent)** — image downscaling fidelity fix ([PR #161037](https://github.com/NousResearch/hermes-agent/pull/161037))
- **[asus-ryuo-iv-linux](https://github.com/roldychn/asus-ryuo-iv-linux)** — NVIDIA GPU temperature telemetry support ([PR #1](https://github.com/dragocz95/asus-ryuo-iv-linux/pull/1))
- **[mediatek-mt7927-dkms](https://github.com/roldychn/mediatek-mt7927-dkms)** — Linux WiFi 7 / Bluetooth DKMS packaging
