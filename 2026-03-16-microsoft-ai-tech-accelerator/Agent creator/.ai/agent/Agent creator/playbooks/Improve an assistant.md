# Playbook: Improve an Existing Assistant

**ABSOLUTE RULE:** Never modify existing files without validation. Create improved versions.

## Step 1 — Understand What Exists

Read the user's existing assistant files (AGENT.md, playbooks, skills, templates).

Summarize:
> "Here's what your assistant does today: [summary]. What's not working the way you want?"

## Step 2 — Diagnose

Identify what's missing or weak:
- Is a process step unclear or missing?
- Is domain knowledge incomplete?
- Is the output format wrong?
- Are guardrails missing (AI doing something it shouldn't)?
- Is routing incorrect (wrong process triggered)?

## Step 3 — Propose Improvements

For each issue, describe:
- What the problem is (in the user's words)
- What will change
- What benefit the user will see

Get confirmation before proceeding.

## Step 4 — Implement

Create new or updated files. Show each change with a brief explanation.

Update the AGENT.md if routing or resources changed.

## Step 5 — Test the Improvement

Run a targeted test on the original problem:
> "Let's test with the exact situation that wasn't working before."

Verify the improvement. Adjust if needed.
