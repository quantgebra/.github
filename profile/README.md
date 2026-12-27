<h1 align="center">Quantgebra</h1>

<p align="center">
  <strong>Software &amp; quantitative finance — the edge lives in the code.</strong>
</p>

<p align="center">
  Quantgebra is an independent software studio building infrastructure and operational systems for quantitative finance.
  Our own foundational infrastructure — transactional data lakes, multi-format package and container registries,
  release and deployment orchestrators, and embedded authentication/RBAC libraries — is released here as open-source software
  as each project matures.
</p>

<p align="center">
  <a href="#open-source-projects"><strong>Open-Source Projects</strong></a>
  ·
  <a href="#how-the-stack-fits-together"><strong>How the Stack Fits Together</strong></a>
  ·
  <a href="#engineering-principles"><strong>Engineering Principles</strong></a>
  ·
  <a href="#about-quantgebra"><strong>About Quantgebra</strong></a>
  ·
  <a href="#contributing-and-licensing"><strong>Contributing &amp; Licensing</strong></a>
  ·
  <a href="#join-us-and-contact"><strong>Join Us &amp; Contact</strong></a>
</p>

<p align="center">
  <a href="https://www.quantgebra.com">
    <img src="https://img.shields.io/badge/website-quantgebra.com-FF5A1F" alt="quantgebra.com">
  </a>
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue?logo=apache&logoColor=white" alt="Apache-2.0 License">
  <img src="https://img.shields.io/badge/TypeScript-Node.js-3178C6?logo=typescript&logoColor=white" alt="TypeScript & Node.js">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/storage-SQLite%20%7C%20PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="SQLite | PostgreSQL">
  <img src="https://img.shields.io/badge/AI-MCP%20%2B%20Agent%20Skills-7C3AED" alt="MCP + Agent Skills">
  <img src="https://img.shields.io/badge/self--hosted-Docker-2496ED?logo=docker&logoColor=white" alt="Self-hosted Docker">
</p>

---

## Open-Source Projects

