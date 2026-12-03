---
title: Creative Radar Shortlist 2026-12-03
date: 2026-12-03
status: shortlist
tags:
  - radar
  - creative-radar
  - shortlist
---

# Creative Radar Shortlist — 2026-12-03

Source: [[../scored/2026-12-03|Scored 2026-12-03]]

## Навигация

- [Agent Memory / Context](#agent-memory-context) — 2
- [Agent Reliability / Evals & Production](#agent-reliability-evals-&-production) — 1
- [Agent Security / Governance](#agent-security-governance) — 3
- [Automation / Event Workflows](#automation-event-workflows) — 7
- [Design / Image Editing](#design-image-editing) — 1
- [Design Systems / Visual QA](#design-systems-visual-qa) — 1
- [Infographics / Visual Storytelling](#infographics-visual-storytelling) — 1
- [Interactive Reports / Data Apps](#interactive-reports-data-apps) — 1
- [Lancelot / Agent Infrastructure](#lancelot-agent-infrastructure) — 10
- [Mixing / Mastering / Audio Engineering](#mixing-mastering-audio-engineering) — 1
- [OSINT / Investigations](#osint-investigations) — 1
- [Reverse Engineering / Binary Analysis](#reverse-engineering-binary-analysis) — 1
- [Speech / TTS & Voice](#speech-tts-&-voice) — 3
- [Video Production / Editing](#video-production-editing) — 5
- [Web Intelligence / SEO & AI Visibility](#web-intelligence-seo-&-ai-visibility) — 3

## Agent Memory / Context

### InternLM/EMemBench

- Verdict: **WATCH**
- Score: 18
- Stars: 13
- Raw: #835
- URL: https://github.com/InternLM/EMemBench
- Description: [EMNLP 2026 Findings] Official Repository of EMemBench: Interactive Benchmarking of Episodic Memory for VLM Agents
- Why: compound agent memory/context fit, episodic memory

### agentmemoir/clio

- Verdict: **WATCH**
- Score: 18
- Stars: 6
- Raw: #853
- URL: https://github.com/agentmemoir/clio
- Description: Governed long-term memory for AI coding agents. A local-first MCP memory server in Rust: admission before storage, facts kept apart from inferences, and every record tied to the interval when it was true. Works with Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Antigravity and Hermes.
- Why: compound agent memory/context fit, long-term memory, memory server


## Agent Reliability / Evals & Production

### sunkavar/multi-agent-ai-observability-evals-sample

- Verdict: **WATCH**
- Score: 18
- Stars: 7
- Raw: #937
- URL: https://github.com/sunkavar/multi-agent-ai-observability-evals-sample
- Description: Sample multi-agent AI app on Amazon Bedrock AgentCore with end-to-end tracing and agent evaluations in Amazon CloudWatch Omni. Demo code from AWS re:Invent 2026 session COP401.
- Why: agent evaluation, compound agent reliability/evals fit


## Agent Security / Governance

### shkzhang/dsh-together

- Verdict: **WATCH**
- Score: 31
- Stars: 6
- Raw: #537
- URL: https://github.com/shkzhang/dsh-together
- Description: HarnessTogether — A multi-harness plugin for DeepSeek Harness (DSH). Seamlessly switch between Claude Code, Codex, OpenCode and other AI coding agents within the same conversation, with shared context, native tools, permissions, and a unified DSH UI. 多 Harness 聚合插件，同一对话内无缝切换，共享上下文，保留原生工具与权限机制，统一兼容 DSH UI 和交互体验。
- Why: agent control-plane security fit, agent security/governance fit, strong agent-security signal

### vvedantb/eva

- Verdict: **WATCH**
- Score: 29
- Stars: 100
- Raw: #1781
- URL: https://github.com/vvedantb/eva
- Description: Orchestrate sandboxed agents that run in the cloud while you work
- Why: agent control-plane security fit, agent security/governance fit, stars>=100, strong agent-security signal

### A-poc/BlueTeam-Tools

- Verdict: **WATCH**
- Score: 22
- Stars: 5087
- Raw: #1749
- URL: https://github.com/A-poc/BlueTeam-Tools
- Description: Tools and Techniques for Blue Team / Incident Response
- Why: agent security/governance fit, stars>=1000, strong agent-security signal


## Automation / Event Workflows

### nodebudget/nodebudget-vps-bench

- Verdict: **WATCH**
- Score: 24
- Stars: 0
- Raw: #735
- URL: https://github.com/nodebudget/nodebudget-vps-bench
- Description: Zero-dependency Linux 4K random fsync tail-latency & SQLite WAL webhook contention benchmark CLI for self-hosted n8n / AI agents (NodeBudget)
- Why: automation AI/MCP fit, automation ops/tooling fit, n8n, n8n identity fit, webhook, workflow/event integration fit

### malonzhao/n8n-nodes-wechat

- Verdict: **WATCH**
- Score: 22
- Stars: 11
- Raw: #681
- URL: https://github.com/malonzhao/n8n-nodes-wechat
- Description: n8n community nodes for WeChat Official Account, WeCom and WeChat ClawBot · 微信公众号、企业微信与个人微信 ClawBot 的 n8n 社区节点
- Why: automation reusable implementation, n8n, n8n identity fit, n8n node/plugin fit, workflow/event integration fit

### pmackowka/api-ingestion-lab

- Verdict: **WATCH**
- Score: 22
- Stars: 0
- Raw: #731
- URL: https://github.com/pmackowka/api-ingestion-lab
- Description: Python pipelines pulling REST APIs into BigQuery, one folder per source: NBP rates, Open-Meteo weather, Nager.Date holidays, GA4, Search Console, sitemap, HubSpot CRM and Odoo ERP, joined in a dbt lead-to-cash model with a MetricFlow semantic layer, orchestrated by GitHub Actions and Airflow, queried in Slack by an n8n AI agent.
- Why: automation AI/MCP fit, automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, workflow/event integration fit

### Viktornovakuae/youtube-transcript-rag-chunker

- Verdict: **WATCH**
- Score: 22
- Stars: 0
- Raw: #721
- URL: https://github.com/Viktornovakuae/youtube-transcript-rag-chunker
- Description: YouTube Transcript & Chapters to 60s Semantic Markdown RAG Chunks API (?t=Ns citations) — Python, LangChain, n8n & MCP
- Why: automation AI/MCP fit, automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, workflow/event integration fit

### jb-n8n/n8n-nodes-rpa

- Verdict: **WATCH**
- Score: 20
- Stars: 0
- Raw: #682
- URL: https://github.com/jb-n8n/n8n-nodes-rpa
- Description: RPA for self-hosted n8n: browser automation steps that repair themselves with AI, with a person approving every fix. MIT, not an official n8n product.
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, n8n node/plugin fit

### ggjkb22/web-data-mcp-n8n-templates

- Verdict: **WATCH**
- Score: 19
- Stars: 0
- Raw: #707
- URL: https://github.com/ggjkb22/web-data-mcp-n8n-templates
- Description: Remote Streamable HTTP MCP Servers & ready-to-import n8n workflows for Google Ads Transparency, YouTube Transcripts, App Store Reviews NLP, Google News & Shopify
- Why: automation AI/MCP fit, automation ops/tooling fit, n8n, n8n identity fit, workflow/event integration fit

### aigabutbut/ai-queue-worker

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #677
- URL: https://github.com/aigabutbut/ai-queue-worker
- Description: Async AI job worker: NATS JetStream → llama.cpp with at-least-once delivery, DLQ, GPU-aware concurrency and an HTTP gateway for n8n agents.
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, workflow/event integration fit


## Design / Image Editing

### amigo-labs/amigo-pincel

- Verdict: **WATCH**
- Score: 20
- Stars: 6
- Raw: #1384
- URL: https://github.com/amigo-labs/amigo-pincel
- Description: A pixel-art and image editor for web, windows, macos and linux
- Why: image editing fit, image editor, tauri


## Design Systems / Visual QA

### clouduawing87040/pursr-rpocket

- Verdict: **WATCH**
- Score: 24
- Stars: 40
- Raw: #1450
- URL: https://github.com/clouduawing87040/pursr-rpocket
- Description: Visual QA, browser automation, accessibility auditing, screenshot diffing, and MCP tooling for coding agents.
- Why: agent-native structured implementation, agent-native workflow, audit, screenshot diff, stars>=20


## Infographics / Visual Storytelling

### ChanMeng666/archlang

- Verdict: **WATCH**
- Score: 23
- Stars: 118
- Raw: #1768
- URL: https://github.com/ChanMeng666/archlang
- Description: Floor plans as code. Your AI writes ArchLang; the compiler draws a precise, dimensioned plan (SVG, DXF, PDF) and tells it what's wrong. Open source, MIT.
- Why: agent-native workflow, diagram, stars>=100, svg


## Interactive Reports / Data Apps

### tylerjrbuell/reactive-agents-ts

- Verdict: **WATCH**
- Score: 19
- Stars: 33
- Raw: #1601
- URL: https://github.com/tylerjrbuell/reactive-agents-ts
- Description: Agents you can control, audit and improve. An open-source TypeScript framework for building agents, built on a controllable, observable harness that runs reliably on local models and frontier APIs.
- Why: agent-native structured implementation, agent-native workflow, observable, stars>=20


## Lancelot / Agent Infrastructure

### salir-se/grokbot-bitwarden

- Verdict: **KEEP**
- Score: 35
- Stars: 0
- Raw: #583
- URL: https://github.com/salir-se/grokbot-bitwarden
- Description: Zero-plaintext-to-LLM, human-approved Bitwarden credential access for Grok Bot — built on Agent Access Protocol v0, Bun + TypeScript, and Cloudflare Workers/Durable Objects.
- Why: lancelot high fit

### rowanlin-dev/cloud-ops-mcp

- Verdict: **WATCH**
- Score: 18
- Stars: 1
- Raw: #614
- URL: https://github.com/rowanlin-dev/cloud-ops-mcp
- Description: 统一云运维 MCP：阿里云 + 腾讯云，一个连接器管理服务器/部署/建库/上传/DNS/CDN —— 29 个工具。Unified MCP server for Alibaba Cloud + Tencent Cloud ops: SSH, deploy, MySQL provisioning, local-dir upload, ECS/SWAS/CVM/Lighthouse, DNSPod & CDN — 29 tools, one connector.
- Why: lancelot keep fit

### Software-Cookie/Infinity-AI

- Verdict: **WATCH**
- Score: 18
- Stars: 1
- Raw: #584
- URL: https://github.com/Software-Cookie/Infinity-AI
- Description: A software company run entirely by AI agents, live in a realistic 3D campus. Cloudflare Workers, Durable Objects, Three.js. Zero cost.
- Why: lancelot keep fit

### xikhar/papercraft

- Verdict: **WATCH**
- Score: 18
- Stars: 2636
- Raw: #1752
- URL: https://github.com/xikhar/papercraft
- Description: Agent skill to build games, interactive scenes, web pages and animations in a handcrafted pop-up papercraft style
- Why: lancelot keep fit, stars>=1000
- Caution: game

### emirmrkaljevic/mesh2cad

- Verdict: **WATCH**
- Score: 18
- Stars: 178
- Raw: #1766
- URL: https://github.com/emirmrkaljevic/mesh2cad
- Description: Convert STL/OBJ/PLY meshes into editable CAD (STEP + parametric CadQuery/OpenSCAD/FreeCAD) with primitive fitting. CLI + MCP server
- Why: lancelot keep fit, stars>=100

### issamYahiaoui/agent-observability-grafana

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #654
- URL: https://github.com/issamYahiaoui/agent-observability-grafana
- Description: 🔦 Beacon: One Grafana stack for agents built on any SDK: collector rules that normalise each SDK's telemetry to the OpenTelemetry GenAI conventions, and dashboards built only on those names.
- Why: lancelot keep fit

### KimmestOfChis/robopsychology-lab

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #659
- URL: https://github.com/KimmestOfChis/robopsychology-lab
- Description: Sandboxed harness for testing prompt injection attacks and layered defenses on tool-using AI agents.
- Why: lancelot keep fit

### mohd-km/telegram-agent

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #642
- URL: https://github.com/mohd-km/telegram-agent
- Description: Single-owner Telegram AI bot with inline approval buttons I use daily, open-sourced from my Digital Brain stack.
- Why: lancelot keep fit

### PremSaraswat/workgraph

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #615
- URL: https://github.com/PremSaraswat/workgraph
- Description: Permission-aware knowledge graph and workflow agents for Gmail, Drive, Slack, GitHub, Linear, and SharePoint, with hybrid search, MCP tools, and human approvals.
- Why: lancelot keep fit

### victor-velazquez-ai/multi-agent-observability-course

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #652
- URL: https://github.com/victor-velazquez-ai/multi-agent-observability-course
- Description: Curso Observabilidad para sistemas multi-agente: OpenTelemetry, Langfuse y LangSmith sobre una mesa de excepciones ficticia, costo por agente, diagnóstico desde la traza, PII y alertas
- Why: lancelot keep fit


## Mixing / Mastering / Audio Engineering

### P-Layer-app/normaz

- Verdict: **WATCH**
- Score: 18
- Stars: 6
- Raw: #199
- URL: https://github.com/P-Layer-app/normaz
- Description: Free macOS app for batch loudness normalization: EBU R128 / LUFS for MP3, WAV, FLAC and M4A. Made for radio stations and music libraries.
- Why: loudness, mixing/mastering/audio engineering fit, normalization


## OSINT / Investigations

### aixisstudio/Wiretap

- Verdict: **WATCH**
- Score: 18
- Stars: 950
- Raw: #1755
- URL: https://github.com/aixisstudio/Wiretap
- Description: The firewall that knows whether YOU were there when data left. Presence-correlated exfiltration detection, flow DNA, kill-chain correlation, tamper-evident forensics — local-first, 8 languages. / Le pare-feu qui sait si VOUS étiez là quand les données sont parties. 100% local.
- Why: forensics, osint/investigations fit, stars>=100


## Reverse Engineering / Binary Analysis

### marcosd4h/DeepExtractRuntime

- Verdict: **WATCH**
- Score: 18
- Stars: 21
- Raw: #1178
- URL: https://github.com/marcosd4h/DeepExtractRuntime
- Description: AI-driven agent runtime for Windows PE binary analysis. Turns IDA Pro decompiled code and SQLite databases produced by DeepExtractIDA into structured intelligence through specialized agents, analysis skills, and slash commands
- Why: binary analysis, compound reverse engineering fit, stars>=20


## Speech / TTS & Voice

### Renakoni/VoiceBag

- Verdict: **WATCH**
- Score: 20
- Stars: 564
- Raw: #1012
- URL: https://github.com/Renakoni/VoiceBag
- Description: VoiceBag (formerly Voicebox) — 最好用的 Android 离线多模型 TTS 与音色克隆（误），支持 GPU/NPU 加速 | Offline multi-model TTS & voice cloning on Android with GPU/NPU acceleration.
- Why: compound deployable speech/TTS fit, stars>=100, text-to-speech, tts, voice cloning

### ReSerendipity/TTS-Turbo

- Verdict: **WATCH**
- Score: 18
- Stars: 15
- Raw: #1018
- URL: https://github.com/ReSerendipity/TTS-Turbo
- Description: 自托管多引擎语音与音频工作台：整合六种本地 TTS 引擎及 Edge-TTS 在线兜底，支持声音设计、克隆、多角色配音、语音转换与音频编辑。 | A self-hosted speech and audio workstation combining six local TTS engines with an Edge-TTS fallback for voice design and cloning, multi-character dubbing, voice conversion, and audio editing.
- Why: compound deployable speech/TTS fit, text-to-speech, tts, voice design

### sarulab-speech/UTMOST

- Verdict: **WATCH**
- Score: 18
- Stars: 13
- Raw: #1034
- URL: https://github.com/sarulab-speech/UTMOST
- Description: Official implementation of UTMOST: A Multi-Task Model for Assessing Emotional Speech Synthesis (OJSP-ICASSP2027)
- Why: compound deployable speech/TTS fit, speech synthesis


## Video Production / Editing

### JamesDimachkie/make-the-film

- Verdict: **WATCH**
- Score: 31
- Stars: 356
- Raw: #1758
- URL: https://github.com/JamesDimachkie/make-the-film
- Description: Agent skill for coding agents making short films and motion pieces with synced picture and sound from an open brief
- Why: agent-native workflow, ffmpeg, stars>=100, video, video production fit

### Aaronstanley78/VHS-Revive-Studio-Restoration

- Verdict: **WATCH**
- Score: 25
- Stars: 35
- Raw: #1806
- URL: https://github.com/Aaronstanley78/VHS-Revive-Studio-Restoration
- Description: VHS tape restoration suite for SECAM, PAL and NTSC captures, with live before/after view.
- Why: ffmpeg, nle, stars>=20, video, video production fit

### Spikesix/Minload

- Verdict: **WATCH**
- Score: 20
- Stars: 20
- Raw: #1808
- URL: https://github.com/Spikesix/Minload
- Description: Minload is a GUI interface that helps the user download or convert media with YT-dlp and FFmpeg.
- Why: ffmpeg, stars>=20, video, video production fit

### ghost233lism/StateWeaver

- Verdict: **WATCH**
- Score: 18
- Stars: 139
- Raw: #1804
- URL: https://github.com/ghost233lism/StateWeaver
- Description: Official code for StateWeaver: Multi-Agent Coordination of Story-State Transitions for Long-Horizon Video Generation
- Why: agent-native workflow, stars>=100, video

### rasuyas/subtitle-studio

- Verdict: **WATCH**
- Score: 18
- Stars: 6
- Raw: #1317
- URL: https://github.com/rasuyas/subtitle-studio
- Description: A local subtitle generator with alpha-channel export, plus a layout tool for turning landscape clips into vertical (9:16) videos.
- Why: subtitle, video, video production fit


## Web Intelligence / SEO & AI Visibility

### Ryze-AI-Adgent/open-seo-mcp-claude-skills

- Verdict: **WATCH**
- Score: 28
- Stars: 10856
- Raw: #1217
- URL: https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills
- Description: Claude skills for SEO audits, keyword research, rank tracking, and AI referral analysis using the Ryze AI MCP connector.
- Why: compound seo/ai-visibility fit, keyword research, rank tracking, seo, seo audit, stars>=1000

### Ryze-AI-Adgent/marketing-engineering-skills

- Verdict: **WATCH**
- Score: 18
- Stars: 8622
- Raw: #1226
- URL: https://github.com/Ryze-AI-Adgent/marketing-engineering-skills
- Description: Claude skills for marketing: 49 free marketing skills for Claude Code and claude.ai (Google Ads, Meta Ads, SEO, AI visibility) + the Ryze Google Ads MCP / Meta Ads MCP: claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp
- Why: ai visibility, compound seo/ai-visibility fit, seo, stars>=1000

### syntropicsignal-ai/ai-visibility-audit

- Verdict: **WATCH**
- Score: 18
- Stars: 6
- Raw: #1228
- URL: https://github.com/syntropicsignal-ai/ai-visibility-audit
- Description: Open-source AI visibility audit for ecommerce - see if ChatGPT, Gemini & Google AI recommend your store or your competitor's. Self-hosted, printable PDF report.
- Why: ai visibility, compound seo/ai-visibility fit, seo
