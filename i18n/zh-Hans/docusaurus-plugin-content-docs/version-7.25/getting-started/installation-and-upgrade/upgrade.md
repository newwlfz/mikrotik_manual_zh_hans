---
title: "Upgrade"
description: 'This page documents RouterOS upgrade procedures for MikroTik devices, covering automatic updates with release chains (Long term, Stable, Testing, Development), manual upgrades through WinBox/WebFig/FTP, and bootloader upgrade recommendations. It explains version numbering conventions, update workflows, and troubleshooting warnings for critical security steps.'
tags:
  - 'upgrade'
  - 'release-chains'
source: https://manual.mikrotik.com/docs/7.25/getting-started/installation-and-upgrade/upgrade
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T06:57:27.900Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

MikroTik 设备已预装 RouterOS，通常无需安装，仅在裸机 x86 PC 或采用 CHR 映像的虚拟机上安装 RouterOS 时除外。已安装 RouterOS 的设备升级过程简单直接。

## 版本编号 {#version-numbering}

RouterOS 版本按顺序编号，句点用于分隔各序列；句点*不*表示小数点，各序列*不*具有位置含义。例如，标识符 2.5 并非“二点五”，也不是“距版本三一半”；它表示第二个一级修订版本的第五个二级修订版本。因此，v5.2 早于 v5.18，v5.18 更新。

RouterOS 版本通过多个“发布链”发布：Long term、Stable、Testing 和 Development。升级 RouterOS 时，您可以选择要从哪个发布链安装新软件包：

- **Long term**：发布不频繁，仅包含最关键的修复。同一编号分支内的升级不包含新功能。当 **Stable** 版本发布一段时间并足够稳定时，将其提升到 long-term 分支以替代旧版本，旧版本随后移至归档。这样即可连续添加新功能。
- **Stable**：每隔几个月发布一次，包含所有经测试的新功能和修复。
- **Testing**：每隔几周发布一次，仅经过基本内部测试，不应在生产环境中使用。
- **Development**：按需发布。包含原始变更，供软件爱好者测试新功能。

<center>![](/img/f71534dc9d81988a.webp)</center>

## 标准升级 {#standard-upgrade}

软件包升级功能从路由器通过 HTTPS 连接到 MikroTik 下载服务器，并检查所选发布通道中是否有更新的 RouterOS 版本。也可以通过将通道更改为提供更旧但更稳定的发布版本的通道，利用该菜单进行降级。该功能从路由器发起连接，而非从计算机发起，因此路由器本身需要能够通过 HTTPS 连接到 MikroTik 服务器。

在 QuickSet 或 System → Packages 菜单中选择 *Check for Updates* 按钮后，将打开 *Check for Updates* 窗口，显示当前变更日志或最新变更日志（如果存在更新版本）。若有更新版本可用，将显示 *Download* 和 *Download&Install* 按钮。选择 *Download* 将下载最新版本（需要手动重启设备），而选择 *Download&Install* 将开始下载，并在下载成功后自动重启设备。

提供的版本取决于所选的发布通道。并非所有版本都可用。无法通过检查更新一步从旧版本升级到最新版本。例如，如果运行的是 RouterOS v6.x，即使选择名为“Upgrade”的主要版本升级通道，也只会看到 v7.12.1 作为可用版本。必须先升级到该中间版本，之后各通道中才会提供更新的发布版本。也可以通过检查更新完成此中间步骤；首次升级到中间版本后，只需再次检查更新即可。

如果安装了自定义软件包，下载器会考虑这一点，并下载所有必需的软件包。

### 检查更新设置 {#check-for-updates-settings}

在 System → Packages → Check for Updates 窗口中，或使用 [`/system/package/update/set`](/docs/cli-reference/system/package/update) 命令，可对 MikroTik 下载服务器连接进行微调：

