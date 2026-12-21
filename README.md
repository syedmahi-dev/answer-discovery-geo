# Answer Discovery GEO

[![License: MIT](https://img.shields.io/badge/License-MIT-111827?style=flat-square)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Format-Agent%20Skills%20Spec-2563EB?style=flat-square)](https://github.com/agentskills/agentskills/blob/main/docs/specification.mdx)
[![Python 3 Stdlib](https://img.shields.io/badge/Python-3.9%2B%20Stdlib%20Only-3776AB?style=flat-square)](scripts/)

An open-format **Agent Skill** for evidence-led **Generative Engine Optimization (GEO)** and unbranded problem-to-solution discovery. Instead of generating synthetic keyword spam, it guides coding and research agents to mine real buyer questions, evaluate honest product fit, architect verifiable answer pages, audit AI crawler eligibility, and run unbiased ChatGPT Search citation evaluations.

Used in production to plan the question research and answer architecture behind [Vendryx](https://getvendryx.com).

---

## Workflow Pipeline

```mermaid
flowchart LR
    A["1. DISCOVER (Mine Unbranded Buyer Questions & Alternatives)"] --> B["2. PLAN (Score Honest Fit & Map Minimal Answer Pages)"]
    B --> C["3. IMPLEMENT (Draft Evidence-Led Pages & Audit SearchBot Access)"]
    C --> D["4. EVALUATE (Baseline ChatGPT Search Citations & Validate Deliverables)"]
```

### Supported Execution Modes

- **`FULL`** — End-to-end research, honest-fit scoring, page briefs, technical crawlability audit, and ChatGPT Search evaluation sheet.
- **`DISCOVER`** — Hypothesis question seeding and source mining across real buyer workflows.
- **`PLAN`** — Claim register, fit scoring, and minimal high-utility page mapping.
- **`IMPLEMENT`** — Evidence-backed answer page briefs and technical crawler/HTML eligibility checks.
- **`EVALUATE`** — Unbiased ChatGPT Search baseline testing and deliverable validation gates.

---

## Repository Contents

```text
answer-discovery-geo/
├── SKILL.md                        # Primary Agent Skill specification & operating protocol
├── references/                     # Question taxonomy, source mining, technical playbook, test protocol
├── templates/                      # Input brief, research log, claim register, question map, page brief
├── scripts/
│   ├── seed_questions.py           # Hypothesis question generator from an offer brief (not volume data)
│   ├── site_readiness.py           # Read-only URL, robots.txt & HTML crawlability heuristic checker
│   └── validate_deliverables.py    # Automated quality gates for generated GEO artifacts
├── examples/                       # Labeled fictional sample offer & example outputs
├── tests/                          # Python unittest suite for helper scripts
├── RESEARCH_REPORT.md              # Methodology background and empirical citations
└── LICENSE                         # MIT License
```

---

## Installation

Copy the `answer-discovery-geo` directory into your agent harness's skills directory:

| Agent Harness | Global Path | Repo-Local Path |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/skills/answer-discovery-geo/` | `.claude/skills/answer-discovery-geo/` |
| **Codex** | `${CODEX_HOME:-$HOME/.codex}/skills/answer-discovery-geo/` | `.agents/skills/answer-discovery-geo/` |
| **Antigravity / Other** | Your harness's configured Agent Skills directory | `.agents/skills/answer-discovery-geo/` |

---

## Usage

### Prompting Your Agent

> Use `answer-discovery-geo` in `FULL` mode. Our offering is `[describe capabilities and verifiable proof]`. Audience: `[role / location / language]`. Find evidence-backed unbranded questions and current alternatives, score honest fit, plan minimal useful pages, audit OpenAI SearchBot access, and establish a ChatGPT Search baseline. Do not treat generated question hypotheses as search-volume data and do not claim live recommendations without testing.

### Local Helper CLI (Zero External Dependencies)

All helper scripts run on the **Python 3 standard library** — no `pip install` required:

```bash
# Generate hypothesis question seeds from a structured offer brief
python scripts/seed_questions.py examples/fictional-offer.json --output question-seeds.csv

# Run read-only URL, robots.txt, and HTML readiness heuristics
python scripts/site_readiness.py https://example.org --json eligibility.json

# Validate a completed GEO deliverable folder against quality gates
python scripts/validate_deliverables.py /path/to/geo-project

# Run the unit test suite
python -m unittest discover -s tests -v
```

### Standard Deliverable Output

```text
geo-project/
├── 01-offer-and-claims.csv
├── 02-question-map.csv
├── 03-opportunities.csv
├── 04-page-briefs.md
├── 05-technical-audit.md
├── 06-chatgpt-evaluations.csv
├── 07-action-plan.md
└── 08-research-log.md
```

---

## Methodological Guardrails

- **No black-box ranking guarantees:** There is no publicly documented formula that guarantees a ChatGPT recommendation.
- **Separate telemetry properly:** Bing AI Performance data is not a direct ChatGPT Search dashboard.
- **Hypotheses ≠ search volume:** Agent-generated question banks are starting hypotheses until validated against real buyer conversations and search evidence.
- **Crawlability over gimmicks:** Prioritize clean, crawlable, evidence-backed answer pages over `llms.txt` hype or mass programmatic landing pages.

---

## License

MIT License — Copyright (c) 2026 [Syed Mahi](https://syedmahi.me). See [LICENSE](LICENSE) for details.
