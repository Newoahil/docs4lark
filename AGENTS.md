# AGENTS.md

docs4lark 项目的协作规则。本文件只在该项目范围内生效，补充全局规则。

## 项目范围

- docs4lark 是独立的多 Skill 项目，与 team-skills 相互独立；不使用 team-skills 的 skillhub 实现（publish/get/list 等）。
- 当前仅包含 `skills/lark-dev-sync`；新增 Skill 需在 `skills/<skill-name>/` 下同时提供 `SKILL.md` 与 `manifest.yaml`。
- SKILL.md 的 frontmatter 与 manifest.yaml 的 `name` / `description` 必须完全一致；name 即目录名。

## 外部依赖约定

- 飞书原子能力（OAuth、token、API 调用）一律复用官方 lark-cli（larksuite/cli）与官方 lark-* Skills（lark-shared / lark-wiki / lark-doc / lark-base）；本项目不重写这些能力。
- 官方 lark-cli 是外部依赖，不纳入本仓库；官方 Skills 需放入 OpenCode 实际识别的 Skill 目录并验证可被发现加载。

## Skill 行为约束（继承自 lark-dev-sync）

- 所有飞书写操作遵循：唯一定位 → 预览 → 确认 → 写前重读 → 最小写 → 回读，六步缺一不可。
- 不静默覆盖已有值；需求整体状态仅人工确认后更新；业务状态不虚构，无证据不写入。
- 不自动 commit / push / merge / 创建 PR；不自动通知；仅手动触发同步。
- handoff prompt 不含密钥、token、open_id。

## 验证要求

- 修改 SKILL.md 或 manifest.yaml 后，核对两者 name / description 一致。
- 验证阶段不访问真实飞书租户、不使用真实凭证；写回验证使用测试副本并须用户授权。

## 决策与项目记忆

- 影响架构、对外契约、数据/权限边界或长期约定的决定，写进 `docs/adr/`（MADR 4，`NNNN-short-title.md`，`0000` 留给「采用 MADR」）。
- agent 只起草 `proposed`；人确认后改 `accepted`；接受后不改正文，用新 ADR supersede。
- `openwiki/` 是仓库内导航记忆，由 OpenWiki 生命周期生成与维护；不手改其受管索引、控制文件与 setup 区块。
- 本仓库是个人仓库，ADR / OpenWiki 随 PR 提交，不依赖仓库外的私有知识库。

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Do not enumerate, preload, or search wikis at task start. Use retrieval when the user asks for it, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. Stop once the question is grounded.
- When those conditions apply and OpenWiki retrieval tools are available, use `openwiki_search` for just-in-time context and `openwiki_read` for the relevant complete sections. If search returns `workspace_required`, ask which listed workspace to use and retry with its ID.
- Use `openwiki_list_workspaces` or `openwiki_list_wikis` when workspace membership itself needs to be discovered.
- If the retrieval tools are unavailable, read `openwiki/quickstart.md` and follow its links to the relevant pages.
- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

Use the repository's documented maintenance process to refresh generated pages after source changes. Check its configuration and completed runs before relying on automatic updates. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->
