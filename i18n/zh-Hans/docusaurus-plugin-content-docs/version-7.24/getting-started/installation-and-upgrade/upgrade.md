---
title: "升级"
description: "本页介绍 MikroTik 设备的 RouterOS 升级流程，涵盖通过发布分支（Long term、Stable、Testing、Development）进行的自动更新、通过 WinBox/WebFig/FTP 进行的手动升级，以及引导程序（bootloader）升级建议。文中还说明版本编号规则、更新工作流程，以及针对关键安全步骤的故障排除警告。"
tags:
  - 'upgrade'
  - 'release-chains'
source: https://manual.mikrotik.com/docs/7.24/getting-started/installation-and-upgrade/upgrade
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T11:39:08.886Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "升级"
---

MikroTik 设备已预装 RouterOS，因此通常无需安装；但在裸机 x86 PC 或虚拟机上通过 CHR 镜像安装 RouterOS 的情况除外。对于已安装的设备，升级过程十分简单。

## 版本编号 {#version-numbering}

当使用句点分隔序列时，RouterOS 版本号按序列依次编号；该句点*不*代表小数点，各序列也*不*具有位值意义。例如，标识 2.5 并不表示“二点五”或“到版本三的一半”；它表示第二个一级修订版中的第五个二级修订版。因此 v5.2 比 v5.18 旧，而 v5.18 更新。

RouterOS 版本通过多个“发布链”发布：Long term、Stable、Testing 和 Development。升级 RouterOS 时，您可以选择要从哪个发布链安装新软件包：

- **Long term**：极少发布，仅包含最关键的问题修复。同一版本号分支内的升级不包含新功能。当 **Stable** 版本已发布一段时间且看起来足够稳定时，它会被提升到 Long term 分支，替换较旧的版本，而被替换的版本随后移入归档。这样便会持续引入新功能。
- **Stable**：每隔几个月发布一次，包含所有经过测试的新功能和修复。
- **Testing**：每隔几周发布一次，仅经过基本的内部测试，不应在生产环境中使用。
- **Development**：按需发布。包含原始更改，供软件爱好者测试新功能。

<center>![](/img/f71534dc9d81988a.webp)</center>

## 标准升级 {#standard-upgrade}

软件包升级功能由路由器通过 HTTPS（自 v7.23 起）连接到 MikroTik 下载服务器，并检查所选发布通道中是否有更新的 RouterOS 版本。也可以将通道更改为提供更旧但更稳定版本的通道，从而使用该菜单进行降级。请注意，该功能从路由器发起连接，而不是从你的计算机，因此路由器本身需要具备到 MikroTik 服务器的 HTTPS 连接能力。请确保位于该路由器前方的任何防火墙都允许 TCP 端口 443。

在 QuickSet 或 System → Packages 菜单中点击 *Check for Updates* 按钮后，将打开 *Check for Updates* 窗口，显示当前变更日志或最新变更日志（如果存在较新版本）。如果有较新版本可用，将出现 *Download* 和 *Download&Install* 按钮。点击 *Download* 会下载最新版本（需要手动重启设备），而点击 *Download&Install* 会开始下载，并在下载成功后自动重启设备。

提供的版本取决于所选的发布通道。可能并非所有版本都可用。使用 check-for-updates 方式时，无法从较旧版本一步升级到最新版本。例如，如果运行的是 RouterOS v6.x，即使选择了名为“Upgrade”的大版本升级通道，可用版本也只会显示为 v7.12.1。必须先升级到该中间版本，之后通道中才会提供较新的版本。该中间步骤也可以通过 check for updates 完成；只需在首次更新到中间版本后重复执行 check for updates。

如果安装了自定义软件包，下载器会考虑这一点，并下载所有必需的软件包。

:::warning
强烈建议在 RouterOS 更新后升级引导加载程序。要升级引导加载程序，请在 CLI 中执行 [`/system/routerboard/upgrade`](/docs/cli-reference/system/routerboard/upgrade) 命令，然后重启。或者，进入 GUI 的 System → RouterBOARD 菜单，单击“Upgrade”按钮，然后重启设备。
:::

可在系统调度器中运行脚本，以**自动执行**升级过程。该脚本会向 MikroTik 升级服务器查询新版本。如果收到的响应为“New version is available”，脚本随后会执行下面的升级命令。重要提示：如果首次在较旧版本上运行此操作，将不会生效。它可能不会将最新版本视为可用版本；如果运行的是 v6.x，必须先手动选择“Upgrade”通道，以大版本升级方式升级到 v7.12.1 中间版本，之后升级通道中才会显示较新的 v7 版本。

```ros
/system/package/update/check-for-updates
:delay 3s;
:if ( [/system/package/update get status] = "New version is available") do={ /system/package/update/install }
```

## 手动升级 {#manual-upgrade}

可通过以下方式升级 RouterOS：

