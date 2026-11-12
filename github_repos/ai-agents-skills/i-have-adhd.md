> 🔗 **GitHub Repository**: [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)

---

# ⚡ i-have-adhd

> **An opinionated AI coding assistant skill that eliminates conversational filler, bans conversational pleasantries, and forces actionable, ADHD-friendly output.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![GitHub Stars](https://img.shields.io/github/stars/ayghri/i-have-adhd?style=social)](https://github.com/ayghri/i-have-adhd)
[![Claude Code](https://img.shields.io/badge/Agent-Claude_Code_%2F_Codex_%2F_Cursor-purple.svg)](https://claude.com/claude-code)
[![Upstream Repository](https://img.shields.io/badge/upstream-ayghri%2Fi--have--adhd-gold.svg)](https://github.com/ayghri/i-have-adhd)

---

## 🚀 Overview

Modern AI coding agents (Claude Code, Cursor, Codex, ChatGPT) are trained with conversational reinforcement learning that defaults to chattiness: pleasantries, throat-clearing preambles (*"Great question! Let me break that down for you..."*), speculative tangents, and apologetic wrap-ups (*"I hope this helps! Let me know if you'd like me to explain anything else!"*).

For developers with ADHD—or anyone operating under tight cognitive budgets—this conversational sludge creates executive dysfunction:
- The actual fix is buried inside a 400-word paragraph.
- Multi-step instructions are presented in unstructured, rambling text.
- Suggested next actions are ambiguous or open-ended.

**`i-have-adhd`** is a high-signal behavioral skill that forces coding assistants into a direct, action-first response mode. It establishes strict output constraints that guarantee every response is immediately scannable, numbered, and capped.

---

## 🔍 Before vs. After Comparison

<table>
<tr>
<th width="50%">❌ Standard Assistant Response</th>
<th width="50%">✅ With <code>i-have-adhd</code> Skill</th>
</tr>
<tr>
<td>

> Great question! Let me think through this carefully. Your authentication flow has several interconnected moving pieces: the middleware pipeline, the JWT token verification logic, and cookie session handling. 
> 
> Looking closely at `src/auth.ts`, the `verifyToken` function (located around lines 42–58) seems to be using an older syntax from `jsonwebtoken`. One potential approach would be to update the package and rewrite that helper function. After making this change, you will definitely want to run the test suite to confirm nothing breaks. 
> 
> By the way, you might also want to audit your dependency versions overall! Hope this helps! Let me know if you want to dig deeper into any of these areas.

</td>
<td>

> **Edit `src/auth.ts:42` to update token validation.**
>
> 1. Open `src/auth.ts`
> 2. Replace `verifyToken` (lines 42–58) with the snippet below:
>    ```ts
>    export const verifyToken = (token: string) => jwt.verify(token, SECRET);
>    ```
> 3. Run `npm test -- auth.spec.ts`
>
> **Next**: Paste the first failing line if any test fails. Estimated time: ~2 minutes.

</td>
</tr>
</table>

---

## 📜 The 10 Invariant Rules

The skill enforces 10 strict behavioral rules codified in its prompt instructions:

```mermaid
flowchart LR
    A["User Request"] --> B["Rule 1: Action First<br/>Lead with file & line"]
    B --> C["Rules 2 & 9: Structure<br/>Numbered steps (≤ 5 items)"]
    C --> D["Rules 4, 8 & 10: Filtering<br/>Zero pleasantries or fluff"]
    D --> E["Rule 3: Single Next Step<br/>Explicit closing action"]
```

| # | Invariant Rule | Operational Enforcement |
|---|---|---|
| **1** | **Lead with the next action** | First line must state the target file, line number, or command to run. No introductory greetings. |
| **2** | **Number multi-step tasks** | Sequential instructions must use strictly ordered numerical lists (`1.`, `2.`, `3.`). |
| **3** | **End with one concrete next step** | Never conclude with open-ended questions like "What do you think?". Give one exact next command or file to edit. |
| **4** | **Suppress tangents** | Completely discard "By the way...", "You might also consider...", and unrequested architectural lectures. |
| **5** | **Restate state every turn** | Re-anchor current branch, passing tests, and pending task so context is never lost during interruptions. |
| **6** | **Specific time estimates** | Provide realistic completion estimates in minutes (e.g., `~3 minutes`), avoiding vague phrases like "this will take a while". |
| **7** | **Make wins visible** | Highlight completed tasks with clear visual milestones (`✓ 4/5 tests passing`) to sustain momentum. |
| **8** | **Matter-of-fact errors** | State compiler and runtime errors neutrally without apologies, defensive framing, or hedging. |
| **9** | **Cap lists to 5 items** | Never produce cognitive overwhelm; lists exceeding 5 items must be batched or prioritized into top 5. |
| **10** | **Zero preamble, recap, or closers** | Zero "Certainly!", "Sure thing!", "I hope this helps!", or repetitive summaries of what was just done. |

---

## 📦 Installation & Setup

### Option 1: Natural Language Prompt (Fastest)

Send the following instruction to your coding assistant (Claude Code, Cursor, Codex):

```text
Install the i-have-adhd skill/plugin from https://github.com/ayghri/i-have-adhd, 
refer to the repository's AGENTS.md for instructions, and notify me when enabled.
```

---

### Option 2: Claude Code CLI Plugin

```bash
# Add upstream repository to Claude Code plugin marketplace
claude plugin marketplace add ayghri/i-have-adhd

# Install the plugin
claude plugin install i-have-adhd@i-have-adhd
```

---

### Option 3: Manual Global Rules Configuration

For IDEs and agents without direct skill installers (e.g., Cursor, GitHub Copilot, Windsurf):

1. Create or edit your global rules file (e.g., `~/.claude/CLAUDE.md`, `.cursorrules`, or `.github/copilot-instructions.md`).
2. Add the following directives:

```markdown
# Communication & Output Rules (ADHD Mode)
- Never use conversational pleasantries, introductory greetings, or closing sign-offs.
- Always lead with the exact file path and line number to edit or command to execute.
- Number all multi-step instructions sequentially. Limit any list to a maximum of 5 items.
- Conclude every turn with exactly one concrete next step and an estimated completion time in minutes.
- When an error occurs, state it plainly and provide the immediate fix without apologies.
```

---

## 🛠️ Tuning & Customization

If you want to tailor the rules to your own sensory or cognitive preferences:

```bash
# 1. Uninstall the upstream version
claude plugin uninstall i-have-adhd
claude plugin marketplace remove i-have-adhd

# 2. Fork the repo, edit skills/i-have-adhd/SKILL.md, and register your fork:
claude plugin marketplace add <your-github-username>/i-have-adhd
claude plugin install i-have-adhd@i-have-adhd
```

---

## ⚠️ Anti-Patterns & Best Practices

| ❌ Conversational Trap | ✅ High-Focus Alternative |
|---|---|
| Explaining theoretical pros/cons of three different package options. | Selecting the best default option and giving the command to install it. |
| Asking: *"Would you like me to go ahead and run the migration now?"* | Providing the command or executing it and reporting the migration output. |
| Outputting an unnumbered 12-bullet list of potential refactorings. | Giving the top 3 high-impact fixes, with the rest tucked behind an explicit toggle. |
| Saying *"I apologize for the confusion earlier in our conversation."* | Saying *"Test failed at line 18. Fix applied below."* |

---

## 🌍 Real-World Use Case

**Scenario**: A software engineer debugging a race condition in a high-throughput WebSocket server becomes paralyzed by massive conversational AI responses that explain the theory of async event loops while the engineer is trying to find why connections drop under load.

**Outcome with `i-have-adhd`**:
1. The assistant ignores general async theory and outputs:
   > **Inspect `server/socket.go:88` — Mutex unlock missing on reconnect.**
2. A 3-step numbered fix is provided with a concise 4-line patch.
3. The turn ends with: `Run: go test -race ./... (~1 min)`.
4. The engineer applies the fix, runs the race detector, and verifies resolution in 90 seconds without mental fatigue.

---

## 🔗 Official Links

- **GitHub Repository**: [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)
- **Video Breakdown & Analysis**: [Kacper Rutkiewicz | AI Made Simple Review](https://youtu.be/NEl8kPWZP_Y)

