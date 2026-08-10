# CLAUDE.md — 璧山狼队 VI 项目 AI 工作指引

## 项目概述
2026渝超璧山狼队可交互 VI 视觉识别系统预览面板。单文件 Web 应用，支持品牌规范展示、场景图片上传管理、导出等功能。

## 项目根目录
`D:\bishan-wolves-vi\`

## 文件结构索引

| 路径 | 说明 |
|------|------|
| `vi-panel.html` | **主产品** — 可交互 VI 预览面板（单文件 HTML/CSS/JS） |
| `CLAUDE.md` | 本文件 — AI 工作指引 |
| `devlog\` | 每日开发日志（按日期命名：YYYY-MM-DD.md） |
| `docs\requirements.md` | 开发需求文档 |
| `docs\design-spec.md` | 设计规范 — 色彩/字体/场景尺寸标准 |
| `docs\technical-spec.md` | 技术规范 — 架构/API/存储方案/浏览器兼容 |
| `docs\execution-plan.md` | 分阶段执行步骤与里程碑 |
| `docs\changelog.md` | 变更记录 |

## 工作说明

### 日常开发流程
1. 开始工作前，阅读 `devlog\` 最新日志，了解当前进度
2. 对照 `docs\execution-plan.md` 确认当前阶段任务
3. 修改代码时参考 `docs\design-spec.md` 中的设计标准
4. 遵循 `docs\technical-spec.md` 中的技术约定
5. 每日结束时，更新 `devlog\YYYY-MM-DD.md` 记录完成事项和待办
6. 如有需求或设计变更，同步更新 `docs\` 对应文档

### 编码约定
- 单文件架构：HTML + 内嵌 CSS + 内嵌 JS，无外部框架依赖
- 仅 CDN 依赖：Google Fonts（Noto Sans SC, Montserrat）、html2canvas
- 数据持久化：浏览器 localStorage，Key 前缀 `vi_2026_`
- 色彩系统：CSS 变量统一管理（`:root` 中定义）
- 命名：BEM 风格，语义化 class 名
- 注释：JS 函数需有 JSDoc 注释，CSS 分区标注

### 文件操作原则
- 修改 `vi-panel.html` 前先备份当前版本至用户确认
- 大改动前在 `devlog\` 记录计划
- 改动后务必在浏览器中验证

### 待用户提供
- 璧山狼队 LOGO 文件（PNG/SVG/AI）→ 放入项目根目录或指定路径
- 吉祥物设计稿文件 → 同上

### 当前状态
- 阶段 1：项目初始化（进行中）
- 阶段 2：核心框架搭建（待开始）
