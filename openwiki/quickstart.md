---
type: quickstart
title: docs4lark 速查与任务入口
description: 按任务路由到项目概览、lark-dev-sync Skill 说明、ADR 索引与历史方案；并说明本仓的边界与维护方式。
tags: [docs4lark, quickstart, navigation]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T18:55:18.306Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-4b7eb75542f32fc2ad9c3b1a
    resource: repo://docs/%E9%A3%9E%E4%B9%A6%E5%BC%80%E5%8F%91%E5%90%8C%E6%AD%A5Skill%E5%BC%80%E5%8F%91%E6%96%B9%E6%A1%88.md
  - id: openwiki-source-ad966d6b0a022a609a8c370f
    resource: repo://docs/adr/README.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "claude-code", at: "2026-12-19T18:55:18.306Z" }
---

# docs4lark 速查

docs4lark 是一个独立的多 Skill 项目，目标是把飞书文档与多维表格的开发协作流程沉淀为 Skill。当前只包含 [lark-dev-sync](skills/lark-dev-sync.md) 一个 Skill，仓库内容以文档与 Skill 为主。

## 按任务找入口

| 你想做什么 | 去哪里 |
|---|---|
| 了解项目定位、边界、目录结构与项目记忆 | [项目概览](overview.md) |
| 使用或修改 lark-dev-sync | [Skill 说明](skills/lark-dev-sync.md) · [SKILL.md](../skills/lark-dev-sync/SKILL.md) · [manifest.yaml](../skills/lark-dev-sync/manifest.yaml) |
| 查某个决定为什么这样定 | [ADR 索引](../docs/adr/README.md) |
| 看首个 Skill 的历史 PRD / 开发方案 | [飞书开发同步Skill开发方案.md](../docs/飞书开发同步Skill开发方案.md)（只作背景） |
| 新增一个 Skill | [README · 后续 Skill 约定](../README.md#后续-skill-约定) · [AGENTS.md](../AGENTS.md) |
| 确认协作与写入约束 | [AGENTS.md](../AGENTS.md) · [SKILL.md 的安全约束](../skills/lark-dev-sync/SKILL.md) |

## 边界提示

- 本仓库不实现飞书 OAuth、token 或 API 原子能力，统一复用官方 lark-cli 与官方 lark-* Skills。
- 不实现需求表到 GitHub milestone 同步、子任务表规范、HR 索引或主动触发的同步。
- 验证不访问真实飞书租户、不使用真实凭证；写回验证使用测试副本并须用户授权。

## 维护方式

- ADR 采用 MADR 4：复制 [template.md](../docs/adr/template.md) 新建 `NNNN-short-title.md`，并更新 [索引](../docs/adr/README.md)；`0000` 为格式采用记录。
- 本页与其余 OpenWiki 页面由 OpenWiki 生命周期生成与维护；不手改受管索引与控制文件。仓库内记忆随 PR 提交。
