# My Agent Name

**简体中文** | [English](README.en.md)

> 一句话定位:这个 agent 负责什么工作流。

![type](https://img.shields.io/badge/type-agent--workflow-blue)
![license](https://img.shields.io/badge/license-GPLv3-blue)

## 这是什么

两三段说清楚:agent 的输入、处理步骤、输出物、权限边界,以及它和姊妹 skill / agent 仓库的关系。

## 快速开始

```bash
cp -r agent-my-agent-name ~/.claude/agents/my-agent-name
```

```text
触发示例 prompt 1
触发示例 prompt 2
```

## 目录结构

```text
agent-my-agent-name/
├── AGENTS.md
├── references/
│   └── source_boundary.md
└── agents/
    └── openai.yaml
```

## 核心约束

| 约束 | 说明 |
| --- | --- |
| 只读优先 | 默认只读取、分析、生成报告 |
| 人类确认 | 任何外部写操作必须由人类显式触发 |
| 只述不荐 | 输出研究结构与事实归纳,不构成任何投资建议 |

## 免责声明

本仓库仅作研究方法与工作流整理,非官方、不隶属任何被研究对象,不验证任何收益声明,不构成任何投资建议。

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
