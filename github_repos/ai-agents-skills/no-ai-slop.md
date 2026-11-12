> 🔗 **GitHub Repository**: [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop)

---

# ✍️ No AI Slop

> **An AI editing and writing skill for Claude Code, Codex, and ChatGPT that detects and purges 20+ patterns of formulaic AI clichés, robotic cadence, and synthetic puffery while preserving author voice.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![GitHub Stars](https://img.shields.io/github/stars/petergyang/no-ai-slop?style=social)](https://github.com/petergyang/no-ai-slop)
[![Agent Skills](https://img.shields.io/badge/skills.sh-petergyang%2Fno--ai--slop-blueviolet.svg)](https://skills.sh)
[![Upstream Repository](https://img.shields.io/badge/upstream-petergyang%2Fno--ai--slop-crimson.svg)](https://github.com/petergyang/no-ai-slop)

---

## 🚀 Overview

Modern large language models produce grammatically immaculate prose that feels dead on arrival. Because training data rewards agreeable, balanced, and authoritative-sounding phrasing, AI writing defaults to predictable tropes: false dichotomies, throat-clearing declarations, dramatic one-sentence paragraphs, and pseudo-philosophical conclusions.

When writers use AI to polish their drafts, the models routinely sand down the idiosyncratic cadence, subtle humor, specific jargon, and deliberate fragments that give writing human authenticity.

**No AI Slop** is a specialized prompt framework, evaluation engine, and agent skill created by Peter Yang. It acts as an aggressive filter against 20+ documented AI writing clichés without flattening the author's distinct personality or voice.

---

## ⚡ The 10 Most Common AI Slop Archetypes

```mermaid
graph TD
    subgraph SlopPatterns ["Catalog of AI Writing Tropes"]
        P1["Binary Contrasts<br/>'It's not X. It's Y.'"]
        P2["Throat-Clearing<br/>'Here's the thing...'"]
        P3["Faux-Insight<br/>'What nobody tells you...'"]
        P4["Dramatic Fragments<br/>'That's it. That's the post.'"]
        P5["Puffery & Superlatives<br/>'Marks a pivotal moment...'"]
        P6["Fake-Profound Endings<br/>'The future is already here.'"]
    end

    subgraph Remediation ["Skill Remediation Rules"]
        R1["Direct Assertion without False Dilemma"]
        R2["Immediate Substance without Warmup"]
        R3["Empirical Data & Concrete Details"]
        R4["Natural Sentence Rhythms"]
        R5["Measured Factual Statements"]
        R6["Grounded Practical Takeaways"]
    end

    P1 --> R1
    P2 --> R2
    P3 --> R3
    P4 --> R4
    P5 --> R5
    P6 --> R6
```

### Slop Classification & Antidotes

| # | Slop Pattern | Example AI Cliche | Antidote / Human Alternative |
|---|---|---|---|
| **1** | **Binary Contrast** | *"It's not about speed. It's about precision."* | State the affirmative point directly without setting up an artificial strawman. |
| **2** | **Throat-Clearing Opener** | *"Here's the thing,"* or *"Let me be clear."* | Delete the preamble completely and start on the substance. |
| **3** | **Faux-Insight Setup** | *"What nobody tells you about distributed systems is..."* | Name the specific technical trade-off immediately. |
| **4** | **Colon Reveal** | *"The best part: it just works."* | Integrate the observation into natural sentence structure. |
| **5** | **Dramatic Fragment** | *"That's it. That's the whole tweet."* | Express full thoughts rather than manufactured mic-drop theatrics. |
| **6** | **Superficial Puffery** | *"Highlighting the company's tireless commitment to innovation."* | Cite specific metrics, shipped features, or engineering achievements. |
| **7** | **Importance Escalation** | *"This marks a pivotal moment and stands as a testament to..."* | Describe the real-world operational change objectively. |
| **8** | **Weasel Attribution** | *"Experts agree that..."* or *"Studies show..."* | Provide the actual author, paper citation, or benchmark dataset. |
| **9** | **Synonym Cycling** | *"The agent sorts your inbox. The digital assistant drafts replies."* | Use consistent, accurate terminology rather than thesaurus churn. |
| **10** | **Fake-Profound Outro** | *"The future isn't coming. It's already here."* | Conclude with an actionable recommendation, open question, or concrete summary. |

---

## 📦 Installation & Setup

### Option 1: Via the Skills CLI (Recommended)

Install globally into all detected coding assistants (Claude Code, Cursor, Codex):

```bash
npx skills add petergyang/no-ai-slop --skill no-ai-slop --global --yes
```

---

### Option 2: Natural Language Prompt

Paste this into ChatGPT, Claude Code, or Codex:

```text
Install the /no-ai-slop skill globally from https://github.com/petergyang/no-ai-slop
```

---

### Option 3: Manual Installation for Claude Code

```bash
mkdir -p ~/.claude/skills/no-ai-slop
curl -fsSL https://raw.githubusercontent.com/petergyang/no-ai-slop/main/skills/no-ai-slop/SKILL.md \
  -o ~/.claude/skills/no-ai-slop/SKILL.md
curl -fsSL https://raw.githubusercontent.com/petergyang/no-ai-slop/main/skills/no-ai-slop/eval.md \
  -o ~/.claude/skills/no-ai-slop/eval.md
```

---

## 🛠️ Usage & Commands

### 1. Edit and Clean Your Draft

```text
/no-ai-slop [paste your article, announcement, or documentation draft here]
```

**What the skill outputs**:
1. Cleaned version with all 20+ patterns resolved.
2. A bulleted audit detailing every specific trope removed and why.
3. Confirmation that your unique vocabulary and rhythm were preserved.

### 2. Audit Existing Text for Slop

```text
/no-ai-slop is this slop? [paste candidate text]
```

The assistant identifies and quotes every specific pattern present in the text without guessing whether an AI wrote it.

### 3. Satirical Slop Generation

```text
Draft an AI slop post about Kubernetes and edge computing
```

Generates an exaggerated parody post combining every corporate AI cliché for team amusement.

---

## 🔍 Before & After Real-World Transformation

<table>
<tr>
<th width="50%">❌ Original AI Draft</th>
<th width="50%">✅ After <code>/no-ai-slop</code> Pass</th>
</tr>
<tr>
<td>

Building software in 2026 isn't about writing code. It's about orchestrating intelligence.
<br/><br/>
Here's the thing: most engineering teams are still treating AI like a glorified autocomplete. But what nobody tells you is that autonomous agents are fundamentally rewriting the SDLC.
<br/><br/>
The best part: they don't get tired.
<br/><br/>
This release marks a pivotal moment in our architectural journey—a true testament to our team's relentless pursuit of developer experience excellence. 
<br/><br/>
The future isn't coming. It's already here.

</td>
<td>

In 2026, software development centers around coordinating autonomous agent loops alongside traditional compilers.
<br/><br/>
Many teams limit AI to autocomplete, missing how agents can run multi-step test and refactoring loops independently.
<br/><br/>
This release integrates automated linting agents into our CI pipeline, reducing pull request review cycles from 4 hours to 25 minutes.

</td>
</tr>
</table>

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Anti-Pattern | ✅ Better Approach |
|---|---|
| Letting an LLM rewrite your entire essay from a brief bullet list. | Drafting the essay in your own voice first, then running `/no-ai-slop` as an editorial pass. |
| Accepting vague marketing puffery in technical changelogs. | Requiring exact benchmarks, pull request numbers, and API signature changes. |
| Relying on automated AI detectors (which trigger on vocabulary frequency). | Auditing specific stylistic tropes and rhetorical crutches directly. |

---

## 🔗 Official Links

- **GitHub Repository**: [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop)
- **Creator Website**: [Behind the Craft](https://behindthecraft.com)
- **Author Newsletter**: [Creator Economy by Peter Yang](https://creatoreconomy.so)

