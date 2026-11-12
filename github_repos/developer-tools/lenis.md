> 🔗 **GitHub Repository**: [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis)

---

# 🌊 Lenis

> **The modern, high-performance smooth scroll library built on native browser scrolling. Preserves accessibility, CSS `position: sticky`, and anchor links while synchronizing WebGL scenes and GSAP animations.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![npm version](https://img.shields.io/npm/v/lenis?colorA=E30613&colorB=000000)](https://www.npmjs.com/package/lenis)
[![Bundle Size](https://img.shields.io/bundlephobia/minzip/lenis?label=size&colorA=E30613&colorB=000000)](https://bundlephobia.com/package/lenis)
[![GitHub Stars](https://img.shields.io/github/stars/darkroomengineering/lenis?style=social)](https://github.com/darkroomengineering/lenis)
[![Upstream Repository](https://img.shields.io/badge/upstream-darkroomengineering%2Flenis-red.svg)](https://github.com/darkroomengineering/lenis)

---

## 🚀 Overview

Legacy smooth scroll libraries (e.g., Locomotive Scroll v3, SmoothScroll) hijacked the browser's DOM by wrapping the entire page in fixed containers and translating them with CSS `transform: translate3d()`. This "virtual scroll" approach notoriously broke foundational browser features:
- Broken `position: sticky` and fixed headers.
- Broken native keyboard navigation (Page Up/Down, Spacebar, Arrow keys).
- Broken native search (`Ctrl+F` / `Cmd+F`).
- High CPU/GPU battery drain on mobile devices.

**Lenis** (*"smooth"* in Latin), engineered by **Darkroom Engineering**, completely redesigns smooth scrolling by **wrapping and interpolating native browser scroll**. The page scrolls naturally via `window.scrollTo()`, allowing sticky positioning, screen readers, anchor jumps, and mobile gestures to function normally.

---

## ⚡ Architectural Principles

```mermaid
graph TD
    subgraph Browser ["Native Browser Events"]
        W["Wheel / Touch / Keyboard Input"] --> L["Lenis Interpolator"]
    end

    subgraph Core ["Lenis Engine (Single RAF Loop)"]
        L --> I["Physics-Based Interpolation<br/>(Custom Easing & Delta Damping)"]
        I --> N["Native Scroll Position Update<br/>(window.scrollTo)"]
    end

    subgraph Sync ["Synchronized Consumers"]
        N --> S1["CSS position: sticky & Fixed Headers"]
        N --> S2["GSAP ScrollTrigger Sync"]
        N --> S3["Three.js / WebGL Shaders"]
        N --> S4["Custom Parallax Elements"]
    end
```

### Why Lenis Outperforms Virtual Scroll

| Dimension | Legacy Virtual Scroll Libraries | Lenis Smooth Scroll |
|---|---|---|
| **DOM Mechanism** | `transform: translate3d(0, -y, 0)` on fixed wrapper | Native `window.scrollY` / `element.scrollTop` |
| **CSS `position: sticky`** | ❌ Completely broken (transforms break fixed/sticky context) | ✅ 100% native support |
| **Accessibility & Screen Readers** | ❌ Focus and tab navigation lost | ✅ Full keyboard and ARIA compliance |
| **Page Find (`Cmd+F`)** | ❌ Fails to scroll to highlighted search matches | ✅ Native browser scroll tracking |
| **Bundle Size & Dependencies** | Heavy (15–40 KB) with multiple dependencies | **< 4 KB minified + gzipped**, zero runtime dependencies |
| **Animation Sync** | Desynced rAF loops cause jittery parallax | **Single rAF loop** feeds GSAP, WebGL, and Lenis |

---

## 📦 Installation

```bash
# Core package
npm install lenis
# or
pnpm add lenis
# or
yarn add lenis

# Framework-specific bindings
npm install @lenis/react
npm install @lenis/vue
npm install @lenis/snap
```

---

## 💻 Implementation & Code Examples

### 1. Vanilla JavaScript (Modern Setup with `autoRaf`)

```js
import Lenis from 'lenis';
import 'lenis/dist/lenis.css';

// Initialize Lenis with built-in requestAnimationFrame runner
const lenis = new Lenis({
  autoRaf: true,
  duration: 1.2,
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)), // Exponential out
  orientation: 'vertical',
  gestureOrientation: 'vertical',
  smoothWheel: true,
  wheelMultiplier: 1.0,
  touchMultiplier: 2.0,
});

// Listen to scroll events
lenis.on('scroll', ({ scroll, limit, velocity, direction, progress }) => {
  console.log({ scroll, velocity, direction, progress });
});
```

---

### 2. GSAP ScrollTrigger Synchronization

When coordinating complex scroll-driven timeline animations with GreenSock (GSAP), bind Lenis to GSAP's ticker to ensure zero-lag synchronization:

```js
import Lenis from 'lenis';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

// Initialize Lenis without autoRaf so GSAP controls the loop
const lenis = new Lenis();

// Update ScrollTrigger whenever Lenis scrolls
lenis.on('scroll', ScrollTrigger.update);

// Drive Lenis through GSAP's optimized ticker
gsap.ticker.add((time) => {
  lenis.raf(time * 1000);
});

// Disable lag smoothing to prevent animation jumps during frame drops
gsap.ticker.lagSmoothing(0);
```

---

### 3. React Integration (`@lenis/react`)

```tsx
import React, { useRef } from 'react';
import { ReactLenis, useLenis } from 'lenis/react';

export default function Layout({ children }: { children: React.ReactNode }) {
  const lenisRef = useRef(null);

  return (
    <ReactLenis root ref={lenisRef} options={{ lerp: 0.1, duration: 1.5, smoothWheel: true }}>
      <Navbar />
      <main>{children}</main>
      <Footer />
    </ReactLenis>
  );
}

// Subcomponent triggering programmatic scroll
export function ScrollToTopButton() {
  const lenis = useLenis();

  return (
    <button onClick={() => lenis?.scrollTo(0, { duration: 1.5, easing: (t) => 1 - Math.pow(1 - t, 3) })}>
      Back to Top
    </button>
  );
}
```

---

## ⚙️ Configuration Reference

| Option | Type | Default | Description |
|---|---|---|---|
| `autoRaf` | `boolean` | `false` | When `true`, automatically binds an internal `requestAnimationFrame` loop. Set to `false` when using GSAP ticker. |
| `duration` | `number` | `1.2` | Duration of scroll animation in seconds. |
| `easing` | `function` | Exponential | Custom easing function `(t: number) => number`. |
| `lerp` | `number` | `0.1` | Linear interpolation factor (alternative to duration). Lower values increase glide. |
| `orientation` | `'vertical' \| 'horizontal'` | `'vertical'` | Primary scroll axis direction. |
| `smoothWheel` | `boolean` | `true` | Enables smooth scrolling for mouse wheel events. |
| `wheelMultiplier` | `number` | `1` | Sensitivity multiplier for mouse wheel inputs. |
| `touchMultiplier` | `number` | `2` | Sensitivity multiplier for touch inputs on mobile/tablets. |
| `infinite` | `boolean` | `false` | Enables infinite loop scrolling. |

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Anti-Pattern | ✅ Lenis Best Practice |
|---|---|
| Applying `overflow: hidden` on `<html>` or `<body>` without configuring Lenis root. | Keep standard CSS overflow on the root; import `lenis/dist/lenis.css` to handle required layout styles. |
| Running two separate `requestAnimationFrame` loops (one for Lenis, one for WebGL/GSAP). | Feed all animated systems from one unified ticker to eliminate sub-frame tearing. |
| Forgetting to call `lenis.destroy()` on single-page app (SPA) route unmounts. | Always clean up the instance inside `useEffect()` cleanup or component unmount hooks. |
| Completely disabling native touch scrolling on mobile devices. | Maintain natural mobile touch momentum or use standard native gestures unless explicitly required. |

---

## 🔗 Official Links

- **GitHub Repository**: [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis)
- **Live Demo**: [lenis.darkroom.engineering](https://lenis.darkroom.engineering)
- **Showcase Gallery**: [lenis.dev/showcase](https://www.lenis.dev/showcase)
- **Design Manifesto**: [Lenis Manifesto](https://github.com/darkroomengineering/lenis/blob/main/MANIFESTO.md)

