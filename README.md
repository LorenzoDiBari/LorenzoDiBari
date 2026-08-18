# Lorenzo Di Bari

**Full-stack developer — Rust · Angular · PostgreSQL**<br>
Padua, Italy 🇮🇹 · Building production systems for telecom, public safety and events

---

I write backends in **Rust (Axum + sqlx)** and frontends in **Angular 21** / **React 19**, on
**PostgreSQL**. Almost everything I build is multi-tenant, ships behind real authentication, and
is used by someone who is not me — which is the part that makes it interesting.

I'm currently a full-stack developer at **Glik SRL**, working on telco data platforms and the
internal tooling around them. Before that I spent nearly two years at **SIA Informatica** building
a web-application framework in Angular + C#/.NET.

> Most of my work lives in private repositories, so the contribution graph is greener than the
> repo list suggests. Here's what's actually behind it.

---

## What I'm building

### 🚗 ANPR Platform — automatic number-plate recognition
*Rust · Axum · Angular · PostgreSQL · ONNX Runtime · ~17.5k LOC Rust + ~29k LOC frontend*

A plate-recognition runtime for municipalities and law enforcement, plus a separate licensing
console that gates which feature modules each deployment may run.

- Atomic detection pipeline — one API-key-authenticated endpoint updates parking, evaluates alert
  rules and dispatches webhooks **inside a single transaction**.
- Real-time **WebSocket broadcast** over a Tokio broadcast channel; 11 typed event kinds.
- **GDPR retention worker** with three per-module strategies: `DELETE`, `ANONYMIZE`, `AGGREGATE_ONLY`.
- Webhooks signed **HMAC-SHA256**; webhook secrets encrypted at rest with **AES-256-GCM**.
- PostgreSQL with **monthly partitioning** + materialized views; ~50 tables.
- Optional vision module — **YOLOv8 via ONNX Runtime**, gated behind a Cargo feature *and* an env
  flag, so the binary doesn't carry the runtime unless you ask for it.
- Licensing over HTTP with HMAC-signed requests, a last-known-good cache, and per-installation
  rate limiting — a network blip must never brick a customer's installation.

### 📞 Filo — config-driven telecom CRM *(designed and built at Glik)*
*Java 21 · Spring Boot 3.5 · React 19 · Vite · Capacitor · PostgreSQL 17 + pgvector · ~11.6k LOC Java + ~30k LOC TS/TSX*

An installable PWA (wrapped with Capacitor for native iOS/Android) over a Spring Boot backend.

- **The entire UI is data.** Grids, forms, kanban, calendar and map screens all render from database
  configuration plus DB views — adding a screen means adding config rows and registering the string
  keys it references, not writing a page component.
- Server-side pagination, filtering and sorting pushed down to SQL; every business write goes through
  a single CRUD endpoint that dispatches to the menu's stored procedure.
- **pgvector** semantic search across configured entities.
- Auth is real: production is SSO-only (Google OIDC through a backend-for-frontend), with a
  username/password path kept for local development.
- Outbound proxy aggregating four live telecom coverage providers behind one interface.

### 📊 DASH — Retell → BigQuery warehouse *(team project @ Glik)*
*Python · FastAPI · BigQuery · Cloud Run · ~15k LOC*

A data + operations stack: an hourly ingest job pulling call data into BigQuery, and a private
web app turning those calls into a callback queue, appointments register, blacklist and campaign
analytics. Outcome classification is **pure SQL — zero AI tokens** — with two AI-assisted engines
layered on top for prompt improvement and purchase-intent signals. Built with two colleagues;
~140 of the ~280 commits are mine.

### 🧪 A 7-project Rust + Angular monorepo *(personal R&D, ~363k LOC)*

Where I go deep on things production work doesn't leave room for:

| Project | What it explores |
|---|---|
| **home-projects** | WebGPU/WGSL compute shaders for image processing with a WebGL → Canvas 2D fallback chain; a browser CAD kernel in Rust/WASM; in-browser Whisper transcription; multi-LLM consensus trading with Half-Kelly position sizing over pgvector trade memory |
| **party-crm** | Event CRM — Rust + Angular, WhatsApp bridge, local LLM, PDF quote generation; 48 migrations |
| **fpa-platform** | Italian financial planning & analysis — `rust_decimal` money throughout (never `f64` on a money column), soft-delete-only ledger, strict `company_id` tenant scoping |
| **relay** | Tauri 2 desktop client unifying Webex/Gmail/WhatsApp, with a local Gemma model running under llama.cpp |
| **scout-manager** | Group management for an Italian scout association — 6-container stack, parent portal, Web Push |
| **robot-lawn-mower** | ROS2 Humble + Rust on a Jetson: SLAM, Nav2, a SegFormer grass mask, and a **blade-safety gate that defaults OFF** and requires six independent conditions to enable |

---

## How I work

The invariants I hold code to — these are enforced in review, not aspirational:

- **No `unwrap()` / `expect()` in request handlers.** Errors are a `thiserror` `AppError` that
  implements `IntoResponse`. A malformed request is a 400, not a panicked worker thread.
- **Compile-time-checked SQL.** `sqlx` macros with `SQLX_OFFLINE`, so a wrong column name fails
  the build — and CI builds the backend without a live database.
- **Multi-tenancy is a query invariant**, not a convention: every read is scoped
  (`WHERE company_id = $1 AND deleted_at IS NULL`). Ledger and domain rows are **soft-delete only**.
- **Modern Angular, no legacy escape hatches** — signals, `inject()`, `@if`/`@for`. No `*ngIf`,
  no `ngClass`, no `NgModule`.
- **Comments explain *why*, never *what*.** The code already says what it does.
- **Safety gates are default-deny and never widened** — the mower's blade, the trader's fee gate,
  the ANPR license check. If an input is stale, the gate closes; there is no bypass flag.

---

## Stack

**Languages** Rust · TypeScript · Java · Python · C# · SQL · Kotlin<br>
**Backend** Axum · sqlx · Spring Boot · FastAPI · .NET<br>
**Frontend** Angular 21 · React 19 · Tailwind · Capacitor · Tauri 2<br>
**Data** PostgreSQL · pgvector · BigQuery · Flyway<br>
**Infra & ML** Docker · Cloud Run · Caddy · ROS2 · ONNX Runtime · llama.cpp

---

## Outside the editor

Volunteering is not a footnote for me — it's most of my week outside work.

- 🏕️ **AGESCI scout leader** (Reparto E/G, 12–16 year olds) since 2024, after 12 years as a scout
  myself. Planning a year of activities for a couple of dozen teenagers is the best project
  management training I've had.
- 🏊 **[Anpha](https://www.anpha.it/)** — since 2023 I help disabled people learn to swim,
  communicate and feel safe in the water.
- 🌍 **Angelo in Africa ODV** — supporting infrastructure projects in Ethiopia.

Otherwise: building PCs, Raspberry Pi projects, photography, hiking and cycling.

---

## Reach me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Lorenzo%20Di%20Bari-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lorenzo-di-bari-303746349/)
[![Email](https://img.shields.io/badge/Email-lorenzo.dibari%40outlook.it-EA4335?style=flat-square&logo=maildotru&logoColor=white)](mailto:lorenzo.dibari@outlook.it)

*Italian (native) · English B2, Cambridge certified · Spanish A2*
