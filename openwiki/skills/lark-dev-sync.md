---
type: skill
title: lark-dev-sync Skill：SOP、约束与依赖
description: docs4lark 当前唯一的 Skill，负责飞书需求表/PRD/任务表的同步 SOP 编排；本页说明流程、写入六步、状态与安全约束、外部依赖和安装前置。
tags: [docs4lark, lark, feishu, skill, sop]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T18:55:18.306Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-226bffd40bf6a72dd0ec3326
    resource: repo://skills/lark-dev-sync/manifest.yaml
  - id: openwiki-source-543476ebf6ebbaef464cc3cb
    resource: repo://skills/lark-dev-sync/SKILL.md
generated: { by: "claude-code", at: "2026-12-19T18:55:18.306Z" }
---

# lark-dev-sync Skill

lark-dev-sync 是 docs4lark 的首个 Skill，定位是一套面向个人开发者的飞书协作同步 SOP。它以飞书需求表（多维表格）与 PRD 文档为协作现场，复用官方 lark-cli 与官方 lark-* Skills 完成飞书读写，配合 team-sync-prd、ttx-* 与 GitHub CLI 完成开发链路。Skill 只做流程编排，**不重写 OAuth、token 管理与 API 调用**。

- 正文：[SKILL.md](../../skills/lark-dev-sync/SKILL.md)
- 元数据：[manifest.yaml](../../skills/lark-dev-sync/manifest.yaml)
- 历史背景：[飞书开发同步Skill开发方案.md](../../docs/飞书开发同步Skill开发方案.md)（PRD / 开发方案，只作背景，不作为现行规则）

## 何时使用

- 接入并解析飞书需求表 / PRD / 任务表链接。
- 把 PRD 关联到需求（REQ），或把 PRD 链接回填到需求表。
- 按已确认的 PRD 拆开发任务，或在确有多个协作者时给出分工草案。
- 生成协作者 handoff prompt。
- 用户明确要求时，手动同步个人开发进度。

不处理纯文档编辑、OAuth 接入、API 调试（交给官方 lark-* Skills）、PR 创建与发布（交给 ttx-*）、PRD 撰写（交给 team-sync-prd）以及任何定时或主动触发的同步。

## 外部依赖

必需前置能力（流程 0 逐项检查，缺失即停止，不假设已安装、不自动安装）：

| 依赖 | 作用 |
|---|---|
| 官方 lark-cli（larksuite/cli） | 认证、token 管理与飞书 API 执行 |
| lark-shared | 身份、认证、错误语义与输出契约 |
| lark-wiki | 解析 wiki 节点，得到 `obj_type` / `obj_token` |
| lark-base | 多维表格 schema 读取与字段更新 |
| lark-doc | 文档块读取、checkbox 子任务识别与局部更新 |

可选能力：lark-drive（权限与可见性查询）、contact 人员查询（仅流程 D）、team-sync-prd、ttx-feat2dev / ttx-dev2main / ttx-pr4commits、GitHub CLI（只读查询）。

## 流程

| 流程 | 触发 | 结果 |
|---|---|---|
| 0 环境与身份预检 | 所有流程之前 | 确认 CLI、Skills、身份 token 状态与所需身份；不满足即停止 |
| A 接入与资源解析 | 给出需求表 / PRD / 任务表链接 | 按解析出的 `obj_type` 路由并输出资源摘要，全程只读 |
| B PRD 关联 / 创建 / 回填 | 「关联 PRD」「回填链接」 | 唯一定位 REQ、预览新旧值、确认后最小写并回读 |
| C 从已确认 PRD 拆任务 | PRD 已被用户明确确认 | 任务草稿 → 确认目标表 → 逐条写入并回读 |
| D 分工草案 | 「N 个人怎么分工」 | 先过判断门；只给草案，确认后才写负责人 |
| E 生成 handoff prompt | 「给 XX 生成交接 Prompt」 | 纯文本上下文，预览确认后交付 |
| F 手动进度同步 | 用户明确要求同步进度 | 收集事实 → 变更草案 → 预览确认 → 最小写 → 回读 |

关键约束：

- **按类型路由**：先用 lark-wiki 解析 `obj_type`，`bitable` 走 lark-base、`docx` 走 lark-doc；不支持的类型明确停止，不按链接外观猜测。
- **分页完整才算定位**：必须按游标读到结束；分页失败或被截断时禁止唯一匹配、查重和写入。
- **按 schema 编码**：`auto_number` / number 用数值，text(url) 不按 link 写入，link / user / group_chat 用对象数组，select 用已存在的选项名。
- **可见性闸门**：回填团队共享表前先读文档协作成员与公开链接范围；仅本人可见的链接禁止回填。
- **分工判断门**：只有 1 位跟进人或 1 个可独立分配任务时输出「当前不需要分工」，不生成占位成员、不查 contact；真实负责人写入前须经 contact 确认，`open_id` 不进入 handoff prompt。

## 写入六步与状态约束

所有飞书写操作遵循：**唯一定位 → 预览 → 确认 → 写前重读 → 最小写 → 回读**，六步缺一不可。写前预览必须展示目标资源、定位依据、字段 / 块、旧值、新值、影响范围，确认要绑定具体变更；写后必须回读目标值与周围内容，不能只看命令退出码。已有 PRD 不静默覆盖，并发修改需重新确认。

状态规则是硬约束：

| 事件 | 不等于 |
|---|---|
| PR 创建 | 完成 |
| merge 到 dev | 测试完成 |
| merge 到 main | 上线 |

需求整体状态只能人工确认后更新。用户口述（`user_claim`）与仓库事实（`repo_fact`）冲突时并列展示，由用户确认写入语义，不自动选优先级。

安全边界：不自动 commit / push / merge / 创建 PR；不自动通知；仅手动触发同步；handoff prompt 不含密钥、token、open_id；不改需求表结构、字段类型或 ttx-* / team-sync-prd 的产出格式。

## 安装与验证

- 将 `skills/lark-dev-sync/` 复制或链接到 OpenCode 实际识别的 Skill 目录（项目级 `.opencode/skills/<name>/` 或用户级 `~/.config/opencode/skills/<name>/`）。
- 官方 lark-cli 的安装不会自动安装官方 Skills；需按官方说明部署 lark-shared / lark-wiki / lark-doc / lark-base（可选 lark-drive）并验证可被发现加载。
- 修改 SKILL.md 或 manifest.yaml 后，核对两者 `name` / `description` 完全一致；`name` 即目录名 `lark-dev-sync`。
- 验证阶段不访问真实飞书租户、不使用真实凭证；写回验证使用测试副本并须用户授权。
