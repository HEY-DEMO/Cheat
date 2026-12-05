> 🔗 **GitHub Repository**: [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)

---

# 🌟 Awesome LLM Apps

> **A massive, Apache-2.0 open-source collection of 100+ end-to-end AI agents, installable agent skills, multi-agent teams, voice AI agents, MCP integrations, Generative UI frontends, and RAG pipelines.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Python](https://img.shields.io/badge/Language-Python-3776AB.svg?logo=python&logoColor=white)](https://www.python.org)
[![GitHub Stars](https://img.shields.io/github/stars/Shubhamsaboo/awesome-llm-apps?style=social)](https://github.com/Shubhamsaboo/awesome-llm-apps)
[![Upstream Repository](https://img.shields.io/badge/upstream-Shubhamsaboo%2Fawesome--llm--apps-blueviolet.svg)](https://github.com/Shubhamsaboo/awesome-llm-apps)

---

## 🚀 Overview

**`Shubhamsaboo/awesome-llm-apps`** is a hands-on repository of 100+ production-style AI applications, installable agent skills, and Retrieval-Augmented Generation (RAG) tutorials built to work across Claude, Gemini, GPT, DeepSeek, Llama, and Qwen (both cloud APIs and local models).

Unlike link-only "awesome" lists, every template in this repository ships runnable code tested end-to-end under the **Apache-2.0** license—ranging from single-file Streamlit starter agents to multi-agent teams, always-on background scouts, voice pipelines, MCP apps, and framework crash courses.

---

## 🗂️ Template & Skill Categories

```mermaid
graph TD
    Root["Awesome LLM Apps (100+ Templates)"]
    Root --> S["🧩 Agent Skills<br/>(Claude Code, Codex, Cursor)"]
    Root --> A["🤖 Starter & Advanced Agents<br/>(Single, Always-On, Multi-Agent Teams)"]
    Root --> V["🗣️ Voice & Generative UI<br/>(Live Audio, Interactive Frontends)"]
    Root --> M["♾️ MCP AI Agents<br/>(Browser, GitHub, Notion, Airbnb/Maps)"]
    Root --> R["📀 RAG & Memory<br/>(Agentic RAG, CRAG, Hybrid, Local)"]
    Root --> C["🧑‍🏫 Crash Courses & Optimization<br/>(Google ADK, OpenAI Agents SDK, LoRA)"]
```

| Category | Directory | Highlights & Examples |
|---|---|---|
| **🧩 Agent Skills** | `agent_skills/` | Installable coding-agent skills (`project-graveyard`, `first-reader`, `scope-creep-detector`, `commit-archaeologist`, `dependency-doctor`, `thinking-out-loud`, `self-improving-agent-skills`). |
| **🛠️ Standalone Apps & Tools** | `advanced_llm_apps/` | Interactive studios and extensions such as `excaliflow` (animated diagrams & MCP App), `needle`, `ripple`, and `take-back-your-tv`. |
| **🌱 Starter AI Agents** | `starter_ai_agents/` | Single-file starter apps: travel planner, blog-to-podcast, CSV/Excel data analyst, medical imaging, mixture-of-agents, xAI finance, and web scraping agents. |
| **🚀 Advanced & Always-On Agents** | `advanced_ai_agents/` · `always_on_agents/` | Deep research, fraud investigation, VC due diligence, system architect (DeepSeek R1 + Claude), scheduled HN briefing, and release radar agents. |
| **🤝 Multi-Agent Teams** | `advanced_ai_agents/multi_agent_apps/agent_teams/` | Coordinated agent teams for competitor intelligence, finance, legal analysis, recruitment, real estate, software scoping (CrewAI), and blind LLM diff panels. |
| **🗣️ Voice AI & Generative UI** | `voice_ai_agents/` · `generative_ui_agents/` | Real-time voice intake/RAG agents and interactive Generative UI apps (kanban boards, dashboard canvases, MCP App builder, shadcn generator). |
| **♾️ MCP AI Agents** | `mcp_ai_agents/` | Model Context Protocol agents for browser automation, GitHub repo analysis, Notion, multi-MCP routing, and dependency upgrade advising. |
| **📀 RAG & Memory Systems** | `rag_tutorials/` · `llm_apps_with_memory_tutorials/` | Agentic RAG, Corrective RAG (CRAG), hybrid local/cloud search, Vision RAG, Knowledge Graph RAG with citations, and persistent user memory apps. |
| **🧑‍🏫 Crash Courses & Tuning** | `ai_agent_framework_crash_course/` · `llm_finetuning_tutorials/` | Hands-on crash courses for **Google ADK** and **OpenAI Agents SDK**, plus 4-bit LoRA fine-tuning recipes (Gemma 3, Llama 3.2) and token optimization tools. |

---

## 📦 Installation & Quickstart

### Option 1: Install an Agent Skill (Claude Code, Codex, Cursor)

Install any individual skill directly via `npx skills add`:

```bash
# Example: install the Project Graveyard skill
npx skills add https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills/project-graveyard
```

Then ask your coding agent in plain English:
```text
"Why do I never finish my side projects?"
```

### Option 2: Clone and Run Any Agent or RAG App

```bash
# 1. Clone the repository
git clone https://github.com/Shubhamsaboo/awesome-llm-apps.git

# 2. Navigate to any template directory
cd awesome-llm-apps/starter_ai_agents/ai_travel_agent

# 3. Install dependencies and launch
pip install -r requirements.txt
streamlit run travel_agent.py
```

---

## 💻 Example Workflows

### Running a Local, Zero-API-Key RAG Pipeline

Explore offline document question-answering in `rag_tutorials/local_rag_agent/` or `rag_tutorials/local_hybrid_search_rag/` using local models (Llama 3.2 / DeepSeek / EmbeddingGemma) and vector stores such as Qdrant:

```bash
cd awesome-llm-apps/rag_tutorials/local_rag_agent
pip install -r requirements.txt
streamlit run local_rag_agent.py
```

### Learning Agent Frameworks End-to-End

Start with the structured crash courses in `ai_agent_framework_crash_course/`:
- **Google ADK Crash Course** (`google_adk_crash_course/`): Covers starter agents, structured outputs, function/MCP tools, memory, callbacks, plugins, and multi-agent orchestration.
- **OpenAI Agents SDK Crash Course** (`openai_sdk_crash_course/`): Covers tools, structured outputs, memory, evaluations, handoffs, swarm orchestration, and routing logic.

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Anti-Pattern | ✅ Better Approach |
|---|---|
| Building a multi-agent team before verifying a single-agent prompt works. | Prototype with a single-file template in `starter_ai_agents/` first, then graduate to `agent_teams/` only when specialization is required. |
| Hardcoding cloud API keys for prototyping on sensitive local documents. | Start from `rag_tutorials/local_rag_agent/` or `deepseek_local_rag_agent/` to keep embeddings and inference completely local. |
| Ignoring evaluation gates when writing custom agent skills. | Follow the structure in `agent_skills/self-improving-agent-skills/` so skills are tested against evals before deployment. |

---

## 🔗 Official Links

- **GitHub Repository**: [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)
- **Step-by-Step Tutorials**: [Unwind AI](https://www.theunwindai.com)
- **Agent Skills Directory**: [agent_skills/](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills)
