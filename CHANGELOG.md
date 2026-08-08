# Changelog

All notable changes to the Smart Channels Enterprise Inventory Platform.
Format based on [Keep a Changelog](https://keepachangelog.com/); this project uses [Semantic Versioning](https://semver.org/).

---

## [1.0.0] — 2026-07-24

Milestone 1 — General Availability. Independently reviewed and approved (88/100). First production release.

### Added — Platform foundation (Phase 2.0 / 2.0.5)
- Fail-fast environment validation, structured JSON logging (pino) with request/correlation/user IDs, request-correlation middleware, global error envelope, rate-limiting guard, health endpoint.
- Engineering Baseline (framework/tool versions), dependency lock, bootstrap guide, operational checklist — tagged `engineering-baseline-v1.0`.

### Added — Authentication & Authorization (Phase 2.1)
- Session-token authentication (opaque tokens, SHA-256-hashed at rest; not JWT): login, logout, refresh, password recovery, email verification, session management.
- Centralized RBAC (DEC-030): global `AuthGuard` + `PermissionsGuard`; 6 fixed roles (DEC-024); `@RequirePermission` on every protected route.

### Added — Settings (Phase 2.2)
- Company/system settings, user management, roles & permissions, email configuration.

### Added — Catalog (Phase 2.3)
- Product master data: categories, brands, manufacturers, product types/models, units of measure, product attributes.
- Auto **SKU generation** (`SKC-######`, sequential, taxonomy-independent), **barcode generation** (value = SKU), product images/attachments architecture, product lifecycle (Active/Discontinued/Archived — never hard-deleted, DEC-014).
- CSV product import pipeline; search / filter / pagination.
- Cross-cutting infrastructure built as genuine prerequisites: append-only hash-chained **Audit log** with independent verification (DEC-068), **Transactional Outbox** eventing (DEC-064), **Zero-Trust File Security** (fail-closed, DEC-067).
- **Real data:** 127 Smart Channels product models imported and verified.

### Added — Inventory (Phase 2.4)
- Warehouse/location hierarchy (DEC-006/007), data-driven custody model (DEC-008).
- **StockItem** per serialized unit (serial / IMEI / MAC / condition preserved); bulk products tracked by quantity (DEC-011).
- **Immutable, append-only, hash-chained Movement Ledger** (DEC-015) — StockIn/StockOut/Transfer/Return/WriteOff/Adjustment — with its own cryptographic chain, independent of the Audit chain.
- **CurrentStockProjection** (derived read model), movements API with required `Idempotency-Key`, serialized stock import pipeline.
- **Real data:** 2,072 serialized physical assets imported; 2,090-entry ledger verifies with 0 breaks.

### Security / Hardening (post-2.4 hardening pass)
- Concurrency-safe idempotency (unique-violation → idempotent success, not 500).
- Order-independent audit-chain verifier (linkage-walk; no false positives).
- 24 foreign-key indexes; `NULLS NOT DISTINCT` projection uniqueness; `CHECK (quantity > 0)`, `CHECK (reorder_point >= 0)`.
- Bounded upload sizes; **non-root** container; graceful shutdown (`enableShutdownHooks`); Docker `HEALTHCHECK`; `.dockerignore`; Outbox `FOR UPDATE SKIP LOCKED` dequeue.

### Fixed (found via live real-data verification)
- Missing CORS configuration (frontend was unusable against the API).
- Zero foreign-key constraints across the initial Catalog schema.
- Audit hash mismatch on `detail` jsonb key ordering (canonical sorted-key hashing).
- Ledger hash mismatch on `numeric(18,4)` quantity round-trip (scale-normalized hashing).
- Placeholder serials ("NO S/N") no longer stored as real identifiers.

### Data integrity at release
- Audit chain: 2,344 records, **0 breaks** · Movement Ledger: 2,090 records, **0 breaks**.
- Inventory: 2,072 stock items, **0 duplicate serials**, projection reconciles to ledger (**0 mismatches**).
- Eventing: all outbox events delivered, **0 dead-letters**. SKU: 127 contiguous, 0 gaps. Barcode: 127/127 = SKU.

### Testing / Quality
- 100 backend unit tests (19 suites) + 5 frontend tests, all passing; lint 0 errors; 9 reversible migrations, none pending.

### Known limitations
- No external message broker / SMTP / malware scanner (honest no-ops; File Security fail-closed).
- Secrets in sample config must move to a secrets manager for production.
- Minimal frontend (login + products); full inventory/settings UI staged.
- Single-instance topology supported.

### Deferred (not in 1.0.0)
- Export / Reporting endpoints, cycle-count workflow, custody-scope read filter, custody-assignment workflow, multi-warehouse/multi-entity activation, table partitioning.

### Technical debt (tracked for 1.1)
- Catalog product import is not idempotent (Medium); broaden test coverage & e2e; streaming chain verification at scale; de-duplicate import scaffolding; event-type naming alignment.

---

## [engineering-baseline-v1.0] — Phase 2.0.5
- Frozen engineering baseline: framework/tool versions, dependency lock, bootstrap & operational checklists.

---

_Release tags: `engineering-baseline-v1.0`, `v1.0.0-rc1`, `v1.0.0`._
