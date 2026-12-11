# AGENTS.md — OPIC CLC 工作记忆索引（Agent 开工先读本文件）

> 本文件是工作记忆的**索引层**（第二层）。原始记录见 `docs/sessions/`（编年体，只增不改）。
> 维护规则见站点 [工作记忆规范](https://project-opic.github.io/opic-clc/contribute/session-log/)。

## 项目一句话

OPIC CLC（O-CLC）是集群域的可运行能力中心：以规则证据（INV/R）保证每次状态变更可追溯，集群生命周期动作经点火中心（O-IGN）交付门面单步下发。

## 必读顺序（新会话开工前）

1. 本文件（索引）
2. 相关 ADR：`site/content/design/adr-00*/`
3. 相关 SPEC/DESIGN：`docs/specs/`
4. 手册：`site/content/docs/`（架构、快速开始、部署、运维、参考）

## 当前状态（2026-12-11 更新）

- ✅ 文档站上线（OINK 主题，GitHub Pages）：https://project-opic.github.io/opic-clc/
- ✅ 浏览器回归 17/17 通过（含卡片点击与全站链接巡检）：`docs/test-reports/2026-12-11-site/report.md`
- ✅ SDD 流程生效：SPEC 模板、active 队列、Session Log、AGENTS.md 索引
- ✅ 47 个 `/api/clc/*` 端点、五角色/32 权限种子、交付编排与销毁审批可用

## 关键取舍速查

| 主题 | 结论 | 出处 |
|---|---|---|
| 状态变更 | 每次变更带规则证据（INV/R），违反统一 `SYS1009` | ADR-001 |
| 引用与参数 | 中心引用双写；参数派生带覆写保护 | ADR-002 |
| 销毁 | 强制单级审批，无豁免 | ADR-003 |

## 已否决方案（勿重复提议）

- 把集群状态放在本地缓存而不落库（无法审计、无法恢复）
- 引用只写一侧，靠定时对账（不一致窗口不可接受）
- 销毁走普通删除接口（不可逆操作必须审批）
- 自研工作流引擎（Temporal 已覆盖，重复造轮子）
- AI SQL 工具允许写操作或不受限查询（数据泄露风险）

## 下一步方向（按优先级）

1. LABK8S 交付手册场景全覆盖与回归
2. 集群健康探活的双源口径与阈值调优
3. AI 工作区只读 SQL 工具的更多本体查询模板

## 会话索引

| 日期 | 主题 | 记录 |
|---|---|---|
| 2026-12-11 | 文档站上线 + SDD 流程建立 | `docs/sessions/2026-12-11-docs-bootstrap.md` |
| 2026-12-11 | 栏目卡片链接 404 排查与修复（OINK v1.7.0 尾斜杠根路径） | `docs/sessions/2026-12-11-card-links-fix.md` |
