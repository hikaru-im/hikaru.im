---
title: '将 Sunshine 游戏串流主机移植到 Android 的探索'
published: 2026-03-31
description: '探索使用 Android NDK、MediaProjection、MediaCodec 和 JNI 复用 Sunshine 原生串流协议的方式，以及平台适配尚未解决的问题。'
image: ''
tags: [ Android, Sunshine, Moonlight, JNI, C++, MediaCodec ]
category: 技术分享
draft: false
---

平时 Sunshine 配合 Moonlight 都是把电脑的画面串流到手机。我想反过来，把 Android 手机作为串流主机，将手机上的游戏画面传给其他设备。

已有的 Sunshine 是 C++ 实现，Moonlight 的协议也不需要重新写一遍，先尝试直接复用上游。项目放在 [Sunshine-for-Android](https://github.com/hikaru-im/Sunshine-for-Android)，当前还没有完成完整的串流测试。

## Android 平台适配

Android 底层使用 Linux 内核，可以用 NDK 编译 C++ 代码，但 Sunshine 的屏幕捕获、视频编码、音频、输入控制和网络接口都依赖操作系统。

工程采用 Kotlin + C++，HTTP、RTSP、加密和串流协议部分尽量沿用 Sunshine；屏幕录制、硬件编码、服务管理和用户交互放在 Android 侧，通过 JNI 连接。

### MediaProjection + MediaCodec

Android 可以通过 [MediaProjection](https://developer.android.com/media/grow/media-projection) 在用户授权后录制屏幕。我考虑的是直接利用 MediaCodec 的 Surface 输入，避免把每一帧原始画面读回内存。

一帧 1080p RGBA 图像大约 8.3 MB，60 帧是近 500 MB/s 的原始数据。即使还没有网络传输，如果全部在 CPU 中复制一遍也很浪费。

```text
屏幕 → MediaProjection / VirtualDisplay
                   ↓
            MediaCodec Surface
                   ↓
         H.264 / HEVC 编码帧
                   ↓ JNI
         Sunshine 视频包队列
```

在 [CaptureManager.kt](https://github.com/hikaru-im/Sunshine-for-Android/blob/b6f7c73c/app/src/main/java/im/hikaru/sunshine/CaptureManager.kt) 中，先配置编码器的分辨率、帧率和码率，再把创建的输入 Surface 交给 VirtualDisplay。当 MediaCodec 有编码输出时，读取数据到 ByteArray 并通过 JNI 传到原生侧。这样可以避免逐帧处理原始像素，编码后仍有数据复制，并非全链路零拷贝。

解码器配置数据和普通视频帧也要分开处理。当前实现会保存编码配置，并在关键帧前附加配置数据。

### JNI 与服务

Sunshine 原生层收到串流请求时，将尺寸、帧率、码率等参数回调给 Kotlin。Android 完成用户授权、创建 MediaProjection 和编码器后，再通过 JNI 把编码帧交给原生层。

[android_video.cpp](https://github.com/hikaru-im/Sunshine-for-Android/blob/b6f7c73c/app/src/main/cpp/platform/android_video.cpp) 负责将数据包装成 Sunshine 的视频包，送入 `mail::video_packets` 队列。

应用层通过前台服务管理录屏和原生服务。用户可能取消授权、关闭服务或切换应用，所以结束时要释放录屏、编码及回调资源。当前 C++ 侧还使用了全局会话数据，重复连接和多个客户端之间的行为需要验证。

### 网络与构建

局域网服务发现使用 Android 的 NsdManager。配对请求通过 JNI 传给界面，再将用户输入的 PIN 交回原生服务处理，协议和认证逻辑仍使用 Sunshine 自带的实现。

网络标识也有一点差异。上游使用 ioctl 查询网卡 MAC 地址，现在加了一层 Android 网络信息桥接，取不到硬件地址时暂时使用由本地地址推导的伪 MAC，网络切换后可能改变，还需要测试。

原生库使用 NDK + CMake 构建。目前 CMake 纳入 Sunshine 的 HTTP、RTSP、串流、密码学等源文件，以及 OpenSSL、Boost、Opus 等依赖，另外补了 Android 的平台实现和一部分占位接口以解决编译问题。

源码：[CMakeLists.txt](https://github.com/hikaru-im/Sunshine-for-Android/blob/b6f7c73c/app/src/main/cpp/CMakeLists.txt)。

## 尚未完成的部分

音频目前还没有真正实现采集，[android_audio.cpp](https://github.com/hikaru-im/Sunshine-for-Android/blob/b6f7c73c/app/src/main/cpp/platform/android_audio.cpp) 是占位实现。输入也比较麻烦，普通 Android 应用没有权限向其他应用任意注入键鼠或手柄事件，[android_input.cpp](https://github.com/hikaru-im/Sunshine-for-Android/blob/b6f7c73c/app/src/main/cpp/platform/android_input.cpp) 中大部分接口仍待实现。

目前实现了视频采集和编码数据向原生队列的传递，还没有验证 Moonlight 是否能够稳定解码显示，也没有延迟、功耗等实测数据。

如果后面继续做，可以先弄通单客户端 H.264 视频链路，然后再考虑音频、输入和设备兼容性。

相关提交：[b6f7c73c](https://github.com/hikaru-im/Sunshine-for-Android/commit/b6f7c73c)，上游项目：[Sunshine](https://github.com/LizardByte/Sunshine)。
