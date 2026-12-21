---
sidebar_key: "management-tools/flashfig"
sidebar_position: 9
title: "FlashFig"
description: "FlashFig 是一款 Windows 实用工具，可在数秒内通过二层网络传输 RouterOS 设置，从而快速、大批量地配置 MikroTik RouterBOARD 设备。它支持用于自动化预配置的 flash-boot 模式，并附带在较旧型号上启用该模式以及使用脚本的详细说明。"
tags:
  - 'flashfig'
source: https://manual.mikrotik.com/docs/management-tools/flashfig
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

FlashFig 是一款基于 Windows 的工具，专为批量配置 MikroTik RouterBOARD 而设计。它面向 MikroTik 分销商、互联网服务提供商以及其他需要快速向多台设备部署 RouterOS 配置的组织。

将 RouterBOARD 置于 flash-boot 模式，并在托管 FlashFig 的二层广播域内上电后，该应用程序会在大约三秒内将目标 RouterOS 配置文件传输到设备。因此，只需将每台 RouterBOARD 连接到同一个二层网络，并为启用了 FlashFig 的设备供电，即可同时批量配置路由器。

FlashFig 工具可从 MikroTik [下载](https://mikrotik.com/download) 页面下载。

所有自 2010 年 3 月起生产的 RouterBOARD 设备默认启用 FlashFig 模式。对于较旧的型号，可在 RouterBOARD 设置中将 [`boot-device`](/docs/cli-reference/system/routerboard/settings#boot-device) 设置为 `flash-boot` 或 `flash-boot-once-then-nand` 来激活 FlashFig：

```ros
/system/routerboard/settings/set boot-device=flash-boot-once-then-nand
# or
/system/routerboard/settings/set boot-device=flash-boot
```

:::info
每次由软件发起系统重置，或使用复位按钮重置路由器时，都会进入 flash boot 模式。  
如果在给路由器上电前按住复位按钮，则会使用备份 booter。
:::

在全新的 RouterBOARD 上，只有在首次用户成功登录或 FlashFig 尝试成功后，后续启动时才会禁用 FlashFig 模式，以避免日后发生不必要的重新配置。要在同一台路由器上再次使用 FlashFig，需要在 RouterBOARD 设置中启用 **flash-boot**（配置更改成功后或一旦有用户登录到板卡，该设置会恢复为 NAND）。

如果之后使用了 RouterOS 的 *reset-configuration* 命令（或通过复位按钮重置配置），则会加载 FlashFig 配置。要永久覆盖，请使用 Netinstall 过程并勾选 *Apply default configuration*，或在基于 Linux 的命令行中使用 *-r* 标志。

从 RouterOS/FlashFig 7.22 开始，可以使用 Mode 脚本配置 **device-mode**、**protected-routerboot** 及其他设置。Mode 脚本会在任何自定义或默认配置脚本之前执行。执行完成后，该脚本会自动从设备中移除。如果该脚本修改了 device-mode，设备会在执行后立即重启。

你可以在 MikroTik YouTube 频道上观看 FlashFig [视频教程](https://www.youtube.com/watch?v=gticPeOdN54)。

## FlashFig 示例 {#flashfig-example}

以下是一个分步示例，演示如何使用 FlashFig 流程将选定的 MikroTik RouterOS 配置应用到“出厂全新”的 RouterBOARD 上。

### 要求 {#requirements}

Windows 计算机必须配备以下端口，并包含以下文件：

- 可用的以太网端口。
- 有效的 *Config* 和/或 *Mode* 脚本文件，包含与[导出/导入文件](/docs/getting-started/configuration-management#import-a-configuration)类似的 MikroTik RouterOS 配置。除有效的 MikroTik RouterOS CLI 命令外，还可以使用只读变量 *$defconfPassword* 和 *$defconfWifiPassword* 重新应用出厂密码；
- 始终使用从[下载](https://mikrotik.com/download)页面获取的最新版 FlashFig 程序。
- RouterBOARD 必须处于 flash-boot 模式。如果这是首次启动，则无需执行任何操作。

:::info
请注意文本编辑器对 CR/LF 字符的处理方式，并在使用 FlashFig 应用配置之前，先在相同版本的 RouterOS 上正常应用该配置并测试其没有错误，因为运行时错误不可见！
:::

### 准备工作 {#preparation}

#### Windows 计算机 {#windows-computer}

- 运行 FlashFig。
- 准备 *Config* 和/或 *Mode* 脚本 **.rsc** 文件。*Config* 和/或 *Mode* 脚本文件是[普通/导入文件](/docs/getting-started/configuration-management#import-a-configuration)，可接受有效的 MikroTik RouterOS CLI 命令。可以使用任何纯文本编辑器创建 .rsc 文件，例如 Notepad、Notepad++ 或纯文本模式下的 TextEdit。Microsoft Word 等文字处理软件会添加 RouterOS 无法读取的格式。

例如，以下 `config.rsc` 文件在 ether1 上添加 DHCP Client 并设置系统标识：

```ros
/ip/dhcp-client/add interface=ether1
/system/identity/set name="Router"
```

- 分配 **Boot Client Address**，该地址应位于*与计算机以太网接口上配置的子网相同的子网*内。

![FlashFig window with the Boot Client Address field and an empty Scripts list](/img/459f357dafb12f62.png)

- **浏览** *Config* 和/或 *Mode* 脚本的 **.rsc** 文件

![Select RouterOS Script dialog with config.rsc and mode.rsc selected](/img/5b58ab491c2a5392.png)

- 选中 *Config* 脚本文件并 **选择 Config**，选中 *Mode* 脚本文件并 **选择 Mode**。

![FlashFig Scripts list with config.rsc as the config script and mode.rsc as the mode script](/img/3f5383fa37a24c0f.png)

启用 FlashFig 服务器。现在即可进行 FlashFig。当 RouterBOARD 使用配置为 **flash-boot** 或 **flash-boot-once-then-nand** 的 boot-device 上电时，网络中的任意 RouterBOARD 都会执行 FlashFig。

![FlashFig window with the Active indicator green after Activate](/img/1a7ee92b57c059e9.png)

#### RouterBOARD

- 默认情况下，每台 RouterBOARD 出厂时都启用了 FlashFig 模式，这意味着 RouterBOARD 上**无需配置**。

- 如果路由器上未启用 FlashFig，请使用 WinBox/Console 访问 RouterBOARD，并将 boot-device 改为 *flash-boot* 或 *flash-boot-once-then-nand*：

```ros
/system/routerboard/settings/set boot-device=flash-boot
```

或者，对于单次启动 flash-boot，使用更合适的选项：

```ros
/system/routerboard/settings/set boot-device=flash-boot-once-then-nand
```

路由器现已准备好用于 FlashFig。

#### 连接 {#connect}

将 RouterBOARD 的 ***Boot*** 端口与 FlashFig 计算机连接到同一局域网。

#### 运行 FlashFig {#run-flashfig}

- 为 RouterBOARD 接通电源。
- 在 FlashFig 程序中检查状态。

![FlashFig Messages list with a Flashfigged entry for a router](/img/2d128f6e3034cca9.png)

Messages 日志显示“Flashfigged”，并且 RouterBOARD 反复发出字符“/”的摩尔斯电码音（“\_..\_.”并闪烁 LED）——现在可以安全地拔掉电源 / 关闭路由器：

- FlashFig **配置**已应用到 RouterBOARD，它已**准备就绪**，可使用此新配置投入生产。

## 故障排除 {#troubleshooting}

### FlashFig 无法找到路由器 {#flashfig-can-not-find-a-router}

如果 PC 与路由器之间还有其他设备（路由器或交换机），请确保该设备满足以下条件：

- DHCP server 已禁用。
- 如果使用的端口位于网桥中，请将网桥的 *protocol-mode* 设置为 *none*。
- 所用端口的 HW-offload 已禁用。

### FlashFig 找到路由器，但未执行刷机（无 TFTP 请求） {#flashfig-finds-a-router-flashing-is-not-done-no-tftp-request}

确保运行 FlashFig 的计算机仅有一个网络接口处于活动状态。

### FlashFig 已完成，但配置未应用 {#flashfig-is-done-but-a-configuration-is-not-applied}

如果所有步骤均已成功执行，但 .rsc 文件中的 RouterOS 配置未应用，请将[启动延迟](/docs/getting-started/configuration-management#startup-delay)添加到 \*.rsc 配置文件中。原因可能是配置脚本在所有接口启动完成之前就已执行。

### 闪存空间不足，已忽略 {#not-enough-flash-space-ignoring}

当配置文件大于最大大小 4000 字节时，FlashFig 会显示此消息。
