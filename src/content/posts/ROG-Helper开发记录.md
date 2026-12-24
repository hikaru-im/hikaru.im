---
title: '给幻15写一个 macOS 硬件控制工具：ROG-Helper 开发记录'
published: 2026-12-04
description: '从键盘背光、CPU 遥测到 ACPI 固件接口，记录 ROG 幻15 上的 macOS 硬件控制工具设计与实现。'
image: ''
tags: [ macOS, Hackintosh, Swift, ACPI, IOKit, ROG ]
category: 技术分享
draft: false
---

幻15装上 macOS 之后，华硕自己的硬件控制软件也就没办法用了。平时在 Windows 上可以用 Armoury Crate 或者比较轻量的 [G-Helper](https://github.com/seerge/g-helper) 调节键盘灯、切换性能档位、查看风扇转速。

想给 macOS 也做一个类似的工具，所以开了 [ROG-Helper](https://github.com/hikaru-im/ROG-Helper) 这个项目，目前主要适配我的 GA503QR。界面用 Swift 写，有菜单栏、控制面板，也提供了一个 CLI。

## 键盘灯

键盘背光可以走 HID，参考 [macRogAuraCore](https://github.com/4ndv/macRogAuraCore) 和 rogauracore 的实现，把厂商协议封装到 Swift 中，就能控制亮度、常亮和呼吸灯等模式。

这里需要注意设备状态。比如 App 记住了上次设置的亮度，机器重启之后，键盘灯的实际亮度可能已经变了。菜单栏和控制面板也需要读同一份状态。目前的做法是共享设备状态，写入后尽量再读一次设备，不能直接把本地配置显示为当前硬件状态。

CPU 的温度、频率、功耗等数据通过 AMDRyzenCPUPowerManagement 的用户客户端读取，和键盘灯是两套接口。

## 性能档位和风扇

这部分涉及 ACPI。华硕固件中的 AML（ACPI Machine Language）描述了设备以及控制方法，普通 Swift 应用不能直接调用任意 AML 方法。

为此新增了一个 C++ kext，叫 ROGACPIBridge。应用通过 IOKit 用户客户端调用 Bridge，再由 Bridge 执行对应的固件方法。开始只提供能力查询，后面加了性能档位、风扇转速以及厂家风扇曲线。

没有做成直接传 ACPI 方法名和原始参数的通用接口。用户态只能发起 Bridge 已经定义好的操作，内核侧还会核对 DSDT 指纹。不同型号甚至同一型号的不同 BIOS，固件行为可能都不一样。

需要管理员权限的操作交由独立 Helper 处理，因此整个 GUI 不用以 root 身份运行。Helper 会校验 App 的代码签名，App 重新构建之后需要重新配对。

## Fn 快捷键的 panic

在 0.2.4 中，Bridge 尝试使用异步通知将华硕的 ATK 事件传递给用户态。后来出现了内核 panic，调用栈中有 `ipc_port_release_send`。

[Bridge 的修复记录](https://github.com/hikaru-im/ROG-Helper/blob/main/Bridge/README.md) 里有详细的信息：用户客户端错误地释放了不属于自身的异步通知引用，最终导致崩溃。

0.2.5 移除了这条异步注册路径，暂时由用户态串行轮询 ATK 事件。驱动也单独暴露了轮询能力标识。这样各版本的客户端不会仅凭旧的事件标记去调用不兼容的接口。

## 风扇曲线

风扇曲线还有一些比较麻烦的细节。固件的设置方法返回成功，有时并不意味着 EC（嵌入式控制器）也成功执行了这次操作。没有可靠回读时，应用只能确认调用已经提交。

曲线写入前要检查参数数量、温度与百分比的范围以及顺序。之前尝试过一个比较复杂的校准方案，后来改为参考 G-Helper 的实现。旧的 [CALIBRATION-RECOVERY.md](https://github.com/hikaru-im/ROG-Helper/blob/main/CALIBRATION-RECOVERY.md) 只作为历史记录，不是现在的操作流程。

目前 `FanMaxStore` 中保存的最高观测转速主要用于界面显示百分比。它和发送到固件的风扇参数是分开的，界面上的 100% 也不代表实际风扇的物理极限。

## 目前的进度

目前上传的是 App 0.2.23（build 26）、Bridge 源码 0.2.6。仓库记录了 296 项 Swift 测试通过，还有 Bridge 协议与构建检查、App 签名和 Helper 安装预检。早期 Bridge 已有实机加载记录，0.2.6 在两个仓库的验证记录暂不完全一致，还需要进一步确认风扇写入、Fn 键和唤醒等实际表现。

构建 App 和运行测试的方法都放在 [README](https://github.com/hikaru-im/ROG-Helper) 里了。现在还只是针对 GA503QR 的工具，其他机器的固件需要重新验证。

OpenCore 配置单独维护在 [ROG-G15-GA503QR-Opencore](https://github.com/hikaru-im/ROG-G15-GA503QR-Opencore)。
