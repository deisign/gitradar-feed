---
title: Creative Radar Shortlist 2026-12-16
date: 2026-12-16
status: shortlist
tags:
  - radar
  - creative-radar
  - shortlist
---

# Creative Radar Shortlist — 2026-12-16

Source: [[../scored/2026-12-16|Scored 2026-12-16]]

## Навигация

- [Agent Memory / Context](#agent-memory-context) — 1
- [Agent Security / Governance](#agent-security-governance) — 7
- [Automation / Event Workflows](#automation-event-workflows) — 12
- [Design Systems / Visual QA](#design-systems-visual-qa) — 1
- [Infographics / Visual Storytelling](#infographics-visual-storytelling) — 3
- [Lancelot / Agent Infrastructure](#lancelot-agent-infrastructure) — 9
- [Search / Retrieval Engineering](#search-retrieval-engineering) — 1
- [Speech / TTS & Voice](#speech-tts-&-voice) — 3
- [System Architecture / Engineering Patterns](#system-architecture-engineering-patterns) — 1
- [Video Production / Editing](#video-production-editing) — 2
- [Web Data / Crawling & Extraction](#web-data-crawling-&-extraction) — 1

## Agent Memory / Context

### recallium-ai/recallium

- Verdict: **WATCH**
- Score: 18
- Stars: 59
- Raw: #857
- URL: https://github.com/recallium-ai/recallium
- Description: Persistent memory for coding agents and your team: an MCP memory server for Claude Code, Codex, Cursor, Copilot and 60+ MCP clients. The decisions, fixes and rules your agents work out, with their files and commits, shared with the teammates you choose. Recallium Cloud at recallium.ai; self-hosted community edition.
- Why: compound agent memory/context fit, memory server, persistent memory, stars>=20


## Agent Security / Governance

### pymc-labs/daimon

- Verdict: **KEEP**
- Score: 36
- Stars: 27
- Raw: #544
- URL: https://github.com/pymc-labs/daimon
- Description: Daimon governs enterprise agent workflows with tool permissions, independent approvals and verifiable run records.
- Why: agent control-plane security fit, agent security/governance fit, stars>=20, strong agent-security signal

### chuckyatsuk/acidtest

- Verdict: **WATCH**
- Score: 25
- Stars: 8
- Raw: #524
- URL: https://github.com/chuckyatsuk/acidtest
- Description: Security scanner for AI agent skills and MCP servers — static analysis, taint tracking, prompt-injection detection
- Why: agent control-plane security fit, agent security/governance fit, strong agent-security signal

### AgentAvow/AgentAvow

- Verdict: **WATCH**
- Score: 25
- Stars: 7
- Raw: #523
- URL: https://github.com/AgentAvow/AgentAvow
- Description: MCP server security scanner. AgentAvow checks MCP servers, packages and skills before your AI agent connects to them. You get a clear answer (Safe to connect, Review before you connect or Do not connect), the reason, and two scores: trust and adoption.
- Why: agent control-plane security fit, agent security/governance fit, strong agent-security signal

### omnirexflora-labs/omnicoreagent

- Verdict: **WATCH**
- Score: 24
- Stars: 254
- Raw: #552
- URL: https://github.com/omnirexflora-labs/omnicoreagent
- Description: The Python runtime for unattended, governed agents—policy-checked before every action, idempotency-safe across crashes, and trace-backed for continuous learning
- Why: agent control-plane security fit, agent security/governance fit, stars>=100, strong agent-security signal

### daijro/camoucat

- Verdict: **WATCH**
- Score: 22
- Stars: 14696
- Raw: #1784
- URL: https://github.com/daijro/camoucat
- Description: 🐱 Anti-detect browser based on Mozilla's Firefox
- Why: agent security/governance fit, stars>=1000, strong agent-security signal

### shirudo-dev/shirudo

- Verdict: **WATCH**
- Score: 22
- Stars: 2884
- Raw: #1805
- URL: https://github.com/shirudo-dev/shirudo
- Description: eBPF-based security platform
- Why: agent security/governance fit, stars>=1000, strong agent-security signal

### CluvexStudio/ZedSecure

- Verdict: **WATCH**
- Score: 22
- Stars: 1202
- Raw: #1814
- URL: https://github.com/CluvexStudio/ZedSecure
- Description: Multi-core VPN client for Android and desktop: Xray, sing-box, Psiphon, Tor, DNS tunnels, WireGuard/AmneziaWG, OpenConnect, IKEv2
- Why: agent security/governance fit, stars>=1000, strong agent-security signal


## Automation / Event Workflows

### stackin-io/n8n-nodes-stackin

- Verdict: **KEEP**
- Score: 36
- Stars: 0
- Raw: #682
- URL: https://github.com/stackin-io/n8n-nodes-stackin
- Description: n8n node for NF-e and NFS-e: issue, consult, cancel and download nota fiscal eletrônica, look up NCM and CFOP, trigger workflows on invoice events. Nó n8n para emitir nota fiscal pela API da Stackin, sem certificado, XML ou SOAP.
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, n8n node/plugin fit, trigger, webhook, workflow/event integration fit

### LuccaSA/n8n-nodes-lucca

- Verdict: **KEEP**
- Score: 36
- Stars: 2
- Raw: #687
- URL: https://github.com/LuccaSA/n8n-nodes-lucca
- Description: n8n community node package exposing the Lucca public API (employees, job positions, departments, legal entities) and Lucca webhook triggers to n8n workflows.
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, n8n node/plugin fit, trigger, webhook, workflow/event integration fit

### okdataapi/n8n-nodes-okdata

- Verdict: **WATCH**
- Score: 30
- Stars: 0
- Raw: #688
- URL: https://github.com/okdataapi/n8n-nodes-okdata
- Description: n8n community node for okdata: TikTok, RedNote (Xiaohongshu), Douyin, WeChat, Weibo, X and YouTube data in n8n workflows and AI agents, billed per call.
- Why: automation AI/MCP fit, automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, n8n node/plugin fit, workflow/event integration fit

### redis/n8n-nodes-agent-memory

- Verdict: **WATCH**
- Score: 26
- Stars: 1
- Raw: #732
- URL: https://github.com/redis/n8n-nodes-agent-memory
- Description: Memory for n8n AI Agents, backed by Redis Agent Memory: session history with server-side summaries, and long-term memory that the agent can search and save.
- Why: automation AI/MCP fit, automation reusable implementation, n8n, n8n identity fit, n8n node/plugin fit, workflow/event integration fit

### BeatAPI/n8n-nodes-seedance-2-6

- Verdict: **WATCH**
- Score: 26
- Stars: 0
- Raw: #685
- URL: https://github.com/BeatAPI/n8n-nodes-seedance-2-6
- Description: Seedance 2.6 & 2.6 Flash n8n node & native HTTP workflow (announced Dec 16, 2026 at Volcano Engine FORCE; API launching soon) with live Seedance 2.5 & HappyWan support.
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, n8n node/plugin fit, workflow/event integration fit

### Crimson-Pass/n8n-nodes-fablun

- Verdict: **WATCH**
- Score: 26
- Stars: 0
- Raw: #680
- URL: https://github.com/Crimson-Pass/n8n-nodes-fablun
- Description: Official n8n community node for Fablun AI Video & Image API — H3 Pro Object & Character Swap ($0.025/s), MAGI-2, Seedance 2.5, Kling 4.0, Veo 3.1, FLUX 3, plus 3 ready-to-import workflow templates.
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, n8n node/plugin fit, workflow/event integration fit

### taiiswibu/retailops-ai

- Verdict: **WATCH**
- Score: 24
- Stars: 1
- Raw: #698
- URL: https://github.com/taiiswibu/retailops-ai
- Description: End-to-end retail intelligence and AI automation platform featuring real-world data pipelines, n8n workflows, OpenClaw agents, machine learning, human-in-the-loop approval, automated testing and DevOps.
- Why: automation ops/tooling fit, automation platform, event/workflow automation identity fit, n8n, n8n identity fit, workflow/event integration fit

### 3447nazmul/flowverdict

- Verdict: **WATCH**
- Score: 24
- Stars: 0
- Raw: #703
- URL: https://github.com/3447nazmul/flowverdict
- Description: Zero-dependency n8n workflow checker for AI agents: one command audits a workflow JSON offline and returns a pass/warn/fail verdict — credential leaks, import-breaking defects, silent failures, unauthenticated webhooks, cost estimate, safe auto-fix, client report. 15 KB. CLI + MCP + skill.
- Why: automation AI/MCP fit, automation ops/tooling fit, n8n, n8n identity fit, webhook, workflow/event integration fit

### field-ascend-dev/n8n-nodes-field-ascend

- Verdict: **WATCH**
- Score: 24
- Stars: 0
- Raw: #689
- URL: https://github.com/field-ascend-dev/n8n-nodes-field-ascend
- Description: Official n8n community node for Field Ascend field service management — jobs, customers, sites, equipment, quotes, invoices, tickets, schedules and real-time webhooks.
- Why: n8n, n8n identity fit, n8n node/plugin fit, webhook, workflow/event integration fit

### aivoicedb/n8n-elevenlabs-workflows

- Verdict: **WATCH**
- Score: 20
- Stars: 0
- Raw: #673
- URL: https://github.com/aivoicedb/n8n-elevenlabs-workflows
- Description: Voice workflows for n8n and GoHighLevel with authenticated webhook templates, voice ID scanning, and migration examples.
- Why: automation ops/tooling fit, n8n, n8n identity fit, webhook, workflow/event integration fit

### camsbiometrics/n8n-nodes-cams-universal-biometrics-agent

- Verdict: **WATCH**
- Score: 19
- Stars: 0
- Raw: #681
- URL: https://github.com/camsbiometrics/n8n-nodes-cams-universal-biometrics-agent
- Description: 
- Why: n8n, n8n identity fit, n8n node/plugin fit, workflow/event integration fit

### 3am-deploy/n8n-selfhosting-kit

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #737
- URL: https://github.com/3am-deploy/n8n-selfhosting-kit
- Description: n8n self-hosting on a mini PC: Docker Compose, watchdog workflows and nightly backup
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, workflow/event integration fit


## Design Systems / Visual QA

### rob1-alt/ui-taste

- Verdict: **WATCH**
- Score: 23
- Stars: 80
- Raw: #1427
- URL: https://github.com/rob1-alt/ui-taste
- Description: UI taste for coding agents: real screens from well-designed products, measured tokens, reference search and an anti-slop review (Claude Code skill)
- Why: agent-native workflow, design QA fit, stars>=20, tokens


## Infographics / Visual Storytelling

### gongnyang/awesome-ai-infographics

- Verdict: **WATCH**
- Score: 28
- Stars: 82
- Raw: #66
- URL: https://github.com/gongnyang/awesome-ai-infographics
- Description: AI 에이전트가 덱·대시보드를 만들 때 가져다 쓰는 시각화 조각 모음 · Visualization pieces for AI agents building decks and dashboards
- Why: agent-native workflow, infographic, infographics, infographics/visual storytelling fit, stars>=20

### tonyzedginidze/svgdiagram

- Verdict: **WATCH**
- Score: 27
- Stars: 9
- Raw: #1876
- URL: https://github.com/tonyzedginidze/svgdiagram
- Description: 1,073 publication-grade SVG diagram templates your AI agent can render locally from JSON. CLI, stdio MCP server, Agent Skill, and JS SDK.
- Why: agent-native structured implementation, agent-native workflow, chart, diagram, svg

### life908/visual-prompt-reverse-engineer

- Verdict: **WATCH**
- Score: 26
- Stars: 10
- Raw: #64
- URL: https://github.com/life908/visual-prompt-reverse-engineer
- Description: Visual prompt reverse-engineering Agent Skill & Python toolkit for e-commerce product swaps, industrial photography & exploded views, posters, and social infographics.
- Why: agent-native workflow, infographic, infographics, infographics/visual storytelling fit


## Lancelot / Agent Infrastructure

### A7s-AI/a7s-builder

- Verdict: **KEEP**
- Score: 35
- Stars: 141
- Raw: #1832
- URL: https://github.com/A7s-AI/a7s-builder
- Description: Wish-driven coding for production-grade products — Agent-native full-stack builder for Cloudflare Workers, D1, R2, payments & a7S growth. (MIT)
- Why: lancelot high fit, stars>=100

### ahmad-punch/mcp-semver-check

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #614
- URL: https://github.com/ahmad-punch/mcp-semver-check
- Description: Is your MCP server's version bump honest? Snapshot its tools, resources and prompts, classify every change, and fail CI when breaking changes ship as a minor release.
- Why: lancelot keep fit

### spiderth0n/SkilLab-hub

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #600
- URL: https://github.com/spiderth0n/SkilLab-hub
- Description: Convert, catalogue, version and lint AI agent skills (SKILL.md) for Claude, Cursor, Codex, Gemini CLI, Windsurf, Cline, Continue, OpenAI and MCP - CLI, HTTP API, MCP server, chat and PWA.
- Why: lancelot keep fit

### WebDecoy/FCaptcha

- Verdict: **WATCH**
- Score: 18
- Stars: 312
- Raw: #1825
- URL: https://github.com/WebDecoy/FCaptcha
- Description: Self-hosted, invisible CAPTCHA that detects AI agents driving real browsers. GDPR, WCAG 2.2 AA, and EAA: no cookies, no third-party data sharing, and no visual or audio puzzle. With a false-positive budget enforced in CI. Proof of work, drop-in for Turnstile and reCAPTCHA.
- Why: lancelot keep fit, stars>=100

### zcag/tela

- Verdict: **WATCH**
- Score: 18
- Stars: 119
- Raw: #1855
- URL: https://github.com/zcag/tela
- Description: Open-source, self-hostable markdown team wiki with a built-in MCP server — so AI agents read, write, and search your docs as first-class teammates. Live multiplayer, semantic + full-text search. Go + PostgreSQL + React/Milkdown.
- Why: lancelot keep fit, stars>=100

### skillland-io/skill-validator

- Verdict: **WATCH**
- Score: 18
- Stars: 58
- Raw: #1858
- URL: https://github.com/skillland-io/skill-validator
- Description: Lint SKILL.md agent skills for Claude Code, Codex and Cursor. Every rule quotes the official source it relies on.
- Why: lancelot keep fit, stars>=20

### bmtrnavsky/second-shift

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #620
- URL: https://github.com/bmtrnavsky/second-shift
- Description: WordPress MCP server plugin: 176 tools behind three wire calls, with permission checks, an approval queue, an audit log and undo.
- Why: lancelot keep fit

### luminyra/keel

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #619
- URL: https://github.com/luminyra/keel
- Description: A runtime for coding agents in Go: durable sessions, permission rules and approvals, coding tools, sandbox and MCP.
- Why: lancelot keep fit

### TheFrenchMiller/alf-ai-assistant

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #613
- URL: https://github.com/TheFrenchMiller/alf-ai-assistant
- Description: Local-first autonomous AI desktop agent (Tauri v2, React 19, 8 MCP servers, 65+ tools) with 1-click Cloud ↔ Local AI (Ollama/vLLM), GPU telemetry, 6.79× faster local neural voice & verified ASUS Demo Mode.
- Why: lancelot keep fit


## Search / Retrieval Engineering

### milvus-io/milvus-model

- Verdict: **WATCH**
- Score: 18
- Stars: 63
- Raw: #877
- URL: https://github.com/milvus-io/milvus-model
- Description: A library integrating embedding and reranker models from OpenAI, SentenceTransformers etc for semantic search in vector database.
- Why: compound search/retrieval fit, reranker, semantic search, stars>=20


## Speech / TTS & Voice

### ethanplusai/resonance

- Verdict: **WATCH**
- Score: 22
- Stars: 40
- Raw: #1031
- URL: https://github.com/ethanplusai/resonance
- Description: Design a voice by talking to it. Local voice design, cloning and speech synthesis on Apple Silicon with Qwen3-TTS and MLX.
- Why: speech synthesis, stars>=20, text-to-speech, tts, voice design

### kein5/astarot

- Verdict: **WATCH**
- Score: 18
- Stars: 11
- Raw: #1004
- URL: https://github.com/kein5/astarot
- Description: ASTAROT is a Speech, Translation, Accessibility, Revoicing & OCR Toolkit. Real-time speech recognition, translation, text-to-speech and voice conversion for voice chat in VRChat and beyond, with caption overlays and local on-device models on Windows and Linux.
- Why: compound deployable speech/TTS fit, text-to-speech

### ALERTua/styletts2-ukrainian-openai-tts-api

- Verdict: **WATCH**
- Score: 18
- Stars: 46
- Raw: #1047
- URL: https://github.com/ALERTua/styletts2-ukrainian-openai-tts-api
- Description: Archived. Use ha-holos-tts instead: a Ukrainian TTS server for Home Assistant in one container.
- Why: compound deployable speech/TTS fit, stars>=20, text-to-speech, tts


## System Architecture / Engineering Patterns

### mojtaba-arvin/video-service

- Verdict: **WATCH**
- Score: 20
- Stars: 41
- Raw: #1517
- URL: https://github.com/mojtaba-arvin/video-service
- Description: Self-hosted asynchronous video processing and orchestration platform powered by FFmpeg, gRPC and Celery. Supports HLS, MPEG-DASH, CMAF and S3-compatible storage, with durable workflows and a typed MCP interface.
- Why: durable workflow, high-value architecture pattern, stars>=20, system architecture / engineering patterns fit


## Video Production / Editing

### PhiloLabs/agentic-vbench

- Verdict: **KEEP**
- Score: 36
- Stars: 118
- Raw: #1350
- URL: https://github.com/PhiloLabs/agentic-vbench
- Description: AgenticVBench Pro: a video editing and post-production benchmark for AI agents, in CapCut, DaVinci Resolve, Premiere Pro and Kdenlive
- Why: agent-native workflow, kdenlive, stars>=100, video, video editing, video production fit

### gnawbit/tabretake

- Verdict: **WATCH**
- Score: 31
- Stars: 154
- Raw: #1852
- URL: https://github.com/gnawbit/tabretake
- Description: Create repeatable web app demos, README GIFs and 9:16 videos from editable JSON steps or existing screen recordings. Local CLI and Agent Skill for Claude Code, Codex and Cursor.
- Why: agent-native workflow, ffmpeg, stars>=100, video, video production fit


## Web Data / Crawling & Extraction

### ivan-sincek/scrapy-scraper

- Verdict: **WATCH**
- Score: 18
- Stars: 17
- Raw: #1070
- URL: https://github.com/ivan-sincek/scrapy-scraper
- Description: Web crawler and scraper based on Scrapy and Playwright's headless browser.
- Why: compound web crawling/extraction fit, web crawler
