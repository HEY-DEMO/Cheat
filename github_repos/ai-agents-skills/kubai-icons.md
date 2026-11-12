> 🔗 **GitHub Repository**: [kubai087/kubai-icons](https://github.com/kubai087/kubai-icons)

---

# 🎨 Kubai Icons

> **An AI agent skill and open-source design system that generates animated, cohesive SVG icons in a single unified aesthetic.** Includes 2,800+ hand-crafted animated icons for React, Vue, web components, and static SVGs.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Icons: 2800+](https://img.shields.io/badge/icons-2%2C800%2B-blueviolet.svg)](https://icons.kubai.design)
[![React](https://img.shields.io/badge/React-18%2B%20%2F%20Next.js-61DAFB.svg?logo=react&logoColor=black)](https://react.dev)
[![Vue](https://img.shields.io/badge/Vue-3%20%2F%20Nuxt-4FC08D.svg?logo=vuedotjs&logoColor=white)](https://vuejs.org)
[![GitHub Stars](https://img.shields.io/github/stars/kubai087/kubai-icons?style=social)](https://github.com/kubai087/kubai-icons)
[![Upstream Repository](https://img.shields.io/badge/upstream-kubai087%2Fkubai--icons-crimson.svg)](https://github.com/kubai087/kubai-icons)

---

## 🚀 Overview

When AI coding assistants generate frontend components, they often assemble icons from disparate icon packs (Lucide, Heroicons, Material, FontAwesome) or hallucinate inconsistent SVG paths. The result is visual dissonance: mismatched stroke widths, conflicting corner radii, arbitrary viewports, and absent or jerky hover micro-interactions.

**Kubai Icons** solves this by bundling:
1. **An Autonomous Agent Skill**: Equips coding assistants (Claude Code, OpenAI Codex, Antigravity) with geometric rules, visual constraint anchors, and self-critique loops to draw brand-new animated icons in the exact same visual hand.
2. **2,800+ Ready-to-Use Icons**: Covering nearly 900 real-world objects, each with interactive hover states, badged notifications, and slashed "disabled/off" variations.
3. **Multi-Framework Runtimes**: First-class packages for React, Vue, standalone Web Components, and static SVGs.

---

## ⚡ The Kubai Icon Architecture

```mermaid
graph TD
    subgraph Input ["User Prompt to Agent"]
        P["'Draw interactive icons for our cloud deployment pipeline'"]
    end

    subgraph AgentLoop ["Kubai Agent Skill Workflow"]
        R1["1. Object Mapping<br/>Maps abstract features to physical everyday objects"]
        R2["2. Geometric Drafting<br/>Applies 24px grid, stroke weight, and corner rules"]
        R3["3. Animation Scripting<br/>Applies physics-calibrated micro-interaction states"]
        R4["4. Visual Self-Check<br/>Compares rendered screenshots against benchmark set"]
    end

    subgraph Output ["Deliverables"]
        O1["React Component (.tsx)"]
        O2["Vue 3 Component (.vue)"]
        O3["Standalone Animated SVG"]
    end

    Input --> R1 --> R2 --> R3 --> R4 --> Output
```

### Core Design Rules Enforced by the Skill

| Design Axis | Geometric Standard | Rationale |
|---|---|---|
| **Base Canvas** | 24×24px square viewport | Predictable scaling and alignment across UI component libraries. |
| **Stroke Hierarchy** | Primary: `2px`, Secondary/Details: `1.5px` | Maintains crisp pixel alignment without blurry sub-pixel antialiasing. |
| **Corner Radius** | `2px` standard rounding, `full` for rounded terminals | Consistent organic feel without cartoonish distortion. |
| **Motion Physics** | 180ms–240ms duration, `cubic-bezier(0.16, 1, 0.3, 1)` | Snappy, tactile response on hover with zero lingering latency. |
| **Color Semantic** | `currentColor` inheritance + semantic badge overrides | Automatically adapts to dark/light theme switching. |

---

## 📦 Installation & Setup

### 1. Installing the Agent Skill

To enable your coding assistant to draft consistent icons autonomously:

#### For Claude Code
```bash
# Clone the repository directly into Claude's skill directory
git clone https://github.com/kubai087/kubai-icons.git ~/.claude/skills/kubai-icons
```

#### For OpenAI Codex / Cross-Agent Directory
```bash
git clone https://github.com/kubai087/kubai-icons.git ~/.agents/skills/kubai-icons
```

#### Via Natural Language Prompt (Any Agent)
Paste the following command into your assistant's chat prompt:
```text
Install the Kubai Icons skill for me:
clone https://github.com/kubai087/kubai-icons into your skills folder as kubai-icons,
verify that SKILL.md exists in that folder, and notify me when complete.
```

---

### 2. Using Prebuilt Icons in Code

Install the appropriate framework package:

```bash
# React 18+ and Next.js (App Router supported)
npm install kubai-icons-react

# Vue 3 and Nuxt 3
npm install kubai-icons-vue

# Vanilla JS & Web Components
npm install kubai-icons

# Static SVG Assets
npm install kubai-icons-static
```

---

## 💻 Code Examples

### React Usage

```tsx
import React from "react";
import { Folder, CalendarCheck, ShieldCheck, Download } from "kubai-icons-react";

export function DashboardActions() {
  return (
    <div className="flex items-center gap-4">
      {/* Default 24px icon, inherits text color */}
      <Folder />

      {/* Custom size, colored, with semantic badge */}
      <CalendarCheck 
        size={28} 
        color="#3B82F6" 
        variant="soft" 
        badgeColor="semantic" 
      />

      {/* Plays animation when the parent button is hovered */}
      <button 
        data-kubai-trigger 
        className="flex items-center gap-2 px-4 py-2 bg-slate-900 text-white rounded-lg hover:bg-slate-800 transition"
      >
        <Download size={18} trigger="parent" />
        <span>Export Archive</span>
      </button>
    </div>
  );
}
```

### Vue 3 Usage

```vue
<script setup lang="ts">
import { Folder, BellRing } from "kubai-icons-vue";
</script>

<template>
  <div class="icon-group">
    <Folder :size="24" />
    <BellRing :size="28" color="#10B981" trigger="hover" />
  </div>
</template>
```

### Native Web Component

```html
<!-- Load runtime script -->
<script type="module" src="https://unpkg.com/kubai-icons/dist/index.js"></script>

<!-- Render web component -->
<kubai-icon name="cloud-upload" size="32" trigger="hover"></kubai-icon>
```

---

## 🛠️ Prompting the Agent to Draw New Icons

Once the skill is installed, invoke your assistant using natural language prompts:

```text
# Generate new icons matching project domain
"Analyze src/features/billing and draw animated icons for Subscription, Invoice, Refund, and CreditCard."

# Add specific icons with animated hover behaviors
"Create a custom icon for 'Code Review': depict a magnifying glass sweeping across two code brackets on hover."

# Export Figma-compatible assets
"Generate standalone static and animated SVG files for an analytics chart, a funnel, and a metric gauge into public/icons/."
```

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Anti-Pattern | ✅ Kubai Standard |
|---|---|
| Mixing icons from 3 different npm packages with differing stroke weights. | Standardizing on Kubai's unified 24px geometry and 2px primary strokes. |
| Using CSS keyframe animations that cause constant distracting motion loops. | Triggering subtle physics-calibrated micro-animations exclusively on hover or focus. |
| Hardcoding fill colors that break during dark mode toggles. | Using `currentColor` for line art with dedicated CSS custom property slots. |
| Asking LLMs to draw random raw SVGs without visual regression checks. | Using Kubai's self-critique loop to validate aspect ratio, stroke consistency, and layers. |

---

## 🌍 Real-World Use Case

**Scenario**: A design-conscious SaaS development team building an observability platform needs 40 specialized icons (e.g., traces, telemetry spans, circuit breakers, backpressure queues) that do not exist in standard icon libraries.

**Implementation**:
1. The team installs the `kubai-icons` skill into Claude Code.
2. The agent inspects `schema.graphql` and generates 40 custom animated React components in `src/components/icons/`.
3. Each component conforms to the Kubai 24px grid, animates smoothly on hover, supports tree-shaking, and perfectly matches the design tokens of the existing design system.

---

## 🔗 Official Links

- **GitHub Repository**: [kubai087/kubai-icons](https://github.com/kubai087/kubai-icons)
- **Interactive Icon Search & Gallery**: [icons.kubai.design](https://icons.kubai.design)
- **Documentation**: [icons.kubai.design/docs](https://icons.kubai.design/docs/)

