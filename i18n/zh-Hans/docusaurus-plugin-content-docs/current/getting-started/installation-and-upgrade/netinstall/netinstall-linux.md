---
sidebar_key: "getting-started/installation-and-upgrade/netinstall/netinstall-linux"
sidebar_position: 2
title: "Netinstall Linux 版"
description: "netinstall-cli 是 Netinstall 的 Linux 命令行版本：准备好网络接口，配合 RouterOS 软件包运行它，并使用其选项来配置、执行脚本、处理许可证密钥和品牌定制，以及支持多台设备和网络。"
tags:
  - 'netinstall'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "Netinstall Linux 版"
---

`netinstall-cli` 是 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 的 Linux 版本，这是一个命令行程序，功能与 Windows 版本几乎相同。

`netinstall-cli` 需要 root 权限：请以 root 身份运行，或使用 `sudo` 运行。

## 安装设备 {#install-a-device}

1. 从 [MikroTik 下载页面](https://mikrotik.com/download) 下载适用于 Linux 的 Netinstall 以及适用于设备架构的 RouterOS 软件包，例如：

   ```bash
   wget https://download.mikrotik.com/routeros/[VERSION]/netinstall-[VERSION].tar.gz
   ```

2. 解压压缩包：

   ```bash
   tar -xzf netinstall-[VERSION].tar.gz
   ```

3. 为连接到设备的网络接口分配静态 IP 地址（将 `eth0`
   替换为你的接口名称）：

   ```bash
   sudo ip addr add 192.168.88.2/24 dev eth0
   sudo ip link set eth0 up
   ```

4. 使用该接口和软件包启动 `netinstall-cli`。`routeros` 软件包必须位于
   第一位：

   ```bash
   sudo ./netinstall-cli -i eth0 -v -e routeros-[VERSION]-[architecture].npk
   ```

   `-e` 会以空配置启动设备。要保留现有配置，省略
   `-e`（请参阅配置选项）。

5. 在 Etherboot 模式下启动设备（请参阅 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)）。

`netinstall-cli` 等待设备，完成安装后退出：

```text
$ sudo ./netinstall-cli -i eth0 -v -e routeros-7.25.2.npk container-7.25.2.npk
Version: 7.25.2(2026-11-20 11:41:11)
Will apply empty config
Waiting for Link-UP on eth0
Using client IP 192.168.88.3
Waiting for RouterBOARD...
Received a BOOTP request from 02:00:00:00:00:01 (x86_64)
Assigned 192.168.88.3 to 02:00:00:00:00:01
Booting device 02:00:00:00:00:01 into setup mode
Formatting device 02:00:00:00:00:01
Sending packages to device 02:00:00:00:00:01
Packages sent to device 02:00:00:00:00:01
Rebooting device 02:00:00:00:00:01
Successfully finished installing device 02:00:00:00:00:01
```

BOOTP 行显示设备的架构（此处为 `x86_64`）：软件包必须适用于此
架构。

## 命令行选项 {#command-line-options}

```text
netinstall-cli [-r] [-e] [-b] [-m [-o]] [-f] [-c] [-v] [--reboot] [--shutdown] [-k <keyfile>] [-s <userscript>] [-sm <modescript>] [--mac <mac address>] {-i <interface> | -a <client-ip>} [PACKAGE]+
```

运行不带软件包的 `netinstall-cli`，可打印此语法和简要帮助。

### 配置 {#configuration}

| 选项 | 说明 |
| :-- | :-- |
| （无） | 保留现有配置。`netinstall-cli` 会在格式化存储前从设备读取配置，并在安装后恢复该配置。此行为与 Windows 版本中的 **Keep old configuration** 一致。仅保留配置：包括 User Manager 和 The Dude 数据库在内的文件不会保留。 |
| **-r** | 安装后应用默认配置。 |
| **-e** | 以空配置启动（不使用默认配置）。 |
| **-b** | 移除设备上安装的品牌包。未指定 `-b` 时，保留品牌包。出厂时安装的品牌包无法移除。 |

`-r` 和 `-e` 不能同时使用。

### 脚本和许可证密钥 {#scripts-and-license-key}

| 选项 | 描述 |
| :-- | :-- |
| **-s \<userscript>** | 安装自定义默认配置脚本。该脚本替换 RouterOS 的默认配置脚本（参见 `/system/default-configuration/custom-script/print`）。该脚本在 RouterOS 升级后仍保留在设备上，并在每次配置重置后使用，直到设备通过另一个脚本或不使用脚本重新安装。 |
| **-sm \<modescript>** | 仅在安装后的首次启动时运行一次的脚本，在自定义或默认配置脚本之前运行。用于在部署期间设置 [device-mode](/docs/system-information-and-utilities/device-mode)、受保护的 RouterBOOT 和其他设置。脚本运行后，RouterOS 会将其删除。如果该脚本更改 device-mode，设备会在脚本运行后立即重启。 |
| **-k \<keyfile>** | 从 `.key` 文件安装许可证密钥。 |

### 多台设备 {#several-devices}

| 选项 | 说明 |
| :-- | :-- |
| **-m** | 安装多台设备。`netinstall-cli` 在完成一次安装后不会退出，并会响应每个 BOOTP 请求，因此再次以 Etherboot 模式启动的设备会被再次安装。 |
| **-o** | 与 `-m` 一起使用时：本次运行中每台设备只安装一次。`netinstall-cli` 会记住每台已安装设备的 MAC 地址，并忽略其后续的 BOOTP 请求（**Ignoring XX:XX:XX:XX:XX:XX, already installed once**）。 |
| **-c** | 允许在同一台计算机上运行多个 Netinstall 服务器。 |

未使用 `-m` 时，`netinstall-cli` 安装一台设备后即退出。

### Network

| 选项 | 描述 |
| :-- | :-- |
| **-i \<interface>** | 要使用的网络接口。`netinstall-cli` 会为设备分配接口地址之后的下一个地址（例如，接口地址为 192.168.88.2/24 时，设备地址为 192.168.88.3）。 |
| **-a \<client-ip>** | 要分配给设备的 IP 地址。未指定 `-i` 时，`netinstall-cli` 会自行选择接口并打印该接口（**Using interface eth0**）。使用 `-a` 或 `-i`。 |
| **--mac \<mac address>** | 仅安装具有此 MAC 地址的设备。来自其他设备的 BOOTP 请求将被忽略（**Ignoring XX:XX:XX:XX:XX:XX, wrong MAC address**）。 |

### 其他选项 {#other-options}

| 选项 | 说明 |
| :-- | :-- |
| **-f** | 忽略存储空间检查。默认情况下，`netinstall-cli` 会检查设备的存储空间。如果软件包放不下，会显示 **Ignoring XX:XX:XX:XX:XX:XX, not enough space (override with -f)**。 |
| **-v** | 详细输出。 |
| **--reboot** | 重启处于 Netinstall 模式的设备。 |
| **--shutdown** | 关闭处于 Netinstall 模式的设备。 |
| **PACKAGE** | 要安装的 RouterOS 软件包（`.npk` 文件）。`routeros` 软件包必须放在第一位。 |

:::tip
如需其他安装方法，请参阅 [Netinstall for Windows](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows) 或 [Netinstall package](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-package)。
:::
