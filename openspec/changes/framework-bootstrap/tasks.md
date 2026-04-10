## 1. 仓库与工程骨架

- [ ] 1.1 确定仓库目录结构，建立 `apps/`、`packages/`、`infra/`、`doc/` 等基础目录
- [ ] 1.2 初始化移动端 Expo 工程壳子，接入 Expo Router、Zustand、TanStack Query 和 NativeWind
- [ ] 1.3 初始化后端 NestJS 工程壳子，建立 `auth`、`users`、`avatars`、`clothes`、`looks`、`jobs`、`storage`、`ai` 模块目录

## 2. 基础依赖与契约

- [ ] 2.1 接入 Prisma、PostgreSQL、Redis 和 BullMQ 的基础配置
- [ ] 2.2 建立共享契约目录，定义登录、任务查询、上传和 Look 渲染的最小接口类型
- [ ] 2.3 配置环境变量模板和本地启动说明

## 3. 可运行基线

- [ ] 3.1 让移动端与后端可以分别启动
- [ ] 3.2 让数据库连接与队列连接可以完成最小自检
- [ ] 3.3 验证框架搭建阶段的本地开发入口
