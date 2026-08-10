# 变更记录 Changelog

## 2026-08-03 — 项目启动

### Added
- 项目初始化：D:\bishan-wolves-vi\ 目录结构建立
- CLAUDE.md — AI 工作指引文件
- docs\requirements.md — 开发需求文档
- docs\design-spec.md — 设计规范（7色系统、字体系统、9场景尺寸）
- docs\technical-spec.md — 技术规范（架构、存储、API依赖）
- docs\execution-plan.md — 4阶段执行计划
- devlog\2026-08-03.md — 首日开发日志
- vi-panel.html — 可交互 VI 预览面板初版（标签页式，5大板块，9场景卡片，图片上传/持久化/导出）

### Changed
- 色彩系统主色由「璧山绿 #1B3A2F」改为「藏青蓝 #1A2A4A」
- 璧山绿降级保留为辅助色

## 2026-08-03 (v1.1) — UX 增强

### Added
- 键盘快捷键：Ctrl+1~5 切换标签页，Ctrl+E 导出当前页，Esc 关闭预览
- 拖拽上传：场景卡片和吉祥物区域支持拖入图片文件
- 存储用量指示器：Header 显示 localStorage 使用百分比，超 80% 红色预警
- 导出进度遮罩：导出时显示 loading 旋转动画
- 回到顶部按钮：滚动超过 400px 自动显示
- 拖拽悬停时上传区金色高亮视觉反馈
- vi-panel.html.bak 备份文件

### Changed
- vi-panel.html 从 C 盘迁移至 D:\bishan-wolves-vi\
- 标签页按钮增加快捷键提示 (kbd)

### Pending
- 待用户提供璧山狼队 LOGO 文件
- 待用户提供吉祥物设计稿
