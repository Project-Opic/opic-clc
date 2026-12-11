---
title: 参考手册
linkTitle: 参考手册
weight: 6
description: >-
  API、配置、命令与错误码速查。
---

## API 概览

业务接口统一前缀 `/api/clc/*`，使用统一信封；规则违反 `SYS1009`，权限拒绝 `SYS9103`。

| 分组 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| 集群台账 | `/api/clc/clusters` | JWT + 权限码 | 创建/维护/恢复/详情 |
| 节点 | `/api/clc/nodes` | JWT + 权限码 | 添加/移除/重绑定 |
| 交付 | `/api/clc/deliveries` | JWT + 权限码 | 安装/升级/备份/恢复/启停/销毁 |
| 引用 | `/api/clc/references` | JWT + 权限码 | 双写与待同步 |
| 参数 | `/api/clc/params` | JWT + 权限码 | 派生与覆写保护 |
| 快照 | `/api/clc/snapshots` | JWT + 权限码 | 创建/回滚/放弃引用 |
| 探活 | `/api/clc/probes` | JWT + 权限码 | 双源探活与恢复 |
| 观测 | `/api/clc/stats` | JWT + 权限码 | 运行统计与平台参数 |
| 审批 | `/api/clc/approvals` | JWT + 权限码 | 销毁单级审批 |
| 健康 | `/health/live|ready` | 公开 | 探针 |

## 配置项

| 键 | 默认值 | 说明 |
|---|---|---|
| `CENTER_CODE` | `clc` | 中心标识 |
| `PG_HOST / PG_PORT` | `127.0.0.1 / 5433` | PostgreSQL |
| `DB_NAME / DB_SCHEMA` | `opicdb / clc` | 数据库与 schema |
| `IGNITION_BASE_URL` | `—` | IGN 交付门面地址 |
| `IGNITION_TOKEN` | `—` | 门面 Bearer 令牌 |
| `AUTH_MODE` | `local` | local / oidc |
| `JWT_SECRET` | `（生成）` | 必须覆盖默认值 |
| `EVENTBUS_DRIVER` | `local` | local / nats |
| `WORKFLOW_DRIVER` | `local` | local / temporal |

## 常用命令

| 命令 | 说明 |
|---|---|
| `make dev` | 本地后端 |
| `make dev-frontend` | 本地前端 |
| `make build` | 编译后端 |
| `make test` | 单元测试 |
| `make migrate-up/status/down` | 迁移 |
| `make compose-up/down` | 本地栈 |
| `go run ./cmd/smoke` | 冒烟（如提供） |

## 错误码

| 码 | 含义 | 处置 |
|---|---|---|
| `SUC0000` | 成功 | — |
| `SYS1009` | 规则违反（ErrRule） | 按中文原因修正；不要绕过 |
| `SYS9103` | 权限拒绝 | 核对角色与权限码 |
| `HTTP 409` | 状态冲突/唯一约束 | 刷新后重试；不要并发强改 |
| `HTTP 404` | 引用未命中 | 检查对象是否已删除/未同步 |
| `HTTP 500` | 未预期错误 | 查日志；接口不回显数据库原始错误 |

## 目录结构

```text
cmd/techbase/          后端组合根
cmd/smoke/             冒烟入口
internal/api/          `/api/clc/*` 控制器
internal/service/      clc_*.go 业务与规则
migrations/            9 个业务迁移
models/                七模型本体
frontend/              React 控制台 + AI 工作区
docs/                  LABK8S 手册与深度文档
site/                  OINK 文档站
```
