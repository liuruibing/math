# 📐 项目设计规范 (Stitch AI 自动生成)

> 本文档由流水线自动生成，Jules 必须严格遵照执行。

## 🎨 视觉主题与色系

| 属性 | 值 |
|:--|:--|
| 主色调 (Primary) | `#00685a` |
| 标题字体 | `Plus Jakarta Sans` |
| 正文字体 | `Inter` / `Roboto` |
| Body Classes | `bg-background text-on-background font-body min-h-screen pb-24` |

## 🧩 核心 CSS Token

```css

        .material-symbols-outlined {
            font-variation-settings: 'FILL' 0, 'wght' 400, 'GRAD' 0, 'opsz' 24;
            vertical-align: middle;
        }
        .paper-shadow {
            box-shadow: 0 8px 30px rgb(46, 47, 45, 0.06);
        }
        .paper-stack-1 { transform: rotate(-1deg); }
        .paper-stack-2 { transform: rotate(1.5deg); }
        .torn-edge {
            clip-path: polygon(0% 0%, 95% 2%, 100% 15%, 98% 30%, 100% 45%, 97% 60%, 100% 75%, 98% 90%, 95% 100%, 0% 100%);
        }
    
```

## ⚠️ 编码绝对约束
1. 页面所有配色、圆角、阴影必须使用上述 CSS 变量。
2. 不得凭空臆造 UI 风格，必须保持与 `stitch.html` 高度一致。
