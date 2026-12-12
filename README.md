# Roldychn

I build and test tools for running AI agents locally. My recurring question is simple. When a long conversation gets compressed, can the agent still tell which decisions I corrected?

## Try [Elephas](https://github.com/roldychn/elephas)

Change a backup schedule, give the agent a stale summary, and inspect the original quote that restores the right time. Runs on CPU in a temporary SQLite notebook. No API key required.

```sh
uvx elephas-mcp rescue
```

[Try nine handoffs](https://roldychn.github.io/elephas/) · [How a 256-token budget turned into 3,319](https://roldychn.github.io/elephas/story/) · [中文实测](https://roldychn.github.io/elephas/zh/)

[Inspect all 20 answers from a local Qwen run](https://github.com/roldychn/elephas/blob/main/docs/benchmarks/recovery.md) · [Contribute a failure case](https://github.com/roldychn/elephas/issues/new?template=memory-case.yml)

## Core Projects

| Layer | Repository | Focus & Measured Evidence |
| --- | --- | --- |
| **Memory** | **[elephas](https://github.com/roldychn/elephas)** | Keep exact corrections and source quotes across sessions. Local SQLite over MCP, with an optional Dual-NVFP4 backend measured at 2.62 GiB on DGX Spark. |
| **Local Inference & Eval** | **[qwen-fp4-deployment-bench](https://github.com/roldychn/qwen-fp4-deployment-bench)** | Paired capability, 7k–105k long-context ledger, chart vision, and single-stream decode throughput benchmarks comparing local FP4 Qwen deployments on DGX Spark GB10 vs. RTX PRO 6000 Blackwell (`309` paired cases). |
| **Observability** | **[terminal-monitor](https://github.com/roldychn/terminal-monitor)** | Read-only Linux terminal dashboard for local AI infrastructure: workstation & remote GPU telemetry, vLLM serving metrics, and Codex/Hermes usage. |
| **Bounded Local Agent** | **[nightjar](https://github.com/roldychn/nightjar)** | Silent night watchman for home networks: BusyBox router observer + gated repair guard, bounded local-model agent, and owner escalation only when a human is the only actuator left. |
| **Embodied Experiment** | **[sparky-artificial-life](https://github.com/roldychn/sparky-artificial-life)** | Continuously running artificial-life experiment on NVIDIA DGX Spark. |

## Upstream Contributions

- **[hermes-agent](https://github.com/roldychn/hermes-agent)** — image downscaling fidelity fix ([PR #161037](https://github.com/NousResearch/hermes-agent/pull/161037))
- **[asus-ryuo-iv-linux](https://github.com/roldychn/asus-ryuo-iv-linux)** — NVIDIA GPU temperature telemetry support ([PR #1](https://github.com/dragocz95/asus-ryuo-iv-linux/pull/1))
- **[mediatek-mt7927-dkms](https://github.com/roldychn/mediatek-mt7927-dkms)** — Linux WiFi 7 / Bluetooth DKMS packaging
