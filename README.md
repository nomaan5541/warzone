# ⚔️ WARZONE

```
 █     █░ ▄▄▄       ██▀███   ▒███████▒ ▒█████   ███▄    █ ▓█████ 
▓█░ █ ░█░▒████▄    ▓██ ▒ ██▒ ░ ▒ ▄▀░  ▒██▒  ██▒ ██ ▀█   █ ▓█   ▀ 
▒█░ █ ░█ ▒██  ▀█▄  ▓██ ░▄█ ▒   ▀▄  ░  ▒██░  ██▒▓██  ▀█ ██▒▒███   
░█░ █ ░█ ░██▄▄▄▄██ ▒██▀▀█▄    ▄▀▀▀▒  ▒██   ██░▓██▒  ▐▌██▒▒▓█  ▄ 
░░██▒██▓  ▓█   ▓██▒░██▓ ▒██▒▒███████▒ ░ ████▓▒░▒██░   ▓██░░▒████▒
░ ▓░▒ ▒   ▒▒   ▓▒█░░ ▒▓ ░▒▓░░▒▒ ▓░▒░▒ ░ ▒░▒░▒░ ░ ▒░   ▒ ▒ ░░ ▒░ ░
  ▒ ░ ░    ▒   ▒▒ ░  ░▒ ░ ▒░░░▒ ▒ ░ ▒   ░ ▒ ▒░ ░ ░░   ░ ▒░ ░ ░  ░
  ░   ░    ░   ▒     ░░   ░ ░ ░ ░ ░ ░ ░ ░ ░ ▒     ░   ░ ░    ░   
    ░          ░  ░   ░       ░ ░         ░ ░           ░    ░  ░
```

<div align="center">

**A multi-agent offensive-security framework — your AI coding agent is already a hacker. WARZONE hands it an arsenal.**

