> 🔗 **GitHub Repository**: [usestrix/strix](https://github.com/usestrix/strix)

---

# 🦉 Strix

> **An open-source autonomous AI penetration testing framework and multi-agent red team that executes dynamic exploits, validates working Proof-of-Concepts (PoCs), and generates remediation patches.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![GitHub Stars](https://img.shields.io/github/stars/usestrix/strix?style=social)](https://github.com/usestrix/strix)
[![PyPI Version](https://img.shields.io/pypi/v/strix-agent.svg)](https://pypi.org/project/strix-agent/)
[![Docker Sandbox](https://img.shields.io/badge/execution-Docker_Sandbox-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com)
[![Upstream Repository](https://img.shields.io/badge/upstream-usestrix%2Fstrix-green.svg)](https://github.com/usestrix/strix)

---

## 🚀 Overview

Traditional Application Security Testing (AST) is trapped between two flawed models:
1. **Static Analysis (SAST)**: Generates endless false positives by flagging patterns without verifying whether vulnerable paths are reachable or exploitable.
2. **Manual Penetration Testing**: Thorough and verified, but expensive, slow (taking weeks), and outdated the moment the next pull request merges.

**Strix** introduces **autonomous AI penetration testing agents**. Operating inside containerized Docker sandboxes, Strix coordinates a collaborative graph of red-team agents that crawl live applications, audit source code, manipulate HTTP requests with intercepting proxies, synthesize custom Python exploit scripts, and generate verifiable Proof-of-Concepts (PoCs).

Every finding reported by Strix is mathematically or behaviorally proven with an executable exploit script, eliminating alert fatigue.

---

## ⚡ The Multi-Agent Red Team Architecture

```mermaid
graph TD
    subgraph TargetInput ["Assessment Scope"]
        T1["Local Source Code<br/>(Node, Go, Python, Java)"]
        T2["Live Web Application<br/>(URL / Staging Domain)"]
        T3["API Contracts<br/>(OpenAPI / Postman Specs)"]
    end

    subgraph AgentGraph ["Strix Graph of Agents"]
        O["🎯 Lead Orchestrator<br/>Attack surface planning & coordination"]
        R["🔍 Recon & OSINT Agent<br/>Endpoint discovery & parameter crawling"]
        E["💥 Exploitation Agent<br/>Caido proxy & Python sandbox PoCs"]
        V["🛡️ Validation & Patch Agent<br/>Exploit re-run & automated remediation PR"]
    end

    subgraph Sandbox ["Isolated Docker Runtime"]
        S1["Caido HTTP Interceptor"]
        S2["Headless Chromium Browser"]
        S3["Exploit Execution Engine"]
    end

    TargetInput --> O
    O --> R
    R --> E
    E <--> Sandbox
    E --> V
    V --> Out1["Validated PoC Scripts"]
    V --> Out2["Automated Code Patches"]
    V --> Out3["Local Web Viewer (strix view)"]
```

---

## 🛡️ Attack Surface & OWASP Coverage

Strix tests and validates vulnerabilities across the entire modern attack surface:

| Vulnerability Category | Tested Attack Vectors & Mechanics |
|---|---|
| **Broken Access Control** | Insecure Direct Object References (IDOR), horizontal/vertical privilege escalation, missing function-level access checks, multi-tenant leakage. |
| **Server-Side Injection** | SQL injection (blind, error-based, time-based), OS command injection, Server-Side Template Injection (SSTI), Remote Code Execution (RCE). |
| **Server-Side Request Forgery** | Cloud metadata extraction (`169.254.169.254`), internal port scanning, DNS rebinding. |
| **Authentication & Tokens** | JWT signature stripping, algorithm confusion (`none` / RS256→HS256), session fixation, OAuth token redirection flaws. |
| **Client-Side Attacks** | Reflected/Stored/DOM XSS, Cross-Site Request Forgery (CSRF), prototype pollution, clickjacking. |
| **Business Logic Flaws** | Race conditions (e.g., double-spend, coupon replay), rate limit bypasses, workflow bypasses. |
| **API Vulnerabilities** | Mass assignment, broken object property-level authorization (BOLA), schema fuzzing from OpenAPI specs. |

---

## 📦 Installation & Quickstart

### Prerequisites

- **Docker Desktop** or Docker Engine running locally.
- **LLM API Key** (OpenAI, Anthropic Claude, Google Gemini, OpenRouter, or Vercel AI Gateway).

### 1. Install the Strix CLI

```bash
# Automated installer (Linux & macOS)
curl -sSL https://strix.ai/install | bash

# Alternative installation via pipx or uv
pipx install strix-agent
# or
uv tool install strix-agent
```

### 2. Configure Your AI Provider

```bash
# Using Anthropic Claude 3.5 Sonnet / 3.7
export STRIX_LLM="anthropic/claude-3-7-sonnet"
export ANTHROPIC_API_KEY="your-api-key"

# Or using OpenRouter / Vercel Gateway
export STRIX_LLM="openrouter/anthropic/claude-3.5-sonnet"
export LLM_API_KEY="your-api-key"
```

### 3. Launch Your First Assessment

```bash
# 1. Scan a local application repository
strix --target ./my-web-app

# 2. Black-box penetration test against a staging URL
strix --target https://staging.my-app.com

# 3. Targeted API security test using OpenAPI schema
strix --target ./openapi.yaml --target https://api.my-app.com
```

---

## 🖥️ Local Web Viewer

Every security run writes structured logs, captured HTTP traffic, and PoC scripts to `strix_runs/<run-id>/`. Inspect results locally without uploading sensitive data to external servers:

```bash
# Open the most recent security assessment in your browser
strix view

# Inspect a specific run by ID on a custom port
strix view 2026-11-12-auth-audit --port 8080 --no-open
```

The web dashboard displays:
- Real-time agent thought graph and tool execution steps.
- Interactive HTTP request/response inspection via embedded Caido viewer.
- Downloadable Python PoC reproduction scripts and recommended Git patches.

---

## 🤖 Using Strix from Coding Agents (Claude Code, Cursor, Codex)

Strix publishes nine native agent skills compliant with the [Agent Skills](https://agentskills.io) open standard:

```bash
# Add Strix skills to your coding assistant
npx skills add usestrix/strix
```

Once installed, invoke Strix directly inside your normal development flow:

```text
# Run targeted penetration test
"Run a Strix security scan on our payment processing webhook in src/api/stripe.ts"

# Validate and apply an auto-fix
"Review Strix finding VULN-042 (IDOR in user profile endpoint) and write a patch to enforce ownership checks"

# Set up CI pipeline integration
"Add a GitHub Action workflow using Strix to audit pull requests for OWASP Top 10 vulnerabilities"
```

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Dangerous Pentesting Habit | ✅ Strix Security Standard |
|---|---|
| Running automated vulnerability scanners directly against production databases without sandboxes. | Testing against staging environments or isolated Docker sandbox containers. |
| Relying on static regex grep tools that generate thousands of unverified alerts. | Requiring validated working Proof-of-Concept exploits before creating an issue. |
| Manually writing exploit scripts from scratch for common API endpoints. | Pointing Strix at Swagger/OpenAPI files to automate targeted endpoint enumeration. |
| Discarding past pentest discoveries between sprints. | Leveraging Strix continuous learning memory to test regressions on every PR. |

---

## 🌍 Real-World Use Case

**Scenario**: A fintech startup is preparing for a SOC 2 audit and wants to ensure their newly deployed multi-tenant GraphQL API does not expose tenant data through GraphQL field traversal.

**Execution**:
1. The security engineer launches:
   ```bash
   strix --target ./schema.graphql --target https://api.staging.fintech.io \
         --instruction "Focus on multi-tenant isolation and tenant_id spoofing in GraphQL queries"
   ```
2. Strix reconnaissance agents discover a nested resolver `account { transactions { user { organization } } }` that fails to re-validate the tenant session token.
3. The exploitation agent crafts a Python script demonstrating unauthorized cross-tenant transaction retrieval.
4. The auto-fix agent emits a Git diff adding authorization middleware to the nested resolver.
5. Strix re-runs the PoC against the patched codebase and confirms the vulnerability is mitigated.

---

## 🔗 Official Links

- **GitHub Repository**: [usestrix/strix](https://github.com/usestrix/strix)
- **Documentation**: [docs.strix.ai](https://docs.strix.ai)
- **Cloud Platform**: [app.strix.ai](https://app.strix.ai)
- **Agent Skill Reference**: [docs.strix.ai/llms.txt](https://docs.strix.ai/llms.txt)

