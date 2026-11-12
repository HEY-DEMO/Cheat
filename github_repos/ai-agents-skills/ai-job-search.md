> 🔗 **GitHub Repository**: [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search)

---

# 🎯 AI Job Search

> **An autonomous, local-first job application framework built on Claude Code that manages the complete career pipeline: market scraping, candidate-role ranking, LaTeX CV tailoring, cover letter drafting, and interview rehearsal.**

[![License: MIT](https://img.shields.io/badge/License-MIT-2A9D8F.svg)](https://opensource.org/licenses/MIT)
[![GitHub Stars](https://img.shields.io/github/stars/ai-job-search-dev/ai-job-search?style=social)](https://github.com/ai-job-search-dev/ai-job-search)
[![Built on Claude Code](https://img.shields.io/badge/built_on-Claude_Code-2A9D8F.svg)](https://claude.com/claude-code)
[![LaTeX Support](https://img.shields.io/badge/typesetting-LuaLaTeX%20%7C%20XeLaTeX-blue.svg)](https://tug.org/texlive/)
[![Upstream Repository](https://img.shields.io/badge/upstream-ai--job--search--dev%2Fai--job--search-teal.svg)](https://github.com/ai-job-search-dev/ai-job-search)

---

## 🚀 Overview

Applying for engineering roles in modern job markets is plagued by two extremes: spray-and-pray automated spam (which recruiters immediately filter) or exhausting manual tailoring of resumes and cover letters for dozens of openings.

**AI Job Search** is an open-source, local-first career automation framework created by Mads Lorentzen (who used it to transition from geophysics to AI engineering across 69 tailored applications and 20 first-round interviews). 

Rather than sending generic boilerplate, the framework acts as an autonomous career agency running locally on your hardware. It parses job listings, scores alignment against your ground-truth profile, synthesizes customized LaTeX resumes and cover letters using an adversarial drafter-reviewer loop, audits documents against Applicant Tracking Systems (ATS), and conducts realistic simulated interview rounds.

---

## ⚡ The 6-Step Command Loop

```mermaid
flowchart LR
    A["1. /setup<br/>Build Ground-Truth Profile"] --> B["2. /scrape<br/>Fetch Fresh Postings"]
    B --> C["3. /rank<br/>Shortlist Best Cultural & Technical Fits"]
    C --> D["4. /apply<br/>Adversarial Drafter-Reviewer CV & Letter"]
    D --> E["5. /interview<br/>Role-Specific Rehearsal & Q&A"]
    E --> F["6. /outcome<br/>Funnel Analytics & Retrospectives"]
```

### Command Lifecycle Reference

| Command | Action & Mechanism |
|---|---|
| **`/setup`** | Interactive onboarding that constructs your foundational profile (`data/profile.md`), salary baseline, relocation constraints, and verified technical achievements. |
| **`/scrape`** | Executes localized CLI scrapers (LinkedIn, FreeHire, Indeed, Jobindex) to pull raw listings into structured JSON cache. |
| **`/rank`** | Evaluates scraped postings against your profile using a strict multi-dimensional fit matrix, assigning match percentages and gap warnings. |
| **`/apply <url>`** | Runs a dual-agent pipeline: Agent A drafts a tailored resume and cover letter; Agent B reviews for hallucinated claims, ATS keywords, and LaTeX syntax errors. |
| **`/interview <company>`** | Ingests company filings, engineering blog posts, and glassdoor trends to conduct a mock interview with aggressive technical follow-ups. |
| **`/outcome <status>`** | Updates application funnel states (`applied`, `screen`, `technical`, `offer`, `rejected`), maintaining local conversion metrics. |

---

## 🛡️ The Drafter-Reviewer Guardrail

The framework enforces a strict zero-hallucination policy when compiling application documents:

```mermaid
sequenceDiagram
    autonumber
    actor User as Engineer
    participant Drafter as Drafter Subagent
    participant Reviewer as Adversarial Reviewer
    participant Compiler as LaTeX Engine (LuaTeX)

    User->>Drafter: /apply https://company.com/job/senior-infra
    Drafter->>Drafter: Extract requirements & map to data/profile.md
    Drafter->>Reviewer: Submit draft resume.tex & letter.tex
    Reviewer->>Reviewer: Cross-examine draft against profile.md (No fake metrics!)
    alt Hallucination or exaggerated skill detected
        Reviewer-->>Drafter: Reject: "Draft claims 4 years Kafka experience; profile shows 2"
        Drafter->>Drafter: Reframe around verified event-driven projects
        Drafter->>Reviewer: Resubmit corrected draft
    end
    Reviewer->>Compiler: Approve draft & compile PDFs
    Compiler-->>User: output/applications/company/cv.pdf & letter.pdf
```

---

## 📦 Installation & Quickstart

### Prerequisites

- **[Claude Code](https://claude.com/claude-code)** (or Codex / Antigravity with `AGENTS.md`)
- **Python 3.10+** (runs helper utilities and ATS validation)
- **[Bun](https://bun.sh)** (executes portal scrapers)
- **LaTeX Distribution**: TeX Live, MacTeX, TinyTeX, or MiKTeX (with `lualatex` and `xelatex`)
- **pypdf**: `pip install pypdf` (for ATS text extractability audits)

### 1. Initialize Private Repository

> [!IMPORTANT]
> Because `/setup` writes your real contact info, employment history, and compensation goals into git-tracked files, **never use a public fork**. Create a private clone:

```bash
# Clone the repository
gh repo clone ai-job-search-dev/ai-job-search
cd ai-job-search

# Repoint origin to your own private repository
git remote rename origin upstream
gh repo create ai-job-search --private --source=. --remote=origin --push
```

### 2. Install Job Search CLIs

```bash
# Installs zero-dependency scrapers via Bun
python tools/install_portal_clis.py
```

### 3. Build Your Base Profile

Launch Claude Code in the workspace and run the onboarding command:

```text
claude
> /setup
```

Answer the questions honestly. The assistant will compile your skills, career transitions, and portfolio achievements into `data/profile.md`.

---

## 💻 Practical Usage Walkthrough

### Tailoring a Job Application

```text
> /apply https://careers.datadoghq.com/detail/senior-distributed-systems-engineer/
```

**Output**:
1. Analyzes Datadog's job description.
2. Identifies matching profile nodes (Go, eBPF, distributed tracing).
3. Identifies missing criteria (Rust) and notes it as an honest gap rather than fabricating experience.
4. Generates `cv.tex` (compiled via `lualatex`) and `cover_letter.tex` (compiled via `xelatex`).
5. Runs `pypdf` to verify text streams can be parsed by Greenhouse, Lever, and Workday ATS systems.

### Simulating an Interview

```text
> /interview datadog
```

**Output**:
> *"Welcome! I see from your application that you rebuilt the query routing layer in your last role to handle 40k QPS. When traffic surged, how did you prevent cascading thundering-herd failures on the downstream cache layer?"*

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Anti-Pattern | ✅ Framework Best Practice |
|---|---|
| Allowing AI to fabricate years of experience or tools you've never used. | Enforcing strict verification against `data/profile.md`; unverified claims are flagged as fatal errors. |
| Submitting multi-column graphically heavy Canva PDF resumes. | Compiling clean, single-column LaTeX templates guaranteed to pass ATS text extractors. |
| Sending identical generic cover letters to 50 companies. | Tailoring the opening hook and value proposition to the specific company's recent engineering challenges. |
| Forgetting which resume variation was sent to which employer. | Automatically archiving timestamped PDF artifacts and compiled tex sources in `output/applications/<company>/`. |

---

## 🔗 Official Links

- **GitHub Repository**: [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search)
- **Author Story & Context**: [LinkedIn Application Funnel Breakdown](https://www.linkedin.com/in/mads-lorentzen/)
- **Setup Guide**: [SETUP.md Documentation](https://github.com/ai-job-search-dev/ai-job-search/blob/main/SETUP.md)

