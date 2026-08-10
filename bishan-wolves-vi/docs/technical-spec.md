# 技术规范 — 2026渝超璧山狼队 VI 预览面板

## 架构概览

```
vi-panel.html (单文件应用)
├── <style>   — CSS 约 400 行
├── <body>    — HTML 约 200 行（5个Tab面板）
└── <script>  — JavaScript 约 400 行
```

## 技术栈
- **纯前端**：HTML5 + CSS3 + Vanilla JS (ES6+)
- **CDN 依赖**：
  - Google Fonts：Noto Sans SC (300/400/500/700/900)、Montserrat (400-900)
  - html2canvas 1.4.1：用于 PNG 导出
- **持久化**：浏览器 localStorage
- **无构建工具**，无 npm 依赖

## 数据流

```
用户操作 → JS事件处理 → DOM更新
                ↓
         localStorage读写
                ↓
         页面刷新后恢复
```

## 存储方案

| Key 模式 | 内容 | 类型 |
|----------|------|------|
| `vi_2026_logo` | LOGO 图片 Base64 | String |
| `vi_2026_mascot` | 吉祥物图片 Base64 | String |
| `vi_2026_scene_<id>` | 场景图片 Base64（9个） | String |
| `vi_2026_activeTab` | 当前激活标签页ID | String |

- Key 前缀：`vi_2026_`
- 数据格式：Base64 Data URL
- 无过期时间（除非用户手动清除）
- 注意：localStorage 单域名上限约 5-10MB，Base64 图片总大小需控制

## 浏览器兼容

| 浏览器 | 最低版本 | 备注 |
|--------|---------|------|
| Chrome | 90+ | 主力开发环境 |
| Edge | 90+ | Chromium 内核同 Chrome |
| Firefox | 88+ | 需测试 |
| Safari | 14+ | 需测试 |

## CSS 变量定义

```css
:root {
  --navy: #1A2A4A;
  --navy-light: #23395D;
  --navy-dark: #0A1628;
  --red: #C41E24;
  --red-light: #E8353B;
  --gold: #D4AF37;
  --gold-light: #E8C84A;
  --green: #1B3A2F;
  --light: #F5F0E8;
  --gray: #4A5568;
  --gray-light: #8A9AA8;
}
```

## JS 模块划分

| 模块 | 函数前缀 | 功能 |
|------|---------|------|
| Tab 导航 | `initTabs()`, `switchTab()` | 标签页切换 + 状态持久化 |
| 场景卡片 | `initSceneCards()`, `SCENES[]` | 场景数据定义与渲染 |
| 图片上传 | `handleSceneUpload()`, `triggerUpload()` | FileReader → Base64 → localStorage |
| 图片渲染 | `renderSceneImage()`, `removeSceneImage()` | DOM 更新 + 操作按钮 |
| 持久化 | `loadPersistedImages()`, `clearAllData()` | 页面加载恢复 + 重置 |
| 导出 | `exportSceneCard()`, `exportFullPage()` | html2canvas → PNG 下载 |
| 色板交互 | `copyColor()` | 点击复制色值到剪贴板 |
| 图片预览 | `showImageModal()` | 点击图片全屏预览 |

## API 依赖
- `FileReader.readAsDataURL()` — 本地文件读取
- `navigator.clipboard.writeText()` — 色值复制
- `html2canvas()` — DOM 截图导出
- `localStorage.getItem()/setItem()/removeItem()` — 数据持久化
