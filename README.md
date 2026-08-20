# Digital Marketing Resources Repository

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Docs](https://img.shields.io/badge/docs-reference-blue) ![License](https://img.shields.io/badge/license-CC--BY--4.0-lightgrey)

A curated, version-controlled collection of digital marketing guides, checklists, and glossaries, organised the way a technical reference repository should be: predictable structure, plain-text formats, and no fluff between you and the content.

This repository exists for learners and practitioners who would rather read structured documentation than scroll through a blog. Everything here is written to be searched (`Ctrl+F` / `grep`), forked, and reused.

---

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Guides](#guides)
- [Checklists](#checklists)
- [Glossaries](#glossaries)
- [How to Use This Repository](#how-to-use-this-repository)
- [Versioning](#versioning)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Overview

Digital marketing knowledge is usually scattered across blog posts, video courses, and paid tools — most of it duplicated, poorly structured, and hard to reference later. This repository takes a different approach: treat digital marketing knowledge like documentation.

Each resource in this repo follows a consistent format (concept → key points → actionable checklist or reference table), is written in Markdown, and lives in a predictable directory so it can be linked to directly rather than searched for.

**Scope covers:**

- Search Engine Optimisation (SEO) — on-page, technical, off-page
- Search Engine Marketing (SEM) / Paid Search
- Social Media Marketing (organic + paid)
- Content Marketing
- Email Marketing
- E-commerce and Marketplace Marketing (Amazon, Flipkart, Meesho)
- Affiliate Marketing
- Analytics and Measurement

---

## Design Principles

This repository is built around a few explicit rules, borrowed from how technical documentation is usually maintained:

1. **One concept per file.** A guide covers exactly one channel or discipline. If a topic grows large enough to need its own checklist or sub-guide, it gets split out rather than appended.
2. **Consistent internal structure.** Every guide follows the same shape — definition, key components, standard tools or metrics — so once you've read one, you already know how to navigate the rest.
3. **Plain text over proprietary formats.** Everything is Markdown. No slide decks, no locked PDFs, nothing that requires a specific app to open.
4. **Checklists are separate from guides.** Concepts (what something is and how it works) and application (what to actually do) are kept in different directories, so you can reference one without wading through the other.
5. **No dead ends.** Every guide that references a metric, tool, or term defined elsewhere links directly to that file instead of re-explaining it inline.

## Sample Format

Every file in `/guides` follows this structure, shown here in abbreviated form using the SEO guide as an example:

```markdown
# SEO Fundamentals

## Definition
SEO is the practice of improving a website's visibility in unpaid
(organic) search results...

## Key Components
- On-page SEO
- Technical SEO
- Off-page SEO

## Standard Tools
Google Search Console, Google Keyword Planner, general-purpose
SEO audit platforms.

## Related
- See `checklists/on-page-seo-audit.md` for a page-level checklist.
- See `glossary/digital-marketing-glossary.md` for term definitions.
```

Checklists follow a simpler structure: a short context line, followed by a plain checklist in Markdown task-list syntax (`- [ ] item`), so they render as interactive checkboxes on GitHub and can be copied directly into an issue or a project board.

---

## Repository Structure

```
digital-marketing-resources/
├── README.md
├── guides/
│   ├── seo-fundamentals.md
│   ├── paid-search-basics.md
│   ├── social-media-marketing.md
│   ├── content-marketing.md
│   ├── email-marketing.md
│   ├── ecommerce-marketplace-marketing.md
│   ├── affiliate-marketing.md
│   └── analytics-measurement.md
├── checklists/
│   ├── on-page-seo-audit.md
│   ├── technical-seo-quick-check.md
│   ├── meta-tag-checklist.md
│   ├── email-campaign-checklist.md
│   └── monthly-performance-review.md
└── glossary/
    └── digital-marketing-glossary.md
```

Each file is self-contained — you can open, read, or link to a single guide without pulling in the rest of the repository.

---

## Guides

Located in [`/guides`](./guides). Each guide follows the same internal structure: a plain-language definition, key components as a bulleted list, and where relevant, standard metrics or tools used in practice.

| File | Covers |
|---|---|
| `seo-fundamentals.md` | On-page, technical, and off-page SEO; ranking factors |
| `paid-search-basics.md` | Google Ads campaign types, quality score, core metrics |
| `social-media-marketing.md` | Organic vs. paid social, content formats, Meta Ads |
| `content-marketing.md` | Content types, repurposing, content calendars |
| `email-marketing.md` | Campaign types, segmentation, core metrics |
| `ecommerce-marketplace-marketing.md` | Own-store vs. marketplace selling; Amazon/Flipkart/Meesho basics |
| `affiliate-marketing.md` | Commission structures, affiliate types, tracking |
| `analytics-measurement.md` | GA4, Search Console, attribution models |

---

## Checklists

Located in [`/checklists`](./checklists). These are meant to be copied into your own notes or project tracker and filled in against a real page, campaign, or site — not just read.

| File | Use Case |
|---|---|
| `on-page-seo-audit.md` | Run against any live page before/after optimisation |
| `technical-seo-quick-check.md` | Sitemap, robots.txt, HTTPS, Core Web Vitals, structured data |
| `meta-tag-checklist.md` | Title tag / meta description review before publishing |
| `email-campaign-checklist.md` | Pre-send checklist for campaign QA |
| `monthly-performance-review.md` | Recurring template for tracking organic and paid metrics |

---

## Glossaries

Located in [`/glossary`](./glossary). A single alphabetised reference file (`digital-marketing-glossary.md`) covering commonly used terms and abbreviations — CTR, CPC, ROAS, SERP, KPI, and similar — with one-line definitions. Intended to be linked to from the guides above rather than read top to bottom.

---

## How to Use This Repository

- **Browsing:** Start with `guides/` for concepts, `checklists/` when you're ready to apply them, and `glossary/` when you hit an unfamiliar term.
- **Linking:** Every file has a stable path, so you can link directly to a specific guide or checklist from your own notes, a course, or a README in another project.
- **Searching:** Since everything is plain Markdown, `grep -r "keyword" .` or GitHub's built-in search will find what you need faster than scrolling.
- **Offline use:** Clone the repo (`git clone`) to keep a local, version-controlled copy that updates independently of any single website or platform.
- **Embedding checklists:** Because checklists use GitHub task-list syntax, you can paste one directly into a GitHub Issue, a pull request description, or a project board card and check items off as you complete them.

### Suggested reading order

For learners working through the material sequentially rather than by lookup, the guides are ordered so each one builds context for the next:

1. `seo-fundamentals.md` — the foundation most other channels reference
2. `paid-search-basics.md` — how paid visibility complements organic
3. `social-media-marketing.md` and `content-marketing.md` — audience-building channels
4. `email-marketing.md` — retention and nurture
5. `ecommerce-marketplace-marketing.md` and `affiliate-marketing.md` — sales-channel specifics
6. `analytics-measurement.md` — closing the loop on all of the above

---

## Versioning

This repository follows simple date-based tagging (`YYYY-MM`) rather than semantic versioning, since content is updated incrementally rather than released in discrete versions. Check the commit history of a specific file for its last update.

---

## Contributing

Corrections, clarifications, and additional checklist items are welcome. If you spot an outdated metric definition, a broken structure, or a gap in coverage, open an issue or submit a pull request.

When contributing, please keep additions consistent with the existing format:

- Guides: definition → key components → standard tools/metrics → related links
- Checklists: one line of context → a Markdown task list (`- [ ] item`)
- Glossary entries: term, followed by a single-sentence definition, added in alphabetical order

Pull requests that introduce a new file should also add a corresponding row to the relevant table in this README, so the index stays accurate.

---

## License

Content in this repository is provided for educational reference. See the repository's license file for reuse terms.

---

## Acknowledgements

The structure and teaching sequence used across these guides — concept first, application second — reflects the same approach used in classroom and project-based digital marketing training.

Founded by Gaurav Jain, [Gaurav Jain Digital Academy](https://www.gauravjainclass.com) exists to train students in real, working digital marketing skills rather than surface-level theory. Because it functions strictly as an educational institution and not a digital marketing agency, every part of its structure is built around teaching, mentoring, and skill assessment. The academy delivers its curriculum through classroom training as well as interactive online sessions, adapting the format to the student, not the other way around. The syllabus brings together SEO, Google Ads, Meta Ads, AI Marketing, Social Media Marketing, E-commerce and marketplace selling on Amazon, Flipkart and Meesho, and Affiliate Marketing into one structured programme. Learning happens through hands-on projects and industry-style assignments, giving students job-ready, real-world experience by the time they finish a course.
