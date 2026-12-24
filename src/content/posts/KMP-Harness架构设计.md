---
title: 'KMP Harness：一个可扩展的跨平台 Agent 运行框架设计'
published: 2026-12-14
description: '基于 Kotlin Multiplatform 构建 Agent Harness 的阶段性实践，记录插件生命周期、模型协议抽象及本地与远程访问架构。'
image: ''
tags: [ Kotlin, KMP, AI Agent, Harness Engineering ]
category: 技术分享
draft: false
---

今年开了一个 [KMP Harness](https://github.com/hikaru-im/kmp-harness) 项目。最开始是想用 Kotlin Multiplatform + Compose Multiplatform 学习和复刻 Codex Desktop 的 UI 和交互，后来逐渐把重点放在了 Agent 运行框架本身。

项目现在还处于开发阶段，先记录一下已经确定的几个设计。

## Runtime 和插件系统

Runtime 的部分主要参考了 Cordis 和 DeepSeek Harness（DSH）。

我比较关注插件的生命周期。比如一个插件初始化时注册了服务、启动了协程，最后一步却出现异常。如果只是捕获异常，那么已经注册的服务和协程可能还在运行，下次重新加载就会出现问题。

目前 Runtime 中主要有 Context、Plugin、Fiber 和 EffectScope。一个 Plugin 可以使用不同配置安装多次，每次安装都有独立的 Fiber。EffectScope 会记录插件注册的副作用，在卸载或者初始化失败时按反向顺序清理，并保留原始错误。

Loader 在此基础上负责处理配置。比如同时替换两个插件，其中一个成功了，另一个失败了，此时仅清理失败实例还不够，需要尽可能恢复之前的整组配置。

Cordis 的模块加载机制在 KMP 中不能直接照搬。JVM、Android、Kotlin/Native 没有统一的动态加载方式，所以目前使用显式 Registry 和编译期插件目录。运行期间可以调整配置、重新加载实例，暂不考虑源码级热替换，更新插件代码通过应用发布或重启即可。

详细设计见 [runtime-lifecycle.md](https://github.com/hikaru-im/kmp-harness/blob/main/docs/runtime-lifecycle.md) 和 [management-layer.md](https://github.com/hikaru-im/kmp-harness/blob/main/docs/management-layer.md)。

## LLM 协议

之前项目使用 Koog 进行模型调用，现在把模型调用层单独拆了出来。Koog 暂时还在用，不过只作为 Adapter。

```text
Agent / Session / Tool（规划）
              ↓
          LlmRuntime
              ↓
          LlmAdapter
              ↓
         Koog / 厂商协议
```

公共模型定义放在 `modules/llm`，用于表达结构化消息、工具调用、生成参数、流式事件、Token 用量等。Adapter 处理具体厂商的 API，流式响应通过 Kotlin 的 `Flow<StreamChunk>` 向上层传递。

不同厂商的消息结构、工具调用与推理参数差异很大。例如 OpenAI Responses 和 Anthropic Messages 的工具调用消息结构不同，模型的推理强度参数也不完全对应，不能简单地把所有参数转换成 OpenAI Chat Completions 的格式。

模型元数据与调用参数也需要分开。目前单次请求的最大生成长度和模型支持的最大输出长度是不同字段。模型发现、能力描述和真正的调用适配也分开，即使能够列出一个模型，也不能直接认为当前 Adapter 支持它的语音、图像、工具等所有能力。

最近一次[模型配置与设置界面调整](https://github.com/hikaru-im/kmp-harness/commit/ace8db0b) 就涉及这一块。后续准备先做 OpenAI 和 Anthropic，再考虑 Gemini。

## 本地和远程连接

之前考虑过手机端是否也要运行完整的 Runtime。目前设计是桌面端负责本地执行，手机可以连接已有的 Host 查看进度、控制任务。如果在本机运行，也不需要通过 HTTP 或 WebSocket 绕一圈。

```text
Desktop UI → LocalConnection ────┐
                                 │
Mobile → Backend Relay → Host ───┤（规划）
                                 ▼
                            API Gateway
                                 ↓
                            Runtime / Plugins
```

Gateway 负责 Harness API 的统一语义。LocalConnection 可以直接在进程内完成调用；远程 Host 主动与后台建立连接，移动端再通过后端 Relay 通信，不需要直接暴露桌面端的监听端口。

目前仓库中引入了 RuoYi 后端，负责认证、Host 注册和基础转发。后端还是 JVM，和客户端采用 KMP 并不冲突。以后如果支持云端 Host，可以继续使用同一套通信协议。

现阶段本地连接、Gateway、Host 生命周期、握手和后端基础请求转发已经有实现，但 RemoteConnection、HostRelayConnection、事件订阅仍在计划中。

## 接下来

目前主要完成了 Runtime、Context、Fiber、Loader、插件配置、LLM 抽象和 Koog 适配基础、部分桌面 UI，以及上述本地 Host 和 Relay 基础。

下一步需要继续实现 Session、Agent Loop、MCP、Skill 等模块，先把一条可用的 Agent 执行链路跑通。之前在 UI 复刻和模型配置上花了不少时间，接下来也想继续用实际的 Agent 执行验证 Runtime 和插件边界。

源码和设计文档：[KMP Harness](https://github.com/hikaru-im/kmp-harness)、[LLM 模块](https://github.com/hikaru-im/kmp-harness/tree/main/modules/llm)、[Host 与 API](https://github.com/hikaru-im/kmp-harness/blob/main/docs/harness-host-api.md)。
