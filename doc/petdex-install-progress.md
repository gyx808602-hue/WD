# Petdex 安装进展文档

## 2026-05-26

### 阶段 1：准备执行
- 用户要求执行全局安装命令：`npx petdex@latest install ghostface`
- 本次关注点：
  - 命令是否成功执行
  - `ghostface` 最终安装路径是否为全局位置
  - 是否存在额外的初始化提示

### 阶段 2：执行安装
- 已执行命令：`npx petdex@latest install ghostface`
- 安装器首次提示需下载 `petdex@0.4.1`，已确认继续执行。
- 安装器提示会收集匿名遥测信息，可通过 `petdex telemetry off` 关闭。

### 阶段 3：安装结果核验
- 安装器输出显示：`Installed Ghostface`
- 安装器给出的目标路径：
  - `~/.petdex/pets/`
  - `~/.codex/pets/`
- 已核验以下全局路径存在：
  - `C:\Users\Administrator\.codex\pets\ghostface`
- 已核验以下文件存在：
  - `C:\Users\Administrator\.codex\pets\ghostface\pet.json`
  - `C:\Users\Administrator\.codex\pets\ghostface\spritesheet.webp`
- 同时也已安装到：
  - `C:\Users\Administrator\.petdex\pets\ghostface`

### 当前结论
- `ghostface` 已完成全局安装。
- Codex Desktop 可通过 `Settings -> Appearance -> Pets` 启用该宠物。