- WinBox – 将文件拖放到 Files 菜单。
- WebFig - 从 Files 菜单上传文件。
- FTP - 将文件上传到根目录。

:::warning
强烈建议在升级 RouterOS 后升级 bootloader。要升级 bootloader，请在 CLI 中执行 [`/system/routerboard/upgrade`](/docs/cli-reference/system/routerboard/upgrade) 命令，然后重启设备。或者，在 GUI 中导航到 System → RouterBOARD 菜单，点击“Upgrade”按钮，然后重启设备。

**警告：** 无法通过串口线升级 RouterOS。使用此方法仅可升级 [RouterBOOT](/docs/getting-started/installation-and-upgrade/routerboot#simple-upgrade)。
:::

### 手动升级过程 {#manual-upgrade-process}

- 访问 [www.mikrotik.com](http://www.mikrotik.com) 并前往 Software 页面，然后选择已安装 RouterOS 的系统的架构（系统架构可在 System → Resource 中查看）。
- 下载 **routeros *(main)*** 以及设备上已安装的额外软件包。
- 使用前面提到的任一方法将软件包上传到设备。

如果需要跳过某个特定软件包的升级，或某个软件包文件已不可用，请使用 [`/system/package/update/install ignore-missing`](/docs/cli-reference/system/package/update/install) 跳过缺失的软件包。

#### 使用 WinBox {#using-winbox}

选择系统类型，然后下载升级包。使用 WinBox 连接到路由器。用鼠标选中已下载的文件，并将其拖到 Files 菜单中。如果已存在某些文件，请确保将升级包放在根菜单中，而不是放在 hotspot 文件夹内！上传将开始。

<center>![](/img/0dc7b4abcd83694c.webp)</center>

完成后，重启设备。新的版本号将显示在 WinBox 标题栏和 Packages 菜单中。

#### 使用 S/FTP {#using-sftp}

- 打开常用的 S/FTP 程序，选择升级包，并将其上传到路由器。
- 如需检查，可以确认文件是否已成功传输到路由器（可选）。

```ros
[admin@MikroTik] >/file/print
Columns: NAME, TYPE, SIZE, CREATION-TIME
#  NAME                  TYPE       SIZE     CREATION-TIME       
0  routeros-7.9-arm.npk  package    13.0MiB  2023-05-18 16:16:18
1  pub                   directory           2022-11-04 11:22:19
2  ramdisk               directory           1970-01-01 03:00:24
```

- 重启路由器以开始升级过程。

```ros
[admin@MikroTik] >/system/reboot
Reboot, yes? [y/N]: y

```

- 重启后，路由器将更新至最新版本，可在以下菜单中查看：

```ros
/system/package/print

```

- 如果路由器未正确升级，请务必检查 **log**

```ros
/log/print without-paging

```

## RouterOS 本地升级 {#routeros-local-upgrade}

你可以通过在一台已具备所有所需软件包的设备上使用 [`/system/package/local-update`](/docs/cli-reference/system/package) 工具，来升级本地网络中的一台或多台 MikroTik 路由器。以下是一个包含 3 台路由器的简单示例（相同方法也适用于路由器数量不受限制的网络）：

- 在主路由器上，将所需软件包放到 Files 菜单下：

<center>![](/img/33416bc0f10bc51a.webp)</center>

**Optional**, you can set a mirror device between the main ones, if not needed, skip this step:

- 选择 Local Package Sources 并启用 Mirror device。将 Primary Server 设置为软件包所在位置，即 10.155.136.50。Check Interval 的**最小值**可设置为 00:07:12，此时设备将使用 Winbox 连接到主设备并检查软件包。  
  如果有新的软件包可用，它将开始下载；请注意，下载过程较慢，在文件数量较多时可能需要一些时间。如果出现部分失败，下载将在下一次检查时恢复。

<center>![](/img/19a7104b3178b5ef.webp)</center>

- 将创建新的 `packs` 文件夹，镜像设备会在其中存储软件包：

<center>![](/img/f4440913970c962d.webp)</center>

- 在将要更新的设备上添加新的软件包源，本示例使用镜像设备 10.155.136.71：

<center>![](/img/5f508bcb1902b63e.webp)</center>

- 在 Local Update packages 选项卡中点击 **Refresh** 后，使用 Winbox 的设备将尝试连接源，并检查是否有新的软件包。

<center>![](/img/b1034914a72f4b14.webp)</center>

- 选择软件包并点击 **Download**，下载完成后，设备需要重启才能更新。

<center>![](/img/0f893624b863b331.webp)</center>

在脚本中使用 `/system/package/local-update/refresh` 自动完成此操作。可使用 Fetch 工具从我们的网页下载软件包，例如：

```ros
/tool/fetch url=https://download.mikrotik.com/routeros/7.16.1/routeros-7.16.1-arm.npk
```
