---
sidebar_key: "getting-started/installation-and-upgrade/upgrade"
sidebar_position: 2
title: "升级"
description: "通过路由器使用 check-for-updates 和发布渠道（long-term、stable、testing、development）升级 RouterOS，使用上传的软件包文件升级，使用 scheduler 自动完成升级，排查与升级服务器的连接问题，以及从本地源升级多台路由器。"
tags:
  - 'upgrade'
  - 'release-chains'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/upgrade
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "升级"
---

MikroTik 设备已预装 RouterOS，通常无需安装，仅在裸机 x86 PC 或采用 CHR 映像的虚拟机上安装 RouterOS 时除外。已安装 RouterOS 的设备升级过程简单直接。

## 版本编号 {#version-numbering}

RouterOS 版本按顺序编号，句点用于分隔各序列；句点*不*表示小数点，各序列*不*具有位置含义。例如，标识符 2.5 并非“二点五”，也不是“距版本三一半”；它表示第二个一级修订版本的第五个二级修订版本。因此，v5.2 早于 v5.18，v5.18 更新。

RouterOS 版本通过多个“发布链”发布：Long term、Stable、Testing 和 Development。升级 RouterOS 时，您可以选择要从哪个发布链安装新软件包：

- **Long term**：发布不频繁，仅包含最关键的修复。同一编号分支内的升级不包含新功能。当 **Stable** 版本发布一段时间并足够稳定时，将其提升到 long-term 分支以替代旧版本，旧版本随后移至归档。这样即可连续添加新功能。
- **Stable**：每隔几个月发布一次，包含所有经测试的新功能和修复。
- **Testing**：每隔几周发布一次，仅经过基本内部测试，不应在生产环境中使用。
- **Development**：按需发布。包含原始变更，供软件爱好者测试新功能。

图中将 Testing 链标记为 **Beta**：该链包含 beta 版和候选发布（rc）版。

![Diagram of the release chains: Development (alpha versions), Beta (beta and rc versions, the Testing chain), Stable and Long-term, and how versions move between them](/img/f71534dc9d81988a.webp)

## 标准升级 {#standard-upgrade}

软件包升级功能从路由器通过 HTTPS 连接到 MikroTik 下载服务器，并检查所选发布通道中是否有更新的 RouterOS 版本。也可以通过将通道更改为提供更旧但更稳定的发布版本的通道，利用该菜单进行降级。该功能从路由器发起连接，而非从计算机发起，因此路由器本身需要能够通过 HTTPS 连接到 MikroTik 服务器。

在 QuickSet 或 System → Packages 菜单中选择 *Check for Updates* 按钮后，将打开 *Check for Updates* 窗口，显示当前变更日志或最新变更日志（如果存在更新版本）。若有更新版本可用，将显示 *Download* 和 *Download&Install* 按钮。选择 *Download* 将下载最新版本（需要手动重启设备），而选择 *Download&Install* 将开始下载，并在下载成功后自动重启设备。

在命令行中检查是否有新版本，然后安装：

```routeros
/system/package/update/check-for-updates
/system/package/update/install
```

`check-for-updates` 显示已安装版本和当前通道中的最新版本，状态为 `New version is available`。`install` 的作用与 *Download&Install* 相同：下载新软件包并重启路由器以完成安装。如需立即下载并稍后重启，请使用 `/system/package/update/download`：状态会变为 `Downloaded, please reboot router to upgrade it`，路由器将在下次重启时安装这些软件包。如果路由器已是最新版本，状态为 `System is already up to date`。如果无法连接到服务器，状态以 `ERROR:` 开头，例如 `ERROR: IPv4: could not resolve dns name (timeout)` 或 `ERROR: IPv4: server is not responding`；详情请参阅下文的故障排除。

升级前请创建[备份](/docs/getting-started/configuration-management/backup)。

