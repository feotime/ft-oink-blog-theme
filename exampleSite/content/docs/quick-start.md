---
title: 快速开始
weight: 10
description: 三步搭出一个文档区。
---

## 建目录

在 `content/docs/` 下放置 `_index.md` 与文档页，按 `weight` 排序。

## 写内容

普通 Markdown，OINK 的提示块、标签页、步骤等扩展语法全部可用。

> [!NOTE]
> 文档页自动带页内目录与上下篇导航。

## 加入导航

`hugo.yaml` 里设 `doc_enable: true`，主题自动注入「文档」导航项；
用 `nav_menu` 自定义菜单时，自行添加一条 `identifier: docs` 即可。
