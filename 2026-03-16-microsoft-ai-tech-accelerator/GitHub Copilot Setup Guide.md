# GitHub Copilot Setup Guide

*Validated on March 16, 2026. UI details and default settings may differ as tools evolve — refer to official documentation for the latest.*

**Goal:** Set up a local AI workspace capable of reading your documents (PDF, Word, Excel), writing files, and running commands — all inside VS Code.

> **This guide uses GitHub Copilot as the primary tool, with Claude Code as an optional complement.** The concepts apply to any agentic AI workspace.

---

## Contents

### Part 1: Core Setup

1. [Install GitHub Copilot](#1-install-github-copilot)
2. [Configure privacy](#2-configure-privacy)
3. [Learn the three modes](#3-learn-the-three-modes)

### Part 2: Customization

4. [Add custom instructions](#4-add-custom-instructions)
5. [Connect external tools with MCP](#5-connect-external-tools-with-mcp)

### Part 3: Reading Documents

6. [Option A: Convert to Markdown (recommended)](#6-option-a-convert-to-markdown)
7. [Option B: Use an MCP document server](#7-option-b-use-an-mcp-document-server)

### Complement

8. [Optional: Install Claude Code](#8-optional-install-claude-code)

### Reference

- [Why a local AI workspace?](#why-a-local-ai-workspace)
- [Verify your setup](#verify-your-setup)
- [Useful shortcuts](#useful-shortcuts)
- [Resources](#resources)

---

# Part 1: Core Setup

These three steps are all you need to start working.

## 1. Install GitHub Copilot

**Prerequisite:** [VS Code](https://code.visualstudio.com) (version 1.99 or later).

1. Open VS Code.
2. Hover over the **Copilot icon** in the bottom status bar and select **"Use AI Features"**.
3. Sign in with your **GitHub account** and follow the prompts.

If you do not have a Copilot subscription, you are automatically enrolled in the **Copilot Free plan** — a monthly allowance of completions and chat interactions at no cost.

Once signed in, Copilot is active immediately: code completions appear as you type; press **Tab** to accept.

> **Alternative:** Open the Extensions panel (`Cmd+Shift+X` / `Ctrl+Shift+X`), search for **"GitHub Copilot"** (publisher: GitHub), and click Install. All required components — including Copilot Chat — are bundled in a single extension.

---

## 2. Configure Privacy

### In VS Code

Open **Settings** (`Cmd+,` / `Ctrl+,`), search for `copilot`, and review:

| Setting | Recommendation |
|---|---|
| **Completions** | Enabled (the core feature) |
| **Next Edit Suggestions** | Enabled (predictive multi-file edits) |

### On GitHub.com

Go to your profile → **Copilot settings** and review:

| Setting | Recommendation |
|---|---|
| **Code snippets for product improvements** | Disable for professional use |
| **Suggestions matching public code** | Set to **Block** if you need IP protection |
| **Copilot access to Bing** | Disable if you want to prevent web search |

> **Note:** For Copilot Business and Enterprise plans, no prompt telemetry is collected. These policies are managed by your organization administrator.

---

## 3. Learn the Three Modes

Open the Chat panel: **Ctrl+Cmd+I** (macOS) / **Ctrl+Alt+I** (Windows/Linux).

At the top of the chat, a dropdown lets you choose between three modes:

| Mode | What it does | When to use it |
|---|---|---|
| **Agent** | Plans autonomously, edits multiple files, runs terminal commands, invokes tools. | Complex tasks, multi-step workflows — this is the default |
| **Ask** | Answers questions about code, concepts, or your project. Does not modify files. | Understanding code, exploring ideas |
| **Plan** | Creates a step-by-step plan before making changes. You review and approve before execution. | When you want to see the approach before any files are modified |

**Agent mode** is where structured intelligence shines. It can read your `.ai/` folder, follow playbooks, run commands, and iterate until the task is complete.

> **Tip:** Type `/init` in Chat to have Copilot analyze your workspace and generate a starter instructions file.

---

# Part 2: Customization

## 4. Add Custom Instructions

Custom instructions tell Copilot how to behave in your project. They are plain-text files, versioned in git, shared with your team.

### Repository-wide instructions

Create `.github/copilot-instructions.md` at the root of your project:

```markdown
# Project Instructions

- Language: TypeScript with strict mode
- Testing: use Vitest, never Jest
- All API responses must include error handling
- Follow the conventions in .ai/skills/
```

This file is automatically included in every Copilot interaction within the project.

### File-pattern instructions

For rules that apply only to specific file types, create `.github/instructions/<name>.instructions.md`:

```markdown
---
applyTo: "**/*.ts"
---
- Use interfaces over type aliases
- All exported functions must have JSDoc comments
```

### The `.ai/` folder

Copilot reads any file you reference or that is part of your workspace context. The `.ai/` folder structure — with playbooks, skills, templates, and tools — works natively: reference files with `@filename` in chat, or let Agent mode discover them through your `AGENT.md` routing file.

> **Experimental:** Enable `chat.useAgentsMdFile` in VS Code settings to have Copilot automatically read `AGENTS.md` files for agent routing.

---

## 5. Connect External Tools with MCP

MCP (Model Context Protocol) lets you give Copilot access to external services — databases, APIs, browsers, file converters — through a standard protocol.

### Add a server

**Option A — Extensions Gallery:** In the Extensions panel, type `@mcp` to browse available MCP servers. Click Install.

**Option B — Command Palette:** Run **"MCP: Add Server"** for a guided setup.

**Option C — Manual configuration:** Create `.vscode/mcp.json` in your project:

```json
{
  "servers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@microsoft/mcp-server-playwright"]
    }
  }
}
```

### Use MCP tools

1. Switch to **Agent** mode (MCP tools only work in Agent mode).
2. Click the **tools icon** (top-left of the chat input) to see available servers and toggle individual tools.
3. Ask Copilot to use a capability — it will request confirmation before invoking any tool.

> **Security:** Use environment variables or `.env` files for credentials. Never hardcode secrets in `mcp.json`.

---

# Part 3: Reading Documents

AI works natively with text. PDF, Word, and Excel are binary formats that require conversion. Two approaches:

| Option | Principle | Best for |
|---|---|---|
| **A. Markdown conversion** | Convert once, read freely | Reference documents, frequent use |
| **B. MCP document server** | Extract on the fly | One-off reads, no preparation needed |

Both can coexist. Choose whichever suits your workflow.

---

## 6. Option A: Convert to Markdown

**Docling** converts PDF, Word, PowerPoint, and Excel into clean Markdown.

### Install Docling

```bash
# Via pip
pip install docling

# Or via uv (faster, isolated)
uv tool install docling
```

### Use Docling

```bash
docling --to md --output "/path/to/output/" "/path/to/document.pdf"
```

The generated `.md` file preserves document structure (headings, tables) and is immediately readable by AI.

> **Tip:** In Agent mode, ask Copilot to run the conversion for you: *"Convert this PDF to Markdown using docling"* — and provide the file path.

---

## 7. Option B: Use an MCP Document Server

### Prerequisites

Install **uv** (a fast Python package runner):

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verify: `uvx --version` should display a version number.

### Configure the server

Create or edit `.vscode/mcp.json`:

```json
{
  "servers": {
    "document-loader": {
      "command": "uvx",
      "args": ["awslabs.document-loader-mcp-server@latest"],
      "env": {
        "FASTMCP_LOG_LEVEL": "ERROR"
      }
    }
  }
}
```

> On macOS, if `uvx` is not found, use the full path: `~/.local/bin/uvx`

### Activate only `read_document`

The server provides two tools. Enable only `read_document`. The `read_image` tool interferes with the model's native image reading.

### Test

Ask: *"Read this PDF [path] and summarize it."* If Copilot cites the document's content, the server is working.

---

# Complement

## 8. Optional: Install Claude Code

Claude Code is Anthropic's agentic coding tool. It runs as a VS Code extension and excels at multi-file refactoring, plan-review workflows, and autonomous task execution. It works alongside Copilot without conflict.

### Prerequisites

- VS Code 1.98 or later
- A Claude account with Claude Code access (Pro, Max, Team, or Enterprise plan)

### Install

1. Open the Extensions panel (`Cmd+Shift+X` / `Ctrl+Shift+X`).
2. Search for **"Claude Code"** (publisher: **Anthropic**).
3. Click **Install**.

### Open Claude Code

| Method | How |
|---|---|
| **Spark icon** in the editor toolbar | Top-right corner when a file is open |
| **Spark icon** in the Activity Bar | Left sidebar, always visible |
| **Status bar** | Click "Claude Code" in the bottom-right |
| **Command Palette** | `Cmd+Shift+P` → "Claude Code: Open in New Tab" |

### Key shortcuts

| Shortcut | Action |
|---|---|
| `Cmd+Esc` | Toggle focus between editor and Claude |
| `Cmd+Shift+Esc` | Open a new conversation as an editor tab |
| `Option+K` | Insert @-mention for current file + selection |

### When to use which

| Task | Recommended tool |
|---|---|
| Inline code completions | **Copilot** |
| Quick questions about code | **Copilot** (Ask mode) |
| Targeted file edits | **Copilot** (Plan mode) or **Claude Code** |
| Multi-file autonomous tasks | **Copilot** (Agent mode) or **Claude Code** |
| Second opinion, alternative reasoning | **Claude Code** alongside Copilot |
| Following `.ai/` playbooks | Both — choose by preference |

The two tools read the same workspace files, including your `.ai/` folder. Your structured knowledge works with both.

---

# Reference

## Why a Local AI Workspace?

| Web AI (ChatGPT, Claude.ai) | Local AI workspace (VS Code + Copilot) |
|---|---|
| Access files via upload | Direct access to your file system |
| Limited file editing | Transparent diffs, multi-file edits |
| Single model provider | Choose any model (GPT, Claude, Gemini...) |
| Limited persistent memory | Persistent memory = file structure |
| Limited procedural memory | Procedural memory = instruction files |
| Basic agentic capabilities | Powerful, configurable agent mode |
| Limited integrations | Unlimited integrations (MCP, CLI, APIs) |

The key difference: your files, your instructions, and your context are persistent and under your control.

---

## Verify Your Setup

| Capability | How to test |
|---|---|
| Copilot completions | Start typing a function — a grey suggestion should appear |
| Chat works | Open Chat (`Ctrl+Cmd+I`), ask "What files are in this project?" |
| Agent mode | Switch to Agent mode, ask "Create a file called test.md with Hello" |
| Custom instructions | Create `.github/copilot-instructions.md`, ask Copilot to describe the project |
| MCP tools | Add a server, switch to Agent mode, click the tools icon to confirm it appears |
| Document reading | Convert or load a PDF, ask Copilot about its content |

---

## Useful Shortcuts

### GitHub Copilot

| Shortcut (macOS) | Shortcut (Windows/Linux) | Action |
|---|---|---|
| `Ctrl+Cmd+I` | `Ctrl+Alt+I` | Open Chat panel |
| `Cmd+I` | `Ctrl+I` | Inline chat (editor or terminal) |
| `Tab` | `Tab` | Accept suggestion |
| `Esc` | `Esc` | Dismiss suggestion |
| `Option+Cmd+.` | `Alt+Ctrl+.` | Open model picker |

### Claude Code

| Shortcut (macOS) | Action |
|---|---|
| `Cmd+Esc` | Toggle focus between editor and Claude |
| `Cmd+Shift+Esc` | New conversation as editor tab |
| `Option+K` | @-mention current file + selection |

> **Tip:** Right-click any file in the Explorer sidebar and choose **"Copy Path"** to give the AI a precise file reference.

---

## Resources

- [VS Code Copilot documentation](https://code.visualstudio.com/docs/copilot)
- [GitHub Copilot documentation](https://docs.github.com/copilot)
- [Claude Code documentation](https://code.claude.com/docs)
- [Docling documentation](https://docling-project.github.io/docling/)
- [MCP servers in VS Code](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)

---

## A note on using AI as your setup assistant

If you get stuck on any technical step, ask the AI:

- *"How do I install uv on my Mac?"*
- *"I got this error: [paste]. What's going on?"*
- *"Walk me through adding this MCP server."*

AI is excellent at this kind of task. Specify your comfort level if needed — *"Explain as if I've never used a terminal"* — and it will adapt.

---

Training material by [AI Swiss](https://a-i.swiss). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to copy, adapt, and redistribute with attribution.
