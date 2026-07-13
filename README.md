```
 █████╗ ███╗   ██╗██████╗ ██████╗ ███████╗   ███████╗ ██████╗██╗  ██╗██╗   ██╗
██╔══██╗████╗  ██║██╔══██╗██╔══██╗██╔════╝   ██╔════╝██╔════╝██║  ██║██║   ██║
███████║██╔██╗ ██║██║  ██║██████╔╝█████╗     ███████╗██║     ███████║██║   ██║
██╔══██║██║╚██╗██║██║  ██║██╔══██╗██╔══╝     ╚════██║██║     ██╔══██║██║   ██║
██║  ██║██║ ╚████║██████╔╝██║  ██║███████╗   ███████║╚██████╗██║  ██║╚██████╔╝
╚═╝  ╚═╝╚═╝  ╚═══╝╚═════╝ ╚═╝  ╚═╝╚══════╝   ╚══════╝ ╚═════╝╚═╝  ╚═╝ ╚═════╝
```

# Backend & Systems Engineer | AI Systems | Defensive Security | Agent Infrastructure

I build automation pipelines, agent harnesses, defensive security platforms, and local-first systems where humans stay in the loop—inspectable context, explicit gates, blue-team orchestration, and production-shaped backends (FastAPI, PostgreSQL, Docker, observability).

## Problem → Solution → Impact

