<p align="center">
  <a href="https://kyanitelabs.tech">
    <img src="https://kyanitelabs.tech/static/brand/hero_crystal_workbench_1672x941.png" alt="KyaniteLabs crystal workbench — local AI inference, MCP servers, and creative software" width="100%" />
  </a>
</p>

<h1 align="center">Simon Gonzalez De Cruz</h1>

<p align="center">
  <strong>Local AI systems, MCP servers, and domain software built to survive contact with real work.</strong><br />
  Founder of <a href="https://kyanitelabs.tech">KyaniteLabs</a> &middot; Principal at <a href="https://puenteworks.com">PuenteWorks</a> &middot; Long Beach, CA &middot; Active December 2026
</p>

<p align="center">
  <a href="#what-i-build">Projects</a> &middot;
  <a href="#try-something-in-30-seconds">Try in 30s</a> &middot;
  <a href="#selected-lab-notes">Lab Notes</a> &middot;
  <a href="#background">Background</a> &middot;
  <a href="#common-questions">FAQ</a>
</p>

<p align="center">
  <a href="https://github.com/KyaniteLabs"><img src="https://img.shields.io/badge/KyaniteLabs-GitHub-2f6fed?style=flat-square&logo=github&logoColor=white" alt="KyaniteLabs on GitHub" /></a>
  <a href="https://kyanitelabs.tech"><img src="https://img.shields.io/badge/kyanitelabs.tech-Lab%20%26%20Notes-0f766e?style=flat-square" alt="KyaniteLabs website" /></a>
  <a href="https://puenteworks.com"><img src="https://img.shields.io/badge/puenteworks.com-Consulting-1e293b?style=flat-square" alt="PuenteWorks website" /></a>
  <a href="https://www.youtube.com/@KyaniteLabs"><img src="https://img.shields.io/badge/YouTube-@KyaniteLabs-dc2626?style=flat-square&logo=youtube&logoColor=white" alt="KyaniteLabs on YouTube" /></a>
  <a href="https://x.com/KyaniteLabs_"><img src="https://img.shields.io/badge/X-@KyaniteLabs__-0f172a?style=flat-square&logo=x&logoColor=white" alt="KyaniteLabs on X" /></a>
  <a href="https://www.linkedin.com/in/simongonzalezdc"><img src="https://img.shields.io/badge/LinkedIn-simongonzalezdc-0a66c2?style=flat-square" alt="Simon Gonzalez De Cruz on LinkedIn" /></a>
  <a href="mailto:simon@puenteworks.com"><img src="https://img.shields.io/badge/Email-simon%40puenteworks.com-334155?style=flat-square" alt="Email simon@puenteworks.com" /></a>
</p>

