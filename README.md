<div align="center">

<img src="docs/assets/readme/hero-banner.svg" width="100%" alt="Find_out — AI-Assisted Digital Risk Protection Platform" />

<br />

[![Live Demo](https://img.shields.io/badge/🌐_Live_Platform-findout--henna.vercel.app-0ea5e9?style=for-the-badge&labelColor=081121)](https://findout-henna.vercel.app)
[![CI Pipeline](https://img.shields.io/github/actions/workflow/status/pandraladharmakovid-cyber/Find_out/ci.yml?branch=main&style=for-the-badge&label=⚡_CI_Pipeline&labelColor=081121&color=10b981)](https://github.com/pandraladharmakovid-cyber/Find_out/actions/workflows/ci.yml)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-38bdf8?style=for-the-badge&logo=typescript&logoColor=white&labelColor=081121)](https://www.typescriptlang.org/)
[![React 19](https://img.shields.io/badge/React-19.0-22d3ee?style=for-the-badge&logo=react&logoColor=22d3ee&labelColor=081121)](https://react.dev/)
[![Express 5](https://img.shields.io/badge/Express-5.3-818cf8?style=for-the-badge&logo=express&logoColor=white&labelColor=081121)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-PGlite_WASM-34d399?style=for-the-badge&logo=postgresql&logoColor=34d399&labelColor=081121)](https://www.postgresql.org/)
[![Resend](https://img.shields.io/badge/Alerts-Resend_API-f43f5e?style=for-the-badge&labelColor=081121)](https://resend.com/)

**[⚡ Quick Start](#quick-start)** ·
**[🏗️ Architecture](#architecture)** ·
**[🌐 External Watch](#external-watch)** ·
**[🛡️ Brand Guard](#brand-guard)** ·
**[🤖 AI Copilot](#ai-copilot)** ·
**[🧾 Rulebook v2](#rulebook-v2)** ·
**[🖼️ Logo & Look-Alike](#logo-intel)** ·
**[🚀 Deploy](#deploy)** ·
**[🧪 Verify](#verify)**

<br />

<img src="docs/assets/readme/stats-strip.svg" width="100%" alt="Find_out Live Engineering Telemetry: 174 Unit Tests, 48+ E2E/UI Checks, 15 AI Agent Tools, 9 Intel Feeds, 28 Postgres Tables, 3x286 Trilingual Keys" />

</div>

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

## 🎯 Why `Find_out` Exists

Modern brand impersonation spans **newly issued TLS domains**, **homoglyph typosquats** (`paypa1-login.top`), **cloned mobile apps** (`com.paypa1.wallet`), and **deceptive social channels**. Traditional scanners drown security teams in false positives—either flagging a brand's own legitimate subdomains or reporting "0 threats found" when an upstream API key was simply missing.

**`Find_out`** is an **evidence-first AI Digital Risk Protection (DRP) platform** built around four non-negotiable engineering invariants:

| Pillar | What `Find_out` Enforces in Code |
| :--- | :--- |
| 🛡️ **Zero False Alarms on Official Assets** | Domains proven via **DNS TXT / HTTPS `.well-known`** challenges and exact verified social handles / app bundle IDs are excluded **by construction** (`score = 0`, status `CLOSED`, and `CONFIRMED` decisions on them are rejected by the API). |
| 🔍 **Unconfigured ≠ Clean** | Missing API keys, rate limits, or upstream outages are explicitly surfaced as `not_configured` or `unavailable`—**never** synthesized into a false "safe" verdict. |
| ⚖️ **Coverage-Aware Risk Scoring** | Unavailable threat feeds lower **confidence**, instead of averaging zeros into the risk score and diluting a `94/100` homoglyph phishing site down to `12/100`. |
| 🧾 **Human-in-the-Loop Auditability** | Every detection follows **Rulebook v2** (`NEW → UNDER_REVIEW → CONFIRMED | FALSE_POSITIVE → CLOSED`) with an immutable `who + when + why` event log and verbatim evidence takedown drafts. |

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

## 🖥️ 11-Screen SOC Command Center

Every screen in the **React 19 + Tailwind CSS** frontend (`frontend/src/App.tsx`) connects to live **Express 5 + PostgreSQL** services—zero static mock screens:

<div align="center">
  <img src="docs/assets/readme/ui-screens-matrix.svg" width="100%" alt="11-Screen React 19 SOC Command Center Matrix" />
</div>

<details>
<summary><b>📂 View All 11 Frontend Screens &amp; Their Backing Modules (Click to expand)</b></summary>
<br />

| Tab | Frontend Module | Backing Service(s) | Key Capabilities |
| :--- | :--- | :--- | :--- |
| **1. Dashboard** | `frontend/src/dashboard.tsx` | `brands.ts`, `monitoring.ts`, `agent.ts` | Embedded **AI Copilot** chat box, live domain-resolved brand logo strip, threat posture KPIs, recent discoveries. |
| **2. AI Copilot** | `frontend/src/agent.tsx`, `agent-chat.tsx` | `backend/src/ai-agent/*` | Multi-step autonomous investigations, live platform Q&A, module health chips, deterministic fallback transparency. |
| **3. Brand Profiles** | `frontend/src/brands.tsx`, `brand-guard-popup.tsx` | `brands.ts`, `assets.ts`, `brand-guard.service.ts` | Register official brands, DNS/HTTPS ownership verification challenges, **Brand Guard** conflict popup, live logo resolver check. |
| **4. Monitoring** | `frontend/src/monitoring.tsx` | `monitoring.ts`, `social.ts`, `app-stores.ts` | Concurrent scans across Bluesky, YouTube, Apple App Store & Google Play with explicit per-source availability badges. |
| **5. External Watch** | `frontend/src/external-watch.tsx` | `external-watch.service.ts`, `ct-log.client.ts` | Continuous internet-wide watch (`crt.sh` CT logs + live DNS probes + apps/social), schedule controls, deduplicated Resend alerts. |
| **6. Detections** | `frontend/src/detections.tsx` | `detection-records.service.ts` | **Rulebook v2** analyst queue (top-8 priority strip, confirm/dismiss decisions, audit history, one-time high-risk alerts, takedown drafts). |
| **7. Findings** | `frontend/src/findings.tsx` | `monitoring.ts`, `exclusion-engine.service.ts` | Filterable candidate inventory showing lexical similarity, perceptual logo hash scores, and excluded official assets. |
| **8. Look-alike & Logo** | `frontend/src/intelligence.tsx` | `lookalike.service.ts`, `logo-similarity.service.ts` | Permutations generator (homoglyphs, bitsquatting, combosquatting), batch evaluator, and side-by-side `8×8` perceptual logo comparator. |
| **9. Investigations** | `frontend/src/investigations.tsx` | `investigations.ts`, `risk.ts`, `evidence-narrative.ts` | `0–100` composite risk gauge, 5-factor contribution bars, Safe Browsing + URLhaus + Gemini verdicts, plain-English evidence sentences. |
| **10. Security & Recovery** | `frontend/src/recovery.tsx` | `recovery.ts` | Scenario-tailored post-incident checklists (credential entry, rogue APK install, brand impersonation), stalled-job recovery, system audit summary. |
| **11. Reports & Alerts** | `frontend/src/reports.tsx` | `reports.ts`, `complaints.ts`, `threat-feed.client.ts` | Forensic JSON/Markdown dossiers, abuse complaint tracking & verified SMTP/webhook dispatch, live **CISA KEV** vulnerability feed. |

</details>

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

<a id="architecture"></a>

## 🏗️ End-to-End Architecture

<div align="center">
  <img src="docs/assets/readme/architecture-pipeline.svg" width="100%" alt="Find_out Animated 5-Stage End-to-End Architecture Pipeline" />
</div>

<details>
<summary><b>🗺️ Interactive Mermaid Architecture Graph &amp; Repository Tree (Click to expand)</b></summary>
<br />

```mermaid
flowchart LR
  subgraph Sources["🌐 9 External Discovery & Intel Feeds"]
    CT["crt.sh CT Logs"]
    DNS["Live Public DNS Probe"]
    Social["Bluesky + YouTube API"]
    Stores["Apple Store + Google Play"]
    Intel["Safe Browsing + URLhaus + CISA KEV"]
  end

  subgraph Core["⚙️ Express 5 + TypeScript Backend"]
    SafeHTTPS["SSRF-Pinned HTTPS\nsafe-https.ts"]
    Match["Look-Alike + 8x8 Logo Hash\nsharp + Unicode Normalizer"]
    Gate{"Verified Asset\nExclusion Gate"}
    Risk["5-Factor Noisy-OR Risk\n+ Gemini 2.5 Flash"]
    Agent["AI SOC Copilot\nClaude Sonnet 4.5 · 15 Tools"]
    Guard["Brand Guard + External Watch\nCorroboration + Dedupe"]
  end

  subgraph Data["🗄️ Persistence & Dispatch"]
    PG[("PostgreSQL 16 / PGlite\n28 Auto-Migrated Tables")]
    Resend["Resend Email API\n+ Verified SMTP / Webhook"]
  end

  Sources --> SafeHTTPS --> Match --> Gate
  Gate -- "Verified Official Asset" --> Closed["Score = 0 · AUTO-CLOSED"]
  Gate -- "Unverified / Suspect" --> Risk --> PG
  Risk --> Guard --> Resend
  PG <--> Agent
```

### Repository Layout

```text
Find_out/
├── api/[...path].ts                     # Serverless Express wrapper with lazy schema init
├── backend/
│   ├── src/
│   │   ├── ai-agent/                    # Agent loop, OpenAI-compatible gateway, 15 tools, diagnostics
│   │   ├── integrations/                # crt.sh, Bluesky, YouTube, Google Play, Safe Browsing, URLhaus, Gemini, Resend, CISA KEV
│   │   ├── routes/                      # 9 modular Express 5 routers (/agent, /brands, /brand-guard, /external-watch, ...)
│   │   ├── asset-proof.ts & assets.ts   # DNS TXT & HTTPS .well-known ownership challenges + revocation audit
│   │   ├── brand-guard.service.ts       # Pre-registration impersonation conflict engine + Resend alerts
│   │   ├── detection-records.service.ts # Rulebook v2 state machine, priority queue, audit trail, takedown drafts
│   │   ├── exclusion-engine.service.ts  # Construction-level exclusion of verified official assets
│   │   ├── external-watch.service.ts    # Autonomous internet-wide brand watch scheduler & corroboration gate
│   │   ├── logo-resolver.service.ts     # 4-tier real logo discovery & hotlink-safe binary streaming
│   │   ├── logo-similarity.service.ts   # 64-bit (8x8 greyscale) perceptual image hashing via sharp
│   │   ├── lookalike.service.ts         # Homoglyph, typosquat & deceptive-affix permutation/scoring engine
│   │   ├── risk.ts                      # 5-factor coverage-aware Noisy-OR risk & confidence scoring
│   │   ├── safe-https.ts                # SSRF-pinned HTTPS client re-validating every redirect hop
│   │   └── schema.ts                    # Idempotent 28-table PostgreSQL schema initializer
│   ├── scripts/                         # demo-server.cjs (PGlite), e2e.cjs, brand-guard-smoke.cjs, external-watch-smoke.cjs
│   └── tests/                           # 28 backend Vitest test suites (+ 5 root cross-cutting suites = 33 total)
├── frontend/
│   ├── src/                             # React 19 + TypeScript views, BrandGuardPopup, AgentChat, BrandLogo, i18n
│   ├── src/locales/{en,hi,te}.json      # 286 localized keys per language (English, Hindi, Telugu)
│   └── scripts/ui-smoke.cjs             # 20-check jsdom UI harness running against the live Express + PGlite server
├── database/                            # Reference SQL migrations & seed fixtures
├── docs/                                # Architecture notes, rubric map, demo guide & animated README SVGs
├── docker-compose.yml                   # Local PostgreSQL 16 Alpine container with healthcheck
├── render.yaml                          # Render Blueprint for the Express API service
└── vercel.json                          # Vercel static build config for the Vite React bundle
```

</details>

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

<a id="external-watch"></a>

## 🌐 External Brand Watch (Internet-Wide Impersonation Hunting)

Registered brands are automatically enrolled into **External Brand Watch** (`backend/src/external-watch.service.ts`), which continuously hunts **outside** the platform across public internet infrastructure—either on a recurring background schedule (default every `60` minutes) or on demand:

<div align="center">
  <img src="docs/assets/readme/external-watch-radar.svg" width="100%" alt="External Brand Watch Autonomous Internet Discovery and Corroboration Gate" />
</div>

### How External Watch Eliminates Both Blind Spots & Alert Fatigue

1. **Multi-Vector Discovery (`ct-log.client.ts` + `monitoring.ts`)**:
   - Queries **Certificate Transparency (`crt.sh`)** for newly issued TLS certificates matching brand stems.
   - Generates typosquat, homoglyph, and deceptive-affix (`-login`, `-verify`, `-secure`, `-support`) domain permutations and runs bounded **live public DNS resolution**—immediately discarding `NXDOMAIN` / unregistered domains and RFC1918 / loopback / reserved IPs.
   - Sweeps **Apple App Store**, **Google Play Store**, **Bluesky**, and **YouTube**, then enriches top suspects through **Google Safe Browsing** and **URLhaus**.
2. **Corroborating Abuse Signal Gate**:
   - **Official brand domains & verified assets** (`primary_domain`, `associated_domains`, verified `official_assets`) are excluded up front (`score = 0`).
   - **Bare similarity alone is never treated as fraud**: a domain with a similar name but zero corroborating abuse indicators (`DECEPTIVE_AFFIX`, `SUSPICIOUS_TLD`, `THREAT_INTEL_MATCH`, `PUBLISHER_MISMATCH`, `CREDENTIAL_HARVEST_INDICATOR`) is capped at `≤ 55` for quiet analyst review without triggering alarm spam.
   - **Corroborated impersonation** escalates into `external_watch_seen_assets`, opens a **Rulebook v2** detection record, creates an in-app alert, and dispatches a structured HTML + plain-text **Resend** alert to the brand's official `contact_email`.
3. **Strict Alert Deduplication & Human Control**:
   - `external_watch_notifications` enforces a unique `dedupe_key` so repeat scans of unchanged findings send **0 duplicate emails** (`deduplicated_alerts_skipped`).
   - `Find_out` **never** auto-submits external registrar/platform takedowns without explicit analyst action.

| Endpoint | Purpose |
| :--- | :--- |
| `GET /api/external-watch/overview` | Scheduler state, per-source telemetry, newly discovered / escalated external assets, and notification audit log. |
| `POST /api/external-watch/scan/:brandId` | Trigger an immediate internet-wide External Brand Watch scan for a specific brand. |
| `POST /api/external-watch/run-due` | Execute all due scheduled brand watches immediately. |
| `PATCH /api/external-watch/schedules/:brandId` | Configure `isEnabled`, `intervalMinutes` (`5–1440`), or `alertRiskThreshold` (`40–100`). |

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

<a id="brand-guard"></a>

## 🛡️ Brand Guard (Pre-Registration Impersonation Alerts via Resend)

Whenever an official brand registers its profile, it can set an **Official contact e-mail** (`contact_email`, or configure one later via `POST /api/brand-guard/brands/:brandId/contact`). If anyone subsequently attempts to register a confusingly similar name, alternate name, or look-alike domain (`PayPa1`, `paypa1-login.top`), **Brand Guard** intercepts the submission in real time:

<div align="center">
  <img src="docs/assets/readme/brand-guard-demo.svg" width="100%" alt="Brand Guard Pre-Registration Impersonation Interception and Resend Delivery" />
</div>

- **`GET /api/brand-guard/status`** — Reports whether `RESEND_API_KEY` e-mail delivery is live.
- **`POST /api/brand-guard/check`** — Evaluates `{ name, domain }` against all active brands and returns similarity percentages plus verdicts (`EXACT MATCH` · `LIKELY IMPERSONATION` · `LOOKALIKE`).
- **`POST /api/brand-guard/alert`** — Triggered by **Notify Official Brand** inside `BrandGuardPopup`: delivers a structured HTML + plain-text alert via **Resend** and writes an audit row to `impersonation_alerts`. Only marks `status = 'sent'` after Resend responds HTTP `2xx` with a `provider_message_id` (returns HTTP `503 not_configured` when `RESEND_API_KEY` is unset).
- **`GET /api/brand-guard/alerts`** — Returns auditable impersonation alert history (globally or filtered by `?brandId=...`).

```ini
# backend/.env (or Render Environment)
RESEND_API_KEY=re_...
RESEND_FROM_EMAIL=onboarding@resend.dev
RESEND_FROM_NAME=Find_out Brand Guard
BRAND_GUARD_SIMILARITY_THRESHOLD=0.72
```

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

<a id="ai-copilot"></a>

## 🤖 AI SOC Copilot & 15-Tool Autonomous Agent

The dashboard opens with **Find_out SOC Copilot** (`frontend/src/agent-chat.tsx`) wired to `backend/src/ai-agent/`. Before answering, the agent inspects live PostgreSQL state and real-time module diagnostics—**explicitly naming unconfigured or degraded modules** instead of guessing:

<div align="center">
  <img src="docs/assets/readme/ai-copilot-demo.svg" width="100%" alt="Find_out AI SOC Copilot Live Snapshot Chat and Honest Module Diagnostics" />
</div>

- **Dual-Engine Resilience**: Connects to any OpenAI-compatible gateway (`OPENAI_BASE_URL`, `OPENAI_API_KEY`, `OPENAI_MODEL`, automatic fallback across `OPENAI_FALLBACK_MODELS`, and automatic `Chat Completions → Responses API` transport fallback). When no key is configured—or if an upstream gateway fails—the copilot seamlessly answers via its **deterministic telemetry engine** and surfaces a transparent `notice` badge explaining why.
- **Trilingual Reasoning**: Responds natively in **English (`en`)**, **Hindi (`hi`)**, or **Telugu (`te`)**.

<details>
<summary><b>🛠️ View All 15 Live Agent Tools in <code>backend/src/ai-agent/tools.ts</code> (Click to expand)</b></summary>
<br />

| # | Tool Name | Mode | What It Executes |
| :-: | :--- | :---: | :--- |
| 1 | `system_diagnostics` | Read | Probes PostgreSQL, AI gateway, Gemini, URLhaus, Safe Browsing, YouTube, Bluesky, Apple Store, Google Play, logo/risk engines & i18n. |
| 2 | `list_brands` | Read | Lists registered brand profiles, primary domains, alternate names, and status. |
| 3 | `get_brand_overview` | Read | Loads a brand's verified/pending assets, latest scan status, and high-risk candidate counts. |
| 4 | `run_monitoring_scan` | Write | Executes a live social + mobile app store scan for a registered brand. |
| 5 | `list_findings` | Read | Queries discovered candidates filtered by brand, risk level, or exclusion state. |
| 6 | `findings_summary` | Read | Aggregates total, suspicious, high-risk, and excluded official counts. |
| 7 | `investigate_target` | Write | Runs a full URL/domain investigation (Safe Browsing, URLhaus, brand resemblance, heuristics, Gemini). |
| 8 | `get_investigation` | Read | Retrieves stored composite risk score, 5-factor breakdown, and plain-English evidence narrative. |
| 9 | `generate_lookalikes` | Read | Generates homoglyph, typosquat, bitsquat, and affix permutations for a brand + TLD. |
| 10 | `evaluate_lookalike` | Read | Scores a domain against a brand name and explains the exact impersonation technique. |
| 11 | `compare_logos` | Read | Computes 64-bit `8×8` perceptual average-hash similarity between official and suspect logos. |
| 12 | `list_alerts` | Read | Lists open/acknowledged security alerts across monitored brands. |
| 13 | `live_threat_feed` | Read | Pulls live exploited vulnerabilities from the **CISA KEV** catalog. |
| 14 | `complaint_delivery_status` | Read | Checks whether outbound SMTP or webhook takedown delivery is configured. |
| 15 | `draft_takedown_notice` | Write | Builds an evidence-backed registrar/platform abuse complaint draft from an investigation. |

</details>

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

<a id="rulebook-v2"></a>

## 🧾 Rulebook v2 Detection Records & 5-Factor Risk Engine

Every suspicious candidate is synchronized into a structured **Rulebook v2 Detection Record** carrying the five mandatory SOC fields—**Source**, **Suspected Asset**, **Plain-English Evidence**, **Similarity/Risk Score**, and **Status**—paired with a `0–100` coverage-aware risk breakdown:

<div align="center">
  <img src="docs/assets/readme/detection-lifecycle.svg" width="100%" alt="Rulebook v2 Detection Lifecycle State Machine, 5-Factor Risk Gauge, and 8x8 Perceptual Logo Hash" />
</div>

### Key Rulebook v2 & Risk Guarantees

- **5-Factor Coverage-Aware Risk Engine (`backend/src/risk.ts`)**:
  - Weights **Brand & Hostname Resemblance (`34%`)**, **Threat Intelligence Feeds (`26%`)**, **AI Semantic Page Analysis (`16%`)**, **URL/Domain Heuristics (`12%`)**, and **Community Signals (`12%`)**.
  - Only **available** sources enter the weighted denominator; unconfigured feeds reduce `confidenceScore` instead of artificially pulling risk toward zero.
- **Full Audit Trail (`detection_record_events`)**: Every `POST /api/detection-records/:id/decision` records `actor` (`body.actor` or `x-analyst-name` header), `from_status`, `to_status`, `note`, and timestamp.
- **Verbatim Takedown Drafts (`GET /api/detection-records/:id/takedown-draft`)**: Generates ready-to-review abuse notices containing every stored plain-English evidence sentence verbatim.
- **One-Time High-Risk Alerts (`high_risk_alerts`)**: Unique `dedupe_key` guarantees high-risk records alert analysts once rather than spamming on every scan.

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

<a id="logo-intel"></a>

## 🖼️ Perceptual Logo Intelligence & Look-Alike Engine

- **4-Tier Real Brand Logo Streaming (`GET /api/intelligence/logo/brand/:brandId/image`)**:
  Resolves real brand logos in strict priority order: **uploaded verified logo bytes (`BYTEA`)** → **verified logo asset URL** → **brand `logo_url`** → **automatic primary-domain discovery** (`apple-touch-icon`, `icon`, `og:image`, `twitter:image`, web manifest). Streams bytes directly from the backend with SSRF-pinned HTTPS redirect validation (`safe-https.ts`), `sharp` pixel decoding, `X-Content-Type-Options: nosniff`, and 6-hour caching so hotlink blockers never break dashboard logos.
- **64-Bit `8×8` Perceptual Logo Hashing (`POST /api/intelligence/logo/compare`)**:
  Resizes decoded images to `8×8` greyscale via `sharp`, computes a 64-bit average hash (`aHash`), and measures Hamming similarity—catching re-encoded or resized app store icon clones while reporting `Not assessed` (never `0% match`) if an icon fails to download.
- **Unicode & Homoglyph Look-Alike Engine (`POST /api/intelligence/lookalike/generate` & `/evaluate`)**:
  Detects Cyrillic/Latin homoglyphs (`l → 1`, `o → 0`, `rn → m`), character swaps, omissions, insertions, and deceptive security affixes (`-login`, `-auth`, `-wallet`, `-support`).

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

## 🌏 Native Trilingual Support (`English · हिन्दी · తెలుగు`)

<div align="center">
  <img src="docs/assets/readme/trilingual-showcase.svg" width="100%" alt="Trilingual Support Showcase: English, Hindi, and Telugu with 286 Keys Parity" />
</div>

Switch languages live from the top navigation bar—every screen, risk badge, recovery checklist, and AI Copilot query supports **English (`en`)**, **Hindi (`hi`)**, and **Telugu (`te`)** with **286 / 286 translation keys** verified for 100% parity in `backend/tests/i18n.test.ts`.

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

<a id="quick-start"></a>

## ⚡ 60-Second Quick Start

### Option A — Instant Demo Server (Zero External Database Required!)

Boot the full production Express 5 backend + built React 19 UI on a single port (`http://localhost:5000`) backed by **PGlite** (real PostgreSQL compiled to WebAssembly), pre-seeded with **PayPal**, **GitHub**, and **Wikipedia** brands, candidates, and Rulebook v2 detection records:

```bash
# 1. Install dependencies
npm --prefix backend install && npm --prefix frontend install

# 2. (Optional) Configure AI Copilot / Resend / threat-intel keys
cp backend/.env.example backend/.env

# 3. Build frontend & launch single-origin demo server on http://localhost:5000
VITE_API_URL=/api npm --prefix frontend run build
npm --prefix backend run demo
```

### Option B — Full Local Development with PostgreSQL 16 (Docker)

```bash
# 1. Start PostgreSQL 16 Alpine container (port 5432, db: findout)
docker compose up -d

# 2. Configure backend/.env
cp backend/.env.example backend/.env
# Set DATABASE_URL=postgresql://findout:findout_dev_password@localhost:5432/findout

# 3. Start backend (:5000) and Vite frontend (:5173) — 28 tables initialize automatically!
npm run dev:backend
npm run dev:frontend
```

<details>
<summary><b>🔑 Complete Environment Variable Matrix (Click to expand)</b></summary>
<br />

All secrets live exclusively in **`backend/.env`** (never in `VITE_*` frontend variables). Every third-party integration is optional—unconfigured sources report `not_configured` rather than failing startup or faking clean results:

| Variable | Required? | Default / Example | Purpose |
| :--- | :---: | :--- | :--- |
| `DATABASE_URL` | Prod | `postgresql://...` | PostgreSQL connection string (not needed for `npm run demo`). |
| `DATABASE_SSL` | No | `false` (`true` recommended) | Enforces TLS on PostgreSQL connections. |
| `FRONTEND_URL` | No | `http://localhost:5173` | Comma-separated allowed CORS origins. |
| `OPENAI_BASE_URL` | Optional | `https://api.aicredits.in/v1` | OpenAI-compatible gateway for AI SOC Copilot. |
| `OPENAI_API_KEY` | Optional | `sk-...` | Gateway credential; falls back to deterministic copilot if unset. |
| `OPENAI_MODEL` | Optional | `anthropic/claude-sonnet-4.5` | Primary LLM model (+ `OPENAI_FALLBACK_MODELS`). |
| `RESEND_API_KEY` | Optional | `re_...` | Enables **Brand Guard** & **External Watch** email alerts via Resend. |
| `BRAND_GUARD_SIMILARITY_THRESHOLD` | Optional | `0.72` | Similarity cutoff (`0.3–1.0`) for pre-registration conflict popup. |
| `EXTERNAL_WATCH_SCHEDULER_ENABLED` | Optional | `true` | Enables autonomous periodic internet-wide brand scans. |
| `EXTERNAL_WATCH_DEFAULT_INTERVAL_MINUTES` | Optional | `60` | Default External Watch scan cadence per brand (`5–1440` min). |
| `GEMINI_API_KEY` | Optional | `AIza...` | Enables `gemini-2.5-flash` semantic page phishing analysis. |
| `GOOGLE_SAFE_BROWSING_API_KEY` | Optional | `AIza...` | Google Safe Browsing v4 URL reputation checks. |
| `URLHAUS_AUTH_KEY` | Optional | `...` | abuse.ch URLhaus malware URL lookup credential. |
| `BLUESKY_HANDLE` / `BLUESKY_APP_PASSWORD` | Optional | `user.bsky.social` | Authenticated Bluesky post/profile monitoring. |
| `YOUTUBE_API_KEY` | Optional | `AIza...` | YouTube Data API v3 channel & video impersonation search. |
| `SMTP_HOST` / `SMTP_USER` / `SMTP_PASS` | Optional | `smtp.example.com` | Verified outbound complaint delivery (or `COMPLAINT_WEBHOOK_URL`). |
| `ASSET_REGISTRY_ADMIN_KEY` | Optional | `>= 32 chars` | Timing-safe operator credential for brand updates & asset revocations. |

</details>

<details>
<summary><b>🗄️ View All 28 Auto-Initialized PostgreSQL Tables in <code>backend/src/schema.ts</code> (Click to expand)</b></summary>
<br />

| Domain | PostgreSQL Tables |
| :--- | :--- |
| **Brand Registry & Ownership Proof** | `brands`, `official_assets`, `exclusion_rules`, `asset_verification_challenges`, `asset_verification_events`, `official_asset_matches` |
| **Monitoring & Candidate Evidence** | `monitoring_jobs`, `monitoring_runs`, `discovered_candidates`, `candidate_evidence`, `risk_assessments` |
| **External Brand Watch** | `external_watch_schedules`, `external_watch_runs`, `external_watch_seen_assets`, `external_watch_notifications` |
| **Brand Guard (Resend)** | `impersonation_alerts` (+ `brands.contact_email`) |
| **Rulebook v2 Detection Workflow** | `detection_records`, `detection_record_events`, `high_risk_alerts` |
| **Deep URL Investigations** | `investigations`, `evidence_items`, `source_audit_logs` |
| **AI SOC Copilot** | `agent_runs`, `agent_messages` |
| **Response, Dossiers & Governance** | `complaints`, `alerts`, `reports`, `audit_logs` |

</details>

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

## 🔐 Security & Reliability Engineering

- **SSRF-Pinned Outbound HTTPS (`backend/src/safe-https.ts` & `url-safety.ts`)**: Resolves DNS before connecting, rejects loopback (`127.0.0.0/8`, `::1`), RFC1918 private ranges, link-local metadata (`169.254.169.254`), CGNAT, and multicast IPs, pins the resolved socket IP, and re-validates every redirect hop.
- **Cryptographic Ownership Gate (`backend/src/asset-proof.ts`)**: New assets start `PENDING_VERIFICATION`; client attempts to pass `is_verified: true` are rejected with **`HTTP 403 SELF_APPROVAL_FORBIDDEN`**. Exclusions activate only after DNS TXT or HTTPS `.well-known` challenge verification.
- **Timing-Safe Operator Auth**: Administrative registry mutations validate `x-registry-admin-key` via `crypto.timingSafeEqual` over `SHA-256` digests.
- **Hardened Express 5 Middleware**: Strict origin-allowlist CORS, per-window rate limiters (`120 req/min` global, `60 req/min` write decisions, `20 req/min` AI agent), `X-Content-Type-Options: nosniff`, bounded payload sizes, and Zod environment validation at boot.

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

<a id="deploy"></a>

## 🚀 Cloud Deployment (Vercel + Render)

| Tier | Platform | Config File | Production Target |
| :--- | :--- | :--- | :--- |
| **Frontend SPA** | **Vercel** | [`vercel.json`](vercel.json) | [`https://findout-henna.vercel.app`](https://findout-henna.vercel.app) (`frontend/dist`) |
| **Express 5 API** | **Render** | [`render.yaml`](render.yaml) | `find-out-api` (`rootDir: backend`, healthcheck `/api/health`) |

1. **Deploy API on Render**: Choose **New + → Blueprint** in Render and connect this repository. Supply `DATABASE_URL` (use a TLS-enabled PostgreSQL endpoint with `DATABASE_SSL=true` whenever possible) and any optional integration keys (`OPENAI_API_KEY`, `RESEND_API_KEY`, `GEMINI_API_KEY`, etc.) in Render's dashboard—never commit `.env` files.
2. **Deploy Frontend on Vercel**: Import the repository with root `./`. `vercel.json` builds the workspace and serves `frontend/dist`. Set `VITE_API_URL` to `<your-render-url>/api` if using a custom Render URL, and match `FRONTEND_URL` in Render for CORS.
3. **Verify Live Connectivity**: Open `<Render URL>/api/health` and check `GET /api/agent/diagnostics?deep=0` from the dashboard copilot.

<img src="docs/assets/readme/section-divider.svg" width="100%" alt="" />

<a id="verify"></a>

## 🧪 Verification & Continuous Integration

Every push and pull request runs the 3-job GitHub Actions pipeline in [`.github/workflows/ci.yml`](.github/workflows/ci.yml). Run the exact same verification suite locally:

```bash
# 1. Type-check & compile backend + run all 174 unit/integration tests across 33 files (real Postgres via PGlite)
cd backend && npm run build && npx vitest run --root ..

# 2. Run the 3 end-to-end HTTP smoke harnesses (Core E2E + Brand Guard + External Brand Watch)
npm run e2e
npm run smoke:brand-guard
npm run smoke:external-watch

# 3. Type-check, build production React bundle & run 20 live jsdom UI checks
cd ../frontend && npm run typecheck && VITE_API_URL=/api npx vite build
# (With backend demo server running on :5000)
node scripts/ui-smoke.cjs http://127.0.0.1:5000
```

| Verification Suite | Scope | Checks |
| :--- | :--- | :---: |
| **`vitest run --root ..`** | Schema migrations, Noisy-OR risk, official asset exclusion, look-alikes, `8×8` logo hash, Brand Guard, External Watch, AI fallback, CORS/SSRF, i18n parity | **174 tests · 33 files** |
| **`npm run e2e`** | Full lifecycle: brand → asset → scan → findings → investigation → logo → AI agent → complaint → report → Rulebook v2 → CISA feed | **28 HTTP checks** |
| **`npm run smoke:brand-guard`** | Official brand registration → look-alike conflict detection → Resend alert delivery → audit log & negative paths | **End-to-End Pass** |
| **`npm run smoke:external-watch`** | Auto-enrollment → `crt.sh` discovery → official domain exclusion → corroboration cap (`≤ 55`) → Resend alert + repeat-scan deduplication | **End-to-End Pass** |
| **`ui-smoke.cjs`** | Mounts real React 19 bundle in `jsdom` against live API: copilot chat, streamed `<img>` logos, Rulebook v2 fields, risk gauge & recovery checklist | **20 UI checks** |

<br />

<div align="center">

## 👨‍💻 Developer & License

Built with precision by **[Pandrala Dharma Kovidh](https://github.com/pandraladharmakovid-cyber)** · Digital Risk Protection — Social, App & Domain Intelligence.  
Available for educational and hackathon evaluation purposes; add a formal open-source or commercial license before external redistribution.

<br />

<img src="docs/assets/readme/footer-wave.svg" width="100%" alt="Find_out Animated Wave Footer" />

</div>
