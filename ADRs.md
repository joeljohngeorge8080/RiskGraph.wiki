# Architecture Decision Records

| # | Title | Status |
|---|---|---|
| [0001](ADR-0001-modular-monolith) | Modular monolith with API and worker roles | accepted |
| [0002](ADR-0002-stack) | Python/FastAPI/SQLAlchemy/Celery/React stack | accepted |
| [0003](ADR-0003-ids-tenancy-deletion) | UUID v7 ids, single tenant, deletion policy | accepted |
| [0004](ADR-0004-auth-model) | Local users, argon2id, JWT + rotating refresh, RBAC, API keys | accepted |
| [0005](ADR-0005-hosting) | Docker Compose on one VM; AWS optional | accepted |
| [0006](ADR-0006-graph-storage) | Postgres graph tables + NetworkX; Neo4j rejected | accepted |
| [0007](ADR-0007-task-queue) | Celery + Redis instead of a Postgres job table | accepted |
| [0008](ADR-0008-sync-sqlalchemy) | Synchronous SQLAlchemy sessions in API and worker | accepted |
| [0009](ADR-0009-subprocess-scanner-runner) | MVP runs scanners as subprocesses in the worker (DockerRunner deferred) | accepted |
| [0010](ADR-0010-mvp-scope) | MVP vertical slice and its deviations from the blueprint | accepted |
| [0011](ADR-0011-manifest-context-scoring) | Context-aware scoring from the repository manifest (MVP level 2) | accepted |
| [0012](ADR-0012-reachability-tiers-mvp) | Reachability tiers L0–L2 in the MVP (tree-sitter import graph) | accepted |
| [0013](ADR-0013-graph-paths-triage-history) | Attack paths with effective impact; triage, history and the CI gate | accepted |
| [0014](ADR-0014-container-scanner-runner) | Scanners run as hardened containers (DockerRunner), with pinned images | accepted |
| [0015](ADR-0015-l3-call-graph-and-nvd-refresh) | L3 reachability by intraprocedural call graph; NVD refreshed by Beat | accepted |
| [0016](ADR-0016-ai-explanation) | Evidence-grounded explanations with a local model and a template fallback | accepted |
| [0017](ADR-0017-evidence-and-assurance) | One evidence and assurance contract; no edge without evidence | accepted |
| [0018](ADR-0018-runtime-and-image-intel) | Runtime and image intelligence: EOL from a stored feed, image scans behind an allow-list | accepted |
| [0019](ADR-0019-graph-from-compose-and-kubernetes) | A graph from Compose and Kubernetes when the manifest declares no services | accepted (owner review pending) |
| [0020](ADR-0020-assurance-aware-paths-and-credential-links) | Assurance-aware path search, missing evidence, and manifest credential links | accepted |
| [0021](ADR-0021-tier1-taint-catalogue) | Tier-1 taint rules from one RiskGraph catalogue; the taint evidence contract | accepted (off by default until F-2-1) |
| [0022](ADR-0022-route-inventory-and-guards) | Route inventory and guard detection, stored as evidence, with an honest guard status | accepted |
| [0023](ADR-0023-authorization-findings) | Authorization findings, the manifest `authz:` section, an interim Low ceiling, non-traversable authz edges | accepted (interim score replaced by 0024) |
| [0024](ADR-0024-risk-model-v2) | Risk model v2: factor tables for image packages, taint, runtime end-of-life and authorization findings | accepted |
| [0025](ADR-0025-joern-tier2-deep-profile) | Tier-2 taint with Joern in an opt-in `deep` profile; allow-list lookups sanitize | accepted |
