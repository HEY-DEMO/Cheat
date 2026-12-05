> 🔗 **GitHub Repository**: [emilkowalski/skills](https://github.com/emilkowalski/skills)

---

# ✨ Emil Kowalski's Skills

> **A suite of 20 design-engineering and animation Agent Skills built from production experience at Vercel and Linear—giving AI coding agents UI taste, motion physics discipline, layout-shift diagnostics, and mobile-native polish.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![skills.sh](https://skills.sh/b/emilkowalski/skills)](https://skills.sh/emilkowalski/skills)
[![GitHub Stars](https://img.shields.io/github/stars/emilkowalski/skills?style=social)](https://github.com/emilkowalski/skills)
[![Upstream Repository](https://img.shields.io/badge/upstream-emilkowalski%2Fskills-blueviolet.svg)](https://github.com/emilkowalski/skills)

---

## 🚀 Overview

AI coding agents rarely struggle to generate syntactically valid React or CSS—they struggle with **taste**. Left unguided, agents routinely make subtle UI and motion mistakes that accumulate into generic, sluggish interfaces: choosing `ease-in` for enter animations instead of `ease-out`, rendering harsh solid borders instead of subtle semi-transparent shadows, adding noisy animations to keyboard shortcuts, or causing cumulative layout shifts.

**`emilkowalski/skills`** codifies Emil Kowalski's design-engineering judgment (honed at Vercel, Linear, and as creator of [Sonner](https://sonner.emilkowal.ski)) into **20 targeted Agent Skills** so coding assistants make crisp interface, animation, gesture, and mobile-web decisions automatically.

---

## ⚡ Skill Ecosystem Map

```mermaid
graph TD
    Root["emilkowalski/skills (20 Skills)"] --> Motion["🎞️ Motion & Animation<br/>animate · animate-expo · choreograph · gestures<br/>review-animations · improve-animations<br/>find-animation-opportunities · remove-animations<br/>animation-performance · animation-vocabulary"]
    Root --> Craft["🎨 UI Craft & Polish<br/>emil-design-eng · apple-design · prototype<br/>mobile-native · break-ui · fix-layout-shift"]
    Root --> Meta["🧭 Tooling & Feedback<br/>pick-ui-library · learn-taste<br/>ask-emil · ask-sonner"]
```

---

## 📋 Complete 20-Skill Reference

### Motion & Animation Skills

| Skill | Purpose & Capabilities |
|---|---|
| **`animate`** | Builds animations from scratch using proper easing curves, durations, and GPU-composited properties. |
| **`animate-expo`** | React Native & Expo motion bar: gestures, sheets, haptics, screen transitions, and keeping animations off the JS thread. |
| **`review-animations`** | Strict code review of existing animations against design-engineering motion rules. |
| **`improve-animations`** | Audits every animation across a codebase and produces prioritized, self-contained remediation plans. |
| **`find-animation-opportunities`** | Scans UI flows for places that genuinely benefit from motion—while identifying what *not* to animate. |
| **`remove-animations`** | Strips unnecessary motion: animations on keyboard shortcuts, excessive section fade-ins, or delays on every tooltip in a group. |
| **`choreograph`** | Coordinates multi-element motion: what leads, what follows, what runs in parallel, and what stays static. |
| **`animation-performance`** | Diagnoses and fixes dropped frames and subtle compositor/paint bottlenecks most agents miss. |
| **`animation-vocabulary`** | Equips prompts with precise motion terminology so you can describe desired physics and timing cleanly. |
| **`gestures`** | Implements drag, swipe, and sheet interactions that track fingers 1:1, inherit release velocity, and remain interruptible mid-flight. |

### UI Craft, Diagnostics & Meta Skills

| Skill | Purpose & Capabilities |
|---|---|
| **`emil-design-eng`** | Flagship skill combining core animation rules with practical UI design engineering guidance. |
| **`apple-design`** | Apple's interface and fluid-motion principles distilled from WWDC talks and translated for the web. |
| **`pick-ui-library`** | Steers agents toward battle-tested UI libraries rather than hand-rolling fragile primitives or installing abandoned packages. |
| **`prototype`** | Builds multiple UI variations of a component and wires a switcher so you can compare them directly. |
| **`mobile-native`** | Eliminates web-on-mobile paper cuts: sticky hover states, tap highlight flashes, `100vh` bugs, auto-zooming inputs, laggy taps, and safe areas. |
| **`break-ui`** | Stress-tests UI layouts against worst-case data: ultra-long names, single-character strings, massive counts, empty states, and overflowing labels. |
| **`fix-layout-shift`** | Tests pages on throttled connections at mobile and desktop widths, pinpoints root causes of layout shifts, fixes them, and outputs before/after videos. |
| **`learn-taste`** | Captures every design correction and manual edit made in a session and codifies them into `DESIGN.md` rules with rationales for future agents. |
| **`ask-emil`** | Routing helper: describe your situation and get pointed to the right skill or sequence of skills from concept to ship. |
| **`ask-sonner`** | Dedicated guide for [Sonner](https://sonner.emilkowal.ski) toast setup, styling, recipes, and common troubleshooting. |

---

## 📦 Installation & Setup

### Option 1: Universal Skills CLI (Recommended)

```bash
npx skills@latest add emilkowalski/skills
```

### Option 2: Claude Code Plugin Marketplace

```text
/plugin marketplace add emilkowalski/skills
/plugin install emil@emilkowalski
```

Plugin skills are namespaced (e.g., `/emil:animate`, `/emil:review-animations`, `/emil:fix-layout-shift`), and Claude Code also triggers them automatically when a prompt matches.

---

## 💻 Example Prompts

```text
# Build a physically responsive drawer or popover
"/emil:animate Make this dropdown enter smoothly without feeling sluggish"

# Strip distracting UI noise
"/emil:remove-animations Audit this modal and toolbar for unnecessary motion"

# Catch edge-case layout failures before shipping
"/emil:break-ui Test our user profile card and billing table with extreme inputs"

# Persist your design preferences after a session
"/emil:learn-taste Record the spacing and shadow edits I just made into DESIGN.md"
```

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Agent Default Anti-Pattern | ✅ Emil Kowalski Skill Standard |
|---|---|
| Using `ease-in` on entering UI elements (makes interfaces feel hesitant). | Using strong `ease-out` curves for entrances and responsive micro-interactions. |
| Animating every section fade-in and delaying tooltips in a toolbar group. | Restraining motion via `remove-animations`—especially keeping keyboard shortcuts instant. |
| Testing components only with neat placeholder data ("John Doe"). | Stress-testing layouts with `break-ui` across empty lists, giant numbers, and overflowing text. |
| Correcting the same spacing or border styling across multiple agent sessions. | Running `learn-taste` at session end to persist concrete rules and reasons in `DESIGN.md`. |

---

## 🔗 Official Links

- **GitHub Repository**: [emilkowalski/skills](https://github.com/emilkowalski/skills)
- **Interactive Skill Showcase**: [aiforui.dev/skills](https://aiforui.dev/skills)
- **Design Essay ("Agents with Taste")**: [emilkowal.ski/ui/agents-with-taste](https://emilkowal.ski/ui/agents-with-taste)
- **Animation Tips**: [emilkowal.ski/ui/7-practical-animation-tips](https://emilkowal.ski/ui/7-practical-animation-tips)
