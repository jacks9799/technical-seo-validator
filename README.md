# Technical SEO Validator | Architecture & QA Showcase

> **Notice:** This repository is a **public architecture and CLI output showcase**. The complete Python validation engine, custom rule suite, and internal test fixtures are maintained in a private repository. All rights reserved. Live walkthroughs are available during technical interviews.

## Why I built this
Manual pre-launch SEO reviews miss small mistakes that break crawling and indexing fast. To catch those regressions consistently on static web builds (Astro, Eleventy, Hugo, or plain HTML), I built a zero-dependency Python 3 quality gate that runs automatically before deployment and blocks builds with technical SEO defects.

## System Architecture

```mermaid
flowchart LR
  A["Static Build Output"] --> B["HTML & <head> Parser"]
  B --> C["Metadata & Heading Checks"]
  C --> D["Structured Data & Canonical Parity"]
  D --> E["Staging vs. Production Gate"]
  E --> F{"Blocking Errors?"}
  F -- "No (Exit 0)" --> G["Publish to Production"]
  F -- "Yes (Exit 1)" --> H["Block Deploy & Emit Report"]
```

## Core Validation Areas
- **Valid `<head>` HTML:** Confirms legal document structure and essential head metadata.
- **Metadata Quality:** Checks title and meta description completeness and uniqueness across pages.
- **Staging vs. Production Safety:** Prevents staging crawl blocks from leaking into live releases.
- **Structured Data:** Validates JSON-LD syntax and clean homepage schema hygiene.

## Sample CLI Output

```text
Summary: 0 error(s), 0 warning(s)
```

When a defect is caught, the tool exits non-zero and emits structured JSON (see [`examples/sample-report.json`](examples/sample-report.json)) so CI blocks deployment automatically.

## Tech Stack
- **Language:** Python 3 (standard library only, zero external runtime dependencies)
- **Integration:** Automated CI/CD pre-deploy gate with regression tests
- **Live Example:** Used to check my personal portfolio at [jacks9799.github.io](https://jacks9799.github.io/)

## Author & Contact
**Joel A. Jackson** | Remote Technical SEO & Growth Systems Specialist (UTC-6 year-round, same as U.S. Central in winter, Mountain in summer)
- Portfolio: [jacks9799.github.io](https://jacks9799.github.io/)
- ATS Resume: [jacks9799.github.io/resume/](https://jacks9799.github.io/resume/)
- LinkedIn: [linkedin.com/in/joel-jackson-2b0891244](https://www.linkedin.com/in/joel-jackson-2b0891244)
- Email: [jajackson141@gmail.com](mailto:jajackson141@gmail.com)
