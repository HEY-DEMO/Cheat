> 🔗 **GitHub Repository**: [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)

---

# 🎮 awesome-gamedev-agent-skills

> **79 open-source game development Agent Skills (`SKILL.md`) and an automatic skill router spanning 12 game engines—pinned to real engine releases and validated across 366 blind test prompts.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Skills](https://img.shields.io/badge/skills-79%20%2B%20router-brightgreen.svg)](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/main/skills)
[![Agent Skills Standard](https://img.shields.io/badge/format-Agent%20Skills-informational.svg)](https://agentskills.io)
[![GitHub Stars](https://img.shields.io/github/stars/gamedev-skills/awesome-gamedev-agent-skills?style=social)](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)
[![Upstream Repository](https://img.shields.io/badge/upstream-gamedev--skills%2Fawesome--gamedev--agent--skills-blueviolet.svg)](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)

---

## 🚀 Overview

AI coding agents frequently hallucinate deprecated game-engine APIs (such as Godot 3.x signatures in Godot 4.x, PixiJS v7 patterns in v8, or Phaser 3 patterns in Phaser 4) and dump unfocused boilerplate because they lack engine-specific architectural guardrails.

**`awesome-gamedev-agent-skills`** packages **79 specialized game-dev skills** plus an intelligent **router skill** (`router/SKILL.md`) adhering to the open [Agent Skills](https://agentskills.io) standard:
- **Zero Manual Skill Picking**: Describe your goal in plain English; the router detects the project's engine from workspace files (e.g., `project.godot`, `*.uproject`) and loads only the 2–3 relevant skills before generating code.
- **Verified Against Real Engines**: Written from official docs and pinned to current toolchains (Godot 4.7.2, Unity 6.3 LTS, Unreal 5.8, Phaser 4.2.1, three.js r187, Bevy 0.20, Defold 1.14.1, and more), with code examples compiled/executed on real toolchains for 10 of the 12 engines and a **98.7% routing accuracy** across 366 blind prompts.
- **Cross-Agent Native**: Loads natively in Claude Code, Cursor, Windsurf, Cline, Codex, Gemini CLI, GitHub Copilot, Kiro, Antigravity, VS Code, and Oh My Pi (`omp`) without translation.

---

## ⚡ How the Router Works

```mermaid
flowchart LR
    Prompt["User Prompt<br/>'add a double jump to my Godot player'"] --> D1["1. Detect Engine<br/>(Exclusive: project.godot → Godot)"]
    D1 --> D2["2. Parse Intent<br/>(Concept / Discipline / Genre / Workflow)"]
    D2 --> D3["3. Compose Minimal Skills<br/>godot-2d-movement + platformer"]
    D3 --> Code["Version-Pinned Engine Code<br/>(Skips 76+ irrelevant skills)"]
```

- **Engine Selection (Exclusive)**: Loads exactly one engine domain based on project fingerprints.
- **Additive Composition**: Layers cross-engine **disciplines** (e.g., shaders, save systems, AI), **genres** (e.g., platformer, roguelike, RPG), and **workflows** (e.g., game jam, Steam/itch publishing) on top without re-teaching primitives.

### Example Routing Behavior

| Plain-English Request | Skills Loaded Automatically |
|---|---|
| *"add a double jump to my Godot player"* | `godot-2d-movement` + `platformer` |
| *"make an inventory for my Unity RPG"* | `unity-scriptableobjects` + `rpg` + `save-systems` |
| *"build a 2D puzzle in Go with Ebitengine"* | `ebitengine-game` + `puzzle` |
| *"procedural dungeon roguelike in Godot"* | `godot-tilemap` + `procedural-gen` + `roguelike` |
| *"make a cohesive pixel-art player, enemies, and tiles"* | `create-game-assets` + detected engine importer |
| *"publish my game on itch with butler"* | `itch-publish` |

---

## 🗂️ Catalog Breakdown (79 Skills Across 9 Categories)

### 1. Game Engines (50 Skills Across 12 Engines)

| Engine / Group | Count | Baseline Version | Highlights |
|---|---|---|---|
| **Godot** | 16 | Godot 4.7 | `godot-gdscript`, `godot-nodes-scenes`, `godot-2d-movement`, `godot-tilemap`, `godot-physics`, `godot-shaders`, `godot-multiplayer`, `godot-csharp`, `godot-gdscript-headless-testing` |
| **Unity** | 9 | Unity 6.3 LTS (6000.3) | `unity-csharp-scripting`, `unity-input-system`, `unity-physics`, `unity-animation`, `unity-scriptableobjects`, `unity-navmesh`, `unity-build-pipeline`, `unity-build-size` |
| **Unreal Engine** | 6 | Unreal 5.8 | `unreal-blueprints`, `unreal-cpp-gameplay`, `unreal-enhanced-input`, `unreal-behavior-trees`, `unreal-niagara`, `unreal-packaging` |
| **Web Engines** | 6 | Phaser 4.2 · PixiJS 8.23 · three.js r187 | `phaser-core`, `phaser-arcade-physics`, `pixijs-rendering`, `threejs-scene-setup`, `threejs-gltf-loading`, `threejs-materials-lighting` |
| **Roblox** | 8 | Luau / Studio | `roblox-luau`, `roblox-datastores`, `roblox-ui`, `roblox-networking`, `roblox-characters`, `roblox-physics`, `roblox-studio-workflow`, `roblox-simulator-economy` |
| **Ebitengine** | 1 | v2.10.6 (Go 1.25+) | `ebitengine-game` (2D loop, pixel-art scaling, desktop/WASM/mobile) |
| **Bevy / Python / Lua / Defold** | 4 | Bevy 0.20 · pygame-ce 2.5.8 · LÖVE 11.5 · Defold 1.14.1 | `bevy-ecs`, `pygame-core`, `love2d-core`, `defold-core` |

### 2. Cross-Engine Disciplines, Genres & Workflows (29 Skills)

| Category | Count | Included Skills |
|---|---|---|
| **Disciplines** | 15 | `create-game-assets`, `game-ai`, `ai-behavior-trees-utility-ai`, `procedural-gen`, `dialogue-systems`, `save-systems`, `audio-design`, `shader-programming`, `physics-tuning`, `level-design`, `input-systems`, `game-feel`, `game-ui-ux`, `camera-systems`, `performance-optimization` |
| **Genres** | 9 | `platformer`, `roguelike`, `rpg`, `fps-shooter`, `tower-defense`, `card-game`, `visual-novel`, `survival-crafting`, `puzzle` |
| **Workflows** | 5 | `game-jam`, `prototype-fast`, `steam-publish`, `itch-publish`, `game-docs` |

---

## 📦 Installation & Setup

### Option 1: Universal CLI (Recommended)

Requires Node.js 22.20+. Detects your installed coding agents and places the router and all 79 skills into their native skill directories:

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills
```

Useful flags:
```bash
# Preview skills before installing
npx skills add gamedev-skills/awesome-gamedev-agent-skills --list

# Install globally across all projects or target a specific agent
npx skills add gamedev-skills/awesome-gamedev-agent-skills -g -a claude-code
```

### Option 2: Claude Code Plugin Marketplace (Full or Per-Engine Bundle)

If you only build in one engine, install the `router` plus that engine's bundle to conserve skill-listing context budget:

```bash
# Register marketplace
claude plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills

# Install everything
claude plugin install gamedev@awesome-gamedev-agent-skills

# Or install only router + your target engine bundle
claude plugin install router@awesome-gamedev-agent-skills
claude plugin install godot@awesome-gamedev-agent-skills
# Available bundles: godot · unity · unreal · ebitengine · web-engines · other-engines
```

### Option 3: Manual Skill Paths

| Agent | Directory |
|---|---|
| **Claude Code** | `.claude/skills/` |
| **Codex · Gemini CLI · GitHub Copilot · Antigravity** | `.agents/skills/` |
| **Cursor** | `.cursor/skills/` (also reads `.agents/skills/`) |
| **Windsurf** | `.devin/skills/` (also reads `.windsurf/skills/`) |
| **Cline / Kiro** | `.cline/skills/` · `.kiro/skills/` |

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Anti-Pattern | ✅ Better Approach |
|---|---|
| Loading all 79 skill descriptions into a single agent when you only build with Unity or Godot. | Install `router` + your single-engine bundle, or raise Claude Code's `skillListingBudgetFraction` (e.g., `0.02`) so skill descriptions aren't truncated. |
| Writing genre code (e.g., coyote time, jump buffering) alongside raw engine setup from memory. | Let the router compose the engine skill (`godot-2d-movement`) with the genre skill (`platformer`) cleanly. |
| Generating one-off disparate sprites with incompatible palettes. | Use `create-game-assets` alongside your engine's importer skill to enforce a consistent style guide, deterministic normalization, and in-game verification. |

---

## 🔗 Official Links

- **GitHub Repository**: [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)
- **Web Catalog**: [gamedev-skills.github.io/awesome-gamedev-agent-skills](https://gamedev-skills.github.io/awesome-gamedev-agent-skills/)
- **Agent Skills Standard**: [agentskills.io](https://agentskills.io)
- **Eval Results & Engine Versions**: [evals/RESULTS.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/evals/RESULTS.md) · [docs/VERSION-SUPPORT.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/docs/VERSION-SUPPORT.md)
