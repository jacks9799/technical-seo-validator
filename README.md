# Technical SEO Validator | Architecture & QA Showcase

> **Notice:** This repository is a **public architecture and CLI output showcase**. The complete Python validation engine, custom rule suite, and internal test fixtures are maintained in a private repository. All rights reserved. Live code walkthroughs are available during technical interviews.

## Why I built this
Manual pre-launch SEO reviews miss small mistakes that break crawling and indexing fast: an invalid tag inside `<head>` that stops Google from parsing canonicals, a staging `noindex` or `Disallow: /` left on production, skipped heading levels, missing image dimensions that cause CLS, broken internal links, or malformed JSON-LD.

To eliminate those errors on static web builds (Astro, Eleventy, Hugo, or plain HTML), I built a zero-dependency Python 3 quality gate that runs automatically before deployment and blocks any build with technical SEO defects.

## System Architecture

```mermaid
flowchart LR
  A["Static Build Output (dist/)"] --> B["HTML & <head> Parser"]
  B --> C["Metadata & H1-H3 Rules"]
  C --> D["JSON-LD & Canonical Parity"]
  D --> E["Crawl Mode Gate (Staging vs. Prod)"]
  E --> F{"0 Blocking Errors?"}
  F -- "Yes (Exit 0)" --> G["Publish to Production"]
  F -- "No (Exit 1)" --> H["Block Deploy & Emit Report"]
```

## Rule Categories Enforced

| Category | What the Quality Gate Verifies |
| :--- | :--- |
| **Valid `<head>` HTML** | Rejects invalid tags inside `<head>` (`<img>`, `<div>`, `<iframe>`); requires `charset` and `viewport`. |
| **Metadata Discipline** | Enforces unique `<title>` and `<meta name="description">` site-wide within configurable character budgets (`< 58` chars for titles). |
| **Heading Hierarchy** | Enforces strictly one `<h1>` per page and sequential `H1 -> H2 -> H3` outlines with zero skipped levels. |
| **Staging vs. Prod Safety** | Requires `Disallow: /` + `noindex` in staging; fails production builds immediately if any staging block leaks through. |
| **Canonicals & Sitemap** | Validates absolute `https://` canonicals, blocks preview host leaks, and verifies 100% parity with `sitemap.xml`. |
| **Structured Data (JSON-LD)** | Validates JSON-LD syntax on every page and ensures `WebSite` schema appears only on the root homepage. |
| **Images & Internal Links** | Requires `alt`, explicit `width`/`height` (for `CLS = 0`), valid local assets, and unbroken internal links and `#fragment` anchors. |

## Sample CLI Output (Sanitized Example)

```text
$ seo-validator --dir ./dist --mode production --max-title-len 58
Technical SEO Validator (production): checked 8 HTML file(s) in ./dist
Summary: 0 error(s), 0 warning(s)
```

When a defect is caught (for example, a staging `noindex` leak or skipped heading level), the tool exits with status `1` and outputs machine-readable JSON (see [`examples/sample-report.json`](examples/sample-report.json)) so CI blocks deployment automatically.

## Tech Stack
- **Language:** Python 3 (standard library only, zero external runtime dependencies)
- **Integration:** Automated CI/CD pre-deploy gate + unit test suite covering pass/fail regression cases
- **Live Example:** Validated directly against my personal portfolio at [jacks9799.github.io](https://jacks9799.github.io/)

## Author & Contact
**Joel A. Jackson** | Remote Technical SEO & Growth Systems Specialist
- Portfolio: [jacks9799.github.io](https://jacks9799.github.io/)
- ATS Resume: [jacks9799.github.io/resume/](https://jacks9799.github.io/resume/)
- LinkedIn: [linkedin.com/in/joel-jackson-2b0891244](https://www.linkedin.com/in/joel-jackson-2b0891244)
- Email: [jajackson141@gmail.com](mailto:jajackson141@gmail.com)
