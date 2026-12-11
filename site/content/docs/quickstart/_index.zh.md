---
title: 快速开始
linkTitle: 快速开始
weight: 2
description: >-
  环境准备、本地启动、种子与冒烟路径。
---

## 前置条件

| 工具 / 资源 | 版本 | 用途 |
|---|---|---|
| Go | ≥ 1.27 | 后端 |
| Node.js | ≥ 20 | 前端 |
| PostgreSQL | 16+ | schema `clc` |
| Docker + Compose | 最近版 | 本地依赖栈 |
| Temporal | 可选 | 审批流与 SLA |

## 首次启动

### 1. 克隆与依赖

```bash
git clone https://github.com/Project-Opic/opic-clc.git
cd opic-clc
go mod download
(cd frontend && npm install)
cp configs/config.yml configs/config.local.yml
```
### 2. 本地启动

```bash
make dev            # 后端 :9680，自动迁移 + M5/M6 种子
cd frontend && npm run dev   # :5173，代理 /api → :9680
```
### 3. 登录与种子账号

默认本地账号由种子创建（以 `docs/ONBOARDING.md` 为准）；首次登录后改密。
五角色 / 32 权限 / 菜单在启动时幂等导入。
### 4. 冒烟路径

```bash
go run ./cmd/smoke   # 如仓库提供 smoke 入口
```

或按 UI 走一遍：创建集群台账 → 添加节点 → 发起安装 → 查看任务 → 快照 → 销毁审批。

## 验证

- `curl -fsS http://localhost:9680/health/live`
- `curl -fsS http://localhost:9680/health/ready`
- `curl -fsS http://localhost:9680/metrics | head`
- `打开 `http://localhost:5173` 登录并进入集群台账`

## 注意

- 交付动作依赖 `IGNITION_BASE_URL` 与 `IGNITION_TOKEN`；未配置时只能做本地台账操作。
- Temporal 未启用时审批流走本地降级路径（以配置为准）。
- 不要把生产 schema 指向本地库；使用独立 `.env`。
