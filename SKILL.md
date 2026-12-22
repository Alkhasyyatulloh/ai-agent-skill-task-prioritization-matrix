---
name: ai-agent-skill-task-prioritization-matrix
description: Prioritise a task list with an impact/effort/deadline matrix and a realistic plan for today.
---

# Task Prioritization Matrix (AI Agent Skill)

An independent skill for AI agent (framework-agnostic). This project is not official and is not endorsed by AI agent.

## Purpose

Prioritise a task list with an impact/effort/deadline matrix and a realistic plan for today.

Use it when: Everything feels urgent and the day ends with the wrong things done.

It produces: A scored task table, today's top three, a defer/drop list with reasons, and time blocks.

## Inputs to gather

- Full task list, however messy
- Deadlines that are real
- Hours available today
- What 'a good day' means this week

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Capture everything

One list, no judging yet; split tasks that hide two tasks.

### 2. Score honestly

Impact, effort, and deadline pressure each 1-5, with a one-line justification.

### 3. Pick today's three

Highest impact that fits the hours available; everything else is explicitly not today.

### 4. Defer or drop

Each remaining task gets a date, a delegate, or a deletion, with a reason.

### 5. Time-block

Put the top three in the calendar with buffers and a shutdown review.

## Output format

A scored task table, today's top three, a defer/drop list with reasons, and time blocks.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A scored task table, today's top three, a defer/drop list with reasons, and time blocks.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Do not invent deadlines or commitments; ask which dates are real.
- A plan that needs 14 hours in an 8-hour day must be called out, not squeezed.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Intermediate (Sedang) tier skill for AI agent (framework-agnostic). It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