| Project | Category | Runtime &amp; Storage | Summary |
| :--- | :--- | :--- | :--- |
| **[BearPond](https://github.com/quantgebra/bearpond)** | Transactional data lake &amp; sync client | Python · FastAPI · SQLite / PostgreSQL | Atomic multi-file commits, content-addressed SHA-256 storage, and incremental local NVMe mirrors for Parquet, CSV, and JSON datasets. |
| **[PackRat](https://github.com/quantgebra/packrat)** | Multi-format artifact &amp; OCI registry | TypeScript · Express 5 · SQLite / PostgreSQL | Native Maven, npm, NuGet v3, PyPI, OCI containers/artifacts, and Generic Artifact feeds with atomic transactions and CI build provenance. |
| **[YardDog](https://github.com/quantgebra/yarddog)** | Release &amp; deployment automation | TypeScript · Express 5 · SQLite / PostgreSQL | Git-backed declarative config, immutable digest-pinned release snapshots, and DAG pipeline promotion over standard OpenSSH. |
| **[BarnOwl (`barnowl-ts`)](https://github.com/quantgebra/barnowl-ts)** | Auth, OIDC, API keys &amp; RBAC toolkit | TypeScript · MikroORM 7 · Express 5 | Embedded Argon2id local accounts, OIDC + PKCE, prefixed SHA-256 API keys, RBAC, and route-separated HTTP gates for Node.js servers. |
| **[BarnOwl (`barnowl-py`)](https://github.com/quantgebra/barnowl-py)** | Auth, OIDC, API keys &amp; RBAC toolkit | Python · SQLAlchemy 2.0 · FastAPI | The Python counterpart to `barnowl-ts`, bringing the same database-backed session, OIDC, API-key, and RBAC architecture to FastAPI servers. |

### Self-Hosted Infrastructure Servers

- **[BearPond](https://github.com/quantgebra/bearpond)** — *Where bears (Pandas and Polars) come to play.* Gives research and data-engineering teams lakehouse guarantees — atomic all-or-nothing commits across tens or hundreds of thousands of files, loud `409 Conflict` detection on concurrent writes, tamper-evident hash-chained commit history, multiplexed small-file packfiles, and `O(Δ)` incremental pulls onto local SSDs ready for DuckDB, Polars, or pandas — from a single Python server process with no Spark, JVM metastore, or S3 gateway.
- **[PackRat](https://github.com/quantgebra/packrat)** — *One registry for polyglot teams.* Speaks the native wire protocols of Maven, npm, NuGet v3, PyPI (PEP 503), and OCI Distribution v1.1 (`/v2/` container images, Helm charts, ORAS artifacts), plus versioned Generic Artifact bundles, from one Node.js container and one `/data` volume. Multi-file releases stage in isolated transactions and carry clickable links back to their Git commit and CI workflow run.
- **[YardDog](https://github.com/quantgebra/yarddog)** — *Structured release management without Kubernetes.* Compiles Git-backed JSON definitions (`target`, `package-repository`, `process`, `environment`, `pipeline`, `project`) into immutable release snapshots pinned to cryptographic package and OCI `sha256:…` digests, then promotes them across ordered environment DAGs over standard OpenSSH (`docker compose` and confined scripts) with zero target-side agent daemons and full secret-masked command diagnostics.

### Embedded Identity &amp; Access-Control Foundations

- **[BarnOwl for TypeScript (`barnowl-ts`)](https://github.com/quantgebra/barnowl-ts)** &amp; **[BarnOwl for Python (`barnowl-py`)](https://github.com/quantgebra/barnowl-py)** — *Zero external auth infrastructure.* Parallel three-package monorepos (`barnowl-auth`, `barnowl-rbac`, `barnowl-http`) that embed directly inside a host server's existing SQLite or PostgreSQL database. Both provide strict `(issuer, subject)` user identity (never auto-merging mutable email addresses), OWASP-aligned Argon2id local accounts with one-time invite bootstrap, standards-compliant OIDC + PKCE with administrator dry-run claim inspection, product-prefixed SHA-256 API keys (`bp_…`, `pr_…`, `yd_…`) with optional read-only ceilings, OIDC group-to-role mappings, and immediate next-request revocation.

---

## How the Stack Fits Together

Each project stands completely on its own with zero hard dependency on sibling servers, while composing cleanly into a self-hosted engineering and research platform:

```mermaid
flowchart LR
    CI["CI Pipelines (GitHub Actions)"] -->|"Transactional publish + provenance"| PackRat["PackRat (Maven, npm, NuGet, PyPI, OCI)"]
    CI -->|"Register release"| YardDog["YardDog (Release & DAG Orchestrator)"]
    PackRat -->|"Resolve immutable digests"| YardDog
    YardDog -->|"OpenSSH + Docker Compose"| Hosts["Linux VMs & Bare-Metal Targets"]

    ETL["Market & Research ETL Pipelines"] -->|"Atomic multi-file commit"| BearPond["BearPond (Transactional Data Lake)"]
    BearPond -->|"O(Δ) verified local mirror"| Workstations["Research Workstations (DuckDB, Polars, pandas)"]

    BarnOwlTS["BarnOwl (barnowl-ts)"] -.->|"Embedded Auth, OIDC & RBAC"| PackRat
    BarnOwlTS -.->|"Embedded Auth, OIDC & RBAC"| YardDog
    BarnOwlPy["BarnOwl (barnowl-py)"] -.->|"Embedded Auth, OIDC & RBAC"| BearPond

    Agents["AI Coding & Research Agents"] <-->|"Read-only /mcp + Agent Skills"| PackRat
    Agents <-->|"Read-only /mcp + Agent Skills"| YardDog
    Agents <-->|"Read-only /mcp + Agent Skills"| BearPond
```

---

## Engineering Principles

*No black boxes in the code.* Every project in this organization is built around the same operational constraints:

- **Single-process operational simplicity:** Every server runs as a single unprivileged process inside one hardened Docker container against one persistent `/data` directory. SQLite (WAL mode) works out of the box with zero external dependencies, and switching to PostgreSQL is a single `DATABASE_URL` setting — no mandatory JVM heaps, Elasticsearch clusters, Redis caches, or sidecar proxies.
- **Transactional &amp; cryptographic integrity:** Multi-file publishes and dataset updates execute inside explicit transactions backed by SHA-256 content-addressed storage. Partial failures never expose half-written releases or datasets, and concurrent conflicts fail loudly rather than silently overwriting data.
- **Database-backed identity &amp; immediate revocation:** Local accounts, OIDC SSO providers, role grants, and SHA-256 hashed API keys live inside the server's own database. Disabling an account, ending a browser session, or revoking an API key takes effect on the very next HTTP request, while browser cookies and bearer API keys stay strictly separated at the route boundary.
- **First-class AI &amp; MCP ergonomics:** Self-hosted servers expose permission-scoped Streamable HTTP `/mcp` endpoints alongside RFC 8615 `/.well-known/agent-skills/index.json` discovery so AI coding and research assistants can inspect live schemas, catalogs, commit lineage, and deployment diagnostics using read-only keys.
- **Codebases small enough to read end to end:** Strict module boundaries, explicit units of work, zero hidden global state, and fast deterministic test suites.

---

## About Quantgebra

[Quantgebra](https://www.quantgebra.com) is a small, independent software studio made up of software developers, machine learning engineers, and researchers building software to support quantitative finance:

- **Open-source infrastructure:** Our internal infrastructure goes public under the Quantgebra name as each system matures.
- **Systems built for clients:** Custom quantitative and operational platforms — including **Trinity**, the fund-operations platform behind the trading, IBOR/ABOR bookkeeping, NAV calculation, and broker/custodian reconciliation of the Return Stacked family of ETFs. *(Client work belongs to the client; proprietary research stays private.)*
- **Engineering advisory &amp; team mentoring:** Consulting with and mentoring software development teams.

Quantgebra is led by its founder, **[Maciej Zawadzki](https://www.linkedin.com/in/maciejbzawadzki)** — co-founder and CEO of UrbanCode (acquired by IBM in 2013) and architect of AnthillPro, uDeploy, and the UrbanCode line of DevOps tools.

---

## Contributing and Licensing

All public Quantgebra repositories are released under the **[Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)** — free to use, modify, and operate in commercial and internal production environments.

Quantgebra projects follow an **open-source, not open-contribution** model:

- **Source available, maintained in-house:** All code changes are authored and maintained internally so architecture, security invariants, and code style stay cohesive with zero CLA overhead. External pull requests are not accepted.
- **Issues warmly welcomed:** Community feedback through **GitHub Issues** on each repository — bug reports with reproduction steps, edge cases, operational feedback, and feature requests describing your workflow — directly shapes what we build and refine next.
- **Security disclosures:** Please do not report security vulnerabilities in public GitHub issues. Use **GitHub Private Vulnerability Reporting** (`Security` &rarr; `Report a vulnerability`, documented in each repository's `SECURITY.md`).

---

## Join Us and Contact

We hire curious, high-craft generalists — including engineers straight out of university — and train them in markets, data systems, and quantitative infrastructure. What we look for is the ability to learn quickly and a deep insistence on quality across every dimension of the work.

- **Website:** [www.quantgebra.com](https://www.quantgebra.com)
- **General inquiries:** [hello@quantgebra.com](mailto:hello@quantgebra.com)
- **Careers:** [careers@quantgebra.com](mailto:careers@quantgebra.com)

---

<sub>Copyright &copy; Quantgebra. Quantgebra does not manage money for, or solicit investment from, outside parties.</sub>
