# Backend & Systems Engineer | AI Systems | Defensive Security | Agent Infrastructure

I build tools that help humans stay in control of AI systems: clear handoffs, input safety, defensive monitoring, and production backends you can inspect.

**What → who → why**

| What I ship | Who it is for | Why it exists |
|-------------|---------------|---------------|
| Agent harnesses & context graphs | Operators running multi-session AI work | Intent gets lost across chats; humans need gates and memory |
| Content safety + shared threat patterns | Anyone putting untrusted text near an LLM | Prompt injection is real; local nodes need shared signatures without sharing raw prompts |
| Blue-team / observability platforms | Defenders watching agent networks | Autonomous attackers need autonomous (human-gated) defense |
| Caption + homelab platform APIs | Production media / ops | Real pipelines need SSO, gateway, and metrics—not demos |

## Projects (plain language)

### Stay in control of agents

| Project | One line |
|---------|----------|
| [OpenHarness](https://github.com/ManintheCrowds/OpenHarness) | Portable harness: handoffs, context, and intent alignment |
| [OpenGrimoire](https://github.com/ManintheCrowds/OpenGrimoire) | Local-first context graph and Sync Session workspace |
| [arc-forge-wiki](https://github.com/ManintheCrowds/arc-forge-wiki) | Public sterile LLM-Wiki + vault scripts extract |

### Keep untrusted content out of the model

| Project | One line |
|---------|----------|
| [SCP](https://github.com/ManintheCrowds/SCP) | Inspect, sanitize, contain, quarantine LLM inputs (OWASP LLM01/LLM06) |
| [scp-mycelium-registry](https://github.com/ManintheCrowds/scp-mycelium-registry) | Shared anonymized threat-pattern snapshots for SCP nodes (data only) |

### Defend and watch

| Project | One line |
|---------|----------|
| [T3MP3ST_BLU3H4T](https://github.com/ManintheCrowds/T3MP3ST_BLU3H4T) | Autonomous blue team — D3FEND operators, AI red-team detection, governance gates |
| [moltbook_watchtower](https://github.com/ManintheCrowds/moltbook_watchtower) | Read-only observability for agent networks (leak / injection / behavior) |

### Ship production backends

| Project | One line |
|---------|----------|
| [media-ops-platform](https://github.com/ManintheCrowds/media-ops-platform) | CaptionPipeline + Platform API — captions, SSO, gateway, observability |

### Experiments (EEG / visual I/O)

| Project | One line |
|---------|----------|
| [ENTHEA](https://github.com/ManintheCrowds/ENTHEA) | Fork of Pliny’s visualizer — our focus is Muse EEG as I/O (features-only seam; live hardware still commissioning) |
| [eeg-connection-hub](https://github.com/ManintheCrowds/eeg-connection-hub) | LAN-first multi-stream EEG feature broker — LSL in, derived features out, multi-app WebSocket fan-out (synthetic-tested beta) |

## How they connect

```mermaid
flowchart TB
  Intent[Human intent]
  OH[OpenHarness]
  SCP[SCP]
  Reg[mycelium registry]
  T3[T3MP3ST]
  WT[watchtower]
  MOP[media-ops]
  OG[OpenGrimoire]

  Intent --> OH
  OH --> SCP
  Reg -.->|signed snapshots| SCP
  SCP -->|gates tools| MOP
  SCP -->|gates tools| OG
  SCP -->|gates agents| T3
  T3 -.-> WT
  WT -.-> SCP
```

## Evidence (as-of dates)

- **CaptionPipeline** (2025-12): 256+ caption files, 330+ content hours, &lt;1% pipeline errors across 9 feeds — *operational metrics, not WER* → [portfolio kit](https://github.com/ManintheCrowds/media-ops-platform/blob/main/docs/portfolio/README.md)
- **SCP** (2026-06): 16/16 promptfoo tier probes (OWASP LLM01/LLM06)
- **OpenHarness** (2026-06): pin-able by commit SHA; autoresearch Tier B 5/5 on foam-pkm + frontend-a2ui
- **T3MP3ST_BLU3H4T** (2026-07): 8 D3FEND operator archetypes; 17-technique AI red-team detection playbook

*Metrics SSOT:* [metrics.json](https://github.com/ManintheCrowds/media-ops-platform/blob/main/docs/portfolio/metrics.json)

## Evaluate in ~10 minutes

| Step | Repo | Try |
|------|------|-----|
| 1 | [OpenHarness](https://github.com/ManintheCrowds/OpenHarness) | `python scripts/verify_script_index.py` |
| 2 | [SCP](https://github.com/ManintheCrowds/SCP) | `npx promptfoo eval` (README § Testing) |
| 3 | [scp-mycelium-registry](https://github.com/ManintheCrowds/scp-mycelium-registry) | Fetch [latest.json](https://raw.githubusercontent.com/ManintheCrowds/scp-mycelium-registry/main/latest.json) |
| 4 | [media-ops-platform](https://github.com/ManintheCrowds/media-ops-platform) | README Quick start |
| 5 | [OpenGrimoire](https://github.com/ManintheCrowds/OpenGrimoire) | `npm install && npm run dev` (default branch: **master**) |

## GitHub pins (UI)

**Live pins (6):** OpenHarness · moltbook_watchtower · media-ops-platform · OpenGrimoire · SCP · [scp-mycelium-registry](https://github.com/ManintheCrowds/scp-mycelium-registry)

Pin action closed: [docs/PIN_ACTION.md](docs/PIN_ACTION.md).

| Project | One line | CI |
|---------|----------|----|
| [OpenHarness](https://github.com/ManintheCrowds/OpenHarness) | Portable harness: handoffs, context, intent alignment | [![CI](https://github.com/ManintheCrowds/OpenHarness/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/OpenHarness/actions/workflows/ci.yml) |
| [SCP](https://github.com/ManintheCrowds/SCP) | MCP guardrail for LLM inputs | [![CI](https://github.com/ManintheCrowds/SCP/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/SCP/actions/workflows/ci.yml) |
| [scp-mycelium-registry](https://github.com/ManintheCrowds/scp-mycelium-registry) | Shared anonymized threat-pattern snapshots (data) | data + validators |
| [moltbook_watchtower](https://github.com/ManintheCrowds/moltbook_watchtower) | Read-only agent-network observability | [![Tests](https://github.com/ManintheCrowds/moltbook_watchtower/actions/workflows/tests.yml/badge.svg)](https://github.com/ManintheCrowds/moltbook_watchtower/actions/workflows/tests.yml) |
| [media-ops-platform](https://github.com/ManintheCrowds/media-ops-platform) | CaptionPipeline + Platform API | [![tests](https://github.com/ManintheCrowds/media-ops-platform/actions/workflows/tests.yml/badge.svg)](https://github.com/ManintheCrowds/media-ops-platform/actions/workflows/tests.yml) |
| [OpenGrimoire](https://github.com/ManintheCrowds/OpenGrimoire) | Local-first context graph / Sync Session | [![CI](https://github.com/ManintheCrowds/OpenGrimoire/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/OpenGrimoire/actions/workflows/ci.yml) |

Also in the proof narrative (not all pinned in the UI): [T3MP3ST_BLU3H4T](https://github.com/ManintheCrowds/T3MP3ST_BLU3H4T), [arc-forge-wiki](https://github.com/ManintheCrowds/arc-forge-wiki).

## Other projects

| Project | One line |
|---------|----------|
| [LangChainChatBot](https://github.com/ManintheCrowds/LangChainChatBot) | Local-first RAG over YouTube transcripts |
| [PrusaXL_Monitor](https://github.com/ManintheCrowds/PrusaXL_Monitor) | 3D printing observability (Flask, PrusaLink, Grafana) |
| [ENTHEA](https://github.com/ManintheCrowds/ENTHEA) | Fork of [elder-plinius/ENTHEA](https://github.com/elder-plinius/ENTHEA) — EEG headset as I/O experiment |
| [eeg-connection-hub](https://github.com/ManintheCrowds/eeg-connection-hub) | LAN-first multi-stream EEG feature broker — LSL in, derived features out, multi-app WebSocket fan-out |

## Stack

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![MCP](https://img.shields.io/badge/MCP-30333a?style=for-the-badge)](https://modelcontextprotocol.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)

---

Open an issue on any repo for collaboration. Audit evidence: [PUBLIC_REPO_AUDIT_RESULTS §8](https://github.com/ManintheCrowds/media-ops-platform/blob/main/docs/portfolio/PUBLIC_REPO_AUDIT_RESULTS.md) (2026-07-18).
