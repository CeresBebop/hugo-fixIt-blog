---
title: "Hello, World —— 博客的第一篇文章"
date: 2026-12-19T10:00:00+08:00
lastmod: 2026-12-19T10:00:00+08:00
draft: false
categories: ["随笔"]
tags: ["Hugo", "FixIt"]
description: "用 Hugo extended + FixIt 搭建个人技术博客的起点。"
math: true
mermaid: true
---

## 你好，世界

这是本站的第一篇文章，采用 **Page Bundle** 结构：`content/posts/hello-world/index.md` 与同目录下的图片资源放在一起。

> 这是一段引用。FixIt 会自动渲染引用样式。

<details>
<summary>内嵌 HTML 示例（由 goldmark.renderer.unsafe 开启）</summary>

快捷键：<kbd>Ctrl</kbd> + <kbd>K</kbd> 打开搜索。
</details>

## 数学公式

行内公式 $E = mc^2$，独立公式：

$$
\int_0^1 x^2 \, dx = \frac{1}{3}
$$

## 流程图

```mermaid
flowchart LR
  A[写作] --> B[Hugo 构建]
  B --> C[Cloudflare Pages]
  C --> D[读者]
```

## 代码高亮

```typescript
const greet = (name: string): string => `Hello, ${name}!`;
console.log(greet("Ceres"));
```

代码块支持一键复制与行号显示。
