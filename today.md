---
title: Creative Radar Shortlist 2026-12-25
date: 2026-12-25
status: shortlist
tags:
  - radar
  - creative-radar
  - shortlist
---

# Creative Radar Shortlist — 2026-12-25

Source: [[../scored/2026-12-25|Scored 2026-12-25]]

## Навигация

- [Agent Memory / Context](#agent-memory-context) — 5
- [Agent Security / Governance](#agent-security-governance) — 1
- [Automation / Event Workflows](#automation-event-workflows) — 12
- [Design Systems / Visual QA](#design-systems-visual-qa) — 2
- [Font Creation / Typography Tools](#font-creation-typography-tools) — 1
- [Infographics / Visual Storytelling](#infographics-visual-storytelling) — 2
- [Lancelot / Agent Infrastructure](#lancelot-agent-infrastructure) — 7
- [Mixing / Mastering / Audio Engineering](#mixing-mastering-audio-engineering) — 2
- [Newsroom / Data Journalism](#newsroom-data-journalism) — 1
- [Search / Retrieval Engineering](#search-retrieval-engineering) — 2
- [Speech / TTS & Voice](#speech-tts-&-voice) — 2
- [Telegram Bots / Automation](#telegram-bots-automation) — 1
- [Web Data / Crawling & Extraction](#web-data-crawling-&-extraction) — 1

## Agent Memory / Context

### tech4biz-yasha/agent-memory-integrity

- Verdict: **WATCH**
- Score: 18
- Stars: 7
- Raw: #827
- URL: https://github.com/tech4biz-yasha/agent-memory-integrity
- Description: Agent Memory Integrity: a conformance test suite that measures whether AI agent memory and checkpoint stores notice tampering. Measured on LangGraph, OpenAI Agents SDK, LlamaIndex, CrewAI, OpenClaw, Hermes, Letta, Mem0, Vertex AI Memory Bank and the integrity tools that claim tamper evidence. IETF draft-khandelwal-bmwg-agent-memory-integrity.
- Why: agent memory, compound agent memory/context fit

### EvolutionUnleashed/bimri

- Verdict: **WATCH**
- Score: 18
- Stars: 22
- Raw: #843
- URL: https://github.com/EvolutionUnleashed/bimri
- Description: BIMRI is a free, open source persistent memory for AI agents in Claude Code and Codex. Tell it something once, and every chat you open in that folder knows it, kept as plain text on your own computer.
- Why: compound agent memory/context fit, persistent memory, stars>=20

### A79-ai/ampup-memory

- Verdict: **WATCH**
- Score: 18
- Stars: 71
- Raw: #828
- URL: https://github.com/A79-ai/ampup-memory
- Description: AmpUp Memory: open-source long-term memory for AI agents and apps. Remembers each user, cites its sources, learns from past runs. Python, TypeScript, HTTP API, MCP, Claude Code plugin. Rust.
- Why: compound agent memory/context fit, long-term memory, stars>=20

### hercyna/hercyna

- Verdict: **WATCH**
- Score: 18
- Stars: 50
- Raw: #825
- URL: https://github.com/hercyna/hercyna
- Description: Hercyna scores agent memory products by the action an agent acts on after reading what they return. Wrong action and withheld action are measured side by side, each above the decider's own repeat noise on the full history.
- Why: agent memory, compound agent memory/context fit, stars>=20

### dumboai-studio/MemoryH

- Verdict: **WATCH**
- Score: 18
- Stars: 11
- Raw: #821
- URL: https://github.com/dumboai-studio/MemoryH
- Description: SQLite for AI Agent Memory — embedded Rust engine with native MVCC, hybrid recall, and built-in MCP.
- Why: agent memory, compound agent memory/context fit


## Agent Security / Governance

### WallCod/mcp-shield

- Verdict: **KEEP**
- Score: 38
- Stars: 7
- Raw: #530
- URL: https://github.com/WallCod/mcp-shield
- Description: AI Agent & MCP Security Firewall — blocks prompt injection, SSRF & RCE, redacts secrets/PII, and enforces RBAC & HITL approvals
- Why: agent control-plane security fit, agent security/governance fit, strong agent-security signal


## Automation / Event Workflows

### AlperCna/CRM-n8n-Project

- Verdict: **WATCH**
- Score: 25
- Stars: 0
- Raw: #730
- URL: https://github.com/AlperCna/CRM-n8n-Project
- Description: CRM with n8n integration: Contact → Lead → Customer pipeline, webhook-based workflow automation, monitoring and audit trail. .NET 8 / Angular 21 / SQL Server.
- Why: automation ops/tooling fit, n8n, n8n identity fit, webhook, workflow automation, workflow/event integration fit

### mostly-so/n8n-nodes-mostly

- Verdict: **WATCH**
- Score: 24
- Stars: 0
- Raw: #697
- URL: https://github.com/mostly-so/n8n-nodes-mostly
- Description: n8n community node for Mostly: schedule and publish social posts, and trigger workflows when posts go live or fail.
- Why: n8n, n8n identity fit, n8n node/plugin fit, trigger, workflow/event integration fit

### BeatAPI/n8n-nodes-google-flow

- Verdict: **WATCH**
- Score: 23
- Stars: 0
- Raw: #704
- URL: https://github.com/BeatAPI/n8n-nodes-google-flow
- Description: Google Flow API alternative powered by Veo 3.1 API on BeatAPI. n8n community node and polling workflow for Lite and Fast.
- Why: automation ops/tooling fit, n8n, n8n identity fit, n8n node/plugin fit, workflow/event integration fit

### bearcatty/n8n-nodes-timemoat

- Verdict: **WATCH**
- Score: 23
- Stars: 0
- Raw: #696
- URL: https://github.com/bearcatty/n8n-nodes-timemoat
- Description: Open-source zero-dependency n8n community node and workflow templates for TimeMoat (supply-chain anomalies, market & cloud prices, OEM PDF warranty cliffs)
- Why: automation ops/tooling fit, n8n, n8n identity fit, n8n node/plugin fit, workflow/event integration fit

### benthepythondev00/railwatch-n8n-make-templates

- Verdict: **WATCH**
- Score: 23
- Stars: 0
- Raw: #715
- URL: https://github.com/benthepythondev00/railwatch-n8n-make-templates
- Description: Free MIT-licensed n8n workflows, Make.com blueprints, Tier-1 river kits, and HMAC-SHA256 webhook verifiers for RailWatch's Top 10 vertical micro-SaaS change monitors (alerts.listingrail.com).
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, webhook, workflow/event integration fit

### finnvy-ai/n8n-nodes-finnvy

- Verdict: **WATCH**
- Score: 20
- Stars: 0
- Raw: #698
- URL: https://github.com/finnvy-ai/n8n-nodes-finnvy
- Description: Zero-dependency n8n Community Node for sub-3s B2B Domain Tech-Stack/MX/RDAP Enrichment & Website-to-RAG Markdown (Finnvy)
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, n8n node/plugin fit

### formtracklabs/verifeed-apify-integrations

- Verdict: **WATCH**
- Score: 19
- Stars: 0
- Raw: #692
- URL: https://github.com/formtracklabs/verifeed-apify-integrations
- Description: Static security scanner (Verifeed SkillGuard) and MCP server integrations for AI agent skills, MCP configs, and verified B2B extraction via Apify.
- Why: automation AI/MCP fit, automation ops/tooling fit, n8n, n8n identity fit, workflow/event integration fit

### AthrunChen/n8n-nodes-ainestra

- Verdict: **WATCH**
- Score: 19
- Stars: 0
- Raw: #703
- URL: https://github.com/AthrunChen/n8n-nodes-ainestra
- Description: n8n community node and 5 zero-install workflow JSON templates for multi-model Chat failover, batch Image generation, async Video quote/poll & live public pricing via Ainestra Cloud
- Why: n8n, n8n identity fit, n8n node/plugin fit, workflow/event integration fit

### benthepythondev00/apify-casa-it-scraper-n8n-make-templates

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #724
- URL: https://github.com/benthepythondev00/apify-casa-it-scraper-n8n-make-templates
- Description: Ready-to-import n8n workflows and Make.com blueprints for Casa.it Scraper (Italy Real Estate) on Apify, with curl/Node/Python quickstarts and live sample output
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, workflow/event integration fit

### benthepythondev00/apify-google-maps-business-scraper-n8n-make-templates

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #722
- URL: https://github.com/benthepythondev00/apify-google-maps-business-scraper-n8n-make-templates
- Description: Ready-to-import n8n workflows and Make.com blueprints for Google Maps Scraper (Business Leads by City: Phone & Website) on Apify, with curl/Node/Python quickstarts and live sample output
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, workflow/event integration fit

### benthepythondev00/apify-reddit-scraper-n8n-make-templates

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #726
- URL: https://github.com/benthepythondev00/apify-reddit-scraper-n8n-make-templates
- Description: Ready-to-import n8n workflows and Make.com blueprints for Reddit Scraper (Posts, Full Comment Threads, Excel Rows, RSS Replacement) on Apify, with curl/Node/Python quickstarts and live sample output
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, workflow/event integration fit

### benthepythondev00/apify-tiktok-profile-videos-scraper-n8n-make-templates

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #725
- URL: https://github.com/benthepythondev00/apify-tiktok-profile-videos-scraper-n8n-make-templates
- Description: Ready-to-import n8n workflows and Make.com blueprints for TikTok Profile & User Videos Scraper (All Videos, No Login) on Apify, with curl/Node/Python quickstarts and live sample output
- Why: automation ops/tooling fit, automation reusable implementation, n8n, n8n identity fit, workflow/event integration fit


## Design Systems / Visual QA

### winuihub/winonweb

- Verdict: **WATCH**
- Score: 20
- Stars: 23
- Raw: #1456
- URL: https://github.com/winuihub/winonweb
- Description: WinUI 3 controls for the web: design tokens, web components, and React and Vue packages. Not affiliated with Microsoft.
- Why: design QA fit, design tokens, stars>=20, tokens

### native-shell/nsh-ui

- Verdict: **WATCH**
- Score: 20
- Stars: 21
- Raw: #1455
- URL: https://github.com/native-shell/nsh-ui
- Description: A component library for NSH (Native Shell) apps: one Rust implementation for TSX and Rust apps, with a neutral look customizable through design tokens.
- Why: design QA fit, design tokens, stars>=20, tokens


## Font Creation / Typography Tools

### chiakich/kumiko-font-editor

- Verdict: **WATCH**
- Score: 18
- Stars: 6
- Raw: #1
- URL: https://github.com/chiakich/kumiko-font-editor
- Description: Kumiko Font Editor is a pure frontend font editor and collaboration tool
- Why: font, font editor, font/typography tooling fit


## Infographics / Visual Storytelling

### haseeb090/3d-world-building

- Verdict: **WATCH**
- Score: 21
- Stars: 6
- Raw: #84
- URL: https://github.com/haseeb090/3d-world-building
- Description: An agent skill that builds websites a visitor travels through by scrolling: a 3D world made in code, a product built from its own label, a film, a scanned place. Next.js, React Three Fiber, three.js. Twenty examples, for Claude Code, Codex, Grok Build and more.
- Why: agent-native workflow, infographics/visual storytelling fit, scrollytelling

### omnieditxstudio-IT/antigravity-animation-skill

- Verdict: **WATCH**
- Score: 18
- Stars: 24
- Raw: #91
- URL: https://github.com/omnieditxstudio-IT/antigravity-animation-skill
- Description: Free open-source multi-style AI animation and explainer video skill suite for Antigravity, Gemini CLI, Claude Code and Codex. Non-robotic 2D character acting (2-bone IK), editorial motion graphics, rough sketch, 2.5D collage, 3D layers, ElevenLabs word-sync and -14 LUFS SFX.
- Why: agent-native workflow, infographics/visual storytelling fit, stars>=20


## Lancelot / Agent Infrastructure

### alanlekah/mcp-guardrails

- Verdict: **KEEP**
- Score: 35
- Stars: 0
- Raw: #637
- URL: https://github.com/alanlekah/mcp-guardrails
- Description: Per-agent tool permissions, human approval and an audit log for MCP servers
- Why: lancelot high fit

### jdogo-dev/jdogo-mcp-proxy

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #626
- URL: https://github.com/jdogo-dev/jdogo-mcp-proxy
- Description: @jdogo/mcp-proxy: put JDogo in front of any MCP server. Lossless compact tool results, adaptive context handles and delta sync (4.0).
- Why: lancelot keep fit

### futantan/agent-skills.md

- Verdict: **WATCH**
- Score: 18
- Stars: 414
- Raw: #616
- URL: https://github.com/futantan/agent-skills.md
- Description: Find awesome Agent Skills
- Why: lancelot keep fit, stars>=100

### Omm28/Orbit

- Verdict: **WATCH**
- Score: 18
- Stars: 1
- Raw: #644
- URL: https://github.com/Omm28/Orbit
- Description: Browser agent that pauses every order, payment and deletion until you say yes. Also works under Playwright MCP
- Why: lancelot keep fit

### cyamz/PaintSkills

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #611
- URL: https://github.com/cyamz/PaintSkills
- Description: Agent Skill + 零依赖编译器：把任意 SKILL.md 编译成离线交互说明书与 README 卡片
- Why: lancelot keep fit

### Mansi090/spotify-mcp

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #625
- URL: https://github.com/Mansi090/spotify-mcp
- Description: MCP server with 26 tools that lets Claude control Spotify, find music you haven't heard, and build playlists
- Why: lancelot keep fit

### pphatdev/skills

- Verdict: **WATCH**
- Score: 18
- Stars: 0
- Raw: #612
- URL: https://github.com/pphatdev/skills
- Description: A curated collection of skills for agent workflows, following the open Agent Skills SKILL.md format.
- Why: lancelot keep fit


## Mixing / Mastering / Audio Engineering

### IfeanyiNowak/goodhertz-tone-control

- Verdict: **WATCH**
- Score: 33
- Stars: 386
- Raw: #197
- URL: https://github.com/IfeanyiNowak/goodhertz-tone-control
- Description: Goodhertz Tone Control; EQ and tone shaping plugin for the Windows desktop; tilt filters, mid/side tone balance and output trim. Mixing and mastering engineers.
- Why: compressor, mastering, mixing, mixing/mastering/audio engineering fit, stars>=100, vst

### khanhcole/slate-digital-fg-x

- Verdict: **WATCH**
- Score: 18
- Stars: 390
- Raw: #199
- URL: https://github.com/khanhcole/slate-digital-fg-x
- Description: Models, mixes and masters virtual analog drum tones in the Windows plugin Slate Digital FG-X.
- Why: mixing, mixing/mastering/audio engineering fit, stars>=100


## Newsroom / Data Journalism

### news-homepages/news-homepages-runner

- Verdict: **WATCH**
- Score: 25
- Stars: 8
- Raw: #1736
- URL: https://github.com/news-homepages/news-homepages-runner
- Description: A task runner for the homepages.news open-source archive
- Why: archive, homepage, journalism, newsroom fit


## Search / Retrieval Engineering

### Popcornnnnnnnn/wechat-mcp

- Verdict: **WATCH**
- Score: 18
- Stars: 51
- Raw: #891
- URL: https://github.com/Popcornnnnnnnn/wechat-mcp
- Description: Local-first WeChat 4.x MCP server & SQLCipher 4 decryptor for macOS & Windows: real-time sync, hybrid search, multi-account isolation, and guarded iLink send.
- Why: compound search/retrieval fit, hybrid search, stars>=20

### ashvardanian/DejaLens

- Verdict: **WATCH**
- Score: 18
- Stars: 163
- Raw: #896
- URL: https://github.com/ashvardanian/DejaLens
- Description: Real-time on-device text-to-image and image-to-image Semantic Search with video stream camera capture using USearch & UForm AI Swift SDKs for Apple devices 🍏
- Why: compound search/retrieval fit, semantic search, stars>=100
- Caution: ios, swiftui


## Speech / TTS & Voice

### eugenehp/espeak-ng-rs

- Verdict: **WATCH**
- Score: 18
- Stars: 28
- Raw: #1029
- URL: https://github.com/eugenehp/espeak-ng-rs
- Description: Pure Rust port of eSpeak NG text-to-speech: text to IPA and speech in 100+ languages, bit-identical to the C engine. Runs in the browser via WebAssembly.
- Why: compound deployable speech/TTS fit, stars>=20, text-to-speech, tts

### redeian/capy-nano-tts

- Verdict: **WATCH**
- Score: 18
- Stars: 17
- Raw: #1031
- URL: https://github.com/redeian/capy-nano-tts
- Description: Capy Nano TTS — a 0.8M-parameter Thai-first text-to-speech model: 3.6 MB, 4 voices, 264× real-time on CPU.
- Why: compound deployable speech/TTS fit, text-to-speech, tts


## Telegram Bots / Automation

### rocketgram/rocketgram

- Verdict: **WATCH**
- Score: 18
- Stars: 71
- Raw: #402
- URL: https://github.com/rocketgram/rocketgram
- Description: Modern and powerful asynchronous telegram bot framework.
- Why: bot framework, stars>=20, telegram bot, telegram bot/agent fit


## Web Data / Crawling & Extraction

### RustXNG/RustCrawl

- Verdict: **WATCH**
- Score: 18
- Stars: 15
- Raw: #1096
- URL: https://github.com/RustXNG/RustCrawl
- Description: Zero-DOM streaming web crawler and Markdown extractor in Rust, C11, and x86_64 AVX2 assembly
- Why: compound web crawling/extraction fit, web crawler
