<h1 align="center">My Agent Name</h1>

<p align="center"><a href="README.md">简体中文</a> | <b>English</b></p>

<p align="center">One-line positioning: what workflow this agent runs and what problem it solves.</p>

<p align="center">
  <img alt="Type" src="https://img.shields.io/badge/type-agent--workflow-blue">
  <img alt="Runtime" src="https://img.shields.io/badge/runtime-Claude%20Code%20%7C%20Codex%20%7C%20Cursor%20%7C%20OpenClaw-10A37F">
  <img alt="Scope" src="https://img.shields.io/badge/scope-research·no%20auto%20writes-orange">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0-green">
</p>

> This is a QuantSkills agent: `agent-my-agent-name`. In one or two sentences, say who it serves, what it turns into readable/reviewable/handoff-ready materials, and what it does NOT do (e.g. no auto orders, no external writes).

## What It Helps You Answer

> **State the core question this agent answers here.**

## Workflow

> Draw the main path from input to deliverables with Mermaid, marking human-confirmation / boundary points.

```mermaid
flowchart LR
    q["Research question / input"] --> data["Fetch / collect<br/>list data sources or APIs"]
    data --> ev["Evidence<br/>charts + structured scorecard"]
    ev --> sc["Scenarios<br/>base / upgrade / downgrade / insufficient"]
    sc --> pack["Report pack<br/>checklist · journal · handoff"]
    pack --> human["Human decision"]
    sc -. no auto writes · human confirm .-> human
```

## What This Is

Describe in two or three paragraphs the agent inputs, workflow steps, outputs, permission boundary, and relationship to sibling skills/agents.

## Deliverables

> If the actual Agent has `outputs/`, `examples/`, `reports/`, `screenshots/`, or `demo/` artifacts, show real links, screenshots, or chart previews here. Do not keep image tags that point to missing placeholder files.

When real outputs exist, use a structure like this:

```html
<table>
<tr>
<td width="33%" align="center"><img src="outputs/live/charts/chart_main.png" width="100%"><br><sub><b>Main evidence</b><br/>describe this chart</sub></td>
<td width="33%" align="center"><img src="outputs/live/charts/chart_support.png" width="100%"><br><sub><b>Supporting</b><br/>describe this chart</sub></td>
<td width="33%" align="center"><img src="outputs/live/charts/chart_scorecard.png" width="100%"><br><sub><b>Scorecard</b><br/>describe this chart</sub></td>
</tr>
</table>
```

| Group | File | Use |
| --- | --- | --- |
| **Core report** | `report.html` | Main report: conclusion, evidence charts, scenarios, invalidation conditions. |
| | `*_memo.md` | Text memo. |
| | `*_scorecard.json` | Structured scorecard. |
| | `agent_snapshot.json` | Machine-readable snapshot for other AI agents. |
| **Decision & watch** | `decision_matrix.csv` | Turns scenarios into next actions. |
| | `monitoring_checklist.csv` | Watch items for the next window. |
| | `alert_rules.json` | Alert rules a scheduler can read. |
| **Review & handoff** | `research_journal_template.md` | Evidence, counter-evidence, and rerun conditions. |
| | `handoff_card.md` | Handoff for another researcher or AI agent. |
| | `deliverable_index.md` | Index of all outputs. |
| **Data backing** | `data_dictionary.csv` | Tables, fields, and row counts used. |
| | `run_summary.json` | Run summary. |

## Quick Start

```bash
cp -r agent-my-agent-name ~/.claude/agents/my-agent-name
```

Trigger inside an AI agent:

```text
example trigger prompt 1
example trigger prompt 2
```

## Project Layout

```text
agent-my-agent-name/
├── AGENTS.md              Agent definition, workflow, boundaries (multi-runtime entry)
├── agents/openai.yaml     OpenAI / compatible runtime adapter
├── references/            Methodology and boundary docs
├── outputs/               Deliverables (report·charts·decision·watch·handoff·data)
└── LICENSE
```

## Runtime Compatibility

`AGENTS.md` is the single entry point; the agent loads in **Claude Code, Codex, Cursor, and OpenClaw** and other agent-capable runtimes, with `agents/openai.yaml` as an OpenAI-compatible adapter. If it relies on data capabilities, state the skills it depends on here.

## Core Constraints

| Constraint | Meaning |
| --- | --- |
| Read-first | Reads, analyzes, and reports by default. |
| Human confirmation | Any external write must be explicitly triggered by a human. |
| Describe, not recommend | Outputs research structure and facts, not investment advice. |

## Limitations And Risk Boundaries

- List data sources, assumptions, parameter windows, and known limitations.
- State the human-confirmation boundary, especially for publishing, pushing, order placement, or external writes.

## Disclaimer

This repository organizes research and workflow methods only. It is not affiliated with any covered entity, validates no return claims, and **does not constitute investment advice**.

## Maintainer

Created or maintained by `abgyjaguo`.

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).

## 🐼 PandaAI / QUANTSKILLS Community

<div align="center">
  <img src="https://raw.githubusercontent.com/quantskills/.github/main/profile/assets/pandaai-community-qr.jpg" alt="PandaAI community QR code" width="220">
  <br>
  <sub>Scan the QR code to join the PandaAI community for QUANTSKILLS skills, agent workflows, and quantitative research practice.</sub>
</div>
