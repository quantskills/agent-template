# QuantSkills Agent Template

[简体中文](README.md) | English

This is the canonical `agent-template` repository, maintained by `abgyjaguo`, for creating catalog-contract v2 QuantSkills agents. The root `AGENTS.md` describes this template repository; the copy-ready research-orchestration declaration lives only in `references/declaration-example.yml`.

| Runtime | Entry point or thin adapter |
| --- | --- |
| Codex | `AGENTS.md` |
| Claude Code | `CLAUDE.md` → `AGENTS.md` |
| Cursor | `.cursor/rules/quantskills-agent.mdc` → `AGENTS.md` |
| Hermes | `agents/portable-loader.md` → `AGENTS.md` |
| OpenClaw | `agents/openai.yaml` → `AGENTS.md` |

Do not include secrets or private data. Cite upstream sources and preserve licenses. Quantitative projects must disclose data sources, assumptions, parameters, limitations, risk boundaries, and research-only scope; they must not promise returns or constitute investment advice.

## License

`GPL-3.0-only`. See [LICENSE](LICENSE).
