> 🔗 **GitHub Repository**: [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)

---

# 🧠 LearnHarness

> **An open-source agent harness for mastering difficult technical concepts through diagnostic measurement, dependency-mapped lessons, and persistent knowledge graphs.**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](https://opensource.org/licenses/AGPL-3.0)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![GitHub Stars](https://img.shields.io/github/stars/amosblomqvist/learnharness?style=social)](https://github.com/amosblomqvist/learnharness)
[![Upstream Repository](https://img.shields.io/badge/upstream-amosblomqvist%2Flearnharness-blueviolet.svg)](https://github.com/amosblomqvist/learnharness)

---

## 🚀 Overview

Most AI tutoring tools operate as passive answer machines: you ask a question, receive an explanation, and assume you understand. When confronted with difficult technical concepts (e.g., distributed consensus, type theory, kernel internals), this passive loop creates an illusion of competence that collapses under real-world application.

**LearnHarness** replaces passive reading with an active, agent-driven pedagogical loop:
- **Diagnostic Baseline**: Measures where your understanding ends on every prerequisite before teaching begins.
- **Dependency Map**: Constructs a targeted directed acyclic graph (DAG) connecting what you already grasp to your target concept.
- **Step-by-Step Scaffolding**: Builds understanding one inferential leap at a time. The agent requires you to predict outcomes and explain reasoning before revealing answers.
- **Persistent Knowledge Graph**: Accumulates validated propositions, reasoning chains, and conceptual links across sessions rather than discarding session context.

---

## ⚡ The Four-Phase Learning Loop

```mermaid
graph TD
    subgraph Loop ["LearnHarness Pedagogical Loop"]
        A["1. Measure<br/>Find boundary of understanding via probing questions"] --> B["2. Plan<br/>Generate dependency DAG from baseline to goal"]
        B --> C["3. Teach<br/>Predict → Scaffold → Verify understanding"]
        C --> D["4. Practice<br/>Retrieval practice without naming target concept"]
        D -->|Reinforce / Surface Gaps| A
    end

    subgraph Memory ["Long-Term Knowledge Graph"]
        K1["Propositions & Premises"]
        K2["Reasoning Chains"]
        K3["Cross-Session Mastery"]
    end

    C -.->|Persist Claims| Memory
    Memory -.->|Seed Next Session| B
```

### Core Architecture Components

| Phase / Component | Function & Mechanism |
|---|---|
| **1. Diagnostic Measurement** | Probes your mental model with targeted questions, assessing confidence scores and self-reported reasoning to determine where prerequisite understanding ends. |
| **2. Dynamic Dependency Plan** | Generates an inspectable dependency map from baseline knowledge to the goal. Re-plans automatically if foundational confusions emerge mid-lesson. |
| **3. Socratic Teaching** | Presents concise concept increments. Enforces prediction before explanation; confusion must be resolved before proceeding to dependent steps. |
| **4. Retrieval Practice** | Delivers diverse, out-of-context challenges that force memory retrieval and synthesis without naming the target pattern up front. |
| **Think-Out-Loud Stream** | Dedicated input fields capture stream-of-consciousness explanations, doubts, and half-formed hypotheses via typing or speech dictation. |
| **Propositional Knowledge Graph** | Stores learned concepts as atomic propositions tied to supporting premises and source session links, accessible by future learning loops. |

---

## 📦 Installation & Setup

LearnHarness is available as a desktop application (macOS Apple Silicon, Windows x64, Linux AppImage/deb) and as a self-hosted developer suite.

### Option 1: Desktop Application

Download prebuilt releases from the official portal or GitHub:
- **macOS (Apple Silicon)**: Download `.dmg`, drag to Applications.
- **Windows (x64)**: Run the `.exe` installer.
- **Linux (x64)**: Download `.AppImage` (`chmod +x` and execute) or install the `.deb` package.

### Option 2: Running from Source

```bash
# Clone the repository
git clone https://github.com/amosblomqvist/learnharness.git
cd learnharness

# Install dependencies and setup plugin harness
npm ci
npm run plugins:setup

# Start the local development web server
npm run dev
# Accessible at http://localhost:3000

# Execute unit and provider test suites
npm test
```

---

## 🔌 Provider & Agent Integrations

LearnHarness connects directly to your own models and tools without subscriptions or token markups:

| Integration | Supported Endpoints / Providers | Configuration Notes |
|---|---|---|
| **Coding Agents** | Claude Code CLI | Point LearnHarness directly to your local `claude` CLI binary. |
| **Hosted LLMs** | Anthropic, OpenAI, Google Gemini, Groq, Mistral | Configure API keys in `Settings → Providers`. Includes real-time token cost estimation. |
| **Local Models** | Ollama, LM Studio, vLLM, LocalAI | Enter your local OpenAI-compatible endpoint (e.g., `http://localhost:11434/v1`). |
| **Web Research** | Tavily, Brave, Exa, Firecrawl | Grants agents background web research capabilities to verify factual citations. |
| **Audio Dictation** | Whisper / Local speech-to-text | Enables hands-free verbal explanations into the think-out-loud stream. |

---

## 🛠️ Usage Workflow

### 1. Initiating a Concept Session

1. Open LearnHarness and define your target learning objective:
   ```text
   Goal: "Understand Raft consensus leader election and log replication invariants"
   Prerequisites I know: "Basic networking, TCP/IP, state machines, primary-replica replication"
   ```
2. The agent executes initial diagnostic probes:
   > *"What prevents two servers in a basic primary-backup cluster from both believing they are primary during a network partition?"*
3. Enter your explanation into the **Think Out Loud** panel.

### 2. Inspecting the Generated Dependency Map

LearnHarness renders a visual roadmap before proceeding:
```
[Distributed State Machines] ──► [Split-Brain Vulnerability]
                                           │
                                           ▼
[Randomized Election Timers] ──► [Quorum Leader Election]
                                           │
                                           ▼
[Term Monotonicity] ──────────► [Log Matching Property]
```

### 3. Reviewing the Knowledge Graph

All validated concepts are saved locally as plain markdown propositions with directional edges. You can inspect, edit, or export your graph at any time.

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Ineffective Learning Pattern | ✅ LearnHarness Approach |
|---|---|
| Skimming AI-generated summaries without testing comprehension. | Enforcing prediction and reasoning *before* reading the formal explanation. |
| Treating forgotten concepts as personal failure. | Generating retrieval practice problems drawn directly from past knowledge graph nodes. |
| Relying on cloud lock-in for notes and flashcard histories. | Storing all graph data, session transcripts, and prompts locally in open formats. |
| Hiding model prompt templates behind proprietary APIs. | Full system prompt inspectability and editable pedagogical plugins. |

---

## 🌍 Real-World Use Case

**Scenario**: A senior frontend engineer needs to transition to systems programming and understand memory safety semantics, borrow checking, and lifetimes in Rust.

**Workflow**:
1. The engineer inputs: `"Master Rust borrow checker mechanics, non-lexical lifetimes (NLL), and interior mutability (`RefCell`, `Mutex`)."`
2. LearnHarness diagnoses existing C/C++ pointer knowledge, highlights where manual heap mental models clash with affine types, and drafts a 6-step dependency ladder.
3. In Step 3, LearnHarness presents a code snippet and asks: *"Will this compile under Rust 2021 edition? Why does the reference invalidation occur here?"*
4. The engineer thinks out loud; the agent corrects a misconception regarding lexical scopes vs. non-lexical lifetimes before moving to smart pointers.
5. Two weeks later, LearnHarness automatically injects an unannounced lifetime puzzle into a practice session to verify retention.

---

## 🔗 Official Links

- **GitHub Repository**: [amosblomqvist/learnharness](https://github.com/amosblomqvist/learnharness)
- **Official Website & Downloads**: [learnharness.ai](https://learnharness.ai)
- **Community Discord**: [LearnHarness Discord](https://discord.gg/5tCHHQEB2e)

