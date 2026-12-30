---
title: OpenRender
date: '2026-11-27'
tags:
  - Rust
  - MarkdownParser
draft: false
summary: 用 Rust 增量解析流式 Markdown，把模型逐段发来的回复转换成界面可以按块更新的指令。
related:
  - works/cfm
repoUrl: 'https://github.com/raine-x/OpenRender'
---

## 为什么自己写 OpenRender

给 CodeForge-Mobile 做聊天界面时，我需要在模型回复还没写完的时候，就把代码、表格和公式显示出来。找过一些现成方案，当时没找到一套能同时接收流式文本、输出结构化数据，又方便接进原生界面的项目。现在有 AI 辅助开发，从搭原型到验证 Markdown 被切在不同位置的表现，成本低了很多。我就用 Rust 做了 OpenRender，先把自己 App 里最需要的能力做出来。

## 能识别哪些内容，界面怎么用

OpenRender 支持常见 Markdown 和 GFM 扩展，也识别 LaTeX、音频链接和可配置的链接预览。解析结果带有明确的类型和字段，App 可以据此选择用哪个组件显示，保留各类内容自己的交互方式。 [类型定义](https://github.com/raine-x/OpenRender/blob/main/crates/openrender-core/src/ir.rs)

| 内容 | 解析结果与用途 |
| --- | --- |
| 代码块 | 保留语言、源码和围栏闭合状态，界面可以按语言高亮、提供复制按钮，生成中也能先显示 |
| 表格与任务列表 | 保留表头、表格行和列对齐方式，以及任务项的勾选状态，方便 Compose 分别绘制 |
| 行内与块级公式 | 保留 LaTeX 源码，启用 RaTeX 后可输出公式图片 |
| 图片、音频和链接预览 | 保留地址和对应的媒体类型，由 App 负责显示图片、提供音频播放控件或绘制链接卡片 |

CFM 通过 JNI 把新增文本交给 OpenRender，拿回带块 ID 的 JSON 更新指令，再用 Compose 绘制。比如模型先发出 `| 型号 | 价格 |`，界面可以先显示成一行文字。表格分隔线到达后，引擎会更新这个块，Compose 再把它画成表格。网页演示用了同一份 Rust 内核的 WASM 构建，把这些指令应用到 DOM。 [CFM 的增量接入](https://github.com/raine-x/codeforge-mobile/blob/main/app/src/main/java/com/hxy/codeforge/render/RenderIr.kt) · [CodeForge-Mobile](/works/cfm)

![OpenRender 流式演示，左侧展示逐步生成的内容，右侧显示解析指标和最近一次增量指令](/assets/openrender-demo.gif)

[演示源码](https://github.com/raine-x/OpenRender/tree/main/web)

## 流式解析有多快

每次收到新片段，引擎只重新解析新增内容和可能被后文改变的尾部。已经稳定的段落保留块 ID，界面可以继续复用。默认尾部切分阈值是 8 KiB。遇到很长的代码块，引擎会分批把完整的新行追加进去，减少反复传输整段代码的开销。 [增量解析实现](https://github.com/raine-x/OpenRender/blob/main/crates/openrender-core/src/engine.rs)

我用博客现有的 Marked 15.0.12 做对照。两边用同一份混合段落、链接、表格、任务列表和代码块的 Markdown。测试环境为 Windows x64、i7-12700H 和 Node.js v26.7.0，每组预热 2 次后取 7 次的中位数。OpenRender 使用 WASM 构建，计时包含生成 JSON 和在 JavaScript 中解码。Marked 的计时包含生成 HTML。两边的计时范围均止于输出生成和读取，页面绘制与网络等待在计时范围之外。 [OpenRender WASM 演示](https://github.com/raine-x/OpenRender/tree/main/web)

### 全文到齐后解析一次

两边都一次性接收完整文档，可用于比较加载一条已完成的回复要花多久。

| 语料大小 | OpenRender 一次性解析 | Marked 一次性解析 |
| --- | ---: | ---: |
| 16 KiB | 0.71 ms | 1.38 ms |
| 64 KiB | 5.07 ms | 11.73 ms |

### 边生成边更新

三种方式都每收到 256 B 就生成一次结果。增量模式处理新增文本和未稳定的尾部，并在流结束时结算。全量模式每次都从头解析当前累计的全文。表中是整轮处理的累计耗时。

| 语料大小 | 分片数 | OpenRender 增量更新 | OpenRender 全量重解析 | Marked 全量重解析 |
| --- | ---: | ---: | ---: | ---: |
| 16 KiB | 64 | 1.15 ms | 22.76 ms | 43.36 ms |
| 64 KiB | 256 | 8.86 ms | 661.94 ms | 1422.26 ms |

64 KiB 语料在 OpenRender 里按片更新，全量重解析累计 **661.94 ms**，增量更新累计 **8.86 ms**，耗时约为前者的 **1/75**。这两列使用同一个引擎和相同分片，差距主要来自全量模式反复解析、生成和传递已经显示的内容。

仓库还有一组独立的原生 Release 基准。以 4 KiB 分片处理约 1 MB 语料，普通段落约耗时 **13.8 ms**，密集表格和列表约耗时 **70 ms**，均包含 JSON 序列化。Windows x64 默认构建的 DLL 约 **494 KiB**。 [原生基准与测试条件](https://github.com/raine-x/OpenRender/blob/main/README.ZH.md#量化结果)
