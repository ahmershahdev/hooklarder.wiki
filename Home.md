<!-- markdownlint-disable MD033 -->
<div align="center">
  <img src="https://raw.githubusercontent.com/ahmershahdev/hooklarder/main/services/web/public/favicon.svg" width="96" height="96" alt="HookLarder logo">
  <h1>HookLarder</h1>
  <p>Keep incoming webhooks, detect format changes, and replay on demand.</p>
  <p>
    <a href="https://hooklarder.ahmershah.dev/">Website</a> ·
    <a href="https://hooklarder.ahmershah.dev/docs/">Installation</a> ·
    <a href="https://github.com/ahmershahdev/hooklarder/releases/latest">Release</a> ·
    <a href="https://github.com/ahmershahdev/hooklarder/wiki">Wiki</a>
  </p>
</div>
<!-- markdownlint-enable MD033 -->

## Project portfolio

- [Project page and screenshots](https://ahmershah.dev/projects/hooklarder)
- [Narrated walkthrough](https://ahmershah.dev/projects/hooklarder/walkthrough-720.mp4)
- [Engineering article](https://ahmershah.dev/blogs/a-webhook-success-response-is-a-durability-promise)
- [Architecture and implementation case study](https://ahmershah.dev/blogs/hooklarder-case-study-durable-webhooks)

## Screenshots

The self-hosted interface with synthetic fixture events and redacted payload samples.

| Product overview | Installation guide |
| --- | --- |
| ![HookLarder landing page](https://raw.githubusercontent.com/ahmershahdev/hooklarder/main/docs/screenshots/landing.webp) | ![Installation guide](https://raw.githubusercontent.com/ahmershahdev/hooklarder/main/docs/screenshots/installation.webp) |
| **Event archive and delivery history** | **Format change detection** |
| ![Event details and replay](https://raw.githubusercontent.com/ahmershahdev/hooklarder/main/docs/screenshots/events.webp) | ![Format history](https://raw.githubusercontent.com/ahmershahdev/hooklarder/main/docs/screenshots/formats.webp) |

## Verified quality

**100% branch, statement, function and line coverage** across 53 application TypeScript source files.
The [verified main-branch CI run](https://github.com/ahmershahdev/hooklarder/actions/runs/50536665610) on
December 19, 2026 passed all 393 tests. CI enforces 100% coverage for every measured source file using
Vitest, V8, Chromium, MongoDB and NATS JetStream.

| Coverage metric | Covered / total | Result |
| --- | ---: | ---: |
| Branches | 1,604 / 1,604 | **100%** |
| Statements | 1,837 / 1,837 | **100%** |
| Functions | 375 / 375 | **100%** |
| Lines | 1,571 / 1,571 | **100%** |

See [Operations](Operations#verification) for test commands, coverage reports, accessibility checks,
five-client Docker testing, load benchmarks and recovery results.

## Quick start

Install Docker with Compose and Node.js 24, then clone and configure the project.

```sh
git clone https://github.com/ahmershahdev/hooklarder.git
cd hooklarder
cp .env.example .env
```

Set distinct passwords and API credentials, an encryption key, and your source definitions in `.env` using the
[installation guide](https://hooklarder.ahmershah.dev/docs/).
Start the stack with `docker compose up -d --build`.
Access your console at `http://localhost:3000/app/`. For Kubernetes, see the [Helm chart](https://github.com/ahmershahdev/hooklarder/blob/main/charts/hooklarder/README.md).

## Architecture

```mermaid
flowchart LR
    Provider[Webhook provider] -->|Signed raw bytes| Intake[Intake]
    Intake -->|Durable write| Mongo[(MongoDB)]
    Mongo -->|Publish pending events| Courier[Courier]
    Courier <--> JetStream[(NATS JetStream)]
    Courier -->|Delivery and retry| Handler[Your handler]
    Courier -->|Update delivery history| Mongo
    Console[Web console] -->|Authenticated requests| API[API]
    API -->|Search and replay| Mongo
    API -->|Observe and compare| Schema[Schema inference]
    Schema -->|Versioned observations and alerts| Mongo
    Tekton[Tekton task] --> API
```

### Data model

Logical relationships across MongoDB collections. Delivery attempts are embedded in each delivery document.

```mermaid
erDiagram
    SOURCE_POLICY ||--o{ EVENT : governs
    EVENT ||--o{ DELIVERY : delivered_as
    EVENT ||--o{ EVENT_KEY : deduplicated_by
    EVENT ||--o{ DUPLICATE : matched_by
    EVENT ||--o| OBSERVATION : inspected_as
    BASELINE ||--o{ OBSERVATION : compared_with
    OBSERVATION ||--o| INSPECTION : reports
    BULK_REPLAY }o--o{ EVENT : snapshots
    EVENT {
        string _id PK
        string source
        date receivedAt
        binary body
        object encryption
    }
    DELIVERY {
        string _id PK
        string eventId FK
        string status
        array history
    }
    BASELINE {
        string _id PK
        string eventType
        number version
        string shape
    }
    OBSERVATION {
        string _id PK
        string baselineId FK
        number baselineVersion
        string status
    }
    BULK_REPLAY {
        string _id PK
        array eventIds
        string status
        number rate
    }
```

## Stack

| Layer | Technology |
| --- | --- |
| Services | Node.js 24, TypeScript, NestJS 12 |
| Persistence and delivery | MongoDB, NATS JetStream |
| Web interface | React, Vite, Geist |
| Verification | Vitest, Playwright, axe-core |
| Infrastructure | Docker Compose, Helm, Kubernetes, KEDA, kind |
| CI and replay pipelines | GitHub Actions, Tekton |
| Supply-chain security | Sigstore, SPDX SBOM, SLSA provenance |

See the [changelog](https://github.com/ahmershahdev/hooklarder/blob/main/CHANGELOG.md) and [security policy](https://github.com/ahmershahdev/hooklarder/blob/main/SECURITY.md).

## Public documentation site

The public site includes responsive pages, canonical URLs, Open Graph images, JSON-LD software and breadcrumb
schemas, a custom favicon and 404 page. Its [sitemap](https://hooklarder.ahmershah.dev/sitemap.xml),
[robots.txt](https://hooklarder.ahmershah.dev/robots.txt), [llms.txt](https://hooklarder.ahmershah.dev/llms.txt)
and [llms-full.txt](https://hooklarder.ahmershah.dev/llms-full.txt) describe the public content.
Self-hosted console pages are excluded from indexing. The production web service uses content-hashed assets,
Brotli and gzip compression, and no-store private responses.

## Documentation

- [Installation](Installation) — Docker Compose, Helm and the local console.
- [Security](Security) — data handling, authentication and operational boundaries.
- [Operations](Operations) — replay, monitoring, backup and recovery.
- [Helm package](https://artifacthub.io/packages/helm/hooklarder/hooklarder) and [Tekton package](https://artifacthub.io/packages/tekton-task/hooklarder-tekton/hooklarder-replay), both signed and displaying Verified Publisher status. [Catalog status and signature verification](Security#release-integrity).
- [Full configuration and API reference](https://github.com/ahmershahdev/hooklarder#readme).
