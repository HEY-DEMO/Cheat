> 🔗 **GitHub Repository**: [every-app/open-seo](https://github.com/every-app/open-seo)

---

# 🔍 OpenSEO

> **The open-source, privacy-first alternative to Semrush and Ahrefs. Features keyword intelligence, backlink audits, rank tracking, and an integrated Model Context Protocol (MCP) server with pre-built AI agent skills.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![GitHub Stars](https://img.shields.io/github/stars/every-app/open-seo?style=social)](https://github.com/every-app/open-seo)
[![MCP Enabled](https://img.shields.io/badge/Protocol-MCP%20Server-purple.svg)](https://modelcontextprotocol.io)
[![Docker](https://img.shields.io/badge/deployment-Docker%20%7C%20Cloudflare-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com)
[![Upstream Repository](https://img.shields.io/badge/upstream-every--app%2Fopen--seo-darkgreen.svg)](https://github.com/every-app/open-seo)

---

## 🚀 Overview

Enterprise SEO suites like Semrush and Ahrefs cost between \$150 and \$500 per seat per month. Most engineering and marketing teams pay for bloated dashboards when they only need core data: keyword search volume, rank movement, backlink profiles, technical crawler audits, and AI search visibility.

**OpenSEO** is an open-source, self-hostable alternative built for both human engineers and AI coding agents:
- **Zero Monthly SaaS Lock-in**: Pay-as-you-go directly using your own DataForSEO API key, typically costing a fraction of commercial subscriptions.
- **Agent-First Architecture**: Exposes an integrated Model Context Protocol (MCP) server, allowing Claude Code, OpenClaw, Hermes Agent, and Codex to analyze SEO health directly from the terminal.
- **Dual Deployment Modes**: Run locally in seconds via Docker Compose or deploy serverless on Cloudflare's global edge network.

---

## ⚡ System Architecture

```mermaid
graph TD
    subgraph Clients ["Client Interfaces"]
        UI["Web Dashboard<br/>(Modern React / Next.js)"]
        Agent["AI Coding Agents<br/>(Claude Code, Hermes, OpenClaw)"]
    end

    subgraph CoreEngine ["OpenSEO Engine"]
        API["OpenSEO Core API"]
        MCP["MCP Server Endpoint"]
    end

    subgraph DataLayer ["Data & Search Providers"]
        DFS["DataForSEO API<br/>(Keywords, SERPs, Backlinks)"]
        GSC["Google Search Console MCP"]
    end

    subgraph Hosting ["Self-Hosting Options"]
        D1["Docker / Docker Compose (Coolify, Dokploy)"]
        D2["Cloudflare Pages & Workers (Edge Serverless)"]
    end

    UI --> API
    Agent --> MCP
    MCP --> API
    API --> DFS
    API --> GSC
    API -.-> Hosting
```

---

## 🛠️ Core SEO Workflows

| Capability | What It Does & Delivers |
|---|---|
| **Keyword Intelligence** | Global search volume, search intent classification, keyword difficulty (KD%), and related search query clustering. |
| **Rank Tracking** | Monitors daily desktop and mobile SERP positions across search engines and localized target markets. |
| **Backlink Analysis** | Detailed domain authority, referring domains, anchor text distribution, and newly lost/acquired backlink alerts. |
| **Technical Site Audits** | Automated crawler auditing core web vitals, broken links, redirect chains, canonical tags, and missing schema.org metadata. |
| **AI Search Visibility** | Tracks brand presence and recommendation citations across LLM engines (ChatGPT Search, Perplexity, Google Gemini Overviews). |
| **Agent Skills & MCP** | Exposes structured functions to coding agents to conduct on-the-fly SEO audits during pull requests and markdown content editing. |

---

## 📦 Deployment & Self-Hosting

### Option 1: Docker Compose (Server or Local Machine)

Create a minimal `docker-compose.yml`:

```yaml
version: "3.8"

services:
  openseo:
    image: ghcr.io/every-app/open-seo:latest
    container_name: openseo
    restart: always
    ports:
      - "3000:3000"
    environment:
      - DATAFORSEO_LOGIN=your-dataforseo-login
      - DATAFORSEO_PASSWORD=your-dataforseo-password
      - DATABASE_URL=file:/data/openseo.db
      - NEXTAUTH_SECRET=super-secret-random-key-32chars
    volumes:
      - openseo-data:/data

volumes:
openseo-data:
```

Start the container:
```bash
docker compose up -d
# Accessible at http://localhost:3000
```

---

### Option 2: Cloudflare Serverless Deployment

Deploy directly onto your own Cloudflare account (works on the Cloudflare Workers free plan):

```bash
# Clone the repository
git clone https://github.com/every-app/open-seo.git
cd open-seo

# Deploy to Cloudflare via Wrangler
npm install
npm run deploy:cloudflare
```

Configure Cloudflare Access in front of your deployment to enforce zero-trust authentication without maintaining a user database.

---

## 🤖 Configuring OpenSEO MCP for AI Agents

To allow your coding assistant to query keywords, rankings, and audits while drafting content:

### In Claude Code (`~/.claude/config.json`)

```json
{
  "mcpServers": {
    "openseo": {
      "command": "npx",
      "args": ["-y", "@every-app/openseo-mcp"],
      "env": {
        "OPENSEO_API_URL": "http://localhost:3000/api",
        "OPENSEO_API_KEY": "your-openseo-api-key"
      }
    }
  }
}
```

### In Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "openseo": {
      "command": "node",
      "args": ["path/to/openseo/mcp-server.js"]
    }
  }
}
```

---

## 💻 Example Agent Prompts

```text
# Keyword opportunity discovery
"Use OpenSEO to find 10 low-competition keywords related to 'Rust web framework' with KD < 30."

# Competitor audit
"Audit backlinks for competitor-domain.com and identify top referring domains in the devtools niche."

# Content optimization pass
"Inspect our draft blog post in content/posts/redis-cache.md against OpenSEO SERP data for 'Redis cache invalidation' and highlight missing subtopics."
```

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Commercial Trap | ✅ OpenSEO Practice |
|---|---|
| Paying \$299/mo for an enterprise seat used only twice per month. | Paying \$2–\$5 directly to DataForSEO for the exact queries executed. |
| Manually copying SEO metrics from a SaaS tab into your engineering docs. | Querying the OpenSEO MCP server directly from your coding assistant. |
| Storing proprietary search data and client lists on third-party marketing servers. | Retaining all crawler logs, rank histories, and API keys on your own self-hosted database. |

---

## 🔗 Official Links

- **GitHub Repository**: [every-app/open-seo](https://github.com/every-app/open-seo)
- **Hosted Cloud & Demo**: [openseo.so](https://openseo.so)
- **Documentation**: [openseo.so/docs](https://openseo.so/docs)
- **DataForSEO API Provider**: [dataforseo.com](https://dataforseo.com)

