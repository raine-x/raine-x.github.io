---
title: CodeForge-GO
date: '2026-11-27'
tags:
  - Agent
  - AI
draft: false
repoUrl: 'https://github.com/raine-x/CodeForge-GO'
summary: Go 开发的跨平台自托管 AI 编码助手，打开浏览器就能让它在 Windows、Linux 或安卓手机上读项目、改代码、跑命令。
status: active
---

宿舍限电的时候，电脑没法一直开着，手头的代码却还没写完。我想到的是桌上那台平板。以前我在网页版聊天框里贴代码、问怎么改，再把答案复制回编辑器。这套流程搬到平板上，光是切窗口、找文件、贴终端输出就够麻烦了。

那阵子 AI 编程工具更新很快，vibe coding 也火了起来。我感兴趣的是工具调用开始连成一串。模型可以读文件、执行命令，再根据结果决定下一步。对平板来说，这意味着我可以少做几次窗口切换，把屏幕留给真正需要我看的东西，比如这次准备改哪几行、测试到底有没有通过。CodeForge-Go 就是从这个使用场景开始的。

## 为什么把 Python 版推倒重做

我当时已经用 Python 做过一版。TRAE 刚出来不久，我照着它做过一套界面。成品的观感我自己就不满意。更麻烦的是，我把桌面 IDE 的布局一起搬进来了。可我拿起平板时，主要是想选项目、说清楚要做什么、看它改了什么。沿着旧界面继续改，得先拆掉一堆日常用不到的交互。

Go 版把界面和执行分开。网页用 `go:embed` 嵌进二进制，浏览器通过 HTTP 加载界面，用 WebSocket 收发会话事件。Android 上由 Termux 启动 Go 进程，文件读写和命令都在运行进程的设备上发生，模型推理交给配置的 API。同一套界面也用于 Windows 和 Linux。

浏览器界面也有移动端的坑。安卓浏览器弹出软键盘时，聊天容器按原来的视口高度排版，贴在底部的输入框就会跑出可见区。旋转事件触发时马上读高度，也可能读到旋转前的值。后来我用 `visualViewport.height` 和 `innerHeight` 中较小的值驱动容器高度，并在旋转后用有上限的逐帧测量等高度稳定。这段代码解决的就是一个很直接的问题，拿着平板打字时得看得见输入框。[视口修复提交](https://github.com/raine-x/CodeForge-GO/commit/9779aab5eb8b02ed4338b8108b5fca19be0feaef)

## 一轮对话怎么变成多步操作

拿「修掉失败的测试，再跑一次」举例。模型发出读取测试文件的请求，AgentLoop 把请求交给工具执行器。文件内容连同调用 ID 一起作为 `tool_result` 写回会话，模型在下一步才有依据继续读源码、提交编辑或跑测试。浏览器同时收到工具调用和结果事件，所以即使模型还没生成最终回复，页面也能显示这一步做了什么。

这里有两件事得分开处理。工具是否出现在发给模型的清单里，由工具暴露配置决定。一个调用到了执行器，能否放行、需不需要审批，则由执行策略决定。审批回答的是「我同意这次操作吗」。等到真正落盘时，还得另答一个问题，刚才读过的那份内容现在还在吗？[Agent 循环](https://github.com/raine-x/CodeForge-GO/blob/master/pkg/agent/agent.go) · [工具执行器](https://github.com/raine-x/CodeForge-GO/blob/master/pkg/tools/executor.go)

## 两个会话都读到 v1，谁能写回去

旧的写入流程会分别读取文件来统计改动、比对指纹和准备撤销副本，最后再写文件。问题出在「检查通过」和「实际写入」之间。两个会话都读到 `v1`，也都通过了检查，如果 A 先写、B 后写，两边都可能报成功，磁盘上却只剩 B 的版本。

现在 `casWrite` 和 `casEdit` 都按路径加锁，在同一个临界区里读取当前字节、校验该会话记录的指纹，再提交修改。A 先写完，B 进来时看到的是 A 写入后的内容，和自己读到的 `v1` 对不上，于是收到 `ErrStaleContent`，需要重新读取。撤销副本也直接用写入函数拿到的旧字节，省掉一次可能读到新版本的读盘。

同目录临时文件加重命名处理的是另一个问题，避免进程中断后只留下半截正文。路径锁协调的是 CFG 内经过这套工具的写入。外部编辑器在比对前保存的改动可以靠指纹发现，它也可以在比对后抢先写入，因为它不参与 CFG 的锁。仓库里的 `TestConcurrentWritesOnlyOneWins` 专门让两个会话先读到同一个版本，再并发写，断言只有一个成功，且磁盘内容来自成功的那一方。[CAS 改造提交](https://github.com/raine-x/CodeForge-GO/commit/16441b92e91e7cdf52020b8ba27156a4c58fbce3) · [并发写入测试](https://github.com/raine-x/CodeForge-GO/blob/master/pkg/tools/builtin/write_cas_test.go)

## 「继续」为什么要有一个单独的入口

早期点「继续」，前端实际发的是一条用户消息「继续」。翻历史时会留下我没输入过的话，模型也得自己猜，这到底是一个新要求，还是应该从上次中断的地方往下跑。

目前前端发的是 `continue_turn` 事件。服务端检查历史里有没有缺结果的工具调用，必要时补上一条说明中断状态的结果，再给当次模型请求附上一段续跑提示。这样既能保留之前已经显示的正文，也能让有严格消息顺序要求的模型接口收到成对的调用与结果。

续跑保留现场。编辑重发和重试允许截断对话，并可根据 SQLite 里的文件检查点回退改动。会话记录能说明当时走到了哪一步，但一次已经发出去的命令可能产生会话之外的副作用，文件检查点无法把这类操作一起撤销。[续跑实现](https://github.com/raine-x/CodeForge-GO/blob/master/pkg/agent/agent.go) · [WebSocket 续跑测试](https://github.com/raine-x/CodeForge-GO/blob/master/pkg/server/continue_turn_ws_test.go)

[运行演示](https://github.com/raine-x/CodeForge-GO/blob/master/test/codeforge-demo.gif) · [安装和配置](https://github.com/raine-x/CodeForge-GO/blob/master/README_ZH.md)
