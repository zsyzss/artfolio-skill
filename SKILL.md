---
name: artfolio
description: 创建风格独特的美术作品集个人网页（HTML 单文件，含样式和动画）
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [artfolio, portfolio, art, html, design, creative]
    related_skills: [claude-design, sketch, creative]
---

# Artfolio — 美术作品集网页

创建风格独特的美术作品集个人网页。

## 风格选项

| 风格 | 特点 | 适合类型 |
|------|------|---------|
| **暗黑艺术风** | 深色背景 + 霓虹色 + 故障效果 | 现代艺术、数字艺术 |
| **极简主义风** | 大量留白 + 衬线字体 + 优雅 | 摄影、素描、高端品牌 |
| **波普/漫画风** | 鲜艳色彩 + 粗边框 + 漫画元素 | 插画、动漫、潮牌 |
| **自然手绘风** | 水彩质感 + 手写字体 + 暖色调 | 手绘作品、水彩、油画 |

## 快速创建

### 1. 确认风格和基本信息
- 风格偏好（4选1或自定义）
- 作品类型（油画/水彩/素描/插画等）
- 作品数量
- 是否需要联系表单

### 2. 生成单文件 HTML
- 所有 CSS 内联，无需构建
- 使用 Google Fonts 加载中文字体
- 系统字体回退栈
- 响应式设计（移动端适配）

### 3. 典型结构
- Hero 区 — 艺术标题 + 水彩/抽象背景
- 作品展示 — 网格布局 + hover 效果
- 关于我 — 艺术家介绍 + 统计数据
- 联系方式 — 社交链接

### 4. 部署上线
```bash
# 创建 GitHub 仓库
gh repo create owner/artfolio --public --source . --push

# 启用 GitHub Pages
curl -X POST -H "Authorization: Bearer *** \
  "https://api.github.com/repos/owner/artfolio/pages" \
  -d '{"source":{"branch":"master","path":"/"}}'
```

访问: `https://owner.github.io/artfolio/`

## 设计原则
- 风格独特，避免模板化
- 色彩系统定义在 :root 变量中
- 动画要 subtle，不要太夸张
- 手写字体用于标题，衬线/无衬线用于正文

## 后续定制
- 替换占位图片为真实作品
- 调整配色匹配艺术家品牌
- 增加作品分类/筛选功能
- 添加灯箱预览效果

## 设计参考
- **[natural-hand-drawn-style.md](references/natural-hand-drawn-style.md)** - 自然手绘风 + 极简主义风配色、字体、动画参数参考

## 风格选择指南

**暗黑艺术风** — 适合：数字艺术、概念设计、游戏美术
**极简主义风** — 适合：摄影、素描、高端品牌、画廊展示
**波普/漫画风** — 适合：插画、动漫、潮牌设计
**自然手绘风** — 适合：水彩、油画、手绘作品
