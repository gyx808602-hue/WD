# 后端模块拆分

## 1. 技术栈建议
- NestJS
- Prisma
- PostgreSQL
- Redis
- BullMQ
- 对象存储（OSS / COS / R2）

---

## 2. 后端模块总览

### 2.1 auth 模块
职责：
- 登录
- JWT 签发
- 鉴权守卫

### 2.2 users 模块
职责：
- 用户资料维护
- 当前用户查询

### 2.3 avatars 模块
职责：
- 创建人物任务
- 查询当前人物
- 重新生成
- 人物处理队列

### 2.4 clothes 模块
职责：
- 录入衣服
- 查询衣服列表
- 更新衣服信息
- 删除衣服
- 衣服处理队列

### 2.5 looks 模块
职责：
- 创建穿搭渲染任务
- 保存 Look
- 查询 Look 列表
- 查询 Look 详情
- 删除 Look

### 2.6 jobs 模块
职责：
- 查询任务状态
- 保存任务输入输出
- 错误跟踪

### 2.7 storage 模块
职责：
- 上传文件
- 生成签名 URL
- 文件地址管理

### 2.8 ai 模块
职责：
- 调用图像理解模型
- 调用图像生成模型
- 构造 prompt
- 统一模型接口封装

---

## 3. 数据模块

### 3.1 users 表
- 用户身份
- 基础资料

### 3.2 avatars 表
- 人物图片
- 人物状态
- prompt 信息

### 3.3 clothes 表
- 原图
- 去背图
- 分类
- 标签
- 状态

### 3.4 looks 表
- 四类单品 id
- preview 图
- hd 图
- 标题

### 3.5 jobs 表
- job type
- status
- input payload
- output payload
- error

---

## 4. API 模块拆分

### 4.1 auth API
- POST /api/auth/login

### 4.2 avatar API
- POST /api/avatars
- GET /api/avatars/current
- POST /api/avatars/:id/regenerate

### 4.3 clothes API
- POST /api/clothes
- GET /api/clothes
- PATCH /api/clothes/:id
- DELETE /api/clothes/:id

### 4.4 looks API
- POST /api/looks/render
- POST /api/looks
- GET /api/looks
- GET /api/looks/:id
- DELETE /api/looks/:id

### 4.5 jobs API
- GET /api/jobs/:id

---

## 5. 队列模块拆分

### 5.1 avatar-generate queue
处理：
- 人体分割
- 特征提取
- 生成人物

### 5.2 cloth-process queue
处理：
- 去背景
- 分类识别
- 标签提取

### 5.3 look-render queue
处理：
- 拼装输入
- 默认白衣白裤补足
- 生成预览图
- 生成高清图

---

## 6. 推荐目录结构

```text
src/
  main.ts
  app.module.ts
  common/
  config/
  modules/
    auth/
    users/
    avatars/
    clothes/
    looks/
    jobs/
    storage/
    ai/
  prisma/
```

---

## 7. 后端开发优先级

### 第一阶段
- 工程初始化
- Prisma
- PostgreSQL
- JWT
- jobs 查询

### 第二阶段
- avatars 模块
- clothes 模块

### 第三阶段
- looks 模块
- 队列处理
- 存储与 AI 接口接入
