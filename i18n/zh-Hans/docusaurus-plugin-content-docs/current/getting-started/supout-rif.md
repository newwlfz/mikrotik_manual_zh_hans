---
sidebar_key: "getting-started/supout-rif"
sidebar_position: 10
title: "Supout.rif"
description: "supout.rif 文件是路由器的诊断快照，供 MikroTik 支持使用。可通过 CLI、WinBox 或 WebFig 创建，下载后使用 Supout.rif 查看器打开。"
tags:
  - 'supout-rif'
  - 'debugging'
source: https://manual.mikrotik.com/docs/getting-started/supout-rif
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

支持输出文件（`supout.rif`）是供 MikroTik 支持团队使用的路由器诊断快照。它包含路由器的配置、日志、各进程的状态、监控命令的输出（例如接口状态），以及 RouterOS 崩溃时的崩溃数据。请在问题仍然存在时创建该文件，使其反映路由器当时的状态，并通过 [MikroTik 支持](https://mikrotik.com/support)页面随请求一并发送。

在发生意外重启或崩溃后，请在再次升级或重启路由器之前立即创建该文件。如果文件列表中包含 `autosupout.rif` 和 `autosupout.old.rif`，也请一并发送。

该文件已编码。要查看其内容，请登录 MikroTik 账户，并使用左侧导航栏中的“Supout.rif viewer”工具上传并分析该文件。

## 创建文件 {#create-the-file}

在 CLI 中运行 [`/system/sup-output`](/docs/cli-reference/system/sup-output)：

```ros
/system/sup-output
```

该命令会写入 `supout.rif`，并以 `created: 42%` 直至 `created: 100%` 的形式显示进度。在配置较多的路由器上，耗时从几秒到更长时间不等。文件大小取决于路由器；在家用路由器上，该文件通常约为 1 MB。

如需使用其他名称，请设置 `name`。当名称中没有扩展名时，RouterOS 会添加 `.rif` 扩展名，因此 `name=supout.rif` 同样会写入 `supout.rif`。同名文件会被替换。指定路径可将文件写入某个文件夹，例如写入 USB 磁盘：

```ros
/system/sup-output name=usb1/supout
```

如果路由器的文件列表中存在 `flash` 文件夹，则该文件夹之外的文件在重启后会丢失。如果路由器可能在你下载文件之前重启，请将文件写入 `flash`（`name=flash/supout`）。参见 [Files](/docs/system-information-and-utilities/files)。

### 在指定时间创建文件 {#create-the-file-at-a-set-time}

对于在已知时间发生的问题，例如每天晚上出现的问题，可让调度程序创建该文件：

```ros
/system/scheduler/add name=evening-supout start-time=20:00:00 \
    interval=1d on-event="/system/sup-output name=evening-supout"
```

每次运行都会替换前一天的文件。在所需的那次运行结束后，下载 `evening-supout.rif` 并删除该条目：

```ros
/system/scheduler/remove evening-supout
```

### WinBox

在主菜单中选择 **Make Supout.rif**，然后在打开的窗口中选择 **Start**。该窗口会显示文件名以及 **Created** 中的进度。**Stop** 会在文件创建过程中取消该操作。

![WinBox main menu with Make Supout.rif and the Make it! window with the file name supout.rif, the progress 15% and the Stop button](/img/b4b84dd91ffbdd49.webp)

文件准备就绪后，会列在 **Files** 中。右键单击该文件并选择 **Download...**，或选中该文件后在 **Actions** 下选择 **Download...**（参见 [在 WinBox 中管理文件](/docs/system-information-and-utilities/files#manage-files-in-winbox)）。

![WinBox Files list with supout.rif selected and the right-click menu with Download](/img/d900b36f4f00b150.webp)

### WebFig

在菜单中选择 **Make Supout.rif**。然后打开 **Files**，选中 `supout.rif`，并在 **Actions** 下选择 **Download**。

![WebFig Files page with supout.rif selected, Download under Actions and Make Supout.rif in the menu](/img/4f4ce4d9fb91e0dd.webp)

## 下载文件 {#download-the-file}

在 WinBox 或 WebFig 中通过 **Files** 下载该文件（参见 [在 WinBox 中管理文件](/docs/system-information-and-utilities/files#manage-files-in-winbox)），或在您的计算机上使用 `scp` 或 SFTP 下载。这些方式需要路由器已启用 SSH 服务，并允许从您的计算机访问（参见 [服务](/docs/system-information-and-utilities/services)）：

```bash
scp admin@192.168.88.1:supout.rif .
```

对于文件夹中的文件，给出其路径：

```bash
scp admin@192.168.88.1:usb1/supout.rif .
```

当路由器的 FTP 服务已启用时，FTP 同样可用。

## 崩溃后自动生成 supout {#automatic-supout-after-a-crash}

当 RouterOS 软件发生故障时，路由器会自行写入 `autosupout.rif`，而先前的文件会被重命名为 `autosupout.old.rif`。Watchdog 设置 `automatic-supout` 控制此行为，且该设置默认开启。通过 `auto-send-supout`，路由器还会以电子邮件发送该文件；这需要 Watchdog 的电子邮件设置。Watchdog 重启不属于软件故障，不会写入该文件。请参阅 [Watchdog](/docs/diagnostics-monitoring-and-troubleshooting/watchdog)。

## 技术细节 {#technical-details}

### 输出宽度 {#output-width}

如果查看器显示的该文件命令输出过窄，请使用更大的 `output-width` 重新创建该文件：

```ros
/system/sup-output name=supout output-width=300
```

### 文件格式 {#file-format}

该文件为文本：由一系列编码段组成，每个段均位于一行 `--BEGIN ROUTEROS SUPOUT SECTION` 与一行 `--END ROUTEROS SUPOUT SECTION` 之间。没有查看器便无法读取这些段。

有关参数，请参阅 [`/system/sup-output`](/docs/cli-reference/system/sup-output) CLI 参考。
