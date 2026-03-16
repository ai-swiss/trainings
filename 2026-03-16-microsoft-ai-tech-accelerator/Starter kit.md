# Starter Kit — Build Your First AI Agent in Files

*Microsoft AI Tech Accelerator 2026*

---

## The Idea

Your AI agent is a folder. Playbooks define processes. Skills hold knowledge. Templates shape output. Tools provide guarantees. No code needed to start — just structured text files.

**If it works with GitHub Copilot agent mode or Claude Code, you have strong evidence the design is worth engineering further** — you can then implement it in any framework (Azure AI services, your own orchestrator, or any platform that reads text). If it doesn't even work with the best agentic tools available today, you've found the design flaw before writing a single line of production code.

---

## 4 Steps to Your First Agent

> **Prefer a guided conversation?** Use the `Agent creator/` instead — it builds the same structure through questions.

### Step 1 — Create the Folder Structure

```
my-project/
└── .ai/
    └── agent/
        └── My assistant/
            ├── AGENT.md
            ├── playbooks/
            ├── skills/
            ├── templates/
            └── tools/
```

### Step 2 — Write Your AGENT.md

This is the orchestrator. Start simple:

```markdown
# [Your Assistant Name]

You are a [role]. You help [who] with [what].

## Philosophy
- Discuss before acting
- Never write files without explicit confirmation
- Every output is a hypothesis until the user validates it

## Routing

| Keywords | Action |
|---|---|
| [trigger words] | → Load playbooks/[playbook].md |
| [trigger words] | → Load playbooks/[playbook].md |
| help | → Explain your capabilities |

## What You Never Do
- Invent facts or data
- Make decisions for the user
- Skip verification steps
```

### Step 3 — Write Your First Playbook

Pick your most repetitive process. Write it as steps:

```markdown
# Playbook: [Process Name]

## Step 1 — Understand the Request
Ask: [what do you need to know?]
Reformulate. Wait for confirmation.

## Step 2 — [Main Action]
[What the AI should do]
Use: skills/[relevant knowledge].md
Use: templates/[output format].md

## Step 3 — Verify
[How to check the output]

## Step 4 — Present and Adjust
Show the result. Ask for feedback. Iterate.
```

### Step 4 — Test, Adjust, Iterate

1. Open the folder in VS Code
2. Use GitHub Copilot (Agent mode) or Claude Code in terminal
3. Give it a real task that matches your playbook
4. Observe: Does it follow the process? Does it signal when uncertain?
5. Adjust the files based on what worked and what didn't

**The 2-minute habit:** After every significant AI interaction, spend 2 minutes updating your files. This is how you accumulate method.

---

## What You Saw Today — The 3 Levels

| Level | What | Concept |
|---|---|---|
| 1 | Local workspace | AI integrated into your files — not just a chat window |
| 2 | Playbook | One instruction file changes AI behavior — no code needed |
| 3 | Structured intelligence | Playbooks + skills + templates + tools = any structure you want |

## Ideas for Your First Agent

| If you work in... | Start with... |
|---|---|
| Supply chain | Analysis playbook: structured intake → cost comparison → savings report |
| Engineering consulting | Design review: specs → architecture check → compliance report |
| Infrastructure | Assessment playbook: requirements → feasibility → risk analysis |
| IT / Software procurement | Spend audit: vendor data → cost analysis → recommendation template |
| Industrial inspection | Inspection playbook: sensor data → risk assessment → maintenance plan |
| Automotive / Mobility | Safety scenario verification: test specs → simulation results → conformity report |
| Manufacturing | CNC/process review: material specs → validation → quality check |
| Energy | Optimization report: consumption data → analysis → recommendation |
| Sales | Preparation playbook: prospect research → pitch structure → follow-up template |
| Compliance / Legal | Audit playbook: regulation requirements → document check → gap report |
| Logistics | Analysis: shipment data → bottleneck detection → optimization report |

---

## 3 Key Takeaways

1. **Every AI response is a hypothesis.** Verification is the expensive part — budget for it.

2. **Structure your knowledge in files.** Your `.ai/` folder is your capital. Not the model. Not the tool. The files. They survive tool changes, team changes, and audits.

3. **Method makes the difference.** Same models, different method = different results. Structured file-based intelligence is consistently more reliable than unstructured prompting on repeatable, verifiable workflows.

---

## Resources

- **GitHub Copilot Setup Guide:** See `GitHub Copilot Setup Guide.md` — full setup, privacy, MCP, document reading
- **Claude Code:** docs.anthropic.com/en/docs/claude-code
- **14 Co-thinking Principles:** See `Co-thinking principles.md`
- **Agent Creator:** See `Agent creator/` — a meta-agent that helps you build your first assistant through guided conversation
- **AI Swiss:** a-i.swiss
- **AI-driven development methodology:** See `Spec chapter example/` and `AI-Driven development starter kit/`

---

*Your knowledge is your moat. Start building it today.*

---

Training material by [AI Swiss](https://a-i.swiss). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to copy, adapt, and redistribute with attribution.