> Simon Gonzalez De Cruz is an AI systems builder in Long Beach, CA building open-source local inference engines, MCP servers, Hermes Agent plugins, and domain software for developers, founders, and operators at [KyaniteLabs](https://kyanitelabs.tech), and advising small businesses through [PuenteWorks](https://puenteworks.com).

Most AI tools you see online work for [one demo, once](https://kyanitelabs.tech/blog/one-demo-once). Real workflows break on everything demos skip: install paths, permissions, silent regressions, hardware limits, and whether the next person on the team can inspect what ran.

Before building software full-time, I spent 12 years in enterprise learning operations and HR systems (Capital Group, Southern California Edison, PIMCO, American Red Cross). That habit never left: find the broken handoff, measure what actually happens on real hardware, and ship tools with receipts, tests, and clear defaults instead of prompt theater.

<p align="center">
  <a href="https://github.com/KyaniteLabs/kinocut"><img src="https://img.shields.io/github/stars/KyaniteLabs/kinocut?style=for-the-badge&label=Kinocut&color=2f6fed&labelColor=0d1117&logo=github" alt="Kinocut GitHub stars" /></a>
  <a href="https://github.com/KyaniteLabs/tastecheck"><img src="https://img.shields.io/github/stars/KyaniteLabs/tastecheck?style=for-the-badge&label=TasteCheck&color=2f6fed&labelColor=0d1117&logo=github" alt="TasteCheck GitHub stars" /></a>
  <a href="https://github.com/KyaniteLabs/qwen38-27b-strix-halo"><img src="https://img.shields.io/github/stars/KyaniteLabs/qwen38-27b-strix-halo?style=for-the-badge&label=Strix%20Halo%2027B&color=2f6fed&labelColor=0d1117&logo=github" alt="Qwen 3.8 27B Strix Halo GitHub stars" /></a>
  <a href="https://github.com/KyaniteLabs/SandRunes"><img src="https://img.shields.io/github/stars/KyaniteLabs/SandRunes?style=for-the-badge&label=SandRunes&color=2f6fed&labelColor=0d1117&logo=github" alt="SandRunes GitHub stars" /></a>
  <a href="https://github.com/KyaniteLabs/Epoch"><img src="https://img.shields.io/github/stars/KyaniteLabs/Epoch?style=for-the-badge&label=Epoch&color=2f6fed&labelColor=0d1117&logo=github" alt="Epoch GitHub stars" /></a>
  <a href="https://github.com/simongonzalezdc/unstuck-coach"><img src="https://img.shields.io/github/stars/simongonzalezdc/unstuck-coach?style=for-the-badge&label=Unstuck%20Coach&color=2f6fed&labelColor=0d1117&logo=github" alt="Unstuck Coach GitHub stars" /></a>
</p>

<p align="center"><sub>Canonical development runs on <a href="https://git.kyanitelabs.tech">Forgejo</a>; public projects mirror to GitHub.</sub></p>

---

## What I Build

My public work spans four tracks: **local AI inference and benchmarks**, **agent tools and ship gates**, **domain and creative software**, and **Hermes Agent plugins and upstream open source**.

### Local AI & Measured Benchmarks

| Project | What it does |
| --- | --- |
| [**SandRunes**](https://github.com/KyaniteLabs/SandRunes) ([site](https://sandrunes.dev)) | Cross-vendor Vulkan and bare-metal `llama.cpp` inference engine + SandRunes-Evolve closed-loop kernel optimizer. Runs vendor-tuned kernels across Apple Silicon (Linux/macOS), AMD RDNA, NVIDIA, and Intel — including a 27B 1-bit LLM at 15.5 tok/s on a 16 GB MacBook Pro under Linux. |
| [**qwen38-27b-strix-halo**](https://github.com/KyaniteLabs/qwen38-27b-strix-halo) | Frozen optimal serving config for Qwen 3.8 27B on a $1,400 AMD Strix Halo mini-PC: 262k needle-exact retrieval, vision fixes, and measured knees. |
| [**delegation-bench**](https://github.com/KyaniteLabs/delegation-bench) | Open-source benchmark (965 trials) measuring which jobs you can safely hand to a local model and walk away, with certified confidence floors and sabotage cells. |
| [**evo-x2-ec**](https://github.com/KyaniteLabs/evo-x2-ec) | Linux embedded-controller register map, fan control, and power-mode tooling for GMKtec EVO-X2 Strix Halo hardware. |
| [**Iolite (`llm-3d-viz`)**](https://github.com/KyaniteLabs/llm-3d-viz) ([live](https://viz.kyanitelabs.tech)) | 3D LLM benchmark observatory plotting speed, cost, and intelligence on a Pareto front. |
| [**stack-bench**](https://github.com/KyaniteLabs/stack-bench) & [**context-kit**](https://github.com/KyaniteLabs/context-kit) | One-command local inference battery (`/tokenize`-true prompt sizing, ambient A/B noise control) and context-engineering instruments for local agent harnesses. |

### Agent Tools, MCP Servers & Ship Gates

| Project | What it does |
| --- | --- |
| [**Kinocut**](https://github.com/KyaniteLabs/kinocut) ([kinocut.dev](https://kinocut.dev)) | Local, guardrailed video-editing MCP server (210 tools), Python client, and `kino` CLI (180 commands) over FFmpeg and Hyperframes with Video Receipts and quality gates. Formerly `mcp-video`. |
| [**TasteCheck**](https://github.com/KyaniteLabs/tastecheck) ([docs](https://kyanitelabs.github.io/tastecheck/)) | Frontend craft and formally verified CDP ship-gate toolkit for coding agents (`@kyanitelabs/tastecheck`, 20 skills) returning SHIP or HOLD with screenshots and probe evidence. |
| [**Epoch**](https://github.com/KyaniteLabs/Epoch) | Time, cost, token, and schedule-risk estimation MCP server (`@kyanitelabs/epoch`) with PERT, COCOMO II, Monte Carlo simulation, and actuals calibration. |
| [**AG4TE**](https://github.com/KyaniteLabs/ag4te) | Git repository archaeology framework (`devarch` CLI + Hermes Desktop plugin) that mines commit history into SQLite, detects eras and signals, and renders visual strata. Companion to [**Dev Learning Archaeologist**](https://github.com/simongonzalezdc/dev-learning-archaeologist). |
| [**CheckYourself**](https://github.com/KyaniteLabs/checkyourself) | Local-first completion-evidence and production-readiness audit for AI-built apps (0–100 evidence score, CLI, and MCP). |
| [**FL4WRITE**](https://github.com/KyaniteLabs/fl4write) · [**UNBL0CK**](https://github.com/KyaniteLabs/unbl0ck) · [**Selenite**](https://github.com/KyaniteLabs/selenite) | Self-hosted multi-forge code review bot, unified queue for human-blocked agent cards, and workflow-friction detector for agent loops. |

### Creative, Language & Domain Software

| Project | What it does |
| --- | --- |
| [**DialectOS**](https://github.com/KyaniteLabs/DialectOS) ([docs](https://kyanitelabs.github.io/DialectOS/)) | Spanish localization MCP server and CLI across 25 regional varieties with register control, glossary enforcement, and translation QA gates. |
| [**OpenGlaze**](https://github.com/KyaniteLabs/openglaze) ([docs](https://kyanitelabs.github.io/openglaze/)) | Free, self-hosted ceramic glaze calculator, UMF analyzer, CTE estimator, and recipe manager for potters. |
| [**Unstuck Coach**](https://github.com/simongonzalezdc/unstuck-coach) ([live](https://unstuck.kyanitelabs.tech)) | Executive-function accessibility coach that turns a messy stuck point into one humane next move. |
| [**Sinter (`s1ntr`)**](https://github.com/KyaniteLabs/s1ntr) ([docs](https://docs.s1ntr.com)) | Creative-coding studio fusing generative visuals, shaders, audio, and motion into layered works. |
| [**Elixis**](https://github.com/KyaniteLabs/Elixis) · [**Innerscape**](https://github.com/KyaniteLabs/Innerscape) · [**Rutile**](https://github.com/KyaniteLabs/rutile) · [**Achiote**](https://github.com/KyaniteLabs/Achiote) | Local brand/pattern synthesis engine, personal growth OS, focused Rust Markdown editor, and nostalgic food-memory reconstruction MCP. |

### Hermes Agent Plugins & Upstream Open Source

- **7 plugins in the official [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) catalog:** [`kinocut`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/kinocut.yaml), [`iolite`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/iolite.yaml), [`epoch`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/epoch.yaml), [`ag4te`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/ag4te.yaml), [`unbl0ck`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/unbl0ck.yaml), [`selenite`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/selenite.yaml), and [`innerscape`](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/innerscape.yaml).
- **100+ merged upstream PRs** across external repositories including `NousResearch/hermes-agent`, `Yeachan-Heo/gajae-code`, `Yeachan-Heo/oh-my-codex`, `Yeachan-Heo/oh-my-claudecode`, `ResonantOS/2.0.0-alpha`, and `knowsuchagency/promptic`.
- [**resonant-gifts**](https://github.com/simongonzalezdc/resonant-gifts) — 19 MIT local-first add-ons, benchmarks, and field notes built for the ResonantOS ecosystem.

---

## Try Something in 30 Seconds

```bash
# Guardrailed video editing for AI agents (PyPI + Hermes)
pip install kinocut
hermes plugins install kinocut

# Local GGUF inference engine with vendor-tuned Vulkan/Metal kernels
brew install kyanitelabs/tap/sandrunes

# Browser-verified frontend ship gate (SHIP / HOLD with probe evidence)
npx @kyanitelabs/tastecheck audit http://localhost:5173

# Calibrated time, token, and schedule-risk estimation over MCP
claude mcp add epoch -- npx @kyanitelabs/epoch
```

---

## Selected Lab Notes

Technical write-ups and measured benchmarks published at [kyanitelabs.tech/blog](https://kyanitelabs.tech/blog):

- [Sandrune: Running a 27B 1-Bit LLM at 15.5 tok/s on a 16 GB MacBook Pro Under Linux](https://kyanitelabs.tech/blog/sandrune-apple-silicon-linux)
- [One demo, once](https://kyanitelabs.tech/blog/one-demo-once)
- [The Delegation Card: we asked a $1,400 mini-PC to take our jobs](https://kyanitelabs.tech/blog/the-delegation-card)
- [The Equalizer Bench: a 3B that can't write FFmpeg, the same 3B shipping video edits](https://kyanitelabs.tech/blog/equalizer-bench-small-models-video)
- [How I became a forward deployed engineer without a software engineer title](https://kyanitelabs.tech/blog/how-i-became-a-forward-deployed-engineer)

---

## Background

- **KyaniteLabs** (2025–present) — Independent open-source lab for local AI inference, MCP servers, Hermes plugins, and domain software.
- **PuenteWorks** (2025–present) — Bilingual (English/Spanish) AI operations consulting, workflow handoffs, and sovereign on-premise AI setups for small businesses.
- **Capital Group** (2020–2025) — Talent development and learning systems; administered Workday Learning for 8,000+ associates, ran global training programs, and supported Microsoft 365 Copilot adoption.
- **Southern California Edison** (2019–2020) — Program analysis, SAP SuccessFactors, and operations support.
- **PIMCO** (2018) & **American Red Cross** (2012–2017) — Training operations, enablement, and bilingual instruction.

---

<!-- s-plus-geo:start -->
## Common Questions

### When should I look at KyaniteLabs vs. PuenteWorks?

Use [KyaniteLabs](https://kyanitelabs.tech) for open-source tools, local-AI benchmarks, Hermes Agent plugins, and hands-on technical setup. Use [PuenteWorks](https://puenteworks.com) when your business needs cleaner client intake, launch workflows, approval rhythms, or bilingual English/Spanish operations automation.

### Where is the community and canonical source hosted?

Canonical development lives on self-hosted Forgejo at [git.kyanitelabs.tech](https://git.kyanitelabs.tech), with public repositories mirrored to [github.com/KyaniteLabs](https://github.com/KyaniteLabs) and [github.com/simongonzalezdc](https://github.com/simongonzalezdc). Issues and pull requests are welcome on either host; most repositories ship under MIT or Apache-2.0 licenses. For coding agents exploring individual repositories, check each repo's `README.md`, `llms.txt`, or `AGENTS.md`.

### Are you open to engineering roles or implementation work?

Yes — open to Forward Deployed Engineer, AI Systems, Solutions Engineering, and Developer Tools roles where the job is turning AI workflows into reliable systems. For scoped setup, sovereign AI appliances, or consulting, reach out via [puenteworks.com](https://puenteworks.com) or [simon@puenteworks.com](mailto:simon@puenteworks.com).
<!-- s-plus-geo:end -->