- **Channel**：检查新版本时使用的升级通道。[发布系列](#version-numbering) 在版本编号一节中说明。
- **Mode**：连接到 MikroTik 下载服务器的协议。仅当网络阻止 HTTPS 时使用 `http`。建议使用 HTTPS。
- **IP version**：连接到 MikroTik 下载服务器时优先使用的 IP 版本。
- **Check certificate**：是否以及如何验证服务器 SSL 证书。始终使用 `yes` 以确保安全连接。使用 `yes-without-crl` 可跳过 CRL 验证。

```ros
/system/package/update/set channel=stable mode=https ip-version=auto check-certificate=yes
```

:::warning
强烈建议在 RouterOS 更新后升级 bootloader。要升级 bootloader，请在 CLI 中执行 [`/system/routerboard/upgrade`](/docs/cli-reference/system/routerboard/upgrade) 命令，然后重新启动。或者，打开 GUI 中的 System → RouterBOARD 菜单，选择“Upgrade”按钮，然后重新启动设备。
:::

通过在系统计划任务中运行脚本，可以**自动化**升级过程。该脚本向 MikroTik 升级服务器查询新版本。如果收到的响应为“New version is available”，该脚本将执行下方的升级命令。如果在旧版本上首次运行该脚本，则不会生效，此时可能无法检测到最新版本可用。若运行 v6.x，必须先手动选择“Upgrade”频道，执行主要版本升级至 v7.12.1 中间版本，之后才能在升级频道中看到更新的 v7 版本。

```ros
/system/package/update/check-for-updates
:delay 3s;
:if ( [/system/package/update get status] = "New version is available") do={ /system/package/update/install }
```

### 故障排查 {#troubleshooting}

如果设备未检测到可用的升级，请确认其能够解析并访问升级服务器。

```ros
:put [:resolve upgrade.mikrotik.com]
```

结果应为 `159.148.147.251`。如果该地址无法解析或解析为其他 IP，请检查 DNS 设置。有关详细信息，请参阅 [DNS](/docs/network-management/dns) 文章。

确认 DNS 解析后，验证设备能否访问服务器：

```ros
/tool/ping address=159.148.147.251
```

如果 Ping 失败，检查防火墙规则、路由或上行连通性。

确认 IP 连通性正常后，验证 443 端口是否可达：

```ros
[admin@MikroTik] > /system/telnet 159.148.147.251 port=443
Connecting to 159.148.147.251
Connected to 159.148.147.251
```

## 手动升级 {#manual-upgrade}

可通过以下方式升级 RouterOS：

- WinBox – 将文件拖放到 Files 菜单。
- WebFig - 从 Files 菜单上传文件。
- FTP - 将文件上传到根目录。

:::warning
强烈建议在升级 RouterOS 后升级引导程序。在 CLI 中执行 [`/system/routerboard/upgrade`](/docs/cli-reference/system/routerboard/upgrade) 命令，然后重新启动设备。或者，在 GUI 中进入 System → RouterBOARD 菜单，选择 “Upgrade” 按钮，然后重新启动设备。

**警告**：不能通过串口线缆升级 RouterOS。仅 [RouterBOOT](/docs/getting-started/installation-and-upgrade/routerboot#simple-upgrade) 可通过该方法升级。
:::

### 手动升级过程 {#manual-upgrade-process}

- Visit [www.mikrotik.com](http://www.mikrotik.com) and navigate to the Software page, then choose the architecture of the system you have RouterOS installed on (system architecture can be found in the System → Resource section).
- Download the **routeros *(main)*** and extra packages that are installed on the device.
- Upload packages to the device with one of the methods listed above.

If you need to skip some specific package upgrade or a package file is no longer available, then use [`/system/package/update/install ignore-missing`](/docs/cli-reference/system/package/update/install) to skip missing packages.

#### Using WinBox

Choose your system type and download the upgrade package. Connect to your router with WinBox. Select the downloaded file with your mouse and drag it to the Files menu. If some files are already present, make sure to put the package in the root menu, not inside the hotspot folder! The upload will start.

<center>![](/img/0dc7b4abcd83694c.webp)</center>

After it finishes, reboot the device. The new version number will be seen in the WinBox title and in the Packages menu.

#### Using S/FTP

- Open an S/FTP client, select the package, and upload it to your router.
- You can check if the file is successfully transferred onto the router (optional).

```ros
[admin@MikroTik] >/file/print
Columns: NAME, TYPE, SIZE, CREATION-TIME
#  NAME                  TYPE       SIZE     CREATION-TIME       
0  routeros-7.9-arm.npk  package    13.0MiB  2023-05-18 16:16:18
1  pub                   directory           2022-11-04 11:22:19
2  ramdisk               directory           1970-01-01 03:00:24
```

- Reboot the device for the upgrade to begin.

```ros
[admin@MikroTik] >/system/reboot
Reboot, yes? [y/N]: y

```

- After the reboot, your router will be up to date, and you can check it in this menu:

```ros
/system/package/print

```

- If your router did not upgrade correctly, make sure you check the **log**

```ros
/log/print without-paging

```

## RouterOS local upgrade

You can upgrade one or multiple MikroTik routers within your local network by using [`/system/package/local-update`](/docs/cli-reference/system/package/local-update) tool on one device which has all needed packages. Here is a simple example with 3 routers (the same method works on networks with any number of routers):

- Place needed packages under the Files menu, on your main router:

<center>![](/img/33416bc0f10bc51a.webp)</center>

**Optional:** you can set a mirror device between the main ones. If not needed, skip this step:

- Choose Local Package Sources and enable Mirror device. Set Primary Server (10.155.136.50) where the packages are located. The Check Interval **minimum** setting can be set to 00:07:12, at which the device will connect by using WinBox to a main device and check for packages.  
  If new packages are available, it will begin to download. The download process is slow and may require some time when many files are used. In case of some failures, download will resume on next Check.

<center>![](/img/19a7104b3178b5ef.webp)</center>

- A new `packs` folder is created, where the mirror device will store packages:

<center>![](/img/f4440913970c962d.webp)</center>

- Add a new package source on the device which will be updated, in this example we use mirror device 10.155.136.71:

<center>![](/img/5f508bcb1902b63e.webp)</center>

- When you select **Refresh** in the Local Update packages tab, the device in WinBox will connect to the source and check if there are new packages.

<center>![](/img/b1034914a72f4b14.webp)</center>

- Choose packages and select **Download**. After download completes, reboot the device.

<center>![](/img/0f893624b863b331.webp)</center>

- Use `/system/package/local-update/refresh` to automate this in your scripts. The Fetch tool can be used to download packages from our web page, for example:

```ros
/tool/fetch url=https://download.mikrotik.com/routeros/7.16.1/routeros-7.16.1-arm.npk
```
