---
name: tailwind-palette
description: 根据品牌主色自动生成 Tailwind CSS 色彩体系配置，含 50-900 梯度、语义色和 dark mode 支持。
version: 1.0.0
integration_point: Phase 2 (Ella 生成 design_tokens.json 时，用于计算色彩梯度)
consumed_by: [Ella]
standalone: true
---

# Tailwind 色彩体系生成工具

## 输入参数
- **品牌主色**：{{primary_hex}}（如：`#1677ff`）
- **是否需要 dark mode**：是 / 否
- **辅助色数量**：{{accent_count}}（建议 1-2 个）

## 生成内容

### 1. Tailwind 配置文件
```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: {
          50:  '#eff6ff',
          100: '#dbeafe',
          200: '#bfdbfe',
          300: '#93c5fd',
          400: '#60a5fa',
          500: '#3b82f6',  // 主色
          600: '#2563eb',
          700: '#1d4ed8',
          800: '#1e40af',
          900: '#1e3a8a',
        },
        success: '#52c41a',
        warning: '#faad14',
        error:   '#ff4d4f',
        info:    '#1677ff',
      }
    }
  },
  darkMode: 'class',
}
```

### 2. CSS 变量（兼容方案）
```css
/* src/styles/variables.css */
:root {
  --color-primary:   #1677ff;
  --color-success:   #52c41a;
  --color-warning:   #faad14;
  --color-error:     #ff4d4f;
  --color-text:      #333333;
  --color-text-sub:  #666666;
  --color-border:    #e8e8e8;
  --color-bg:        #f5f7fa;
}
[data-theme='dark'] {
  --color-text:      #ffffffd9;
  --color-bg:        #141414;
  --color-border:    #303030;
}
```

### 3. 色彩使用规范
| 场景 | 颜色 | Tailwind 类 |
|------|------|-------------|
| 主按钮背景 | primary-500 | `bg-primary-500` |
| 悬停状态 | primary-600 | `hover:bg-primary-600` |
| 成功提示 | success | `text-success` |
| 错误提示 | error | `text-error` |
| 页面背景 | bg | `bg-[var(--color-bg)]` |

## 执行方式
提供品牌色值，自动计算 50-900 梯度色阶（基于 HSL 算法），输出可直接粘贴的配置代码。
