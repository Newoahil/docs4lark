# 架构决策记录（ADR）

> 采用 [MADR 4](https://adr.github.io/madr/)；文件名 `NNNN-short-title.md`；`0000` 留给「采用 MADR」。
> 状态：`proposed` 起稿，人确认后改 `accepted`；接受后不改正文，用新 ADR supersede。
> 本目录只记录决策；历史方案正文见 [飞书开发同步Skill开发方案](../飞书开发同步Skill开发方案.md)。

## 本仓库怎么用

- 本仓库是个人仓库，项目记忆随仓库提交：决策放本目录，导航记忆放 [openwiki/](../../openwiki/index.md)。
- 新建：复制 [template.md](template.md) 为 `NNNN-short-title.md`，填写 frontmatter 与正文，并把标题行加入下面的索引；`0000` 已占用，后续从 `0001` 起。
- 接受：人确认后把 `status` 改为 `accepted`，并同步索引中的状态。
- 改变已接受的决策：新增一条 ADR，旧 ADR 标 `superseded` 并回链，不直接改旧正文。
- 校验：`git diff --check`；索引覆盖目录内全部 `NNNN-*.md`；frontmatter 的 `status` 属于五种状态，`date` 为 `YYYY-MM-DD`。

## 索引

<!-- adr-index:start -->
| ADR | 标题 | 状态 | 日期 |
|---|---|---|---|
| [0000](0000-adopt-madr.md) | Adopt MADR 4 for architecture decisions | accepted | 2026-12-20 |
<!-- adr-index:end -->

## 约定

- 什么算决策：影响架构、对外契约、数据/权限边界、长期约定或不可逆取舍。执行细节不写。
- agent 只起草 `proposed`；人确认后才改 `accepted`。
- 接受后原文不动；改变决定时新增 ADR，旧 ADR 标 `superseded` 并回链。
