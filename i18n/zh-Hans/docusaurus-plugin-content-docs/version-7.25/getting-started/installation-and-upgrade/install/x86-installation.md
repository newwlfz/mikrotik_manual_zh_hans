---
title: "x86 安装"
description: "本页提供在 x86 硬件上使用 USB 或 Netinstall 安装 RouterOS 的分步指南，涵盖 Windows/Linux/macOS 下的操作方法、BIOS 设置调整以及启动优先级配置，以确保安装成功。"
tags:
  - 'usb'
  - 'installation'
  - 'boot-priority'
source: https://manual.mikrotik.com/docs/7.25/getting-started/installation-and-upgrade/install/x86-installation
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "x86 安装"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

## USB

### 分步指南 {#step-by-step-guide}

1. 从下载页面下载 x86 CD 镜像文件：https://mikrotik.com/download

    - 在 Windows 系统上：

        - 下载 Rufus：https://github.com/pbatard/rufus/releases（使用最新版本）
        - 连接 USB 驱动器并打开 Rufus
        - 选择已下载的 ISO 镜像，然后单击 **START**

    - 在 Linux、FreeBSD 或 macOS 系统上：

        :::danger
        警告！请仔细核对设备地址是否正确——`dd` 可能不可逆地销毁数据。
        :::

        - 连接 USB 驱动器并确认其设备地址

            macOS:

            ```text
            diskutil list
            ```

            Linux / FreeBSD 系统：

            ```text
            fdisk -l
            ```

        - 在使用 `dd` 命令之前，请确保 USB 驱动器已格式化，并且所有旧数据都已清除

    使用 `dd` 将镜像写入磁盘：

    ```bash
    dd if=<your_downloaded_routeros_ISO> of=<disk_address> bs=1M status=progress
    ```

    macOS:

    ```bash
    dd if=<your_downloaded_routeros_ISO> of=<disk_address> bs=1m status=progress
    ```

    完成后，将 USB 驱动器连接到 x86 系统，并从该驱动器启动。

    按键盘上的 **“i”** 继续安装。

    重启后，将安装 RouterOS。

应在 BIOS 设置中调整启动优先级。如果 RouterOS 安装在 NVMe 驱动器上，则必须以 UEFI 模式启动 USB。

确保在 BIOS 启动设置中禁用 CSM（兼容性支持模块）。

## 使用 Netinstall 安装 x86 系统 {#install-the-x86-system-using-netinstall}

1. 下载适用于你的系统的 Netinstall 工具，并在 PC 上运行
2. 从下载页面下载 x86 CD 镜像文件：https://mikrotik.com/download
3. 将 PC 的 BIOS 启动选项设置为 PXE
4. 保存更改并重启
5. 按照 Netinstall 工具的步骤继续操作
