# docs4lark

docs4lark 是一个独立的多 Skill 项目，目标是沉淀一套围绕飞书文档与多维表格的开发协作 Skill。当前项目只包含首个 Skill **lark-dev-sync**：一套个人开发/协作同步 SOP（接入飞书需求表 / PRD / 任务表、关联与回填 PRD、按已确认 PRD 拆开发任务与分工草案、生成协作者 handoff prompt、手动同步个人进度）。

本项目不引入 team-skills 仓库的 skillhub 实现（skill-publish、skill-get、skill-list 等 CLI 工具与发布流程均不在本项目范围内）；后续如需发布或安装能力，再单独评审引入方式。

## 项目定位与边界

- **独立项目**：docs4lark 与 team-skills 相互独立，各自维护自己的仓库与 Skill 集合。
- **当前内容**：仅含 `skills/lark-dev-sync`，定位是 SOP 编排层——只编排"定位 → 预览 → 确认 → 最小写 → 回读"流程，不重写任何 OAuth、API 调用等原子能力。
- **外部依赖**：飞书原子能力一律复用官方 lark-cli（larksuite/cli，MIT）与官方 lark-* Skills（lark-shared / lark-wiki / lark-doc / lark-base）。官方 lark-cli 是本项目的外部依赖，不纳入本仓库；认证、token 管理由官方 CLI 完成。
- **不做的事**：本期不实现需求表 → GitHub milestone 同步、子任务表规范、HR 索引、主动/自动触发；PR 操作复用既有 ttx-* 流程（若可用）。

## 目录结构

```text
docs4lark/
├── README.md                          # 本文件
├── AGENTS.md                          # 项目级协作规则
├── .gitignore                         # 忽略凭证、本地配置、临时文件
├── docs/
│   ├── adr/                           # 架构决策记录（MADR 4，README 为索引）
│   └── 飞书开发同步Skill开发方案.md     # 首个 Skill 的 PRD / 开发方案（历史方案文档）
├── openwiki/                          # 仓库内 OpenWiki 导航记忆（由 OpenWiki 生成）
└── skills/
    └── lark-dev-sync/
        ├── SKILL.md                   # Skill 正文（frontmatter + SOP 流程）
        └── manifest.yaml              # Skill 元数据（name / version / description 等）
```

## 项目记忆与治理

- [docs/adr/](docs/adr/README.md)：架构决策记录（MADR 4）。影响架构、对外契约、数据/权限边界或长期约定的决定写在这里；`0000` 为格式采用记录，后续从 `0001` 起编号。
- [openwiki/index.md](openwiki/index.md)：仓库内导航记忆，按项目概览、Skill 与流程组织，由 OpenWiki 生命周期维护。
- 本仓库是个人仓库，上述记忆随仓库提交，不依赖仓库外的私有知识库。

## Skill 一览

| Skill | 状态 | 说明 |
|---|---|---|
| lark-dev-sync | 已有初版 | 个人开发/协作同步 SOP，详见 `skills/lark-dev-sync/SKILL.md` |

## 使用方式

OpenCode 会在项目级 `.opencode/skills/<name>/` 或用户级 `~/.config/opencode/skills/<name>/` 目录中发现并加载 Skill。将 `skills/lark-dev-sync/` 复制或链接到上述目录之一即可启用；首次使用前按 SKILL.md 的"首次接入检查"确认官方 lark-cli 与官方 Skills 已安装并认证。

## 后续 Skill 约定

新增 Skill 时：在 `skills/<skill-name>/` 下同时提供 `SKILL.md`（含 frontmatter 的 name / description）与 `manifest.yaml`，两者 name 与 description 必须完全一致；description 用一句话说清 Skill 的定位与边界。