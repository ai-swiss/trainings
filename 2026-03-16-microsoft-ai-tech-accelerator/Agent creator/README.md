# Agent Creator

Build your own AI assistant through guided conversation. No technical skills required.

## Setup

1. Create or open the **project folder** where you want your assistant to live
2. Copy the `Agent creator/.ai/` folder into it
3. Open the project in VS Code
4. Start Copilot Chat (Agent mode) or Claude Code
5. Say: **"I'd like to create an assistant to help me with [your task]"**

> **Note:** The `.ai/` folder is hidden by default on macOS Finder and in GitHub ZIP downloads. In Finder, press `Cmd+Shift+.` to show hidden files. In the terminal: `cp -r "Agent creator/.ai" your-project/`

The AI will ask questions, understand your needs, and build the files for you.

## What You Get

```
your-project/.ai/agent/My assistant/
├── AGENT.md         ← role + routing
├── playbooks/       ← processes
├── skills/          ← domain knowledge
├── templates/       ← output formats
└── tools/           ← scripts for precise operations
```

## Testing Your Assistant

1. Start a **new** Copilot Chat session (the creation conversation is done)
2. Give it a real task — it reads your `.ai/` folder automatically
3. Adjust the files based on what works

**After every significant AI interaction, spend 2 minutes updating the files.** Your assistant improves with your input, not with model upgrades.

---

Training material by [AI Swiss](https://a-i.swiss). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