可提供的版本取决于所选的发布通道。通道仅提供其最新版本；如需安装特定版本，请上传对应的软件包文件。通道也可能提供比已安装版本更旧的版本，例如在运行稳定版的路由器上使用 `long-term`；安装该版本会使路由器降级。在 RouterOS 6.49 上，`upgrade` 通道会提供 RouterOS v7，并可一步完成安装。

如果安装了额外软件包，路由器也会下载其新版本。

### 检查更新设置 {#check-for-updates-settings}

在 System → Packages → Check for Updates 窗口中，或使用 [`/system/package/update/set`](/docs/cli-reference/system/package/update) 命令，可对 MikroTik 下载服务器连接进行微调：

- **Channel**：检查新版本时使用的升级通道。发布链在“版本编号”一节中描述。
- **Mode**：连接 MikroTik 下载服务器所用的协议。仅当网络阻止 HTTPS 时才使用 `http`。建议使用 HTTPS。
- **IP version**：连接 MikroTik 下载服务器时优先使用的 IP 版本。
- **Check certificate**：是否以及如何验证服务器 SSL 证书。始终使用 `yes` 以确保连接安全。可使用 `yes-without-crl` 跳过 CRL 验证。

```routeros
/system/package/update/set channel=stable mode=https \
    ip-version=auto check-certificate=yes
```

:::warning
在 RouterBOARD 设备上，强烈建议在 RouterOS 更新后升级引导加载程序。要升级引导加载程序，请在 CLI 中执行 [`/system/routerboard/upgrade`](/docs/getting-started/installation-and-upgrade/upgrade) 命令，然后重启。或者，在 GUI 中导航到 System → RouterBOARD 菜单，选择“Upgrade”按钮，然后重启设备。
:::

可以通过在系统调度器中运行脚本来**自动化**升级过程。该脚本会在所选通道中向 MikroTik 升级服务器请求新版本；如果状态为 `New version is available`，则安装该版本。将其保存为脚本，并添加每周运行一次的调度器条目；脚本会等待 10 秒以获取服务器的响应：

```routeros
/system/script/add name=auto-upgrade source={
/system/package/update/check-for-updates
:delay 10s
:local status [/system/package/update/get status]
:if ($status = "New version is available") do={
    /system/package/update/install
}
}
/system/scheduler/add name=auto-upgrade interval=7d \
    start-time=03:00:00 on-event=auto-upgrade
```

该脚本会安装通道提供的任何版本。在运行较新稳定版本的路由器上使用 `long-term` 通道时，它会安装较旧的 long-term 版本。

### 故障排查 {#troubleshooting}

如果路由器未提供预期的版本，请先检查更新通道：新版本会先进入 testing 或 development 通道，之后才进入 stable 通道。如果状态显示 `ERROR:`，请确认路由器能够解析并访问升级服务器 `upgrade.mikrotik.com`。

```routeros
:put [:resolve upgrade.mikrotik.com]
```

结果应为 `159.148.147.251`。如果该地址无法解析，或解析为其他 IP，请检查 DNS 设置。详情请参阅 [DNS](/docs/network-management/dns) 文章。

确认 DNS 解析后，验证设备能否访问服务器：

```routeros
/tool/ping address=159.148.147.251
```

如果 Ping 失败，请检查防火墙规则、路由或上游连通性。仅凭 Ping 失败并不能证明服务器不可达：请继续执行下一项检查。

确认 IP 连通性正常后，验证 TCP 端口 443 是否可达。如果可达，路由器会输出 `Connected to 159.148.147.251`；按 <kbd>Control</kbd>+<kbd>C</kbd> 关闭连接：

```routeros
/system/telnet 159.148.147.251 port=443
```

## 手动升级 {#manual-upgrade}

可通过以下方式升级 RouterOS：

- WinBox：将文件拖放到 Files 菜单。
- WebFig：从 Files 菜单上传文件。
- FTP 或 SFTP：将文件上传到根目录。

:::warning
在 RouterBOARD 设备上，升级 RouterOS 后强烈建议升级 bootloader。要升级 bootloader，请在 CLI 中执行 [`/system/routerboard/upgrade`](/docs/getting-started/installation-and-upgrade/upgrade) 命令，然后重启。或者，在 GUI 中导航到 System → RouterBOARD 菜单，选择“Upgrade”按钮，然后重启设备。