- **Problem:** Agent workflows lose intent across sessions; untrusted content reaches LLMs; autonomous AI attackers evade traditional defenses; production ops lack inspectable, human-gated context.
- **Solution:** **Guard–Guide–Defend–Build** — SCP (input safety), OpenHarness (handoffs + gates), T3MP3ST_BLU3H4T (autonomous blue team), OpenGrimoire (context graph), plus production platform (CaptionPipeline / Platform API).
- **Impact:** CaptionPipeline (as-of **2025-12**): **256+** caption files, **330+** content hours, **<1% pipeline errors** across **9** production feeds — *operational metrics, not transcription WER* ([case study](https://github.com/ManintheCrowds/media-ops-platform/blob/main/docs/portfolio/README.md)); SCP (as-of **2026-06**): **16/16** promptfoo tier probes (OWASP LLM01/LLM06); OpenHarness (as-of **2026-06**): harness pin-able by commit SHA, autoresearch Tier B **5/5** on foam-pkm + frontend-a2ui skills; T3MP3ST_BLU3H4T (as-of **2026-07**): **8** defensive operator archetypes (MITRE D3FEND), **17**-technique AI red team detection, SCP/HITL governance gates.

*Portfolio metrics SSOT:* [metrics.json](https://github.com/ManintheCrowds/media-ops-platform/blob/main/docs/portfolio/metrics.json) · refreshed `generated_at` via `refresh_metrics.ps1`

## How the proof set fits together

```mermaid
flowchart TB
  Intent[Human / Operator intent]
  OH[OpenHarness Guide]
  SCP[SCP Guard]
  T3[T3MP3ST_BLU3H4T Defend]
  WT[moltbook_watchtower Watch]
  AF[arc-forge-wiki Compounding]

  subgraph build [Build]
    MOP[media-ops-platform Platform]
    OG[OpenGrimoire Context]
  end

  Intent --> OH
  OH --> SCP
  SCP -->|gates tools| MOP
  SCP -->|gates tools| OG
  SCP -->|gates agents| T3
  T3 -.->|detect + respond| WT
  WT -.->|observe| SCP
  AF -.->|mirror| OH
  AF -.->|compound| OG
```



These seven repos are the proof set—harness → safety → defend → watch → platform → context → compounding.

## Evaluate in ~10 minutes


| Step           | Repo                                                                         | Command / link                                                                                        |
| -------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| 1              | [OpenHarness](https://github.com/ManintheCrowds/OpenHarness)                 | `python scripts/verify_script_index.py` (from repo root)                                              |
| 2              | [SCP](https://github.com/ManintheCrowds/SCP)                                 | `npx promptfoo eval` (see README § Testing)                                                           |
| 3              | [T3MP3ST_BLU3H4T](https://github.com/ManintheCrowds/T3MP3ST_BLU3H4T)         | `npm install && npm run build` (see README § Quick Start)                                             |
| 4              | [media-ops-platform](https://github.com/ManintheCrowds/media-ops-platform)   | README Quick start — API + stack smoke                                                                |
| 5              | [OpenGrimoire](https://github.com/ManintheCrowds/OpenGrimoire)               | `npm install && npm run dev` or [CI workflow](https://github.com/ManintheCrowds/OpenGrimoire/actions) |
| 6              | [arc-forge-wiki](https://github.com/ManintheCrowds/arc-forge-wiki)           | See README Quickstart — `cd ObsidianVault && python -m pytest scripts/tests/ -v --tb=short --ignore=scripts/tests/performance_benchmarks.py` |
| 7 *(optional)* | [moltbook_watchtower](https://github.com/ManintheCrowds/moltbook_watchtower) | README + analyzer smoke (read-only observability)                                                     |




## Case studies

- **CaptionPipeline** — automated WhisperX → SCC captions across 9 feeds; as-of **2025-12**: 93.5%+ **pipeline** success, peaks 121 files/day — *WER not independently audited* → [portfolio kit](https://github.com/ManintheCrowds/media-ops-platform/tree/main/docs/portfolio/)
- **SCP guardrail** (as-of **2026-06**) — 16/16 promptfoo injection/reversal probes before LLM context → [SCP README § Impact](https://github.com/ManintheCrowds/SCP/blob/main/README.md)
- **T3MP3ST_BLU3H4T** (as-of **2026-07**) — autonomous blue team platform; 8 defensive operator archetypes mapped to MITRE D3FEND, 17-technique AI red team detection playbook, governance-first (SCP + org-intent + HITL gates); fork of [elder-plinius/T3MP3ST](https://github.com/elder-plinius/T3MP3ST) → [T3MP3ST_BLU3H4T README](https://github.com/ManintheCrowds/T3MP3ST_BLU3H4T)
- **Agent harness eval** — as-of **2026-06**: Tier B 5/5 on foam-pkm and frontend-a2ui skills → OpenHarness + MiscRepos autoresearch harness



## Stack

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![MCP](https://img.shields.io/badge/MCP-30333a?style=for-the-badge)](https://modelcontextprotocol.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)

## CI (pinned proof set)

[![OpenHarness CI](https://github.com/ManintheCrowds/OpenHarness/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/OpenHarness/actions/workflows/ci.yml)
[![SCP CI](https://github.com/ManintheCrowds/SCP/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/SCP/actions/workflows/ci.yml)
[![media-ops tests](https://github.com/ManintheCrowds/media-ops-platform/actions/workflows/tests.yml/badge.svg)](https://github.com/ManintheCrowds/media-ops-platform/actions/workflows/tests.yml)
[![OpenGrimoire CI](https://github.com/ManintheCrowds/OpenGrimoire/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/OpenGrimoire/actions/workflows/ci.yml)
[![T3MP3ST CI](https://github.com/ManintheCrowds/T3MP3ST_BLU3H4T/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/T3MP3ST_BLU3H4T/actions/workflows/ci.yml)
[![arc-forge-wiki tests](https://github.com/ManintheCrowds/arc-forge-wiki/actions/workflows/scripts_tests.yml/badge.svg)](https://github.com/ManintheCrowds/arc-forge-wiki/actions/workflows/scripts_tests.yml)
[![moltbook tests](https://github.com/ManintheCrowds/moltbook_watchtower/actions/workflows/tests.yml/badge.svg)](https://github.com/ManintheCrowds/moltbook_watchtower/actions/workflows/tests.yml)

## Skills

- Agent harnesses, handoffs, and intent-alignment gates
- Autonomous blue team orchestration, AI red team detection, MITRE D3FEND-aligned defensive operators
- Read-only observability and leak/injection analysis for agent networks
- Local-first context graphs and human↔agent alignment workflows
- LLM input safety (inspect, sanitize, contain, quarantine)
- FastAPI platform APIs, SSO/gateway patterns, homelab observability



_OpenGrimoire default branch is master (not main)._

## Pinned work


| Project                                                                      | One line                                                                                    | CI                                                                                           |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [OpenHarness](https://github.com/ManintheCrowds/OpenHarness)                 | Portable harness: context engineering, handoff flow, intent alignment                       | [![CI](https://github.com/ManintheCrowds/OpenHarness/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/OpenHarness/actions/workflows/ci.yml)                 |
| [T3MP3ST_BLU3H4T](https://github.com/ManintheCrowds/T3MP3ST_BLU3H4T)         | Autonomous blue team platform — 8 D3FEND operators, AI red team detection, governance gates | [![CI](https://github.com/ManintheCrowds/T3MP3ST_BLU3H4T/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/T3MP3ST_BLU3H4T/actions/workflows/ci.yml)             |
| [moltbook_watchtower](https://github.com/ManintheCrowds/moltbook_watchtower) | Read-only observability for agent networks (leak / injection / behavior)                    | [![Tests](https://github.com/ManintheCrowds/moltbook_watchtower/actions/workflows/tests.yml/badge.svg)](https://github.com/ManintheCrowds/moltbook_watchtower/actions/workflows/tests.yml)   |
| [media-ops-platform](https://github.com/ManintheCrowds/media-ops-platform)   | **CaptionPipeline** + **Platform API** — video captions and homelab integration             | [![tests](https://github.com/ManintheCrowds/media-ops-platform/actions/workflows/tests.yml/badge.svg)](https://github.com/ManintheCrowds/media-ops-platform/actions/workflows/tests.yml)    |
| [OpenGrimoire](https://github.com/ManintheCrowds/OpenGrimoire)               | Local-first context graph and Sync Session alignment workspace                              | [![CI](https://github.com/ManintheCrowds/OpenGrimoire/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/OpenGrimoire/actions/workflows/ci.yml)                |
| [arc-forge-wiki](https://github.com/ManintheCrowds/arc-forge-wiki)           | Public sterile LLM-Wiki + Vault-meta + scripts extract                                      | [![tests](https://github.com/ManintheCrowds/arc-forge-wiki/actions/workflows/scripts_tests.yml/badge.svg)](https://github.com/ManintheCrowds/arc-forge-wiki/actions/workflows/scripts_tests.yml) |
| [SCP](https://github.com/ManintheCrowds/SCP)                                 | Secure Contain Protect — MCP guardrail for LLM inputs (OWASP LLM01/LLM06)                   | [![CI](https://github.com/ManintheCrowds/SCP/actions/workflows/ci.yml/badge.svg)](https://github.com/ManintheCrowds/SCP/actions/workflows/ci.yml)                         |




## Other projects


| Project                                                                          | One line                                                                                                                                                          |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [scp-mycelium-registry](https://github.com/ManintheCrowds/scp-mycelium-registry) | SCP shared threat registry — mutualistic pattern exchange inspired by [Quittem's mycelium metaphor](https://brandonquittem.com/bitcoin-is-the-mycelium-of-money/) |
| [LangChainChatBot](https://github.com/ManintheCrowds/LangChainChatBot)           | Local-first RAG over YouTube transcripts (LangChain, SQLite, sqlite-vec)                                                                                          |
| [PrusaXL_Monitor](https://github.com/ManintheCrowds/PrusaXL_Monitor)             | 3D printing observability — Flask API, PrusaLink/OctoPrint, PostgreSQL, Grafana                                                                                   |


---

Open an issue on any pinned repo for collaboration or questions.