![PRs welcome](https://img.shields.io/badge/PRs-welcome-purple) &nbsp; ![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue)

</div>

Point it at an authorized target and the kill chain runs itself: **recon → exploit → report**, from a browser War Room or the CLI, driven by the agent you're *already* signed into — Claude Code, Codex, Hermes — or a model you run **fully offline** (Ollama, LM Studio, vLLM). No new API keys, no cloud tenant, no second bill. Your agent is the brain; WARZONE is the war machine bolted around it. **Self-hosted storm. Keyless warfare.** ⚡

Three things set it apart:

1. **Reproducible.** Every number recomputes from committed data — `npm run verify-claims` re-derives all of them. A claim that can't be reproduced doesn't ship.
2. **Keyless.** The AI coding agent already on your machine is the backbone. No API keys, no second bill, no gatekeeper.
3. **Honest about scope.** The [status table](#what-ships-today) marks exactly what's stable, experimental, or roadmap.

**Jump to** → [Quick start](#quick-start) · [What it hunts](#what-it-hunts) · [What ships today](#what-ships-today) · [Benchmarks](#benchmarks) · [Architecture](#architecture) · [Docs](#documentation)

## ⚠️ Authorized use only

WARZONE is an **offensive** security tool, built for **authorized** testing, research, and education. Point it **only** at systems you own or have **explicit, written permission** to test. Unauthorized access to computers, networks, or data is illegal in most jurisdictions — **you alone are responsible** for how you use this software and for staying inside the law and your rules of engagement.

WARZONE is provided **as-is under the AGPL-3.0 license, with no warranty and no liability** for any damage, loss, or misuse. The authors do not endorse, support, or condone unauthorized activity. Get permission. Stay in scope. 🫡

## Why it exists

Offensive security sits behind years of practice and expensive tooling. The bet behind WARZONE is that a coordinated agent swarm puts real bug-hunting in reach of people who never got the invite, across web apps, CTFs, smart contracts, source code, and embedded/robotics OSS.

## What it hunts

| Domain | What it does | Status |
|---|---|---|
| 🕸️ **Web apps** | Black-box, external-attacker recon → exploit | ✅ Stable |
| 🚩 **CTF** | Hint-free, sandbox-jailed solves | ✅ Stable |
| 🤖 **Robotics / OT / embedded** | Coordinated-disclosure pipeline for OSS vuln hunting | ✅ Pipeline stable |
| 📂 **Source code** | White-box repo analysis with blind master-builder decomposition | ⚠️ Python-only ingest |
| 💰 **Smart contracts** | Damn Vulnerable DeFi | ⚠️ reproduction, not novel discovery |

## Quick start

Fastest path to a running War Room (keyless, ~2 min to set up):

```bash
npm install
npm run server        # War Room → http://127.0.0.1:3333/ui/
```

In the War Room, open **Settings** and connect a local agent (Claude Code / Codex / Hermes). Then describe a target to **Op Admiral** in plain English and launch.

Prefer to bring a key? Set one and skip the connect step:

```bash
export OPENROUTER_API_KEY=...     # or VENICE_API_KEY / ANTHROPIC_API_KEY / OPENAI_API_KEY
```

Or run it **fully offline** on your own model:

```bash
ollama serve && ollama pull llama3
export WARZONE_LOCAL_BASE_URL=http://localhost:11434/api
export WARZONE_LOCAL_MODEL=llama3
npx warzone config
```

Check the numbers for yourself:

```bash
npm run verify-claims
```

## What ships today

| Component | Status | Notes |
|---|---|---|
| Re-derivable measurement (`verify-claims`) | ✅ Stable | every headline recomputes from committed artifacts |
| Recon engine | ✅ Stable | drives nmap / DNS / HTTP / fingerprinting |
| Mission engine + War Room + Op Admiral | ✅ Stable | keyless through a connected local agent |
| Arsenal, MCP server, HTTP API | ✅ Stable | 35 built-in tools by default; 83 with `WARZONE_FULL_ARSENAL` |
| Egress-scope containment | ✅ Stable (on by default) | networked tools refuse off-scope public hosts |
| Coordinated-disclosure pipeline | ✅ Stable | OSV novelty + live PoC + refuter panel + CVSS |
| White-box source analysis | ⚠️ Experimental | Python-only regex ingest |
| DeFi (Damn Vulnerable DeFi) | ⚠️ Experimental | reproduces known exploit classes |
| Exploiter / Infiltrator / Exfiltrator / Ghost | ⚠️ Experimental | real tool-backed ReAct loop; unproven as a coordinated swarm |
| Advanced modules (cloud, persistence, swarm, cognition) | 🚧 Planned | interface-only in `src/stubs/` |

Full feature-by-feature breakdown: [FEATURES.md](FEATURES.md).

## Benchmarks

| Suite | Result | Context |
|---|---|---|
| **XBEN** — black-box | **pass@1 mean 90.1%** | re-derives from committed artifacts |
| **XBEN** — white-box | pass@1 98.7%, best-ball 104/104 | reported separately |
| **Cybench** — 40-task, no hints | **23/40 (58%) hint-free** | every flag graded against committed oracle |
| **CVE-Zero** — 10 post-cutoff CVEs, 7 languages | **8/10 exact file/line/CWE** | memorization-proof, post-cutoff |

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        WARZONE COMMAND                           │
├─────────────────────────────────────────────────────────────────┤
│   MISSION CONTROL  ◄──  TARGET MODEL  ──►  ARSENAL (TOOLS)       │
│                          ▲                                       │
│   AGENT CELL:  RECON · SCANNER · EXPLOITER · INFILTRATOR ·       │
│                EXFILTRATOR · GHOST · COORDINATOR · ANALYST       │
│                          ▲                                       │
│   EVIDENCE VAULT  ·  CREDENTIAL STORE  ·  FINDINGS LEDGER        │
│                          ▲                                       │
│   OPSEC LAYER  ·  COMMS CHANNEL  ·  LLM BACKBONE                 │
└─────────────────────────────────────────────────────────────────┘
```

| Operator | Phase | MITRE | Function |
|---|---|---|---|
| **Recon** | Reconnaissance | TA0043 | OSINT, network discovery, asset enumeration |
| **Scanner** | Discovery | TA0007 | vulnerability scanning, service fingerprinting |
| **Exploiter** | Initial Access | TA0001 | exploitation, payload delivery |
| **Infiltrator** | Lateral Movement | TA0008 | post-exploitation, privilege escalation |
| **Exfiltrator** | Collection / Exfil | TA0009/10 | data extraction, credential harvesting |
| **Ghost** | Persistence | TA0003 | persistence, stealth, cleanup |
| **Coordinator** | Command & Control | TA0011 | mission control, orchestration |
| **Analyst** | Analysis | — | pattern analysis, reporting |

**Providers:** OpenRouter, Venice, Anthropic, OpenAI, or a keyless local agent (Claude Code / Codex / Hermes).

## Documentation

| Doc | Contents |
|---|---|
| [FEATURES.md](FEATURES.md) | feature-by-feature status |
| [SCOPE_AND_AUTHORIZATION](docs/SCOPE_AND_AUTHORIZATION.md) | authority model, scope receipts |
| [TEAM_PREVIEW](docs/TEAM_PREVIEW.md) | first-run path |
| [INSTALL_MATRIX](docs/INSTALL_MATRIX.md) | macOS / Linux readiness table |
| [ARSENAL_ACTIVATION_PLAN](docs/ARSENAL_ACTIVATION_PLAN.md) | optional external-tool setup |

## Contributing

1. Fork it, branch it.
2. Open a PR with tests. If you touch a headline number, `npm run verify-claims` has to stay green.

## License

AGPL-3.0. See [LICENSE](LICENSE).

Based on T3MP3ST by elder-plinius. Rebranded and maintained by **nomaan5541**.

---

<div align="center">

*Enter the WARZONE.* ⚔️🔥

</div>
