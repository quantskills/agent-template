---
name: my-agent-name
description: "One sentence on what this agent does, with concrete capabilities. Use when an agentic workflow needs to <trigger scenario 1>, <trigger scenario 2>, or <trigger scenario 3> across quant research, validation, or operations."
quantSkills:
  organization: https://github.com/quantskills
  repository: quantskills/agent-my-agent-name
  repository_url: https://github.com/quantskills/agent-my-agent-name
  project_type: agent
  collection: <collection-name>
  license: GPL-3.0
  category: workflow-agent     # research-agent / monitor-agent / risk-agent / workflow-agent / review-agent / data-agent / automation-agent
  tags: [tag-one, tag-two]     # lowercase hyphenated tags, 1-10 items
  platforms: [claude-code, codex, openclaw]
  language: zh-en
  status: draft                # draft / active / stable / deprecated
  validation_level: listed     # listed / runnable / verified
  maintainer_type: community   # official / community
  requires: []                 # dependent sibling skill-* or agent-* repository names
  summary_zh: 一句话中文简介(8-120 字符)
  summary_en: One-line English summary (8-200 chars)
---

# My Agent Name

Use this agent to <core workflow in one sentence>.

## Operating Boundary

- Read public or user-provided sources only.
- Do not modify external repositories unless a human explicitly runs a separate execution workflow.
- Produce reviewable artifacts and cite the evidence used.

## Core Workflow

1. Inspect inputs and source boundaries.
2. Run the deterministic or agentic checks.
3. Produce a concise report and handoff list.

## Output Contract

Produce:

- `<output_file_1>`
- a concise report
- a list of human review items

## References

Use `references/source_boundary.md`.
