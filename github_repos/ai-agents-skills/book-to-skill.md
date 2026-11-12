> 🔗 **GitHub Repository**: [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)

---

# 📚 book-to-skill

> **An automated compiler that distills any technical book, documentation directory, or PDF corpus into an open-standard Agent Skill (`SKILL.md`), enabling on-demand, zero-hallucination querying with 24×–51× fewer tokens.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Agent Skills Standard](https://img.shields.io/badge/Agent_Skills-Open_Standard-blueviolet.svg)](https://github.com/agentskills/agentskills)
[![GitHub Stars](https://img.shields.io/github/stars/virgiliojr94/book-to-skill?style=social)](https://github.com/virgiliojr94/book-to-skill)
[![Formats Supported](https://img.shields.io/badge/Formats-PDF%20%7C%20EPUB%20%7C%20DOCX%20%7C%20MD%20%7C%20HTML-brightgreen.svg)](https://github.com/virgiliojr94/book-to-skill)
[![Upstream Repository](https://img.shields.io/badge/upstream-virgiliojr94%2Fbook--to--skill-purple.svg)](https://github.com/virgiliojr94/book-to-skill)

---

## 🚀 Overview

Engineers buy foundational technical books (e.g., *Designing Data-Intensive Applications*, *Database Internals*, *Site Reliability Engineering*), read them once, and struggle to recall intricate details months later. 

Common workarounds fail:
- **Keyword searching PDFs**: Returns page references without conceptual synthesis.
- **Dumping entire PDFs into LLM context**: Incurs massive token costs, hits context degradation ("lost in the middle"), and triggers high API bills.
- **Asking naked LLMs**: Results in subtle hallucinations or fabricated API signatures.

**`book-to-skill`** converts any technical book, whitepaper collection, or internal documentation archive into a structured, modular agent skill adhering to the open **Agent Skills** specification. 

Instead of dumping 300,000 tokens into the prompt on every query, `book-to-skill` extracts mental models, chapter indexes, and decision matrices once. When you ask a question, your agent dynamically loads only the precise chapter required, cutting token consumption by **24× to 51×**.

---

## ⚡ Architecture: The Two-Stage Pipeline

```mermaid
flowchart TD
    subgraph Ingestion ["Stage 1: Deterministic Extractor (Python)"]
        A["Source Document<br/>(PDF, EPUB, DOCX, Markdown)"] --> B["Section & Chapter Parser"]
        B --> C["Metadata & Formula Extractor"]
        C --> D["Normalized Clean Markdown"]
    end

    subgraph Compilation ["Stage 2: Spec-Driven Generator (Agent)"]
        D --> E["Extract Mental Models & Principles"]
        D --> F["Synthesize Decision Cheatsheets"]
        D --> G["Compile Alphabetical Glossary"]
        D --> H["Partition Per-Chapter Reference Files"]
    end

    subgraph GeneratedSkill ["Target Agent Skill Structure"]
        E --> S1["SKILL.md (~4k tokens)"]
        F --> S2["cheatsheet.md (~1k tokens)"]
        G --> S3["glossary.md (~1.5k tokens)"]
        H --> S4["chapters/ch01-*.md (~1k tokens each)"]
    end
```

---

## 📦 What the Compiler Generates

Running `/book-to-skill <source>` compiles a production-grade skill inside `~/.agents/skills/<slug>/`, auto-discovered by Claude Code, Codex, GitHub Copilot CLI, Amp, Hermes Agent, and OpenCode:

| Generated File | Role & Contents | Budget |
|---|---|---|
| **`SKILL.md`** | High-level mental models, core principles, routing rules, and the complete chapter index. Always read first by the agent. | ~4,000 tokens |
| **`chapters/ch*.md`** | Deep technical content, worked proofs, code implementations, and trade-off analyses partitioned per chapter. **Loaded strictly on demand**. | ~1,000 tokens / chapter |
| **`glossary.md`** | Alphabetical registry of terms, mathematical notation, and formal definitions with cross-chapter anchors. | ~1,500 tokens |
| **`patterns.md`** | Complete catalog of architectural patterns, algorithms, and failure recovery protocols described in the book. | ~2,000 tokens |
| **`cheatsheet.md`** | Actionable decision tables, "when-to-use-X-over-Y" heuristics, and operational constraints. | ~1,000 tokens |

---

## 💸 The "Discovery Loop Tax" Explained

When an agent reads a raw PDF, it engages in an expensive discovery loop on every turn:
1. Ingests raw document pages (high token load).
2. Searches table of contents.
3. Backtracks through irrelevant sections.
4. Synthesizes an ad-hoc answer.

`book-to-skill` pays the structural indexing cost **once at conversion time**. Subsequent queries load only the lightweight index plus the single relevant chapter:

| Query Scenario | Raw PDF Ingestion | With `book-to-skill` | Token Reduction |
|---|---|---|---|
| Single architectural question | ~185,000 tokens | ~5,200 tokens | **35.5× reduction** |
| Follow-up on edge-case handling | ~210,000 tokens | ~4,100 tokens | **51.2× reduction** |
| Comparing two algorithms | ~190,000 tokens | ~6,800 tokens | **27.9× reduction** |

---

## 🛠️ Installation & Usage

### 1. Adding the Skill to Your Agent

```bash
# Clone directly into the cross-agent skills directory
git clone https://github.com/virgiliojr94/book-to-skill.git ~/.agents/skills/book-to-skill
```

Or invoke your coding agent:
```text
Install the book-to-skill skill from https://github.com/virgiliojr94/book-to-skill
```

### 2. Converting a Technical Resource

```bash
# Convert a single PDF book
/book-to-skill ./books/designing-data-intensive-applications.pdf

# Convert an EPUB publication
/book-to-skill ./books/database-internals.epub

# Convert an entire folder of internal RFCs / documentation
/book-to-skill ./docs/architecture-decision-records/
```

### 3. Querying the Resulting Skill

Once compiled, query the skill directly using its slug prefix:

```text
# Querying specific distributed systems invariants
/ddia How does total order broadcast relate to linearizable storage?

# Auditing code against the book's principles
/database-internals Review our LSM-tree compaction logic in engine/compactor.go
```

---

## 🏢 Beyond Books: High-Value Use Cases

- **Internal Engineering Runbooks**: Convert complex incident management manuals and post-mortem procedures into an interactive response skill.
- **Design & Architecture Systems**: Compile corporate brand books, accessibility standards, and API style guides so agents write compliant code by default.
- **Academic Research Clusters**: Ingest 15 related whitepapers into a single unified skill with cross-paper citations.
- **Legal & Compliance Specs**: Transform SOC 2, HIPAA, or ISO 27001 audit frameworks into queryable evaluation gates.

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Anti-Pattern | ✅ Better Approach |
|---|---|
| Asking an agent to summarize an entire 600-page book in one chat prompt. | Compiling the book into structured chapter skills loaded lazily. |
| Storing compiled skills only in temporary session scratchpads. | Placing skills in `~/.agents/skills/` for universal cross-agent persistence. |
| Relying on pure vector embeddings that miss sequential chapter logic. | Combining deterministic document parsing with on-demand chapter loading. |

---

## 🔗 Official Links

- **GitHub Repository**: [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)
- **Agent Skills Standard**: [agentskills.io](https://agentskills.io)
- **Documentation & Benchmarks**: [book-to-skill Performance Studies](https://github.com/virgiliojr94/book-to-skill/blob/main/docs/performance.md)

