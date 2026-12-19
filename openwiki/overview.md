---
type: overview
title: 项目概览：定位、边界与仓库结构
description: docs4lark 是多 Skill 项目，当前只含 lark-dev-sync；本页说明它的边界、外部依赖、目录结构与仓库内记忆入口。
tags: [docs4lark, lark, skills, overview]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T18:55:18.306Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-93aaf25b257018e8134524aa
    resource: repo://docs/adr/0000-adopt-madr.md
  - id: openwiki-source-ad966d6b0a022a609a8c370f
    resource: repo://docs/adr/README.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "claude-code", at: "2026-12-19T18:55:18.306Z" }
---

# 项目概览

docs4lark 是一个独立的多 Skill 项目，目标是沉淀一套围绕飞书文档与多维表格的开发协作 Skill。当前只包含首个 Skill [lark-dev-sync](../skills/lark-dev-sync/SKILL.md)。

## 定位与边界

- **独立项目**：docs4lark 与 team-skills 相互独立，不使用 team-skills 的 skillhub 实现（skill-publish / skill-get / skill-list 等发布与安装流程）。
- **SOP 编排层**：Skill 只编排「定位 → 预览 → 确认 → 最小写 → 回读」流程，不重写 OAuth、token 管理或 API 调用等原子能力。
- **外部依赖**：飞书原子能力一律复用官方 lark-cli（larksuite/cli）与官方 lark-* Skills（lark-shared / lark-wiki / lark-doc / lark-base）。官方 CLI 与 Skills 不纳入本仓库，需按官方说明安装并验证可被 OpenCode 加载。
- **本期不做**：需求表到 GitHub milestone 同步、子任务表规范、HR 索引、主动或定时触发；PR 流程复用既有 ttx-* 产出。

## 仓库结构

| 路径 | 作用 |
|---|---|
| `README.md` | 项目定位、目录结构、使用方式与新增 Skill 约定 |
| `AGENTS.md` | 项目级协作规则：Skill 约束、外部依赖、验证要求、决策与记忆约定 |
| `skills/<name>/` | 每个 Skill 同时提供 `SKILL.md` 与 `manifest.yaml`，两者 name / description 必须一致 |
| `docs/adr/` | 架构决策记录（MADR 4），[README](../docs/adr/README.md) 为索引 |
| `docs/飞书开发同步Skill开发方案.md` | 首个 Skill 的历史 PRD / 开发方案，只作背景，不作为现行规则 |
| `openwiki/` | 仓库内导航记忆，由 OpenWiki 生命周期维护 |

新增 Skill 时，在 `skills/<skill-name>/` 下同时提供 `SKILL.md`（frontmatter 的 name / description）与 `manifest.yaml`，name 即目录名。

## Skill 一览

| Skill | 状态 | 说明 |
|---|---|---|
| [lark-dev-sync](skills/lark-dev-sync.md) | 已有初版 | 个人开发/协作同步 SOP；详见 `skills/lark-dev-sync/SKILL.md` |

## 项目记忆

- 决策记录在 [docs/adr/](../docs/adr/README.md)，采用 MADR 4；`0000` 是格式采用记录，后续决策从 `0001` 起编号。
- 导航记忆在 OpenWiki（入口见 [index.md](index.md)），由 OpenWiki 生命周期生成与维护；不要手改受管索引与控制文件。
- 本仓库是个人仓库，ADR / OpenWiki 随仓库提交，不依赖仓库外的私有知识库。

## 使用方式

OpenCode 会在项目级 `.opencode/skills/<name>/` 或用户级 `~/.config/opencode/skills/<name>/` 目录中发现并加载 Skill。将 `skills/lark-dev-sync/` 复制或链接到上述目录之一即可启用；首次使用前按 SKILL.md 的「首次接入检查」确认官方 lark-cli 与官方 Skills 已安装并认证。
