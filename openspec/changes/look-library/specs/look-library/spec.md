## ADDED Requirements

### Requirement: 用户 MUST 能够保存渲染完成的 Look
系统必须允许用户把渲染完成的结果保存成 Look。前端职责是发起保存动作；后端职责是持久化 Look 记录和对应资产引用。

#### Scenario: 用户保存穿搭结果
- **WHEN** 客户端调用 `POST /api/looks`
- **THEN** 系统保存一条 Look 记录

### Requirement: 用户 MUST 能够查询 Look 列表和详情
系统必须允许用户查看自己保存过的 Look 列表和详情。前端职责是展示列表和详情页；后端职责是返回对应数据。

#### Scenario: 用户打开 Look 详情
- **WHEN** 客户端调用 `GET /api/looks/:id`
- **THEN** 系统返回该 Look 的完整详情数据

### Requirement: 用户 MUST 能够删除自己的 Look
系统必须允许用户删除自己的 Look。前端职责是提供删除入口；后端职责是校验归属并执行删除。

#### Scenario: 用户删除已保存的 Look
- **WHEN** 客户端调用 `DELETE /api/looks/:id`
- **THEN** 该 Look 不再出现在列表中
