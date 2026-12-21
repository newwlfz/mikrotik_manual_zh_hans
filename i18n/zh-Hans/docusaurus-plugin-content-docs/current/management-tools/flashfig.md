---
sidebar_key: "management-tools/flashfig"
sidebar_position: 9
title: "FlashFig"
description: "FlashFig 是一款 Windows 实用工具，可在数秒内通过二层网络传输 RouterOS 设置，从而快速、大批量地配置 MikroTik RouterBOARD 设备。它支持用于自动化预配置的 flash-boot 模式，并附带在较旧型号上启用该模式以及使用脚本的详细说明。"
tags:
  - 'flashfig'
source: https://manual.mikrotik.com/docs/management-tools/flashfig
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

FlashFig 是一款用于批量配置 MikroTik RouterBOARD 的 Windows 实用工具。它面向 MikroTik 分销商、互联网服务提供商以及其他需要快速向大量设备部署 RouterOS 配置的组织。

当处于 flash-boot 模式的 RouterBOARD 在包含 FlashFig 的二层广播域中通电时，FlashFig 会在约三秒内将目标 RouterOS 配置文件传输到该设备。要同时为一批路由器执行配置，请将每台 RouterBOARD 连接到同一个二层网络并为设备通电。

从 MikroTik [Downloads](https://mikrotik.com/download) 页面下载 FlashFig 实用工具。[Netinstall 软件包](../getting-started/installation-and-upgrade/netinstall/netinstall-package.md#flashfig-with-the-netinstall-package)也包含 FlashFig 功能，因此 RouterOS 路由器也可以充当 FlashFig。

自 2010 年 3 月起生产的所有 RouterBOARD 设备默认启用 FlashFig 模式。对于较旧的型号，请在 RouterBOARD 设置中将 [`boot-device`](../cli-reference/system/routerboard/settings.md#boot-device) 设置为 `flash-boot` 或 `flash-boot-once-then-nand` 以启用 FlashFig：

```ros
/system/routerboard/settings/set boot-device=flash-boot-once-then-nand
# or
/system/routerboard/settings/set boot-device=flash-boot
```

:::info
每次从软件发起的系统重置，或使用复位按钮重置路由器时，都会启动 flash boot 模式。
如果在路由器上电前按住复位按钮，则使用备用 booter。
:::

在全新的 RouterBOARD 上，只有在首次成功登录用户或首次成功尝试 FlashFig 之后，后续启动才会禁用 FlashFig 模式，以避免之后发生不必要的重新配置。要在同一台路由器上再次使用 FlashFig，请在 RouterBOARD 设置中再次将 `boot-device` 设置为 `flash-boot`。成功更改配置后，或任何用户登录到该板卡后，此设置会恢复为 NAND。

如果之后使用 RouterOS 的 `reset-configuration` 命令（或使用复位按钮重置配置），则会加载 FlashFig 配置。要永久覆盖该配置，请使用 [Netinstall](../getting-started/installation-and-upgrade/netinstall.md) 重新安装设备并启用 **Apply Default Config**，或使用 Linux 命令行版本的 `-r` 标志。

使用 Mode 脚本，可以配置 [device-mode](../system-information-and-utilities/device-mode.md)、protected-routerboot 和其他设置。Mode 脚本在任何自定义或默认配置脚本之前运行。脚本运行结束后，会自动从设备中删除。如果脚本更改了设备模式，设备会在脚本运行后立即重启。

可在 MikroTik YouTube 频道观看 FlashFig [视频教程](https://www.youtube.com/watch?v=gticPeOdN54)。

## FlashFig 示例 {#flashfig-example}

本分步示例使用 FlashFig 将选定的 RouterOS 配置应用到出厂的全新 RouterBOARD。

### 准备工作 {#before-you-begin}

需要准备：

- 一台具有可用以太网端口的 Windows 计算机。
- 一个包含 RouterOS 命令的有效 *Config* 或 *Mode* 脚本文件（或两者皆有），类似[导出/导入文件](../getting-started/configuration-management.md#import-a-configuration)。除了有效的 RouterOS CLI 命令外，脚本还可使用只读变量 `$defconfPassword` 和 `$defconfWifiPassword` 重新应用出厂密码。
- 从[下载](https://mikrotik.com/download)页面获取的最新版 FlashFig 程序。务必使用最新版本。
- 处于 flash-boot 模式的 RouterBOARD。首次启动时无需进行任何操作。

:::info
检查文本编辑器如何处理 CR/LF 字符。在使用 FlashFig 应用配置之前，先在相同版本的 RouterOS 上不使用 FlashFig 应用该配置，并确认其中没有错误，因为 FlashFig 不会显示运行时错误！
:::

### 准备 Windows 计算机 {#prepare-the-windows-computer}

- 运行 FlashFig。
- 准备 *Config* 或 *Mode* 脚本 **.rsc** 文件（或两者）。*Config* 或 *Mode* 脚本文件是普通的[导入文件](../getting-started/configuration-management.md#import-a-configuration)，可接受有效的 RouterOS CLI 命令。使用任意纯文本编辑器创建 .rsc 文件，例如记事本、Notepad++，或以纯文本模式运行的 TextEdit。Microsoft Word 等文字处理软件会添加 RouterOS 无法读取的格式。

  例如，以下 `config.rsc` 文件在 ether1 上添加 DHCP Client 并设置系统标识：

  ```ros
  /ip/dhcp-client/add interface=ether1
  /system/identity/set name="Router"
  ```

- 输入 **Boot Client Address**。该地址必须与*计算机以太网接口上配置的地址位于同一子网*。

  ![FlashFig window with Boot Client Address 192.168.88.50, an empty Scripts list and the Activate button unavailable](/img/459f357dafb12f62.png)

- 选择 **Browse**，然后选择 *Config* 或 *Mode* 脚本 **.rsc** 文件（或两者都选）。

  ![Select RouterOS Script dialog with config.rsc and mode.rsc selected](/img/5b58ab491c2a5392.png)

- 高亮选中 *Config* 脚本文件并选择 **Select Config**。高亮选中 *Mode* 脚本文件并选择 **Select Mode**。

  ![FlashFig Scripts list with config.rsc as the config script and mode.rsc as the mode script](/img/3f5383fa37a24c0f.png)

- 选择 **Activate** 启动 FlashFig 服务器。FlashFig 现在会配置网络中所有已通电且 `boot-device` 设置为 `flash-boot` 或 `flash-boot-once-then-nand` 的 RouterBOARD。

  ![FlashFig window with the Active indicator green and the Disable button after Activate](/img/1a7ee92b57c059e9.png)

### 准备 RouterBOARD {#prepare-the-routerboard}

- 默认情况下，出厂时每台 RouterBOARD 都启用了 FlashFig 模式，因此 RouterBOARD 上**无需任何配置**。
- 如果路由器上未启用 FlashFig，请使用 WinBox 或控制台访问 RouterBOARD，并将 `boot-device` 更改为 `flash-boot` 或 `flash-boot-once-then-nand`：

  ```ros
  /system/routerboard/settings/set boot-device=flash-boot
  ```

  或者，更推荐仅在一次启动中使用 flash-boot：

  ```ros
  /system/routerboard/settings/set boot-device=flash-boot-once-then-nand
  ```

路由器现已准备好用于 FlashFig。

### 连接 {#connect}

将 RouterBOARD 的 ***Boot*** 端口和运行 FlashFig 的计算机连接到同一个局域网。

### 运行 FlashFig {#run-flashfig}

- 为 RouterBOARD 接通电源。
- 在 FlashFig 程序中检查状态。

![FlashFig Messages list with a Flashfigged entry for an RB750Gr4](/img/2d128f6e3034cca9.png)

Messages 日志显示“Flashfigged”，RouterBOARD 会反复发出字符“/”的摩尔斯电码（`_.._.`）蜂鸣声并闪烁 LED。现在可以拔下路由器电源或将其关机：

- FlashFig **配置**已应用到 RouterBOARD，路由器已使用此新配置**准备就绪**，可投入生产。

## 故障排除 {#troubleshooting}

### FlashFig 无法找到路由器 {#flashfig-cannot-find-the-router}

如果 PC 与路由器之间还有另一台设备（路由器或交换机），请确保该设备满足以下条件：

- DHCP Server 已禁用。
- 如果所用端口位于网桥中，则该网桥的 `protocol-mode` 设置为 `none`。
- 所用端口的硬件卸载已禁用。

### FlashFig 能找到路由器，但未执行刷写（无 TFTP 请求） {#flashfig-finds-the-router-but-flashing-is-not-done-no-tftp-request}

确保运行 FlashFig 的计算机只有一个活动网络接口。

### FlashFig 已完成，但配置未生效 {#flashfig-is-done-but-the-configuration-is-not-applied}

如果所有步骤均成功，但 .rsc 文件中的 RouterOS 配置未生效，请向 .rsc 配置文件添加[启动延迟](../getting-started/configuration-management.md#startup-delay)。配置脚本可能会在所有接口就绪之前运行。

### 闪存空间不足，已忽略 {#not-enough-flash-space-ignoring}

当配置文件大于最大大小 4000 字节时，FlashFig 会显示此消息。
