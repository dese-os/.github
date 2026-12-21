<div align="center">

<img src="https://raw.githubusercontent.com/dese-os/.github/main/assets/dese-os-logo.svg" width="84" height="84" alt="DESE OS" />

# DESE OS

**AI-Native Multi-Tenant Operations & ERP/CRM Platform**  
*Saha, teknik servis, inşaat ve hizmet KOBİ'leri için uçtan uca yapay zekâ destekli işletim sistemi.*

[![Website](https://img.shields.io/badge/deseos.cloud-1E4D3B?style=flat-square)](https://deseos.cloud)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-E8A33D?style=flat-square)](https://app.deseos.cloud/demo?rol=ofis)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-DESE%20OS-0A66C2?style=flat-square)](https://www.linkedin.com/company/dese-os/)
[![Contact](https://img.shields.io/badge/merhaba%40deseos.cloud-101B16?style=flat-square)](mailto:merhaba@deseos.cloud)

</div>

---

### Vision & Mission

- **Mission:** Unify fragmented field and office workflows—CRM, quoting, price-masked mobile field operations, customer portals, e-invoicing, and 24/7 AI communication—inside a single, secure, database-isolated platform.
- **Vision:** Build the unified digital operating backbone and trusted service standard for the physical field-services economy.
- **Türkçe Özet:** Dağınık Excel tabloları, kaybolan mesajlar ve ayrı programlar arasında bölünen ofis ve saha işlerini; müşteri takibinden teklife, fiyatsız mobil sahadan müşteri portalına ve ön muhasebeye kadar tek, güvenli çekirdekte toplar.

---

### Real-World Validation ("Customer Zero")

Before opening to multi-tenant commercial use, **DESE OS** was engineered and validated live with its first tenant, **Poolfab** (*DESE Havuz* — our official engineering and pool brand), grounded in **18 years of field-service and commercial leadership**. Today, the platform operates in live multi-tenant production across separate sectors with strict database-level tenant isolation.

> **Advisory:** **M. Tahir Ertüzün** — *Chief CRM & Enterprise Strategy Advisor* (Deutsche Schule Istanbul & METU; former Regional Manager at Philips Netherlands, EVP at Telsim, CEO/GM at Rumeli Telekom).

---

### Platform Ecosystem & Recent Milestones

- **Multi-Tenant Onboarding Center:** Self-serve tenant provisioning and guided 15-minute setup flow.
- **Simplified 9-Column Workspace:** Streamlined office navigation, vertical settings center, and Turkish/English UX parity.
- **Price-Masked Field Mobile Suite:** Companion Android apps for field teams and real-time voice operations, keeping office margins and supplier costs isolated from field views.
- **360° Security & Isolation Verification:** Strict PostgreSQL 17 Row-Level Security (RLS) verified across tenants and personal-line isolation policies.
- **Global Startup Ecosystem Backing:** Selected for multiple global cloud, real-time voice, observability, search, and AI startup programs supporting production reliability and scale.

---

### Core Architecture

```mermaid
flowchart LR
  subgraph Platform["DESE OS Platform"]
    Web["Next.js Web Suite<br/>Office · Field · Portal · Admin"]
    Mobile["Android Field & Voice Apps<br/>Kotlin"]
    Rust["Rust Core Workspace<br/>API · Worker · AI Gateway"]
    DB["PostgreSQL 17<br/>Strict Multi-Tenant RLS"]
  end

  subgraph Autonomy["Agentic Engineering Layer"]
    Harness["DESE Harness<br/>Policy · Budget Shield · MCP"]
    Brain["DESE Brain<br/>Knowledge · Runbooks · Audits"]
  end

  Web --> Rust
  Mobile --> Rust
  Rust --> DB
  Harness --> Platform
  Brain --> Harness
```

| Layer | Responsibility | Stack |
| --- | --- | --- |
| **DESE OS Platform** | Multi-tenant SaaS core — CRM, field service, finance/e-Invoice, stock & RFQ, customer portal | Rust, SQLx, PostgreSQL 17 (RLS), Next.js, TypeScript |
| **DESE Harness** | Deterministic policy & budget shield, multi-provider AI orchestration, MCP runtime | Rust, TypeScript, MCP |
| **DESE Field Mobile** | Companion mobile apps & real-time voice interface for field technicians | Kotlin, Android SDK |
| **DESE Brain** | Institutional memory graph, architectural decisions, runbooks & verification trails | Local-First Knowledge Engine |

---

### Engineering Standards

- **Strict Multi-Tenant Isolation:** Row-Level Security (RLS) enforced at the database layer with zero-trust credential hygiene.
- **Deterministic Verification:** Contract-first OpenAPI schemas, reversible SQL migrations, and automated quality gates.
- **Security & Responsible Disclosure:** Production repositories are maintained privately. See our [Security Policy](https://github.com/dese-os/.github/blob/main/SECURITY.md) or email **info@deseos.cloud** (`[SECURITY]`).

<div align="center">
  <sub>Founded by <a href="https://github.com/tlgselvi">Tolga Selvi</a> · <a href="https://www.linkedin.com/in/tolgaselvi/">LinkedIn</a> · <a href="https://deseos.cloud">deseos.cloud</a> · <a href="mailto:merhaba@deseos.cloud">merhaba@deseos.cloud</a></sub>
</div>
