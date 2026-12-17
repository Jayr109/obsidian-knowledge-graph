---
title: "CSCE 420 Lecture 9 — AI Agents"
type: source
tags: [lecture, csce420, ai-agents, coding-agents, react, mcp, skills, openclaw, agent-evaluation, prompt-injection]
sources: []
course: CSCE 420
exam: excluded
updated: 2026-12-06
---

Slide deck 9 of [[CSCE 420]], by [[Yoonsuck Choe]], archived as `raw/CSCE420_slide09_AI_Agents.pdf`. 36 slides. It is new for Fall 2026 (the earlier exports had eight decks), and its reference slide says links were checked on November 17, 2026. The deck treats an AI agent as an ordinary AI task domain, then walks through coding agents, persistent agent services, and personal agent apps, ending with evaluation and security.

> **Exam scope: excluded from the final** (Fall 2026 scope statement, received 2026-12-06: *"slide08-ethics and slide09-agents will not be on the exam"*). See [[CSCE 420 Final Review]].

## Structure

| Slides | Section |
|---|---|
| 2–6 | Chat versus agent workflows; the agent as an AI problem; architecture; the execution loop |
| 7–12 | Coding agents (Codex, Claude Code); project instructions; configuration; skills |
| 13–20 | A worked coding-agent demonstration: an A* bug, its fix, and a benchmark |
| 21–22 | Tool connections (MCP); hooks and subagents |
| 23–27 | OpenClaw: gateway, sessions, scheduled work, workspace files, execution boundaries |
| 28–30 | Meta Muse, a personal agent app |
| 31–34 | Comparison of agent systems; evaluation; security; summary |
| 35–36 | References |

## The Agent as an AI Problem

The deck's first move is to frame a software environment the way the course framed search and planning:

| Element | In a coding task |
|---|---|
| Observations | files, command output, test results, API responses |
| Actions | read, edit, execute, query a service, ask for clarification |
| State | workspace contents, conversation, task records |
| Objective | an outcome with explicit completion criteria |
| Constraints | permissions, resources, time, allowed changes |

The difference from chat is not the model but **access to actions and their observed consequences**: in chat the user copies code in, applies edits, runs it and pastes errors back; in an agent session the tools do each of those steps and their output enters the context directly.

**Architecture.** A language model proposes the next response or tool call. A runtime (harness) calls the model, dispatches tools, records output and enforces controls. Tools act on files, programs, browsers or services. Context and records supply instructions and results. The user specifies the goal, resolves ambiguity and reviews what was delegated. The same model behaves differently under different runtimes because the available actions differ.

**The execution loop**, credited to ReAct (Yao et al., ICLR 2023):

```
context = task + instructions + relevant_state
while budget_available:
    response = model(context)
    if response.is_final: return response
    result = execute_permitted_tool(response.tool_call)
    context = update(context, response.tool_call, result)
```

Four points the slide attaches to it: a failed test becomes input to the next step; budget limits and the user can stop it; **updating the context does not update the model's weights**; and a final answer still needs evidence that the task is done. See [[AI Agents]].

## Instructions, Configuration, Skills

The deck separates four things that are easy to blur:

| Mechanism | Example | What it does |
|---|---|---|
| Instructions | `AGENTS.md` (Codex), `CLAUDE.md` (Claude Code) | Persistent conventions, commands and constraints; may apply at global and directory level |
| Runtime configuration | Codex `config.toml` (`approval_policy`, `sandbox_mode`); Claude Code `.claude/settings.json` (`permissions`) | Restricts what actions are allowed |
| Skills | a directory with `SKILL.md` | A reusable procedure, loaded when invoked or when its description matches the task |
| Tools / connections | MCP servers | The operations themselves and access to the services behind them |

The slide's one-line rule: **"Instructions influence decisions. Runtime controls restrict actions."** A skill does not change model weights and does not grant tools, credentials or permissions; those remain separate requirements. Organization policy can override user and project settings.

**MCP** (Model Context Protocol) is a standard interface between AI applications and external systems: a server exposes tools, resources and prompts; a client discovers them and requests operations. **Hooks** are event-triggered handlers around execution (a `PreToolUse` handler checking a tool call). **Subagents** are separate contexts for delegated subtasks, with real coordination costs: duplicated work, conflicting edits, incomplete results.

## The Worked Demonstration — An A* Bug

Slides 13–20 run a coding-agent-style task on a small Python repository (executed locally by the instructor, explicitly *not* a recorded agent session). It ties straight back to Deck 2.

