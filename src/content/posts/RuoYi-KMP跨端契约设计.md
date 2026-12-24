---
title: '用 Kotlin Multiplatform 重构 RuoYi 客户端与 API 契约'
published: 2026-09-10
description: '记录 RuoYi KMP 在保留 Spring Boot 后端的同时，共享多端 API 契约、Compose UI 与离线同步逻辑的工程实践。'
image: ''
tags: [ Kotlin, KMP, Compose Multiplatform, Spring Boot, Room, RuoYi ]
category: 技术分享
draft: false
---

最近在研究 Kotlin Multiplatform，尝试用 RuoYi/Yudao 做了一个跨平台开发基座：[RuoYi KMP](https://github.com/hikaru-im/ruoyi-kmp)。

之前的系统通常是 Web 管理端和 JVM 后端，如果再增加 Android、iOS 或 Desktop 客户端，请求响应模型、HTTP Client、登录状态和数据缓存等都得再写。KMP 可以让这些部分在客户端之间共享。

目前使用 Amper 组织单仓库，后端仍然是 Kotlin + Spring Boot + Exposed + PostgreSQL，Compose Multiplatform 用于最终用户客户端。

## API 契约

项目中有单独的 `contracts` 模块，供 JVM、iOS、Android 共同依赖，定义跨端网络协议。

如果直接把所有服务端 DTO 搬过来，可能会遇到 Jakarta Validation、Swagger、Excel 注解以及 JVM 类型等问题。实际上 Controller 的 VO、数据库实体、序列化模型的职责也不一样。现在服务端和客户端都通过自己的 Mapper 映射网络契约：

```text
服务端 VO / Domain
        ↓ Adapter
     KMP Contract
        ↓ Mapper
客户端 Domain / Room Entity
```

后端使用 Jackson，客户端使用 kotlinx.serialization，即便共享数据模型，也需要测试两边的实际序列化结果是否一致。同步命令和回执这部分已经有相关测试。

9 月 10 日重命名了 contracts 的包名，涉及认证、文件、会员、同步等多个模块，相关改动见 [b4877d49](https://github.com/hikaru-im/ruoyi-kmp/commit/b4877d49)。

## 客户端的数据流

共享客户端放在 `apps/shared`，主要采用 MVVM、Flow、Koin、Ktor 和 Room KMP。平台入口负责安全存储、后台调度等系统相关的能力。

以会员等级页面为例，API 是 `GET /app-api/member/level/list`。如果每次进入页面直接请求接口，再将服务端数据返回给 Compose，那么缓存、刷新失败、多个页面读取同一组数据等情况都需要分别处理。

目前采用 Room 作为客户端业务数据的统一来源，网络请求主要用于更新数据库，再由 Room 返回的 Flow 更新页面。

```text
Compose → ViewModel → Repository → Ktor
                           ↓
                          Room
                           ↓ Flow
                         UiState
```

断网或者刷新失败时可以保留已经存下来的数据，并单独展示错误状态。页面不需要在 API 结果和缓存之间来回切换。

## 离线同步

缓存读取相对容易，离线修改则要处理额外的状态。比如用户没网时编辑了地址，直接更新 Room 后把待发送请求保存在内存里，App 退出后就会丢失这个请求。

这里使用事务型 Outbox。更新本地数据时，同时写入一条用于同步的命令，两项操作在一个数据库事务中完成。

```text
BEGIN
    更新本地地址
    写入 Outbox 命令
COMMIT
       ↓
唤醒同步协调器
       ↓
获取服务端回执
```

Outbox 中保存稳定的命令 ID、重试状态与版本信息，可以在重启后处理未完成的修改。服务端已执行命令但客户端没有收到回执时，需要根据命令 ID 进行幂等处理，避免重试造成重复执行。

版本冲突的逻辑也和具体业务相关。例如个人资料的版本只管理昵称、头像等编辑字段，不应将动态计算的积分或会员等级算进去，否则积分变化会影响编辑个人资料。

签到就不能直接在本地宣布成功并发放奖励，需要等服务端的权威结果。目前主要选择地址、个人资料和签到来实现同步，没有把所有 HTTP 请求都直接加入 Outbox。

## 同步触发

实时更新的设计是 WebSocket / Push 只发送变更提示，收到通知后由同步协调器通过 HTTP 拉取实际变更，更新 Room。

如果直接使用推送的数据写表，网络断开时漏掉了一条消息，就很难知道客户端已经落后。使用增量拉取以后，网络恢复、App 回到前台也可以触发同一个同步入口。不同平台的后台执行能力还需要单独适配。

## 目前完成情况

仓库中有共享客户端基础、认证、API 契约、数据访问、Room 持久化，以及部分地址、个人资料和签到的同步实现。服务端迁移了 Member、MP、Pay 等模块，客户端还没完整覆盖这些业务。

[迁移记录](https://github.com/hikaru-im/ruoyi-kmp/blob/main/docs/PROGRESS.md) 有 JVM、Android 的构建通过记录和部分服务端测试，iOS Framework 链接、模拟器运行与 XCTest 仍需要在 macOS/Xcode 下验证。

另外 Compose 客户端走的是 `/app-api/**`，使用最终用户会话，与 Web 管理端的接口和权限区分开。缓存和同步也需要按账号和租户隔离，避免换账号后旧请求更新了新账号的数据。

这个项目主要是作为后续开发的基础。后面有需要再逐个增加业务模块，离线操作也需要根据不同业务设计，暂不做所有管理端功能的跨端移植。

相关文档：[客户端架构](https://github.com/hikaru-im/ruoyi-kmp/blob/main/docs/CLIENT_ARCHITECTURE.md)、[客户端实现记录](https://github.com/hikaru-im/ruoyi-kmp/blob/main/docs/CLIENT_IMPLEMENTATION.md)、[App API 范围](https://github.com/hikaru-im/ruoyi-kmp/blob/main/docs/APP_API_SCOPE.md)。
