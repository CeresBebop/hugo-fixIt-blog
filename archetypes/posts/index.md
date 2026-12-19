---
title: "{{ replace (path.Base (path.Dir .Name)) "-" " " | title }}"
date: {{ .Date }}
lastmod: {{ .Date }}
draft: true
categories: []
tags: []
description: ""
math: false
mermaid: false
---

<!--
  用法：hugo new posts/my-new-post/index.md
  图片与 index.md 放在同一目录，正文中用 ![描述](image.png) 引用。
  math / mermaid 按需改为 true（FixIt 原生支持）。
-->
