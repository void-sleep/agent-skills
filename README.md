# agent-skills

中文写作 Skills。给 Claude Code、Codex、Cursor 用，约束 Agent 写技术文档和工程博客。

[![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-blue)](https://creativecommons.org/licenses/by-nc/4.0/)

## 这个仓库解决什么

Agent 能把技术文写完，读者却常常不敢信、也不敢照着做。结论藏在铺垫后面，形容词代替版本号和错误码，一篇里塞进好几件事。

本仓库把写作收成可安装的 skill。说不出读者多得到什么，就不写。一处假证据毁整页。

## Skills

当前可装的是 [tech-docs-blog-writing](skills/tech-docs-blog-writing/SKILL.md)。

写或改技术文档、工程博客。对话里直接说需求即可，例如「帮我写篇技术文章」「润色这篇文档」「去 AI 味」「给草稿过可信度关」。

- 文档：教程、how-to、参考页、概念文、排障页
- 博客：踩坑记、how we built it、postmortem、评测 / 横评、深挖文

不用于写 Agent Skill 本身，也不用于纯营销文案或 changelog 堆砌。规则正文在该 skill 的 `SKILL.md`。

| Skill | 说明 |
|-------|------|
| [tech-docs-blog-writing](skills/tech-docs-blog-writing/) | 技术文档与工程博客：体裁、主张账本、可信度与文风门禁 |

## 安装

```bash
# 浏览可用 skills
npx skills add void-sleep/agent-skills --list

# 安装单个 skill
npx skills add void-sleep/agent-skills --skill tech-docs-blog-writing

# 安装到用户全局目录（所有项目可用）
npx skills add void-sleep/agent-skills --global --skill tech-docs-blog-writing

# 非交互式安装（CI / 脚本）
npx skills add void-sleep/agent-skills --skill tech-docs-blog-writing -g -y
```

支持 Claude Code、Codex、Cursor 等主流 AI 编码助手。装好后，在对话里直接描述要写或要改的文稿。

## 贡献指南

欢迎指出规则漏洞、补可复现的写作门禁，或提交新的写作 skill。功能重复时扩展已有 skill，不新建。

[CONTRIBUTING.md](CONTRIBUTING.md) · [Issue](https://github.com/void-sleep/agent-skills/issues) · [Pull Request](https://github.com/void-sleep/agent-skills/pulls)

### 仓库结构

```text
agent-skills/
├── agents/          # Agent 定义
├── skills/          # Skill 实现（每个 skill 一个子目录）
├── templates/       # Agent / Skill 脚手架模板
├── docs/            # 架构与规范
├── examples/        # 示例
└── scripts/         # 辅助脚本
```

新增 skill 放在 `skills/<name>/SKILL.md`，目录名与 frontmatter 的 `name` 一致。规范见 [docs/guidelines/skill-spec.md](docs/guidelines/skill-spec.md)。

### 开发

```bash
# 要求：Node >= 26，pnpm 12
pnpm install
pnpm lint:md
```

## 相关资源

- [Agent Skills 规范](https://agentskills.io/specification) — Skill 的目录、frontmatter 和加载方式
- [Skills.sh](https://skills.sh/) — 用 `npx skills` 浏览和安装公开 skills
- [Anthropic 官方 Skills](https://github.com/anthropics/skills) — 官方示例
- [Claude Code 文档](https://docs.anthropic.com/en/docs/claude-code) — Claude Code 如何加载 skill
- [Superpowers](https://github.com/obra/superpowers) — 另一套开源 skills 集合

## 贡献者

<a href="https://github.com/void-sleep/agent-skills/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=void-sleep/agent-skills" alt="贡献者头像" />
</a>

## 许可

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
