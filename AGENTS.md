---
name: agent-template
description: A canonical QuantSkills agent template for authoring portable, catalog-contract v2 agent projects across Cursor, Claude Code, Codex, Hermes, and OpenClaw. Use when creating or migrating a QuantSkills agent repository.
quantSkills:
  schema_version: 2.0.0
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: agent-template
  repository_url: https://github.com/quantskills/agent-template
  project_type: agent
  license: GPL-3.0-only
  maintainer: abgyjaguo
  collection: infrastructure
  catalog: {category: "10", subcategory: 10.agent-template}
  workflow: {primary_stage: orchestration, workflow_stages: [orchestration]}
  tags: [template, agent-authoring]
  requires: []
  summary_zh: 用于创建可移植 QuantSkills 智能体项目的规范模板。
  summary_en: Canonical template for portable QuantSkills agent projects.
  status: active
  validation_level: runnable
  maintainer_type: community
  platforms: [cursor, claude-code, codex, hermes, openclaw]
  interface: {mode: not-applicable, reason: orchestration-only}
---

# QuantSkills Agent Template

Use this repository as the canonical starting point for a portable QuantSkills agent.

## Authoring boundary

- Keep secrets and private datasets out of the repository.
- Cite upstream sources and preserve required licenses when adapting material.
- For quantitative projects, disclose data sources, assumptions, parameters, limitations, risk boundaries, and research-only status. Never promise returns or present output as investment advice.
- The root declaration describes this `agent-template` repository. A copy-ready orchestration-agent declaration is in `references/declaration-example.yml`.

## References

Use `references/source_boundary.md` for source boundaries.
