# 自然手绘风设计参考

## 配色方案

| 颜色 | 色值 | 用途 |
|------|------|------|
| 奶油白 | `#FDF8F0` | 页面背景 |
| 暖白 | `#FFFBF5` | 卡片背景 |
| 沙色 | `#E8DDD3` | 分隔线/边框 |
| 陶土色 | `#D4856A` | 主色调/CTA按钮 |
| 赭石色 | `#C4953B` | 强调色 |
| 鼠尾草绿 | `#8FA68A` | 辅助色 |
| 深绿 | `#4A6741` | 文字/点缀 |
| 靛蓝 | `#4A5D7C` | 辅助强调 |
| 炭灰 | `#3A3A3A` | 正文文字 |
| 墨黑 | `#2C2C2C` | 标题文字 |
| 羊皮纸 | `#F5EDE3` | 区块背景 |

## 字体选择

- **标题**: 马善政 (Ma Shan Zheng) - 手写书法体
- **正文**: Noto Sans SC - 无衬线体
- **装饰**: Noto Serif SC - 衬线体（引用/小字）

## 设计元素

- **水彩纹理**: 径向渐变模拟水彩晕染效果
- **纸张纹理**: repeating-linear-gradient 模拟纸张纤维
- **浮动动画**: 水彩球缓慢漂浮，20s 循环
- **卡片 hover**: translateY + rotate 轻微倾斜
- **渐变背景**: 柔和色彩过渡
- **圆角**: 12-20px，柔和感

## 动画建议

- 渐入动画 (fadeInUp): 1s ease，分阶段延迟
- 浮动动画 (float): 20s ease-in-out infinite
- 滚动提示 (bounce): 2s ease-in-out infinite
- 卡片悬停: 0.4s cubic-bezier 过渡

## 响应式断点

- 768px: 导航紧凑、单列网格、间距缩小
- 媒体查询仅覆盖移动端和桌面端的差异

---

# 极简主义风设计参考

## 配色方案

| 颜色 | 色值 | 用途 |
|------|------|------|
| 纯白 | `#FFFFFF` | 页面背景 |
| 极淡灰 | `#FAFAFA` | 区块背景 |
| 浅灰 | `#E5E5E5` | 分隔线 |
| 中灰 | `#999999` | 次要文字/标签 |
| 深灰 | `#333333` | 正文文字 |
| 墨黑 | `#0A0A0A` | 标题/强调 |
|  Accent 色 | `#111111` | 链接/交互元素 |

> 极简主义配色核心：黑白灰为主，最多一种 Accent 色（通常也是低饱和度）。

## 字体选择

- **标题**: Playfair Display / Cormorant Garamond — 优雅衬线体
- **正文**: Inter / Source Sans 3 — 干净无衬线体
- **英文**: Playfair Display + Inter（国际感）
- **中文**: Noto Serif SC（标题）+ Noto Sans SC（正文）

## 设计原则

1. **大量留白**：padding 至少 80-120px，让呼吸感
2. **极简导航**：最多 3-5 个导航项，可隐藏为汉堡菜单
3. **单列/双列布局**：避免复杂网格，1-2 列足矣
4. **无边框卡片**：用阴影或留白区分区块，而非边框
5. **统一字号**：标题 48-64px，正文 16-18px，行高 1.6-1.8
6. **照片即主角**：作品图片大而清晰，描述精简
7. **无装饰动画**：hover 仅做轻微缩放 (scale 1.02-1.05) 或透明度变化

## 布局结构

```
[Hero — 全屏或半屏大图 + 极简标题 + 一行描述]
    ↓
[作品展示 — 双列瀑布流/等大网格，每行 2 张]
    ↓
[关于 — 左图右文，极简介绍]
    ↓
[Footer — 社交链接 + 版权信息]
```

## 动画建议

- 页面加载：content 渐入 (opacity 0→1, 0.6s ease)
- 滚动进入：Intersection Observer + translateY 20px → 0, 0.8s ease
- Hover：scale(1.02) + 轻微阴影加深，transition 0.3s ease
- 无多余动画：没有浮动、弹跳、旋转

## 响应式断点

- 768px: 双列 → 单列，padding 减半
- 480px: 字号缩小，导航汉堡化
- 优先桌面设计，mobile first 可反向

## CSS 变量模板

```css
:root {
  --color-bg: #FFFFFF;
  --color-bg-alt: #FAFAFA;
  --color-border: #E5E5E5;
  --color-text: #333333;
  --color-text-muted: #999999;
  --color-heading: #0A0A0A;
  --color-accent: #111111;
  --font-heading: 'Playfair Display', 'Noto Serif SC', serif;
  --font-body: 'Inter', 'Noto Sans SC', sans-serif;
  --spacing-section: 100px;
  --radius: 0px; /* 极简主义用直角 */
}