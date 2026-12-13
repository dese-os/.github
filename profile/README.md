<div align="center">

<img src="https://raw.githubusercontent.com/dese-os/.github/main/assets/dese-os-logo.svg" width="84" height="84" alt="DESE OS" />

# DESE OS

**AI-Native Multi-Tenant Operations & ERP/CRM Platform**

[![Website](https://img.shields.io/badge/deseos.cloud-1E4D3B?style=flat-square)](https://deseos.cloud)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-E8A33D?style=flat-square)](https://deseos.cloud/demo)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-DESE%20OS-0A66C2?style=flat-square)](https://www.linkedin.com/company/dese-os/)
[![Contact](https://img.shields.io/badge/info%40deseos.cloud-101B16?style=flat-square)](mailto:info@deseos.cloud)

</div>

---

### Overview

**DESE OS** is a multi-tenant, AI-native operating system engineered for field-service, technical contracting, and modern SMEs. It unifies customer operations, finance & e-Invoice workflows, inventory & RFQ management, real-time messaging/voice, and customer portals on a single high-performance architecture.

```mermaid
flowchart LR
  subgraph Platform["DESE OS Platform"]
    Web["Next.js Web Suite<br/>Office · Field · Portal · Admin"]
    Mobile["Android Field & Voice Client<br/>Kotlin"]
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

---

### Core Architecture

| Layer | Responsibility | Stack |
| --- | --- | --- |
| **DESE OS Platform** | Multi-tenant SaaS core — CRM, field service, finance/e-Invoice, stock & RFQ, customer portal | Rust, SQLx, PostgreSQL 17 (RLS), Next.js, TypeScript |
| **DESE Harness** | Deterministic policy & budget shield, multi-provider AI orchestration, MCP runtime | Rust, TypeScript, MCP |
| **DESE Field Mobile** | Companion mobile app & real-time voice interface for field technicians | Kotlin, Android SDK |
| **DESE Brain** | Institutional memory graph, architectural decisions, runbooks & verification trails | Local-First Knowledge Engine |

---

### Engineering Standards

- **Strict Multi-Tenant Isolation:** Row-Level Security (RLS) enforced at the database layer with zero-trust credential hygiene.
- **Deterministic Verification:** Contract-first OpenAPI schemas, reversible SQL migrations, and automated quality gates.
- **Security & Responsible Disclosure:** Production repositories are maintained privately. See our [Security Policy](https://github.com/dese-os/.github/blob/main/SECURITY.md) or reach us at **info@deseos.cloud**.

<div align="center">
  <sub>Founded by <a href="https://github.com/tlgselvi">Tolga Selvi</a> · <a href="https://www.linkedin.com/in/tolgaselvi/">LinkedIn</a> · <a href="https://deseos.cloud">deseos.cloud</a></sub>
</div>