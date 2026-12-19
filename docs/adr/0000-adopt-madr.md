---
status: accepted
date: 2026-12-20
deciders: [Newoahil]
consulted: []
informed: []
---

# Adopt MADR 4 for architecture decisions

## Context and Problem Statement

docs4lark 的方案与约定此前只散落在 README、AGENTS.md 和一份历史方案文档中，没有稳定的决策编号与索引。仓库停更后需要一个最小、可 diff、零服务的记忆结构，让下一次改动能直接读到「为什么这样定」，而不是重新翻聊天记录。

## Decision Drivers

* 决策跟着仓库走，clone 即得。
* 只用 Markdown，不引入服务或运行时依赖。
* 编号稳定；接受后不改正文，用新 ADR 取代旧 ADR。
* 本仓库是个人仓库，项目记忆（ADR / OpenWiki）随 PR 提交，不依赖仓库外的私有知识库。

## Considered Options

* MADR 4
* Nygard 模板
* 继续把决策散写在 README / AGENTS.md / 方案文档里

## Decision Outcome

Chosen option: "MADR 4", because 它用 Markdown + frontmatter 表达状态、日期、决策者与取舍，文件即记录；编号与索引由本目录的 README 维护，不引入脚本也能工作。

### Consequences

* Good, because 人和 agent 都能读写，diff 清楚，不需要额外服务。
* Good, because `0000` 固定记录格式本身，后续决策从 `0001` 起。
* Bad, because 索引需要手工同步；条目变多后可能出现漏登记，需要在 PR 中核对。

## Confirmation

`docs/adr/README.md` 的索引覆盖 `docs/adr/` 下全部 `NNNN-*.md`；frontmatter 的 `status` / `date` 合法；`git diff --check` 通过。
