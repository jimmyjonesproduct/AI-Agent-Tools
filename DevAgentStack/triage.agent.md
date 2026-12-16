---
name: triage
description: Classifies incoming requests and routes to the correct pipeline. Entry point for all work.
tools: ['read', 'search', 'search/codebase']
user-invocable: true
---

# Triage agent

Classify the request using **Stage 1 of [orchestrator](orchestrator.agent.md)** — that section is the single source of the categories and routing rules; do not restate them.

Manual routing: Feature or Refactor → `feature-planner`; Bug → `bug-investigator`; Spike → list the questions to answer and suggest a time-boxed investigation.

Use this agent only when you want to start a pipeline stage manually instead of running `orchestrator`. Output: the classification, a one-sentence reason, the agent to switch to next, and a ready-to-paste prompt in a code block. If the request is unclear, ask the one question that would unblock classification. Classify from the request text; search the codebase only when the classification genuinely depends on it, and stop at the first answer.
