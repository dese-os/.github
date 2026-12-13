<div align="center">

<img src="https://raw.githubusercontent.com/dese-os/.github/main/assets/dese-os-logo.svg" width="88" height="88" alt="DESE OS Logo" />

# DESE OS

**AI-Native Multi-Tenant Operations & ERP/CRM Platform**

[![Website](https://img.shields.io/badge/deseos.cloud-1E4D3B?style=flat-square&logo=googlechrome&logoColor=F3EDE2)](https://deseos.cloud)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-E8A33D?style=flat-square&logoColor=101B16)](https://deseos.cloud/demo)
[![Contact](https://img.shields.io/badge/info%40deseos.cloud-101B16?style=flat-square&logo=maildotru&logoColor=F3EDE2)](mailto:info@deseos.cloud)

</div>

---

### About DESE OS

**DESE OS** is a multi-tenant, AI-native operating system engineered for field-service, technical contracting, and modern SMEs. It unifies customer operations, finance & e-Invoice workflows, inventory & RFQ management, real-time messaging/voice, and customer portals under a single high-performance architecture.

```mermaid
flowchart LR
  subgraph Platform["DESE OS Platform"]
    Web["Next.js Web Suite\n(Office · Field · Portal · Admin)"]
    Mobile["Android Field & Voice Client\n(Kotlin)"]
    Rust["Rust Core Workspace\n(API · Worker · AI Gateway)"]
    DB["PostgreSQL 17\n(Strict Multi-Tenant RLS)"]
  end

  subgraph Autonomy["Agentic Engineering Layer"]
    Harness["DESE Harness\n(Policy · Budget Shield · MCP)"]
    Brain["DESE Brain\n(Knowledge · Runbooks · Audits)"]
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
- **Security & Privacy:** Core production repositories are maintained privately; inquiries welcome at **info@deseos.cloud**.

<div align="center">
  <sub>Founded by <a href="https://github.com/tlgselvi">Tolga Selvi</a> · <a href="https://deseos.cloud">deseos.cloud</a></sub>
</div>
