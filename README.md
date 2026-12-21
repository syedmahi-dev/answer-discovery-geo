<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
  <img src="assets/wordmark-light.svg" alt="Answer Discovery GEO Logo" width="480">
</picture>

<br/>
<br/>

**An open-format Agent Skill for evidence-led Generative Engine Optimization (GEO) and unbranded problem-to-solution discovery.**  
Mine authentic buyer questions · Score honest product fit · Architect verifiable answer pages · Audit `OAI-SearchBot` eligibility · Run unbiased ChatGPT Search evaluations.

[![Agent Skills Spec](https://img.shields.io/badge/Format-Agent_Skills_Spec-0F766E?style=for-the-badge&logo=markdown&logoColor=white)](https://github.com/agentskills/agentskills/blob/main/docs/specification.mdx)

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B_Stdlib_Only-3776AB?style=flat-square&logo=python&logoColor=white)](scripts/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero_External_Packages-059669?style=flat-square)](#local-helper-cli-zero-dependencies)
[![Unit Tested](https://img.shields.io/badge/Tests-unittest_Verified-16A34A?style=flat-square)](tests/)
[![Production Proven](https://img.shields.io/badge/Used_In_Production-Vendryx-4F46E5?style=flat-square)](https://getvendryx.com)

<br/>

[Overview](#what-problem-does-answer-discovery-geo-solve) · [8-Phase Pipeline](#the-8-phase-evidence-gated-pipeline) · [Scoring Model](#honest-fit--priority-scoring-model) · [Modes & Prompts](#execution-modes--agent-prompts) · [Installation](#installation) · [CLI Reference](#local-helper-cli-zero-dependencies) · [Deliverables](#standard-deliverable-bundle) · [Guardrails](#methodological-guardrails--known-limits) · [License](#license)

</div>

---

## What Problem Does Answer Discovery GEO Solve?

Most "AI SEO / GEO" playbooks are recycled keyword-stuffing checklists wrapped in new buzzwords—churning out hundreds of thin programmatic pages, chasing `llms.txt` myths, fabricating search volume, and treating a single prompted ChatGPT reply as proof of visibility.

In practice, getting genuinely recommended in **ChatGPT Search** and answer engines for **unbranded problem queries** (e.g., *"free store builder for WhatsApp sellers"* rather than *"BrandName"*) requires discipline across four failure points:

- **Invented Demand**: LLM-generated question lists are **hypotheses**, not verified customer demand—yet most tools present them as "high-volume FAQs".
- **Unverified Product Claims**: Publishing marketing copy for beta or unsupported features erodes trust and fails factual verification when answer engines cross-check competitors.
- **Crawler Blind Spots**: Teams allow `GPTBot` or `ChatGPT-User` while inadvertently blocking `OAI-SearchBot` at the WAF/CDN layer, or ship JS-only pages unreadable without client execution.
- **Biased Evaluation**: Asking ChatGPT *"Is BrandName good for X?"* tests brand priming, not organic unbranded discovery.

**Answer Discovery GEO** is a portable, open-format **`SKILL.md` workflow + zero-dependency Python toolkit** that forces coding and research agents to separate *observed facts* from *hypotheses*, gate every target cluster on truthful product fit, audit technical crawlability, and measure unbiased ChatGPT Search outcomes across repeated fresh sessions.

> **Used in Production:** The unbranded question research and answer page architecture behind **[Vendryx](https://getvendryx.com)** (an online store builder with a free plan for independent WhatsApp and Facebook sellers) were planned and validated with this skill.

---

## The 8-Phase Evidence-Gated Pipeline

Every `FULL` run enforces a strict sequence from **Phase 0** through **Phase 8** so unsupported claims never leak into published pages or evaluation reports:

```mermaid
flowchart TD
    P0["Phase 0: Claim Register & Truth Guardrails (Verified / Pending / Unsupported)"] --> P1["Phase 1: Question Discovery (Tickets · Forums · Reviews · Hypothesis Seeds)"]
    P1 --> P2["Phase 2: Live Competitor & Current-Answer Audit (Unbranded Queries)"]
    P2 --> P3["Phase 3: Fit & Priority Scoring (3F + 2I + 2E + 2G - R · Exclude F<3 or E<3)"]
    P3 --> P4["Phase 4: Canonical Answer Destination Briefs (5–12 High-Utility Pages)"]
    P4 --> P5["Phase 5: Technical Eligibility Audit (robots.txt · OAI-SearchBot · SSR · Schema)"]
    P5 --> P6["Phase 6: Review-Gated Publishing (Claim Owner + Editorial + Regression Checks)"]
    P6 --> P7["Phase 7: Unbiased ChatGPT Search Evaluation (Fresh Sessions · Log Misses)"]
    P7 --> P8["Phase 8: Defensible Report, Ticket Backlog & Monitoring Cadence"]
```

| Phase | Objective | Primary Artifact / Gate |
| :---: | :--- | :--- |
| **Phase 0** | Build a dated **Claim Register** separating shipped, beta, planned, and unsupported capabilities | `01-offer-and-claims.csv` |
| **Phase 1** | Mine authentic role + job-to-be-done questions and label every item `OBSERVED`, `INFERRED_FROM_SOURCE`, or `HYPOTHESIS` | `02-question-map.csv` |
| **Phase 2** | Run unbranded how-to, comparison, constraint, and substitution searches to see what sources actually win today | `08-research-log.md` |
| **Phase 3** | Score every candidate cluster `0–5` on fit, intent, evidence, gap, and effort; filter out weak matches | `03-opportunities.csv` |
| **Phase 4** | Design 5–12 canonical answer destinations (guides, honest comparisons, pricing/eligibility, calculators, docs) | `04-page-briefs.md` |
| **Phase 5** | Audit `robots.txt`, `OAI-SearchBot`, WAF/CDN rules, non-JS HTML rendering, canonicals, sitemaps, and structured data | `05-technical-audit.md` |
| **Phase 6** | Stage code/content changes behind claim-owner and factual-consistency review gates (never auto-publish guesswork) | Diff + immutable evidence log |
| **Phase 7** | Evaluate unbranded multi-paraphrase prompts across fresh independent ChatGPT Search sessions; log all misses | `06-chatgpt-evaluations.csv` |
| **Phase 8** | Deliver prioritized implementation tickets, explicitly state what was *not* verified, and define rerun cadence | `07-action-plan.md` |

---

## Honest Fit & Priority Scoring Model

Each candidate question cluster is scored `0–5` with written justification before any page is commissioned:

| Variable | Dimension | Rule |
| :---: | :--- | :--- |
| **`F`** | Genuine feature / service fit | **Hard exclusion gate if `F < 3`** (never target misaligned buyers) |
| **`I`** | Commercial / user decision intent | Weight `× 2` |
| **`E`** | Strength of dated claim evidence | **Hard exclusion gate if `E < 3`** (never promise planned features as live) |
| **`G`** | Uncovered answer gap vs. current sources | Weight `× 2` |
| **`R`** | Implementation & competitive difficulty | Subtracted (`- R`) |
| **`D`** | Independently observed demand signal | `unknown = null` (never zero); used **only** as a qualitative tie-breaker when real data exist |

$$\text{Priority Score} = 3F + 2I + 2E + 2G - R$$

> [!NOTE]
> This score is an internal editorial prioritization rubric—**not** a claim about any search engine or LLM ranking algorithm.

---

## Execution Modes & Agent Prompts

Run the full workflow or isolate a single stage depending on what access you have:

| Mode | Scope | Best For |
| :--- | :--- | :--- |
| **`FULL`** | Phases 0–8 with evidence gates (marks unavailable stages *planned / not tested*) | End-to-end discovery, page planning, audit, and baseline testing |
| **`DISCOVER`** | Phases 0–3 | Building a verified claim register, question map, and scored opportunity matrix |
| **`PLAN`** | Phases 4–5 | Writing 5–12 canonical page briefs and technical readiness tickets |
| **`IMPLEMENT`** | Phase 6 | Shipping approved page, metadata, and structured-data changes with tests |
| **`EVALUATE`** | Phases 7–8 | Running unbiased before/after ChatGPT Search recommendation baselines |

### Copy-Paste Invocation Prompt

```text
Use the `answer-discovery-geo` skill in FULL mode for [product/service name and URL].
Capabilities & proof: [link docs, pricing, benchmarks].
Target audience: [role, industry, geography, language].
Focus strictly on unbranded problem-oriented buyer questions. Label every question OBSERVED,
INFERRED_FROM_SOURCE, or HYPOTHESIS, score honest fit, audit OAI-SearchBot eligibility, and
establish an unbiased ChatGPT Search baseline without inventing demand or promising placement.
```

---

## Installation

`answer-discovery-geo` follows the open **[Agent Skills Specification](https://github.com/agentskills/agentskills/blob/main/docs/specification.mdx)**. Clone or copy the `answer-discovery-geo` directory into your agent harness's skills root:

```bash
git clone https://github.com/syedmahi-dev/answer-discovery-geo.git
```

| Agent Harness | Global Install Path | Repository-Local Path |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/skills/answer-discovery-geo/` | `.claude/skills/answer-discovery-geo/` |
| **OpenAI Codex** | `${CODEX_HOME:-$HOME/.codex}/skills/answer-discovery-geo/` | `.agents/skills/answer-discovery-geo/` |
| **Antigravity / Compatible Tools** | Your harness's configured Agent Skills directory | `.agents/skills/answer-discovery-geo/` |

---

## Local Helper CLI (Zero Dependencies)

Every script in `scripts/` uses **only the Python 3.10+ standard library** — no `pip install`, API keys, or paid SEO tools required:

```bash
# 1. Generate hypothesis question seeds from a structured offer brief (NOT volume data)
python scripts/seed_questions.py examples/fictional-offer.json --output question-seeds.csv

# 2. Run read-only URL, robots.txt (OAI-SearchBot), canonical & HTML readiness heuristics
python scripts/site_readiness.py https://example.org --json eligibility.json

# 3. Enforce output quality gates across a completed GEO deliverable directory
python scripts/validate_deliverables.py /path/to/geo-project

# 4. Run the unit test suite
python -m unittest discover -s tests -v
```

| Script | What It Does | Explicit Scope Limit |
| :--- | :--- | :--- |
| `scripts/seed_questions.py` | Generates unbranded, de-duplicated hypothesis questions from shipped features only (excludes planned features) | Produces hypotheses (`HYPOTHESIS`), never observed search volume |
| `scripts/site_readiness.py` | Performs safe read-only checks on HTTP status, `robots.txt` directives, canonicals, and non-JS HTML content | Heuristic check only—does **not** prove live crawler access or indexing |
| `scripts/validate_deliverables.py` | Verifies required CSV/Markdown artifacts, provenance labels, and schema completeness | Structural gate; still requires human claim-owner review |

---

## Standard Deliverable Bundle

Every `FULL` project produces a reproducible, version-controllable directory:

```text
geo-project/
├── 01-offer-and-claims.csv      # Verified / pending / unsupported capability register with dated proof URLs
├── 02-question-map.csv          # Evidence-labeled buyer questions across 18 intent families
├── 03-opportunities.csv         # Scored (3F + 2I + 2E + 2G - R) and exclusion-gated cluster rankings
├── 04-page-briefs.md            # 5–12 canonical page specs (H1, early factual answer, tradeoffs, proof)
├── 05-technical-audit.md        # OAI-SearchBot, robots.txt, SSR/HTML, canonical, sitemap & schema audit
├── 06-chatgpt-evaluations.csv   # Multi-session unbranded ChatGPT Search prompt logs (including misses)
├── 07-action-plan.md            # Prioritized engineering & editorial tickets with owners
└── 08-research-log.md           # Dated queries, consulted URLs, and explicit "not verified" disclosures
```

---

## Methodological Guardrails & Known Limits

> [!WARNING]
> **Critical Operational Boundaries**
> - **No guaranteed placement:** There is no publicly documented formula that guarantees a ChatGPT recommendation or citation.
> - **Separate crawler identities:** Allowing `ChatGPT-User` or `GPTBot` is **not** a substitute for allowing `OAI-SearchBot`.
> - **Separate measurement platforms:** Microsoft Bing AI Performance / Copilot data is **not** a direct ChatGPT Search dashboard.
> - **Separate funnel metrics:** *Eligible*, *retrieved*, *cited*, *mentioned*, *recommended*, *accurately described*, and *qualified referral* are distinct metrics and must never be conflated.
> - **Zero manipulative tactics:** Never fabricate testimonials, reviews, awards, author bios, hidden prompt injections, or mass programmatic doorway pages.

---

## Repository Structure

```text
answer-discovery-geo/
├── SKILL.md                        # Canonical Agent Skill specification (Phases 0–8 & acceptance gates)
├── RESEARCH_REPORT.md              # Empirical methodology background & source synthesis
├── assets/                         # Dark & light README wordmarks
├── references/                     # Question taxonomy (18 families), research, technical & eval playbooks
├── templates/                      # offer-brief.json, claim register, question map, page brief, eval sheet
├── scripts/
│   ├── seed_questions.py           # Hypothesis question generator (stdlib Python)
│   ├── site_readiness.py           # Read-only crawler & HTML heuristic auditor (stdlib Python)
│   └── validate_deliverables.py    # Deliverable quality-gate validator (stdlib Python)
├── examples/                       # Explicitly labeled fictional sample data
├── tests/                          # Python unittest suite verifying unbranded & non-planned invariants
└── LICENSE                         # Official MIT License
```

---

## Contributing

Contributions improving crawler heuristics, intent taxonomies, or evaluation templates are welcome.

1. Fork the repository and create a feature branch (`git checkout -b feat/your-improvement`).
2. Keep scripts strictly **Python 3.10+ standard library only** and add tests under `tests/`.
3. Run `python -m unittest discover -s tests -v` before opening a pull request.

---

## License

This project is licensed under the **[MIT License](LICENSE)**.

```text
Copyright (c) 2026 Syed Mahi
```

Developed by **[Syed Mahi](https://github.com/syedmahi-dev)** · **[syedmahi.me](https://syedmahi.me)**
