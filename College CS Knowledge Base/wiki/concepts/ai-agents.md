---
title: "AI Agents"
type: concept
tags: [csce420, ai-agents, react, tool-use, mcp, skills, agent-evaluation]
sources: [csce420-lecture-09-ai-agents]
course: CSCE 420
updated: 2026-11-28
---

An **AI agent** is a language model placed inside a runtime that lets it take actions — read and edit files, run commands, call services — and feeds the results back in. [[CSCE 420 Lecture 9 — AI Agents]] frames it as one more AI task domain, in the same terms the course used for search and planning: observations, actions, state, an objective with completion criteria, and constraints.

## What Changes From Chat

The model is the same. What changes is **access to actions and their observed consequences**. In chat, the user carries code in, applies edits, runs things and reports errors. In an agent session, tools do those steps and their output goes straight back into the context, so the agent can repair, rerun and continue without a human relaying each result.

## The Loop

The control structure (after ReAct, Yao et al. 2023):

```
context = task + instructions + relevant_state
while budget_available:
    response = model(context)
    if response.is_final: return response
    result = execute_permitted_tool(response.tool_call)
    context = update(context, response.tool_call, result)
```

Two consequences are easy to miss. **Nothing is learned in the weights**: the "learning" within a task is only the growing context. And **a final answer is not evidence**: completion has to be shown by test output, saved results or diffs.

## Parts of an Agent System

| Part | Role |
|---|---|
| Model | proposes the next response or tool call |
| Runtime / harness | calls the model, dispatches tools, records results, enforces controls |
| Tools | concrete operations, often reached through MCP servers |
| Instructions | conventions and constraints (`AGENTS.md`, `CLAUDE.md`) |
| Skills | packaged procedures (`SKILL.md`) loaded when relevant |
| Configuration | permissions, sandboxing, approval policy |
| User | sets the goal, resolves ambiguity, reviews delegated actions |

The most important distinction in the deck: **instructions influence decisions; runtime controls restrict actions.** A rule written in an instructions file is a request to the model, while a permission setting is enforced by the runtime regardless of what the model decides.

## Three Deployment Shapes

- **Coding agents** (Codex, Claude Code): work in a repository; evidence is diffs, tests and saved outputs.
- **Persistent services** ([[OpenClaw]]): gateway and sessions, triggered by messages, events or schedules.
- **Personal agent apps** (Meta Muse): act through the user's own accounts, with approvals and activity records.

## Evaluating an Agent

Check the outcome independently, look at the actual tool output, make sure experiments use common inputs and report failures, count the cost in time and retries, and confirm the stopping criteria were met. The canonical failure: the test suite passes because the agent removed the failing test.

## Security

Anything the agent reads can carry instructions — web pages, files, messages, skills, other agents — which is why [[Prompt Injection]] is the central risk. The defences are the classic ones: least privilege, isolation, human approval for consequential actions, and audit records with a way to revoke credentials and stop tasks. [[AI Agent Security]] covers the same ground from the CSCE 465 side.

## See Also

- [[CSCE 420 Lecture 9 — AI Agents]]
- [[Large Language Models]]
- [[OpenClaw]]
- [[Prompt Injection]]
- [[AI Agent Security]]
- [[CSCE 420]]
