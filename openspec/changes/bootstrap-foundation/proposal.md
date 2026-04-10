## Why

当前仓库只有产品、前端、后端三个模块拆分文档，还没有形成 OpenSpec 可执行约束，因此后续实现很容易出现产品流程、前端页面状态、后端接口与异步任务各自推进、彼此脱节的问题。现在先把模块文档收敛成统一的 OpenSpec change，可以在编码前把范围、阶段和能力边界一次定清，并强制第一阶段先完成框架搭建。

## What Changes

- 新增一套基于模块边界的 MVP 能力拆分，统一产品模块、前端模块和后端模块的命名与交付顺序。
- 明确首个交付阶段为平台与框架搭建，先建立移动端、服务端、数据库、环境配置与共享契约基线。
- 为账号、人物、衣柜、穿搭、Look、任务追踪等能力建立 OpenSpec 规格文档。
- 补充技术设计文档，说明前后端职责边界、异步任务模型、默认白衣白裤兜底逻辑和存储 / AI 集成边界。
- 输出按阶段推进的任务清单，供后续 `/opsx:apply` 或实际实现直接执行。

## Capabilities

### New Capabilities
- `platform-foundation`: 定义仓库结构、移动端与服务端脚手架、数据库基线、环境变量和基础契约。
- `identity-and-user`: 定义登录、JWT 会话、当前用户信息和前端登录态分流。
- `avatar-generation`: 定义人物上传、生成、当前人物查询、重新生成与任务轮询。
- `closet-management`: 定义衣服上传、自动分类、编辑、删除、分类浏览与前端刷新行为。
- `look-rendering`: 定义四类单品搭配、默认白衣白裤兜底、预览图与高清图渲染。
- `look-library`: 定义 Look 保存、列表、详情、删除和导出能力。
- `job-tracking`: 定义异步任务创建、状态轮询、错误展示和重试约束。

### Modified Capabilities
- None.

## Impact

- 影响 OpenSpec 项目级约束文件：`openspec/config.yaml`
- 影响首个 change 目录：`openspec/changes/bootstrap-foundation/`
- 约束后续仓库结构至少覆盖移动端、服务端、数据库和共享契约层
- 约束后续 API 契约、前端状态流转、后端模块拆分、BullMQ 队列与对象存储接入方式
- 影响依赖选型：Expo、NestJS、Prisma、PostgreSQL、Redis、BullMQ、对象存储与 AI 图像服务
