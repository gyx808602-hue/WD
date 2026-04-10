# 前端模块拆分

## 1. 技术栈建议
- React Native
- Expo
- TypeScript
- Expo Router
- Zustand
- TanStack Query
- NativeWind

---

## 2. 前端模块总览

### 2.1 路由模块
职责：
- 页面路由
- 导航结构
- 登录态分流

建议页面：
- login
- home
- avatar/create
- avatar/preview
- closet/index
- closet/edit-item
- outfit/index
- looks/index
- looks/[id]
- profile/index

### 2.2 UI 基础组件模块
职责：
- Header
- Button
- EmptyState
- LoadingView
- Tabs
- Card

### 2.3 用户状态模块
职责：
- token 管理
- 当前用户信息
- 登录登出状态

### 2.4 人物状态模块
职责：
- 当前人物信息
- 生成状态
- 刷新当前人物

### 2.5 衣柜状态模块
职责：
- 当前分类
- 当前分类下单品列表
- 上传后刷新

### 2.6 穿搭状态模块
职责：
- 当前选中分类
- 四类单品已选 id
- 预览图
- 高清图
- 渲染状态

### 2.7 Look 状态模块
职责：
- Look 列表
- Look 详情
- 保存成功状态

---

## 3. API 调用模块

### 3.1 auth API
- login
- getCurrentUser

### 3.2 avatar API
- createAvatar
- getCurrentAvatar
- regenerateAvatar

### 3.3 clothes API
- createCloth
- getClothes
- updateCloth
- deleteCloth

### 3.4 looks API
- renderLook
- saveLook
- getLooks
- getLookDetail
- deleteLook

### 3.5 jobs API
- getJob

---

## 4. 页面职责拆分

### 4.1 登录页
- 登录按钮
- 协议展示
- 登录成功跳转

### 4.2 首页
- 最近 Look 展示
- 快捷入口

### 4.3 创建人物页
- 图片选择
- 上传
- 发起创建任务

### 4.4 人物预览页
- 查看人物
- 重新生成
- 确认使用

### 4.5 衣柜页
- 分类切换
- 单品列表
- 上传衣服

### 4.6 编辑衣服页
- 名称编辑
- 分类纠正
- 标签修改
- 删除

### 4.7 穿搭页
- 展示预览图
- 切换分类
- 选择单品
- 保存 Look
- 导出图片

### 4.8 Look 列表页
- 展示已保存 look

### 4.9 Look 详情页
- 展示高清图
- 再次编辑
- 删除

---

## 5. 推荐目录结构

```text
app/
  _layout.tsx
  login.tsx
  home.tsx
  avatar/
    create.tsx
    preview.tsx
  closet/
    index.tsx
    edit-item.tsx
  outfit/
    index.tsx
  looks/
    index.tsx
    [id].tsx
  profile/
    index.tsx

src/
  api/
  components/
  hooks/
  store/
  types/
  utils/
  styles/
```

---

## 6. 前端开发优先级

### 第一阶段
- 路由
- 登录页
- 首页
- 通用组件

### 第二阶段
- 创建人物流程
- 衣柜流程

### 第三阶段
- 穿搭流程
- Look 列表
- 导出交互
