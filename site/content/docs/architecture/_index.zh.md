---
title: 架构
linkTitle: 架构
weight: 3
description: 两个运行单元、请求链路、数据模型与规则引擎。
---

## 运行单元

| 单元 | 职责 |
|---|---|
| `cluster-center-mcc` | Gin 后端：`/api/clc/*`（47 端点）、`/health`、`/metrics`；启动执行迁移、M5 种子与 M6 审批流 |
| `frontend` | React SPA：八大业务屏、工作台三页、右侧常驻 AI 工作区 |

## 请求链路

```text
浏览器 ── Traefik(clc.<domain>) ──┬─ /api /health /metrics ── cluster-center-mcc
                                  └─ 其余 ────────────────── frontend

集群动作 ── CLC service ── O-IGN 交付门面（IGNITION_BASE_URL + Bearer）
                          └─ POST /api/v1/ign/delivery/*
```

## 数据模型

- 七聚合主表 + 平台参数表；schema `clc`。
- 平台表：`sys_*` / `flow_*` / `audit_logs` / `sys_notice` / `temporalflow_*` / `ai_*`。
- 迁移：9 个 goose 文件，启动自动 Up。
- 种子：五角色 / 32 权限 / 菜单 / 账号；M6 审批流；全部幂等。

## 规则引擎

CLC 的写操作不是"直接改状态"，而是"提交一个带证据的变更"：

```text
请求 → 参数校验 → 读取当前聚合 → 规则检查（INV/R）
     → 写业务表 + 规则证据 → 发领域事件（可选）
     → 失败：SYS1009 + 中文原因，不落半成品
```

- **INV**：不变量，任何时刻都必须成立（如节点只能属于一个集群）。
- **R**：业务规则，带编号（如 R-02 资产占用拦截、R-10 销毁必须审批）。
- 违反规则统一 `SYS1009`，前端可直接展示原因。

## 交付编排

```text
CLC 交付任务（install/upgrade/backup/restore/start/stop/destroy）
        │
        ▼
O-IGN 交付门面（动作码 + 参数）
        │
        ▼
执行机白名单执行 → 回执/日志 → CLC 写回状态
```

CLC 不持有命令面；动作码到 argv 的映射属于 IGN 私有域。CLC 只关心：
任务是否受理、执行到哪一步、失败原因、成功落点。

## 代码结构

| 路径 | 内容 |
|---|---|
| `cmd/techbase/` | 后端组合根 |
| `internal/api/` | 路由与控制器（`/api/clc/*`） |
| `internal/service/clc_*.go` | 集群、节点、交付、引用、快照、探活、规则 |
| `internal/service/assistant_sqlguard.go` | AI 只读 SQL 守卫 |
| `migrations/` | 9 个业务迁移 |
| `models/` | 七模型本体 YAML |
| `frontend/` | React 控制台与 AI 工作区 |
| `docs/` | 深度文档与 LABK8S 手册 |
