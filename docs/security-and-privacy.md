# LogBook Institution Security & Tenant Isolation

- **One Authorization Surface:** Go API owns all SQL and business-rule enforcement; frontend clients cannot bypass API middleware.
- **Database-Enforced Multi-Tenancy:** Every table carries `org_id` with PostgreSQL 16 Row-Level Security and explicit tenant-scoped repository queries.
- **Negative Capability Verification:** Permission suites assert both permitted roles and unauthorized denials.
- **Planned Field-Level Score Encryption:** Protects sensitive academic score records alongside institutional privacy governance.

Report security issues privately to **[info@syedsystems.dev](mailto:info@syedsystems.dev)** (48-business-hour SLA).