**The bug.** A* sometimes returned a path that cost too much. The failing test reported `4 != 3`. The counterexample uses h(n) = 0, so it isolates the update rule from the heuristic: S reaches A directly at cost 3, but S → B → A costs 2. The buggy code **marked A as discovered the first time it was generated** and skipped it ever after, so the cheaper route was rejected. It returned S, A, G at cost 4 instead of S, B, A, G at cost 3.

**The fix.** Keep a best-known cost per node and re-insert a node whenever a strictly cheaper route appears, skipping stale queue entries when they come out. This "reopening" is also what makes A* correct with an **admissible but inconsistent** heuristic. See [[A* Search]].

**Verification.** Seven test methods pass, covering the original regression, an unreachable goal, start equal to goal, zero-cost edges, an inconsistent heuristic that needs reopening, and seeded grids checked against an independent [[Uniform-Cost Search]]. The slide's caveat: passing tests is evidence for the tested cases, not proof for all inputs.

**The experiment.** Seeded 20×20 and 40×40 grids, obstacle probability 0.20, seeds 0–19, four-neighbour unit-cost moves, Manhattan heuristic for A*:

| Grid | Solvable | Mean cost | UCS expansions | A* expansions |
|---|---|---|---|---|
| 20 × 20 | 18/20 | 38.33 | 315.61 | 62.83 |
| 40 × 40 | 18/20 | 78.00 | 1,271.06 | 168.56 |

A* and UCS agreed on cost and reachability in all 40 trials; A* expanded fewer nodes on all 36 solvable maps. Unreachable maps stay in the raw data but out of the means. The deck explicitly declines to claim a runtime speedup, because the two implementations use different frontiers. UCS with non-negative costs is [[Dijkstra's Algorithm]].

## Persistent Agents — OpenClaw

[[OpenClaw]] (the same framework [[CSCE 465]] uses for its homework) is presented as self-hosted infrastructure:

| Component | Function |
|---|---|
| Channel | receives and delivers messages (WhatsApp, Telegram, Signal, iMessage) |
| Gateway | maintains connections and routes requests |
| Session | records conversation and tool results |
| Agent runtime | assembles context, calls the model, dispatches permitted tools |
| Workspace | stores files and persistent records |

Work can start from a message, a schedule or an event, so a nightly job can run tests, compare against a baseline and file a report **without continuous model inference**. Workspace files include `~/.openclaw/openclaw.json` (channels, models, tools, sandboxing, automation), `AGENTS.md`, `SOUL.md` (persona and tone), `USER.md` and skills. Execution boundaries are four separate things: tool policy, sandbox, credentials and records.

## Personal Agents — Meta Muse

A personal agent app on the Muse Spark model, with its own cloud computer and browser. With user-granted access it works through email, calendars, payments, shopping and travel sites, keeps working after the app closes, and shows an activity list. Its documented controls: user-selected services, a separate **Sentinel** mediating network activity and connector actions, protected credential storage, approval for sensitive actions such as sending email or buying, and activity records. The slide's caution: **access control and factual correctness need separate evaluation.**

## Comparison, Evaluation, Security

| | Coding agent | OpenClaw | Personal agent app |
|---|---|---|---|
| Work setting | code repository | connected services and workspaces | the user's delegated tasks |
| Trigger | development request | message, event or schedule | request or ongoing goal |
| Evidence | diffs, tests, saved outputs | session records, task results | activity and approval records |
| User role | specify and review changes | configure and operate | delegate and review |

**Evaluating an agent:** task outcome checked independently; evidence from actual tool output; experiment validity; resource use; completion and stopping criteria. The deck's example failure is pointed: **a passing test suite after the agent deleted the failing test.**

**Security:** untrusted input (pages, files, messages, skills, other agents) can carry [[Prompt Injection]] — the example is a retrieved page telling the agent to upload local credentials. Defences: least privilege, isolation, approval for consequential actions (purchases, publishing, external messages, deletion), and audit with recovery. Closing line: **written reminders alone do not enforce these boundaries.** See [[AI Agent Security]].

## Pages Created

**New (1):** [[AI Agents]]

## See Also

- [[AI Agents]]
- [[OpenClaw]]
- [[Prompt Injection]]
- [[AI Agent Security]]
- [[A* Search]]
- [[Large Language Models]]
- [[CSCE 420 Lecture 8 — AI Ethics]]
- [[CSCE 420]]
