# wonderful-skills

精选的 Agent Skill 合集。Skill 以独立 zip 包通过 [GitHub Releases](../../releases) 分发，仓库只保留这份索引。

## 快速开始

1. 从 [Releases](../../releases) 下载需要的 zip。
2. 解压，得到以 Skill 命名的文件夹（如 `logo-design/`）。
3. 把文件夹放入 Agent 的技能目录：

   | Agent | 技能目录 |
   | --- | --- |
   | Claude Code | `~/.claude/skills/` |
   | Kilo | `~/.config/kilo/skills/` |

4. 重新加载 Agent。Agent 会根据 `SKILL.md` 中的描述自动决定何时调用。

## Skill 列表

| Skill | 简介 | 版本 | 下载 |
| --- | --- | --- | --- |
| [logo-design](https://github.com/kaankiziltug/logo-design-skill) | 专业 Logo 与品牌标志设计：需求梳理、概念生成、SVG 构建、可用性测试、提案与交付，内置 1400+ 真实案例库 | v1.4.5 | [zip](../../releases/latest/download/logo-design-v1.4.5.zip) |
| [ip-as-logo](https://github.com/s1dashu/ip-as-logo-skill) | 设计适合小尺寸展示的极简 IP 吉祥物：结合产品定位提出 3 个方向，确认后生成 6 个候选形象 | [`6e808f3`](https://github.com/s1dashu/ip-as-logo-skill/commit/6e808f31f30f6a358ccacc85cc145573de3f74a2) | [zip](../../releases/latest/download/ip-as-logo-v6e808f3.zip) |

## 仓库说明

[Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) 是给 AI 编程助手使用的可复用能力包，由 `SKILL.md` 及可选的参考文档、脚本、模板和素材组成。

本仓库只做收藏与分发：

- Skill 源文件不进入 Git，仓库保持轻量
- 每个 Skill 独立打包、独立版本
- 保留上游来源和 LICENSE，方便追溯与更新

## 版本管理

仓库版本与 Skill 版本分开：

- **仓库版本**：整份收藏快照的版本，release tag 为 `v<major>.<minor>.<patch>`，如 `v1.0.0`
- **Skill 版本**：与上游仓库一致，只体现在 asset 文件名和 `skills.json` 中，如 `logo-design-v1.4.5.zip`

这样 Releases 保持一条清晰的仓库版本线，同时每个 Skill 仍能准确对应上游。

## 发布约定

- 每次 release 都是当时全部 Skill 的快照，包含所有 Skill 的 zip 和 `skills.json`，保证 `releases/latest/download/...` 链接稳定
- 仓库版本从 `v1.0.0` 开始；每新增一个 Skill 提升一个 minor 版本（如 `v1.0.0` → `v1.1.0`）
- 更新或重新打包已有 Skill 提升 patch 版本（如 `v1.1.0` → `v1.1.1`）；删除或调整结构提升 major 版本
- asset 命名为 `<skill>-v<upstream-version>.zip`，上游未标版本时使用短 commit ID 代替版本号
- `skills.json` 记录每个 Skill 的上游仓库、版本、许可证和 asset 文件名
- zip 解压后的顶层目录必须是 `<skill>/`，保证可直接复制到技能目录
- Release notes 列出本次变更，并注明上游版本或 commit
- 第三方内容保留原始 LICENSE

## 许可证

- 本仓库仅做索引与打包分发，不对第三方 Skill 内容主张版权
- 每个 Skill 的版权归上游作者所有，使用和分发请遵守 zip 内附带的 LICENSE
- logo-design 采用 [MIT License](https://github.com/kaankiziltug/logo-design-skill/blob/main/LICENSE)
- ip-as-logo 采用 [MIT License](https://github.com/s1dashu/ip-as-logo-skill/blob/6e808f31f30f6a358ccacc85cc145573de3f74a2/LICENSE)
