---
marp: true
math: katex
# Use our custom theme defined below
# (Marp will pick it up from the CSS block with `@theme`)
theme: product-docs
paginate: true
paginateStyle: true
title: Product Documentation — Platform X
author: Sai (23f1002151@ds.study.iitm.ac.in)
---

<!-- _class: lead -->
# Product Documentation — Platform X

**Technical Writer:** Sai  
**Email:** 23f1002151@ds.study.iitm.ac.in

> Maintainable in Git, export to HTML/PDF/PPTX via Marp CLI.

---

## Agenda

- Overview & Architecture
- SDKs & APIs
- Deployment & Ops
- SLAs & SLOs
- Roadmap & Q&A

---

<!-- Background image slide -->
<!-- Put an image at `images/hero.jpg` in your repo -->
![bg cover](images/hero.jpg)

# Platform Overview

*Unified services for ingestion, processing, and analytics.*

<!-- _footer: "© Platform X — Documentation Deck" -->

---

## Architecture

- Event ingestion via HTTP/gRPC
- Streaming (Kafka) + Batch (Parquet on object store)
- Compute: Spark + Flink (managed)
- Serving: REST + GraphQL + Webhooks

```mermaid
flowchart LR
  A[Client SDKs] -->|events| B[Ingest]
  B --> C[Stream]
  C --> D[Processor]
  D --> E[Warehouse]
  E --> F[APIs]
```

---

<!-- Custom coloring with directives -->
<!-- _color: #1a237e -->
### SDK Support

- JavaScript / TypeScript
- Python
- Java / Kotlin
- Go

```bash
npm i @platform-x/sdk
# or
pip install platformx
```

---

### API Quickstart

```http
POST /v1/events HTTP/1.1
Authorization: Bearer <token>
Content-Type: application/json

{
  "source": "web",
  "userId": "u_123",
  "type": "purchase",
  "amount": 129.99,
  "currency": "USD"
}
```

```javascript
import { X } from "@platform-x/sdk";
const x = new X({ token: process.env.X_TOKEN });
await x.track({ type: "purchase", amount: 129.99 });
```

---

<!-- Math / Algorithms slide -->
## Algorithmic Complexity

Ingestion batching reduces requests from **O(n)** to **O(n / b)**.  
Expected processing time under parallelism *p*:

$$
T(n) \approx \frac{n}{p}\,\log \! \left( \frac{n}{p} \right) + \nobreak O(n) 
$$

Cost model (amortized) for a batch size $b$ and overhead $\alpha$ per batch, unit cost $\beta$ per item:

$$
C(n,b) = \alpha\,\left\lceil \frac{n}{b} \right\rceil + \beta n
$$

---

<!-- Header / Footer directives -->
<!-- _header: **Platform X Docs** -->
<!-- _footer: *Page footer — build with Marp CLI* -->

## Deployment

- Docker container images published to registry
- Helm charts for Kubernetes
- Blue/Green or Canary via service mesh

```bash
marp slides.md -o dist/slides.html        # HTML
marp slides.md --pdf --allow-local-files  # PDF
marp slides.md --pptx                     # PowerPoint
```

---

## SLOs & SLAs

- Availability: **99.9%** monthly
- P99 Ingest Latency: **< 250 ms**
- Data Freshness: **< 5 min**

> **Contact:** 23f1002151@ds.study.iitm.ac.in

---

## Roadmap

- Enhanced schema registry
- Row-level security in analytics
- Native dbt adapters

---

## Thank You

- Docs repo includes build scripts and CI
- File an issue or reach out: **23f1002151@ds.study.iitm.ac.in**

---

<!--
Custom Theme: `product-docs`
Place this CSS in the same file (Marp supports inline theme blocks) and select via front matter `theme: product-docs`.
-->

<style>
/* @theme product-docs */

/* Base type */
section {
  font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
  letter-spacing: 0.1px;
}

/* Accent brand color */
h1, h2, h3, strong { color: #1a73e8; }

/* Code blocks */
pre, code { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace; }

/* Page numbers: ensure visibility over images */
section::after {
  /* Marp injects pagination via data-marpit-pagination attributes */
  color: rgba(255,255,255,0.95);
  background: rgba(0,0,0,0.45);
  padding: 6px 10px;
  border-radius: 10px;
  bottom: 16px; right: 16px;
}

/* Lead slide styling */
section.lead {
  background: linear-gradient(135deg, #f5f9ff 0%, #eef4ff 100%);
}

/* Footer/Header text */
header, footer { color: #455a64; }
</style>