**警告：** RouterOS 无法通过串行线缆升级。使用此方法只能升级 [RouterBOOT](/docs/getting-started/installation-and-upgrade/routerboot#simple-upgrade)。
:::

### 手动升级过程 {#manual-upgrade-process}

- 打开 [MikroTik 下载页面](https://mikrotik.com/download)，选择路由器的架构（System → Resources，或在 `/system/resource/print` 中查看 `architecture-name`）。
- 下载 **routeros** 软件包以及路由器上已安装的额外软件包。文件名列在 [Packages](/docs/getting-started/installation-and-upgrade/packages) 页面上。
- 使用上述方法之一将软件包上传到设备。

如果需要跳过某个特定软件包的升级，或某个软件包文件已不可用，请使用 [`/system/package/update/install ignore-missing`](/docs/cli-reference/system/package/update/install) 跳过缺失的软件包。

#### 使用 WinBox {#using-winbox}

选择系统类型并下载升级包。使用 WinBox 连接到路由器。用鼠标选中下载的文件并将其拖到 Files 菜单，或在 Files 菜单中选择 **Upload...** 并选择该文件。如果已存在某些文件，请确保将升级包放在根菜单中，而不是 hotspot 文件夹内！上传将开始。

![WinBox File List with a RouterOS package upload in progress](/img/b05bd0852ed528f2.webp)

上传完成后，重启设备。新版本号会显示在 WinBox 标题栏和 Packages 菜单中。

#### 使用 S/FTP {#using-sftp}

- 打开 S/FTP 客户端，选择该软件包并上传到路由器。
- 可检查文件是否已成功传输到路由器（可选）。

```routeros
/file/print where type=package
```

```text
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                 TYPE     SIZE      LAST-MODIFIED
0 iot-7.25.1.npk       package  576.1KiB  2026-11-23 09:55:33
1 routeros-7.25.1.npk  package  19.9MiB   2026-11-23 09:55:32
```

- 重启设备以开始升级。

```routeros
/system/reboot
```

- 重启后，检查已安装的软件包和日志：

```routeros
/system/package/print
/log/print where message~"install"
```

```text
Columns: NAME, VERSION, BUILD-TIME, SIZE
# NAME      VERSION  BUILD-TIME           SIZE
0 iot       7.25.1   2026-11-02 12:39:53  576.1KiB
1 routeros  7.25.1   2026-11-02 12:39:53  19.9MiB

 2026-11-23 09:56:17 system,info installed system-7.25.1
 2026-11-23 09:56:17 system,info installed iot-7.25.1
```

如果软件包未安装，日志会说明原因，例如当上传的软件包比已安装的版本旧时，日志显示 `omitting package system-<version>:
newer package system-<version> is already installed`（要安装旧版本，请参阅 [Packages](/docs/getting-started/installation-and-upgrade/packages)）。重启后会删除上传的文件。

## 从本地源升级多台路由器 {#upgrade-several-routers-from-a-local-source}

路由器可以从本地网络中的另一台 RouterOS 路由器下载 RouterOS 软件包，而不必从 MikroTik 下载服务器下载。存放软件包的路由器即为软件包源。其他路由器通过 WinBox 服务使用用户名和密码登录到该路由器，每台路由器各自下载与其架构匹配的软件包。此项配置位于 [`/system/package/local-update`](/docs/cli-reference/system/package/local-update)。

示例中的路由器位于 LAN 192.168.88.0/24：主路由器 192.168.88.1 存放软件包，可选的镜像路由器 192.168.88.2 复制这些软件包，待升级的路由器使用这两者之一作为源。相同步骤适用于任意数量的路由器。

### 准备主路由器 {#prepare-the-main-router}

将新版本的软件包文件上传到主路由器的 Files 菜单：为网络中的每种架构上传 `routeros` 软件包，以及路由器已安装的额外软件包。这些文件位于[下载页面](https://mikrotik.com/download)，`/tool/fetch` 可直接下载它们，例如从 `https://download.mikrotik.com/routeros/<version>/routeros-<version>-arm64.npk`。

![WinBox Files menu on the main router with the RouterOS packages](/img/cdaaef8a830dff1f.webp)

为下载软件包的路由器添加用户。该用户所属的组需要 `read`、`winbox` 和 `ftp` 策略：

```ros
/user/group/add name=package-source policy=read,winbox,ftp
/user/add name=packages group=package-source password="Packages-Pass-1"
```

### 添加镜像 {#add-a-mirror}

镜像为可选项。它会将主路由器的所有软件包（涵盖所有架构）复制到其 `packs` 文件夹中，其他路由器可以将其作为软件包来源。例如，在远程站点使用镜像，使该站点的路由器从同一站点的路由器下载软件包。在镜像路由器上：

```ros
/system/package/local-update/mirror/set enabled=yes \
    primary-server=192.168.88.1 user=packages password="Packages-Pass-1"
/system/package/local-update/mirror/force-check
```

镜像每隔 `check-interval`（默认 1 天，最小 5 分钟）检查一次主路由器并下载软件包。`force-check` 会立即开始检查。检查软件包是否已到达：

```ros
/file/print where name~"^packs/"
```

```text
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                             TYPE     SIZE      LAST-MODIFIED      
0 packs/routeros-7.25.2.npk        package  20.0MiB   2026-11-26 15:45:18
1 packs/user-manager-7.25.2.npk    package  408.1KiB  2026-11-26 15:45:18
2 packs/routeros-7.25.2.npk-arm64  package  13.3MiB   2026-11-26 15:45:19
```

其他架构的软件包会在文件扩展名后附带架构名称，例如 `.npk-arm64`。

![WinBox Local Package Sources tab with the Upgrade Mirror dialog: enabled, primary server, check interval, user and password](/img/d5eb1377b06f222b.webp)

![WinBox Files menu of the mirror device with the packs folder](/img/d79caf3f6c688fd7.webp)

### 升级路由器 {#upgrade-a-router}

在每台要升级的路由器上，将主路由器或镜像服务器（192.168.88.2）添加为其软件包来源，并从中读取软件包列表：

```ros
/system/package/local-update/update-package-source/add \
    address=192.168.88.1 user=packages password="Packages-Pass-1"
/system/package/local-update/refresh
```

该列表显示与路由器架构匹配的来源软件包：

```ros
/system/package/local-update/print
```

```text
Columns: SOURCE, NAME, VERSION, STATUS
#  SOURCE        NAME          VERSION  STATUS   
0  192.168.88.1  routeros      7.25.2   available
1  192.168.88.1  user-manager  7.25.2   available
```

![WinBox Package Source dialog with the address, user and password of the mirror device](/img/391d8f3969fc0555.webp)

![WinBox Local Update Packages tab after Refresh, listing the packages of the source](/img/9709c9883bcef2f5.webp)

下载路由器上已安装软件包的较新版本，下载完成后重启：

```ros
/system/package/local-update/download-all reboot-after-download=yes
```

`download-all` 仅下载路由器已安装的软件包。此处 `user-manager` 保留在源设备上。仅当 `download-beta=yes` 时才会下载测试版。如需下载单个软件包，请改用 `/system/package/local-update/download` 并指定软件包，例如 `[find name=routeros]`，随后重启路由器。

![WinBox Local Update Packages tab with the iot package in the status downloaded](/img/ef6ca85c9100321e.webp)

重启后，检查已安装的版本：

```ros
/system/package/print
```

```text
Columns: NAME, VERSION, BUILD-TIME, SIZE
# NAME      VERSION  BUILD-TIME           SIZE   
0 routeros  7.25.2   2026-11-20 11:11:10  20.0MiB
```

`refresh` 和 `download-all` 是命令，因此脚本可以运行它们，例如从 [scheduler](/docs/system-information-and-utilities/scheduler) 中运行。
