<div align="center">
  <br />
  <a href="https://syed-systems.github.io/products/logbook-institution/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/logbook-institution-logo.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/brand/logbook-institution-logo.svg" />
      <img src="./assets/brand/logbook-institution-logo.svg" alt="LogBook Institution — University LMS & Academic ERP by Syed Systems" width="240" />
    </picture>
  </a>
  <p><strong>Multi-tenant university LMS and academic ERP built on a single static Go API, Next.js App Router, and PostgreSQL 16 Row-Level Security.</strong></p>
  <p>
    <strong><a href="https://syed-systems.github.io/products/logbook-institution/">Official Product Page</a></strong> &middot;
    <a href="https://syed-systems.github.io/products/logbook-institution/">GitHub Pages Showcase</a> &middot;
    <a href="./docs/features.md">Capabilities</a> &middot;
    <a href="./docs/architecture.md">Architecture</a> &middot;
    <a href="./docs/security-and-privacy.md">Security</a> &middot;
    <a href="./docs/faq.md">FAQ</a> &middot;
    <a href="./llms.txt">llms.txt</a>
  </p>
  <br />
</div>

## What Is LogBook Institution?

**LogBook Institution** is a multi-tenant university Learning Management System (LMS) and academic ERP under active development by **[Syed Systems](https://syedsystems.dev)** (division of **SMCTi**). Distinct from **LogBook** (the live individual professor PWA at `logbook.syedsystems.dev`), LogBook Institution combines a single static **Go** API binary (`chi v5`, `pgx v5`), **Next.js App Router**, and **PostgreSQL 16 Row-Level Security** to deliver comprehensive Moodle-class institutional workflows—plus offline-first grading, field-level score encryption, OBE/accreditation reporting, finance, and timetable generation—on modest 4 GB campus VMs.

> **Product Distinction:** **LogBook Institution** (Go + Next.js university LMS/ERP in active development) is a separate product from **[LogBook](https://github.com/Syed-Systems/logbook-public)** (`logbook.syedsystems.dev`, live individual professor gradebook & attendance PWA).

## Official Destinations

| Resource | Destination | Notes |
| :--- | :--- | :--- |
| **Official Product Link** | **[https://syed-systems.github.io/products/logbook-institution/](https://syed-systems.github.io/products/logbook-institution/)** | Status: **Active Development** |
| **GitHub Pages Showcase** | **[https://syed-systems.github.io/products/logbook-institution/](https://syed-systems.github.io/products/logbook-institution/)** | Static SSR overview with Schema.org JSON-LD. |
| **Parent Company Hub** | **[syedsystems.dev](https://syedsystems.dev)** &middot; **[Syed-Systems Org](https://github.com/Syed-Systems)** | Corporate disclosures (SMCTi), services, and sibling products. |
| **Source Code Policy** | Proprietary ([Syed Systems](https://syedsystems.dev)) | Public repository for verified documentation, architecture boundaries, compliance posture, and issue tracking. |

---

## Problems Solved & Design Priorities

- **Bloated legacy PHP LMS deployments on campus servers:** Replaces 57,000+ PHP files and heavy Moodle runtimes with a single compiled Go static binary engineered to survive a 4 GB campus VM.
- **Intermittent university campus connectivity:** Designed around offline-first grading and attendance workflows that sync cleanly when connections recover.
- **Multi-campus & white-label tenancy without instance sprawl:** Every PostgreSQL 16 table carries `org_id` enforced by Row-Level Security derived strictly from verified JWT claims.
- **Missing OBE, accreditation & academic ERP workflows:** Integrates Outcome-Based Education (OBE) reporting, accreditation exports, finance, and timetable generation alongside core LMS teaching modules.

---

## Documentation Index

- [`docs/features.md`](./docs/features.md) — Core capabilities and scope
- [`docs/architecture.md`](./docs/architecture.md) — System boundaries and technical stack
- [`docs/security-and-privacy.md`](./docs/security-and-privacy.md) — Security, privacy, and operational safeguards
- [`docs/faq.md`](./docs/faq.md) — Frequently asked questions
- [`llms.txt`](./llms.txt) & [`llms-full.txt`](./llms-full.txt) — Machine-readable summaries for AI search and assistants
- [`ROADMAP.md`](./ROADMAP.md) &middot; [`CHANGELOG.md`](./CHANGELOG.md) &middot; [`SECURITY.md`](./SECURITY.md) &middot; [`NOTICE.md`](./NOTICE.md)

---

## Corporate Operator & Contact

**LogBook Institution** is engineered by **[Syed Systems](https://syedsystems.dev)**, the internal technology and engineering consultancy division of **Syed Monsur Construction Technology & ideas Ltd. (SMCTi)**, Dhaka, Bangladesh.

- Inquiries & Pilot Scoping: [https://syedsystems.dev/request-demo](https://syedsystems.dev/request-demo) &middot; [info@syedsystems.dev](mailto:info@syedsystems.dev)
- Corporate & Legal: [Corporate Information](https://syedsystems.dev/company/corporate-information) &middot; [Privacy Policy](https://syedsystems.dev/privacy) &middot; [Terms of Service](https://syedsystems.dev/terms) &middot; [Compliance Hub](https://syed-systems.github.io/legal/)
