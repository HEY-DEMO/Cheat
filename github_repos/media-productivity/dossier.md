> 🔗 **GitHub Repository**: [AienTech/dossier](https://github.com/AienTech/dossier)

---

# 📑 Dossier

> **A self-hosted, privacy-first career management and job search platform. Stores one verified career profile, drafts tailored resumes and cover letters using local LLMs (Ollama) or Claude via MCP, and tracks every application from draft to offer.**

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](https://opensource.org/licenses/AGPL-3.0)
[![Docker Image](https://img.shields.io/badge/docker-ghcr.io%2Faientech%2Fdossier-2496ED.svg?logo=docker&logoColor=white)](https://github.com/AienTech/dossier/pkgs/container/dossier)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-000000.svg?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL-18-4169E1.svg?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![GitHub Stars](https://img.shields.io/github/stars/AienTech/dossier?style=social)](https://github.com/AienTech/dossier)
[![Upstream Repository](https://img.shields.io/badge/upstream-AienTech%2Fdossier-indigo.svg)](https://github.com/AienTech/dossier)

---

## 🚀 Overview

Job seekers who tailor resumes manually face hours of repetitive reformatting, while those who use third-party cloud AI resume builders surrender their complete employment history, contact details, and compensation targets to commercial data brokers. Furthermore, generic AI models frequently hallucinate qualifications, exposing candidates to embarrassing interview discrepancies.

**Dossier** is a self-hosted, single-user application designed to run on a personal server, Docker container, or local desktop:
- **Absolute Data Sovereignty**: All resumes, private notes, and correspondence stay in your own PostgreSQL database or local SQLite file.
- **Local or Private LLM Inference**: Connects directly to local models via Ollama or LM Studio, ensuring your career history never leaves your machine.
- **Strict Anti-Hallucination Policy**: Dossier only drafts resumes using verified facts from your master profile. Requirements that your profile lacks are explicitly flagged as skill gaps rather than fabricated.
- **Native Claude MCP Integration**: Exposes an MCP connector allowing Claude Desktop or Claude Code to query your applications, rank postings, and stage draft documents.

---

## ⚡ System Architecture

```mermaid
graph TD
    subgraph Client ["Client Interfaces"]
        W["Web Browser UI (Next.js 16)"]
        C["Claude Apps / Claude Code (via MCP)"]
    end

    subgraph DossierCore ["Dossier Server"]
        App["Dossier Application Engine"]
        Chromium["Headless Chromium (PDF Renderer)"]
        Queue["Background Job Agent & Backup Queue"]
    end

    subgraph Intelligence ["LLM Engines (User Choice)"]
        Local["Local LLM (Ollama / LM Studio)"]
        Cloud["Hosted API (Anthropic, OpenAI, Mistral)"]
    end

    subgraph Storage ["Private Storage"]
        DB["PostgreSQL 18 or SQLite File"]
        Data["Exportable JSON & PDF Vault"]
    end

    W --> App
    C --> App
    App --> Chromium
    App --> Queue
    App <--> Intelligence
    App <--> Storage
```

---

## 🛠️ Key Capabilities

| Feature | Detailed Capabilities |
|---|---|
| **Master Profile Editor** | Organizes work history, open-source projects, certifications (with verification URLs), publications (rendered word-for-word), and references. Includes an intelligent profile strength meter. |
| **12 Resume Themes** | Built-in theme builder with live preview. Renders pixel-perfect, single-column and two-column PDFs via server-side Chromium in ~0.25 seconds. |
| **Job Market Scrapers** | Integrated searches across JSearch (LinkedIn, Indeed), Adzuna, FreeHire, Y Combinator startup directories, and Hacker News monthly "Who is hiring?" threads. |
| **Autonomous Job Agent** | Runs up to three saved search queries daily, scores discovered listings against your profile, and flags high-match openings for your review without auto-applying. |
| **Chat Document Refinement** | Refine resumes and cover letters through interactive chat prompts; undo individual AI edits or restore earlier drafts with version rollback. |
| **Gmail & Google Calendar Sync** | Optional Google OAuth link to send applications with attached PDFs, view hiring manager replies in-app, draft contextual responses, and synchronize interview schedules. |
| **Claude MCP Connector** | Connect Claude Desktop, mobile, or CLI to search jobs, score listings against your profile, and draft documents directly from Claude chats. |

---

## 📦 Installation & Quickstart

### Prerequisites

- **Docker Desktop** (macOS, Windows with WSL2) or **Docker Engine with Compose** (Linux)
- Approximately **2 GB free RAM**

---

### Step 1: Create Directory and Environment Secrets

```bash
mkdir ~/dossier && cd ~/dossier

# Download the production Docker Compose file
curl -fsSL -o compose.yml https://raw.githubusercontent.com/AienTech/dossier/main/compose.production.yml

# Generate cryptographic secrets for database and sessions
echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)" > .env
echo "DOSSIER_SECRET=$(openssl rand -base64 32)" >> .env
```

---

### Step 2: Generate Password Hash

Dossier enforces secure `Argon2id` password hashing. Generate your hash:

```bash
docker run --rm -it ghcr.io/aientech/dossier hash-password
```

Copy the output line starting with `argon2id:...` and append it to your `.env` file:
```bash
echo "DOSSIER_PASSWORD=argon2id:$YOUR_HASH_HERE" >> .env
```

---

### Step 3: Launch the Stack

```bash
docker compose up -d
```

Open [http://localhost:3000](http://localhost:3000) in your browser, sign in with your password, and select your AI model in **Settings → AI provider**.

To use local Ollama:
- Set AI provider to **Ollama**.
- Enter endpoint: `http://host.docker.internal:11434` (macOS/Windows) or your host IP (Linux).

---

### Running Without a Database Server (SQLite Mode)

For low-resource environments, Dossier can store all data inside a single SQLite file:

```bash
# Set SQLite database URL in .env
echo "DATABASE_URL=file:/data/dossier.db" >> .env

# Run single container with persistent volume
docker run -d --name dossier \
  --env-file .env \
  -v dossier-data:/data \
  -p 127.0.0.1:3000:3000 \
  ghcr.io/aientech/dossier
```

---

## 🤖 Connecting Claude via MCP

Dossier includes a native Model Context Protocol (MCP) server. To use your Dossier profile and applications directly inside Claude Desktop:

1. Enable the MCP connector in **Settings → MCP connector** inside the Dossier web UI.
2. Add the server to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "dossier": {
      "command": "npx",
      "args": ["-y", "@aientech/dossier-mcp"],
      "env": {
        "DOSSIER_URL": "http://localhost:3000",
        "DOSSIER_API_KEY": "your-dossier-mcp-key"
      }
    }
  }
}
```

Now you can prompt Claude:
```text
"Read my Dossier profile, search for distributed systems roles on Hacker News, and score the top 3 matches."
```

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Dangerous Job Search Habit | ✅ Dossier Practice |
|---|---|
| Handing full resume and address to third-party commercial AI SaaS tools. | Self-hosting on your private server or running locally with SQLite and Ollama. |
| Submitting AI-generated resumes with unverifiable skill claims. | Generating documents strictly from verified profile facts; gaps are highlighted for learning. |
| Spraying 200 automated applications per day without human review. | The Job Agent scores and drafts applications for you, but **never auto-applies**. You retain final sign-off. |
| Forgetting which email address or PDF was sent to which employer. | Tracking every communication, draft version, and interview link on an integrated board. |

---

## 🔗 Official Links

- **GitHub Repository**: [AienTech/dossier](https://github.com/AienTech/dossier)
- **Documentation & Wiki**: [Dossier Wiki](https://github.com/AienTech/dossier/wiki)
- **Latest Releases**: [GitHub Releases](https://github.com/AienTech/dossier/releases/latest)
- **Privacy Policy**: [Dossier Privacy Standards](https://github.com/AienTech/dossier/wiki/Privacy)

