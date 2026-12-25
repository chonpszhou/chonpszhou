<p align="center">
  <img src="banner.svg" width="100%" alt="Paddy Zhou"/>
</p>

<p align="center">
  <a href="https://github.com/chonpszhou/xingchen-quant-os"><img src="https://img.shields.io/badge/Data%20Engineer-Pipelines%20%26%20Data%20Quality-0EA5E9" alt="Data Engineer"/></a>
  <a href="https://github.com/chonpszhou/xingchen-quant-os"><img src="https://img.shields.io/badge/Python-3.12-3776AB" alt="Python"/></a>
  <a href="https://github.com/chonpszhou/cnki-research-helper"><img src="https://img.shields.io/badge/REST%20API-FastAPI-009688" alt="FastAPI"/></a>
  <a href="https://github.com/chonpszhou/workbuddy-chatcut-mcp"><img src="https://img.shields.io/badge/MCP-OAuth2%20%2B%20PKCE-8B5CF6" alt="MCP"/></a>
  <a href="https://img.shields.io/badge/English-README-lightgrey" alt="English"/>
</p>

---

### 👋 Hi, I'm Paddy

**Data engineer based in Beijing.** I build the pipelines that turn messy operational evidence into validated, auditable records — and I write the tooling that runs them.

Day job: **Project Manager, Carbon Asset Management at CHN ENERGY** — carbon accounting, China ETS compliance and data governance for group subsidiaries across power, coal, chemicals and transport.

Off-hours: 🍲 cooking for friends · ⛺ hiking · 🚴 city cycling · 🎨 exhibitions · 🎲 board games · ✈️ trips that start on a whim.

---

### 🛠 Selected work

| Project | What it is | Highlights |
| --- | --- | --- |
| [**xingchen-quant-os**](https://github.com/chonpszhou/xingchen-quant-os) | Multi-market research and paper-trading platform | Data layer with automatic source fallback across six markets, SQLite trade ledger, walk-forward backtests gated on out-of-sample results, launchd / Docker scheduling, zero-JS dashboard |
| [**cnki-research-helper**](https://github.com/chonpszhou/cnki-research-helper) | Batch research-paper ingestion service | Chrome DevTools Protocol proxy → FastAPI REST service (13★); search, metadata extraction and PDF retrieval over HTTP |
| [**ordos-coal-platform**](https://github.com/chonpszhou/ordos-coal-platform) | Data architecture for a coal trading & decision platform | Minimal field dictionary, raw / canonical / persistent zones, immutable computation snapshots, field-level authorisation with audit trail, environment isolation |
| [**workbuddy-chatcut-mcp**](https://github.com/chonpszhou/workbuddy-chatcut-mcp) | MCP integration with OAuth2 + PKCE | Credential and config templates, operation manual, CI secret scanning so no token reaches git |
| [**chatcut-by-openclaw**](https://github.com/chonpszhou/chatcut-by-openclaw) | Tutorial library for driving an MCP video editor | 53 tools documented, 8 worked examples, 6 write-ups |
| [**paddy-helper**](https://github.com/chonpszhou/paddy-helper) | WeChat mini program for organising group events | Full stack on WeChat Cloud (cloud functions + database + storage), shipped end to end |

---

### 📌 Data engineering highlights

- **Evidence ingestion at scale** — built the pipeline behind an annual carbon inventory: 42 document types, a three-tier matcher (reference table → equipment-ID path routing → type fallback), 786 of 890 inventory rows written automatically, and the 104 rows with no matching evidence routed to a remediation list instead of being dropped.
- **Multi-source reconciliation** — four source systems (progress sheet, travel detail, expense ledger, general ledger) across four accounting definitions; one command reproduces the published table row for row (799/799).
- **Contracts before code** — field definitions that carry source id, authorisation reference, raw value with unit, delivery basis, event time vs ingestion time, revision number and data status; original values are never overwritten, standardised values live beside them.
- **Traceable by construction** — every reported figure resolves to a source record → immutable snapshot → calculation rule; missing values, outliers and comparability are gated by rule, not by hope.
- **Shipped and scheduled** — FastAPI services, REST endpoints, SQLite ledgers, launchd / Docker cron schedules, Git versioning, CI secret scanning.

---

### 🧰 Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB" alt="Python"/>
  <img src="https://img.shields.io/badge/SQL-SQLite%20%2F%20PostgreSQL-4479A1" alt="SQL"/>
  <img src="https://img.shields.io/badge/FastAPI-REST%20API-009688" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Docker-compose%20%2F%20cron-2496ED" alt="Docker"/>
  <img src="https://img.shields.io/badge/Node.js-CDP%20proxy-339933" alt="Node.js"/>
  <img src="https://img.shields.io/badge/MCP-Model%20Context%20Protocol-8B5CF6" alt="MCP"/>
  <img src="https://img.shields.io/badge/Git-versioning-F05032" alt="Git"/>
  <img src="https://img.shields.io/badge/WeChat%20Cloud-miniprogram-07C160" alt="WeChat Cloud"/>
</p>

**Domain:** carbon accounting and inventory · China ETS compliance · allowances and CCER · coal, power and emissions data semantics

---

### 📊 GitHub

<p align="center">
  <img src="https://img.shields.io/github/followers/chonpszhou?style=for-the-badge&label=Followers&color=0EA5E9" alt="Followers"/>
  <img src="https://img.shields.io/github/last-commit/chonpszhou/xingchen-quant-os?style=for-the-badge&label=Last%20Commit&color=34D399" alt="Last Commit"/>
  <img src="https://img.shields.io/github/stars/chonpszhou/cnki-research-helper?style=for-the-badge&label=cnki-research-helper%20%E2%AD%90&color=F59E0B" alt="Stars"/>
  <img src="https://img.shields.io/github/stars/chonpszhou/xingchen-quant-os?style=for-the-badge&label=xingchen-quant-os%20%E2%AD%90&color=7C3AED" alt="Stars"/>
</p>

---

### 🌐 Elsewhere

- 💼 [LinkedIn](https://linkedin.com/in/paddyzhou) — professional profile
- 📮 Resume available on request
- 🌐 [Paddy Helper site](https://chonpszhou.github.io/paddy-helper/) — landing page for the mini program

---

<p align="center">

English · <a href="./README.zh.md">中文</a>

</p>
