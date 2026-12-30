---
title: CodeForge-Mobile
date: '2026-11-27'
tags:
  - Android
  - Kotlin
  - Compose
  - Agent
draft: false
summary: 把 CodeForge-Go 的 Agent 内核装进 Android，用原生界面接住端侧编码、流式输出和手机操控。
status: completed
related:
  - works/cfg
  - works/openrender
featured: true
repoUrl: 'https://github.com/raine-x/codeforge-mobile'
---

## CodeForge-Go 的局限性，App 解决了什么

CodeForge-Go 已经能让我在平板上用浏览器给 Agent 派任务，让它读项目、改代码、跑命令。到了 Android 上，我通常得先在 Termux 里启动 Go 服务，再用浏览器打开界面。跑任务时收到审批、从其他 App 拿文件，或者需要去另一个 App 查资料，都有新的操作要做。这些事涉及 Android 的应用和系统权限，光把网页适配到小屏幕上解决不了。

我把 Go 内核编译为**共享库**并和**proot环境**一起打进 CodeForge-Mobile 的 APK，借助APP的权限，就能实现通知、后台保活、突破进程限制等更好的体验。其他 App 的文件可以通过系统分享导入，任务需要确认时可以直接从通知栏处理。原生界面在竖屏把空间留给聊天，横屏空间足够时把项目和会话并排放，UI的体验也会更好。





## 工作原理

**启动内核。** Kotlin 和 Jetpack Compose 负责原生界面，Android 前台服务把 APK 中的 `libcodeforge.so` 作为可执行程序拉起，Go 内核在独立进程里运行。客户端通过 `127.0.0.1` 上的 HTTP 和 WebSocket 连接内核，发送任务和审批结果，接收输出和执行状态。界面连接断开后可以重连，内核异常退出由服务负责重启。 [进程管理](https://github.com/raine-x/codeforge-mobile/blob/main/app/src/main/java/com/hxy/codeforge/core/CoreService.kt) · [消息连接](https://github.com/raine-x/codeforge-mobile/blob/main/app/src/main/java/com/hxy/codeforge/core/HttpCoreTransport.kt)

**执行任务。** Go 内核沿用原来的 AgentLoop 管理会话，调用用户配置的模型，再根据模型返回的工具请求读写工作区、执行命令或发起审批。首启时，App 将 proot 和 Alpine 解包到私有目录，内核通过 `cfrun` 在这套环境里执行命令，所以不用 root 也能安装 Python、Node.js 等工具来跑项目脚本。 [端侧命令环境](https://github.com/raine-x/codeforge-mobile/blob/main/app/src/main/java/com/hxy/codeforge/core/EnvKit.kt)

**显示结果。** `ChatViewModel` 把 WebSocket 收到的正文、工具进度和审批事件更新到界面状态。流式正文的新增部分经 JNI 交给MarkDown解析器 **OpenRender**，客户端拿到中间表示的增量后，再用 Compose 更新 Markdown、公式和表格。比如一张表分几次传完，界面可以跟着新增的行和单元格逐步更新。 [消息渲染](https://github.com/raine-x/codeforge-mobile/blob/main/app/src/main/java/com/hxy/codeforge/ui/chat/OpenRenderMessage.kt) · [OpenRender 工作原理](/works/openrender)

**调用手机能力。** 收到 `@phone` 任务后，Go 内核通过本机 MCP 服务调用 Kotlin 侧的设备工具。工具读取前台 App 的无障碍控件树，执行点击、输入等动作，并把操作后的页面状态传回。以京东筛选为例，如果某个存储规格点完仍未选中，批量动作会停在这一步，让 Agent 重新观察页面后再决定怎么继续。 [手机操控实现](https://github.com/raine-x/codeforge-mobile/blob/main/app/src/main/java/com/hxy/codeforge/phone/PhoneToolDispatcher.kt)
