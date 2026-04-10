## ADDED Requirements

### Requirement: 系统 MUST 用统一 job 模型记录异步任务
系统必须用统一的 job 模型记录人物生成、衣服处理和穿搭渲染等异步任务。前端职责是把 job 当作唯一进度来源；后端职责是保存任务输入、输出、状态和错误。

#### Scenario: 任务被创建
- **WHEN** 任一长耗时流程开始
- **THEN** 系统创建一条可查询的 job 记录

### Requirement: 前端 MUST 能够通过 job 接口轮询状态
系统必须提供稳定的 job 查询接口，供前端轮询使用。前端职责是映射 loading、success 和 failure 状态；后端职责是返回一致的状态值。

#### Scenario: 前端查询任务状态
- **WHEN** 客户端调用 `GET /api/jobs/:id`
- **THEN** 系统返回该任务的当前状态和必要的结果信息

### Requirement: 失败任务 MUST 暴露标准化错误信息
系统必须对失败任务返回标准化错误信息，方便前端展示和后续重试判断。后端职责是统一错误结构；前端职责是展示错误并引导用户下一步操作。

#### Scenario: 任务失败
- **WHEN** job 执行失败
- **THEN** 系统返回标准化错误信息供前端展示
