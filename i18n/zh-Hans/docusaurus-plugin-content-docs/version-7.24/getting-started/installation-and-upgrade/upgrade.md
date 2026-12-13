---
title: "Upgrade"
description: 'This page documents RouterOS upgrade procedures for MikroTik devices, covering automatic updates via release chains (Long term, Stable, Testing, Development), manual upgrades through WinBox/WebFig/FTP, and bootloader upgrade recommendations. It explains version numbering conventions, update workflows, and troubleshooting warnings for critical security steps.'
tags:
  - 'upgrade'
  - 'release-chains'
source: https://manual.mikrotik.com/docs/7.24/getting-started/installation-and-upgrade/upgrade
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T09:10:41.076Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

The versions offered depend on the selected release channel. Not all versions may be available. It is not possible to upgrade from an older version to the latest version in one step when using the check-for-updates approach. For example, if running RouterOS v6.x, even when selecting the major release upgrade channel called "Upgrade", you will only see v7.12.1 as the available version. You must first upgrade to that intermediate version, and only then will newer releases be available in the channels. This intermediate step can be done using check for updates as well; you will simply need to repeat check for updates after the first update to the intermediate version.

If custom packages are installed, the downloader takes this into account and downloads all necessary packages.

:::warning
It is strongly recommended to upgrade the bootloader after RouterOS update. To upgrade the bootloader, execute the [`/system/routerboard/upgrade`](/docs/cli-reference/system/routerboard/upgrade) command in CLI, followed by a reboot. Alternatively, navigate to the GUI System → RouterBOARD menu and click the "Upgrade" button, then reboot the device.
:::

You can **automate** the upgrade process by running a script in the system scheduler. This script queries the MikroTik upgrade servers for new versions. If the response received says "New version is available", the script then issues the upgrade command below. Important note: this will not work, if you are running it for the first time on an older release. It might not see the latest versions as available, if you are running v6.x, you would first have to manually select the "Upgrade" channel to do a major release upgrade to v7.12.1 intermediate version, and only afterwards newer v7 releases will be visible in the upgrade channels.

```ros
/system/package/update/check-for-updates
:delay 3s;
:if ( [/system/package/update get status] = "New version is available") do={ /system/package/update/install }
```

## Manual upgrade

You can upgrade RouterOS in the following ways:

- WinBox – drag and drop files to the Files menu.
- WebFig - upload files from the Files menu.
- FTP - upload files to the root directory.

:::warning
It is strongly recommended to upgrade the bootloader after upgrading RouterOS. To upgrade the bootloader, execute the [`/system/routerboard/upgrade`](/docs/cli-reference/system/routerboard/upgrade) command in CLI, followed by a reboot. Alternatively, navigate to the GUI System → RouterBOARD menu and click the "Upgrade" button, then reboot the device.

**Warning:** RouterOS cannot be upgraded through a serial cable. Only [RouterBOOT](/docs/getting-started/installation-and-upgrade/routerboot#simple-upgrade) is upgradeable using this method.
:::

### Manual upgrade process

- Visit [www.mikrotik.com](http://www.mikrotik.com) and head to the Software page, then choose the architecture of the system you have RouterOS installed on (system architecture can be found in System → Resource section).
- Download the **routeros *(main)*** and extra packages that are installed on the device.
- Upload packages to the device using one of the previously mentioned methods.

If you need to skip some specific package upgrade or a package file is no longer available, then use [`/system/package/update/install ignore-missing`](/docs/cli-reference/system/package/update/install) to skip missing packages.

#### Using WinBox

Choose your system type, and download the upgrade package. Connect to your router with WinBox. Select the downloaded file with your mouse, and drag it to the Files menu. If some files are already present, make sure to put the package in the root menu, not inside the hotspot folder! The upload will start.

<center>![](/img/0dc7b4abcd83694c.webp)</center>

After it finishes - reboot the device. The new version number will be seen in the Winbox Title and in the Packages menu

#### Using S/FTP

- Open your favorite S/FTP program, select the package, and upload it to your router.
- If you wish, you can check if the file is successfully transferred onto the router (optional).

```ros
[admin@MikroTik] >/file/print
Columns: NAME, TYPE, SIZE, CREATION-TIME
#  NAME                  TYPE       SIZE     CREATION-TIME       
0  routeros-7.9-arm.npk  package    13.0MiB  2023-05-18 16:16:18
1  pub                   directory           2022-11-04 11:22:19
2  ramdisk               directory           1970-01-01 03:00:24
```

- Reboot your router for the upgrade process to begin.

```ros
[admin@MikroTik] >/system/reboot
Reboot, yes? [y/N]: y

```

- after the reboot, your router will be up to date, and you can check it in this menu:

```ros
/system/package/print

```

- if your router did not upgrade correctly, make sure you check the **log**

```ros
/log/print without-paging

```

## RouterOS local upgrade

You can upgrade one or multiple MikroTik routers within your local network by using [`/system/package/local-update`](/docs/cli-reference/system/package) tool on one device which has all needed packages. Here is a simple example with 3 routers (the same method works on networks with infinite number of routers):

- Place needed packages under the Files menu, on your main router:

<center>![](/img/33416bc0f10bc51a.webp)</center>

**Optional**, you can set a mirror device between the main ones, if not needed, skip this step:

- Choose Local Package Sources and enable Mirror device. Set Primary Server where the packages are located, 10.155.136.50. Check Interval **minimum** setting can be set to 00:07:12, at which the device will connect using Winbox to a main device and check for packages.  
  If new packages are available, it will begin to download, please note the download process is slow and may require some time when a large amount of files are used. In case of some failures, download will resume on next Check.

<center>![](/img/19a7104b3178b5ef.webp)</center>

- A new `packs` folder is created, where the mirror device will store packages:

<center>![](/img/f4440913970c962d.webp)</center>

- Add a new package source on the device which will be updated, in this example we use mirror device 10.155.136.71:

<center>![](/img/5f508bcb1902b63e.webp)</center>

- Once you click **Refresh** in the Local Update packages tab,  the device using Winbox will try to connect to the source and check if there are new packages.

<center>![](/img/b1034914a72f4b14.webp)</center>

- Choose packages and click **Download**, after download completes, the device will need to reboot for update.

<center>![](/img/0f893624b863b331.webp)</center>

- Use `/system/package/local-update/refresh` to automate this in your scripts. Fetch tool can be used to download packages from our web page, for example:

```ros
/tool/fetch url=https://download.mikrotik.com/routeros/7.16.1/routeros-7.16.1-arm.npk
```
