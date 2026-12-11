---
title: 部署指南
linkTitle: 部署指南
weight: 4
description: >-
  构建、部署、迁移与回滚的完整路径。
---

## 构建矩阵

| 产物 | 命令 | 说明 |
|---|---|---|
| 后端二进制 | `make build` | `bin/techbase` |
| 前端产物 | `make frontend-build` | `frontend/dist` |
| 后端镜像 | `make docker-build` | compose 服务 `clc` |
| 前端镜像 | `make frontend-image` | nginx |
| Harbor 镜像 | `make harbor-build/push` | 受控仓库 |
| 生产部署 | `make deploy-prod` | 服务器侧构建 + compose |

## 部署步骤

### 1. 生产 compose

```text
opic-net
  clc         Gin :9680（schema clc）
  frontend    nginx
入口 Traefik  clc.<domain>
```
### 2. 迁移与种子

启动时自动执行 9 个 goose 迁移；M5 种子（五角色/32 权限/菜单/账号）与 M6 审批流幂等导入。
生产首次启动后核对角色与菜单，再创建业务账号。
### 3. 对接 IGN

```bash
IGNITION_BASE_URL=https://ign.<domain>
IGNITION_TOKEN=<facade-token>
```

令牌只授予交付门面所需权限；不要使用管理员令牌。
### 4. 回滚

```bash
make migrate-down     # 仅最近一笔
# 或回退镜像 tag 后 compose up -d
```

## 升级与回滚

- 应用回滚：恢复上一版镜像 tag。
- 迁移回滚：逐笔 `migrate-down`；跨版本先备份。
- 审批流：回滚前确认在途实例；必要时先取消/终止，再回退。
- 交付任务：回滚不自动撤销已下发的 IGN 任务；需在 IGN 侧取消。

## 注意事项

- CLC 与 IGN 的令牌权限要最小化，按门面接口授权。
- 生产库 schema 固定 `clc`，不要与其他中心共用 schema。
- 所有迁移文件随镜像/发布包走，漏传会卡版本。
