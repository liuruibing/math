# 📐 MathGarden 设计规范 (Stitch AI 自动生成)

> 本文档由 `stitch-push-design.mjs` 从 Stitch 项目 `17047552139023698123` 自动提取。
> Jules 必须严格按照本文档的规范进行 UI 开发。

## 🎨 主题：数字纸艺 (Digital Papercraft)

| 属性 | 值 |
|:--|:--|
| 主色 (Primary) | `#a7295a` |
| 标题字体 | `Plus Jakarta Sans` |
| 正文字体 | `Be Vietnam Pro` |
| 基础圆角 | `1rem` / 大圆角：`2rem` / 全圆：`9999px` |
| Body Classes | `bg-surface font-body text-on-surface selection:bg-primary-container selection:text-on-primary-container` |

## 🦉 吉祥物规范：Hooty the Owl

- 出现位置：顶部导航栏右侧、每个知识点卡片的右下角
- 风格：圆形 Avatar，采用 `bg-primary-container` 底色

## 🧩 核心 CSS (从 Stitch 源码提取)

```css

        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
        }
        .papercraft-shadow {
            box-shadow: 0 12px 32px rgba(167, 41, 90, 0.08);
        }
        .asymmetric-bubble {
            border-top-left-radius: 3rem;
            border-top-right-radius: 3rem;
            border-bottom-right-radius: 3rem;
            border-bottom-left-radius: 0.5rem;
        }
    
```

## 📄 完整 Stitch HTML

完整设计稿见同目录 `stitch.html`。

## 📚 教学内容要求

- **第一学期**：乘法深化、基础除法、时间观念、分数初步
- **第二学期**：几何（周长与面积）、乘除法进阶

## ⚠️ Jules 开发约束

1. 所有组件必须使用上方 CSS 变量与 Tailwind 配置
2. 配色不得自行创造，必须引用 `DESIGN.md` 中的 token
3. 吉祥物 Hooty 必须出现在至少 2 个页面中
