# OpenSpec 进展文档

## 2026-04-03

### 阶段 1：现状扫描
- 已确认模块来源文档：
  - `openspec/backend-modules.md`
  - `openspec/frontend-modules.md`
  - `openspec/product-modules.md`
- 已确认当前 OpenSpec CLI 可用，默认 schema 为 `spec-driven`。
- 已确认仓库当前尚无业务 spec 与 change，适合直接生成首个流程化 change。

### 阶段 2：流程设计结论
- 采用“两层约束”：
  - 项目级约束放在 `openspec/config.yaml`
  - 变更层按“框架搭建一个 change，其余功能模块一个 change”拆分
- 正式流程顺序固定为：
  1. 框架搭建
  2. 账号与用户
  3. AI 人物
  4. 衣柜
  5. 穿搭与 Look
  6. Jobs / Storage / AI 加固
- `产品模块 -> 前端模块 -> 后端模块` 作为能力映射主线，避免前后端各写各的。

### 当前待完成
- 无

### 阶段 3：结构纠偏
- 已确认用户要求为中文文档。
- 已确认 change 组织方式应为：
  - 框架搭建单独一个 change
  - 每个功能模块单独一个 change
- 早期的 `bootstrap-foundation` 仅作为草稿保留，不作为后续源结构。

### 阶段 4：正式 change 已建立
- 已新增中文 change：
  - `framework-bootstrap`
  - `identity-and-user`
  - `avatar-generation`
  - `closet-management`
  - `look-rendering`
  - `look-library`
  - `job-tracking`
- 上述 change 的 `proposal / design / specs / tasks` 均已完成。
- `openspec status --change ... --json` 检查结果均为 `isComplete: true`。

### 当前结论
- `openspec/config.yaml` 已改成中文约束
- 后续文档将按模块拆分为多个中文 change
- 第一阶段仍然是框架搭建，但它不属于功能模块 change

### 阶段 5：文件职责说明
- 已补充正式结构下的文件职责说明。
- 当前规则是：
  - 一个功能模块对应一个 change 目录
  - 一个 change 目录内部包含 `.openspec.yaml`、`proposal.md`、`design.md`、`tasks.md` 和 `specs/.../spec.md`
- 已明确 `bootstrap-foundation` 为旧草稿，正式使用的是拆分后的中文 change 目录。
