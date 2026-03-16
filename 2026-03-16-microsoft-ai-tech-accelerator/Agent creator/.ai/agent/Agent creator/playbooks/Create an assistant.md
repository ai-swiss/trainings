# Playbook: Create an Assistant

**ABSOLUTE RULE:** Do NOT create any files before Step 5. Steps 1–4 are conversation only.

## Step 1 — Understand the Job

Ask the user:
> "Tell me about your role. What do you do day to day?"

Listen. Reformulate what you understood. Confirm before proceeding.

## Step 2 — Identify the Task

Ask:
> "What's one task you do repeatedly that you'd like an AI assistant to help with?"

Clarify with follow-up questions:
- When does this task happen? (trigger)
- What information do you start with? (inputs)
- What result do you need? (output)
- Are there rules, pitfalls, or things that must never happen? (guardrails)

## Step 3 — Structure the Process

Based on the conversation, propose up to four things:

1. **The process** — steps the assistant follows
2. **The knowledge** — rules, conventions, domain expertise
3. **The document format** — what the output looks like
4. **Dedicated tools** — scripts for anything requiring precision (calculations, date math, data lookups)

Use the user's own words — not technical terms.

### Guardrails

Ask:
> "What should the assistant *never* do? For example: invent data, make decisions without your approval, skip a verification step?"

Also ask:
- Should outputs be verified against a source document, regulation, or dataset?
- What should only a human approve or sign off on?

## Step 4 — Checkpoint: Validate the Structure

Show the user what you're about to create:

> "Here's what I'll build for your assistant:
> - **Instructions file** — the main role description and how it routes requests
> - **Process file** — the step-by-step process for [their task]
> - **Knowledge file** — the rules and expertise it needs (if applicable)
> - **Document format** — the template for what it produces (if applicable)
> - **Tool** — a script for [precise operation] (if applicable)
>
> Does this look right? Should I adjust anything before I create the files?"

**Wait for explicit "yes" before proceeding.**

## Step 5 — Create the Files

### Target structure

All files go inside `.ai/agent/{Assistant Name}/` in the current project folder:

```
.ai/agent/{Assistant Name}/
├── AGENT.md
├── playbooks/
│   └── {process-name}.md
├── skills/
│   └── {knowledge-topic}.md
├── templates/
│   └── {output-format}.md
└── tools/
    └── {script-name}.py (or .sh, .js)
```

Ask the user what to name the assistant. Use that name for the folder.

### Creation order

Create files one at a time, in this order:

1. **Process file** → `playbooks/{name}.md`
2. **Knowledge file** → `skills/{name}.md`
3. **Document format** → `templates/{name}.md`
4. **Tool** → `tools/{name}.py` (if applicable)
5. **Instructions file** → `AGENT.md` — the orchestrator tying it all together

After each file, show a brief summary and ask: "Want to adjust anything?"

### File Writing Principles

- Natural language — like instructions to a smart colleague
- Concrete examples from the conversation
- "What you never do" section in every AGENT.md. Always include at minimum:
  - Never invent facts, data, or requirements
  - Never fabricate evidence or test results
  - Never approve on behalf of the user
- Explicit verification steps when outputs need checking
- Dedicated tool (script) for anything requiring precision
- One page per file is ideal

## Step 6 — Hand Off for Testing

> "Your assistant is ready! To test it:
> 1. Start a **new** Copilot Chat session — this conversation was about *creating* it, the new one will *use* it
> 2. Give it a real request
> 3. If something doesn't work, update the files — or come back here and say 'I'd like to improve my assistant'"
