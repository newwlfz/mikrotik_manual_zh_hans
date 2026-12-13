---
title: "FlashFig"
description: "FlashFig 是一款 Windows 实用工具，可通过二层网络在数秒内传输 RouterOS 设置，从而快速、大批量地配置 MikroTik RouterBOARD。它支持 flash-boot 模式以实现自动化配置，并附有在旧型号上启用该模式及使用脚本的详细说明。"
tags:
  - 'flashfig'
source: https://manual.mikrotik.com/docs/7.24/management-tools/flashfig
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T18:29:08.857Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

### 描述 {#description}

FlashFig 是一款基于 Windows 的工具，用于对 MikroTik RouterBOARD 进行大批量配置。它供 MikroTik 经销商、互联网服务提供商以及其他需要快速将 RouterOS 配置部署到多台设备的组织使用。

当 RouterBOARD 进入 flash-boot 模式，并在运行 FlashFig 的二层广播域内通电时，该应用程序会在约三秒内将目标 RouterOS 配置文件传输到设备。因此，只需将每台 RouterBOARD 连接到同一二层网络，并为启用了 FlashFig 的设备供电，即可同时配置一批路由器。

FlashFig 工具可从 MikroTik [下载](https://mikrotik.com/download) 页面下载。

自 2010 年 3 月起生产的所有 RouterBOARD 设备默认启用 FlashFig 模式。对于较旧的型号，可通过 [RouterBOARD](/docs/hardware/routerboard#settings) 设置将 *boot-device* 设为 `flash‑boot` 或 `flash‑boot‑once‑then‑nand`，也可使用 RouterOS 控制台命令：*`/system/routerboard/settings/set boot-device=flash-boot-once-then-nand`* 或 *`/system/routerboard/settings/set boot-device=flash-boot`* 来启用 FlashFig。

:::info
从 RouterOS/RouterBOOT **v7.16** 开始，每次由软件发起的系统重置后，都会以与出厂时相同的方式启用 Flash 启动模式。使用复位按钮重置路由器时也会启用同样的模式（需要 bootloader 版本 v7.16 或更高）。
请注意，如果在路由器上电前按住复位按钮，则会使用备用 booter。此时备用 booter 固件（出厂时安装）也必须为 v7.16 或更高版本。
:::

全新 RouterBOARD 上的 FlashFig 模式，只有在首次成功用户登录或成功尝试 FlashFig 之后，才会在后续启动时被禁用，以避免日后发生非预期的重新配置。若要在同一台路由器上再次使用 FlashFig，需要在 [RouterBOARD](/docs/hardware/routerboard#settings) 设置中启用 **flash-boot**（在成功更改配置后，或任何用户登录到该板之后，该设置将恢复为 NAND）。

如果之后使用了 RouterOS 的 *reset-configuration* 命令（或通过复位按钮重置配置），则会加载 FlashFig 配置。要永久覆盖，请使用 Netinstall 过程并勾选 *Apply default configuration*，或在基于 Linux 的命令行中使用 *-r* 标志。

从 RouterOS/FlashFig 7.22 开始，可使用 Mode script 配置 **device‑mode**、**protected‑routerboot** 及其他设置。Mode script 会在任何自定义或默认配置脚本之前执行。执行完成后，该脚本会自动从设备中删除。如果该脚本修改了 device-mode，设备将在执行后立即重启。

你可以在 MikroTik YouTube 频道上观看 FlashFig [视频教程](https://www.youtube.com/watch?v=gticPeOdN54)。

### FlashFig 示例 {#flashfig-example}

以下是一个分步示例，演示如何使用 FlashFig 流程将选定的 MikroTik RouterOS 配置应用到“出厂全新”的 RouterBOARD 上。

##### 前提条件 {#requirements}

Windows 计算机必须配备以下端口，并包含以下文件：

- 可用的以太网端口。
- 有效的 *Config* 和/或 *Mode* 脚本文件，其中包含类似于[导出/导入文件](/docs/getting-started/configuration-management#configuration-export-and-import)的 MikroTik RouterOS 配置。除了有效的 MikroTik RouterOS CLI 命令外，还可以使用只读变量 *$defconfPassword* 和 *$defconfWifiPassword* 重新应用出厂密码；
- 始终使用 [下载](https://mikrotik.com/download) 页面提供的最新 FlashFig 程序。
- RouterBOARD 必须处于 flash-boot 模式。如果是首次启动，则无需执行任何操作。

:::info
注意文本编辑器对 CR/LF 字符的处理方式，并在通过 FlashFig 应用之前，先在相同版本的 RouterOS 上正常应用该配置并测试其没有错误，因为运行时错误将不可见！
:::

##### Pre-Configuration

###### Windows 计算机 {#windows-computer}

- 运行 FlashFig。
- 准备 *Config* 和/或 *Mode* 脚本的 **.rsc** 文件。*Config* 和/或 *Mode* 脚本文件是[常规/导入文件](/docs/getting-started/configuration-management#configuration-export-and-import)，它接受有效的 MikroTik RouterOS CLI 命令。可以使用任意文本编辑器程序（Notepad、Notepad++、Text Editor、TextEdit、Microsoft Word、OpenOffice Writer）创建 .rsc 文件。

![](/img/9ac639cc13e6d13c.png)

- 分配 **Boot Client Address**，该地址应位于*与计算机以太网接口上配置的子网相同的子网*内。

![](/img/459f357dafb12f62.png)

- **浏览** *Config* 和/或 *Mode* 脚本的 **.rsc** 文件

![](/img/5b58ab491c2a5392.png)

- 选中 *Config* 脚本文件并 **选择 Config**，选中 *Mode* 脚本文件并 **选择 Mode**。

![](/img/3f5383fa37a24c0f.png)

- 激活 FlashFig 服务器。现在即可开始 FlashFig。注意：当任何 RouterBOARD 上电且 boot-device 配置为 **flash-boot** 或 **flash-boot-once-then-nand** 时，它都会在网络中被 FlashFig。

![](/img/1a7ee92b57c059e9.png)

##### RouterBOARD

- 默认情况下，每台 RouterBOARD 出厂时都启用了 FlashFig 模式，这意味着 RouterBOARD 上**无需配置**。

- 如果路由器上未启用 FlashFig，请通过 WinBox/Console 访问 RouterBOARD，并将 [boot-device](/docs/hardware/routerboard#settings) 改为 *flash-boot* 或 *flash-boot-once-then-nand*：

```ros
/system/routerboard/settings/set boot-device=flash-boot
```

或者，对于单次启动 flash-boot，使用更合适的选项：

```ros
/system/routerboard/settings/set boot-device=flash-boot-once-then-nand
```

路由器现已准备好用于 FlashFig。

##### 连接 {#connect}

将 RouterBOARD 的 ***Boot*** 端口与 FlashFig 计算机连接到同一局域网。

##### 运行 FlashFig {#run-flashfig}

- 为 RouterBOARD 接通电源。
- 在 FlashFig 程序中检查状态。

![](/img/2d128f6e3034cca9.png)

消息日志显示“Flashfigged”，并且 RouterBOARD 应反复发出字符“/”的摩尔斯电码提示音（“\_..\_.”并闪烁 LED）——现在可以安全地拔下路由器电源 / 关闭路由器电源：

- FlashFig **配置**已应用到 RouterBOARD，它已**准备就绪**，可使用此新配置投入生产。

### 故障排除 {#troubleshoot}

#### FlashFig 无法找到路由器 {#flashfig-can-not-find-a-router}

如果 PC 与路由器之间还有其他设备（路由器或交换机），请确保该设备满足以下条件：

- DHCP server 已禁用。
- 如果使用的端口位于网桥中，请将网桥的 *protocol-mode* 设置为 *none*。
- 所用端口的 HW-offload 已禁用。

#### FlashFig 找到路由器，但未完成刷机（无 TFTP 请求） {#flashfig-finds-a-router-flashing-is-not-done-no-tftp-request}

确保运行 FlashFig 的计算机仅有一个网络接口处于活动状态。

#### FlashFig 已完成，但未应用配置 {#flashfig-is-done-but-a-configuration-is-not-applied}

如果所有步骤均已成功执行，但 .rsc 文件中的 RouterOS 配置未应用，请将[启动延迟](/docs/getting-started/configuration-management#startup-delay)添加到 \*.rsc 配置文件中。原因可能是配置脚本在所有接口启动完成之前就已执行。

#### 闪存空间不足，已忽略 {#not-enough-flash-space-ignoring}

FlashFig 配置的最大文件大小可达 4000 字节，否则程序将返回上述错误。
