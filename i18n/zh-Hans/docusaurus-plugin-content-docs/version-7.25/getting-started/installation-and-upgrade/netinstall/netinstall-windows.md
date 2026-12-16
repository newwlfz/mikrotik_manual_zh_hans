---
title: "Netinstall for Windows"
description: 'This page explains how to install or reinstall RouterOS on MikroTik devices using the Netinstall utility on Windows, covering prerequisites, network preparation with a static IP, booting the device in Etherboot mode, installation parameters, and post-installation steps.'
tags:
  - 'netinstall'
source: https://manual.mikrotik.com/docs/7.25/getting-started/installation-and-upgrade/netinstall/netinstall-windows
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T06:00:35.220Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

本指南介绍如何在 Windows 计算机上使用 Netinstall 工具，将 RouterOS 安装到 MikroTik 设备上。

## 前提条件 {#prerequisites}

:::tip
在运行 netinstall 工具之前，请确保已为计算机的接口设置静态 IP 地址。
:::

- 从[下载](https://mikrotik.com/download)页面下载 **Netinstall** 工具（Stable、Testing 或 Development 版本）。
- 从[下载](https://mikrotik.com/download)页面下载 RouterOS **System Package**，以及你需要的或特定设备上必须使用的所有额外软件包（例如 wireless、wifi-qcom、container 等）。

:::tip
选择标记为 **LongTerm** 或 **Stable** 的 RouterOS 版本。选择合适的架构（ARM64、ARM、MIPSBE、TILE 等）。如果不确定，请下载适用于所有架构的 RouterOS 软件包；Netinstall 会自动为你的设备选择正确的架构。
:::

该工具要求目标设备以 BOOTP 模式启动，才能被检测到并访问。

### 可用操作和参数 {#available-actions-and-parameters}

| 控件/操作 | 说明 |
| :-- | :-- |
| **Net booting** | 启用、禁用并配置 Netinstall 内置 BOOTP 和 TFTP 服务器的 IP 寻址。使用 Netinstall 客户端对 MikroTik 设备进行网络引导时，此项为必需。 |
| **Shutdown** | 关闭处于 Netinstall 模式的所选 MikroTik 设备。 |
| **Reboot** | 重启处于 Netinstall 模式的所选 MikroTik 设备。 |
| **Install** | 使用指定选项在所选 MikroTik 设备上执行 RouterOS 安装。 |
| **Cancel** | 取消当前正在进行的安装。 |
| **Routers/Drives** | 显示可用于安装的设备。设备只有在以 Netinstall 模式启动后才会出现在此列表中。 |
| **Packages** | 允许选择包含 RouterOS 软件包的目录，并创建软件包集，以供后续安装使用。 |

### Netinstall 参数 {#netinstall-parameters}

| 参数 | 说明 |
| :-- | :-- |
| **Auto Reboot** | 定义设备安装成功完成后执行的操作。 |
| **Software ID** | 显示当前设备的 Software ID。 |
| **Key** | 允许在安装期间指定并安装新的许可证密钥。默认情况下，Netinstall 会保留从设备检测到的许可证密钥。 |
| **Keep Old Configuration** | 指示 Netinstall 在安装后读取并恢复设备核心配置（/export; /users）。此选项不会保留用户文件、Container 或类似数据。 |
| **Keep Branding** | 指示 Netinstall 在设备上存在品牌包时保留该包。<br/>出厂预装的品牌包无法丢弃，并且始终会保留。 |
| **Apply Default Config** | 如果启用，设备将在安装并重启后应用默认配置脚本。请参阅 `/system/default-configuration/script/print`。 |
| **Configure Script** | 允许在安装期间在设备上安装自定义默认配置脚本。这会替换 RouterOS 提供的默认配置脚本。请参阅 `/system/default-configuration/custom-script/print`。该脚本在 RouterOS 更新期间会保留，并在后续配置重置后使用，直到设备使用新脚本重新安装或该脚本被移除。从 RouterOS 7.10beta8 开始，脚本可以使用只读变量 `$defconfPassword` 和 `$defconfWifiPassword` 访问出厂预设密码。 |
| **Mode Script** | 指定一个一次性自定义脚本，该脚本在安装后设备首次启动时运行。使用此脚本可在设备部署期间配置 **device‑mode**、**protected‑routerboot** 及其他设置。该 mode 脚本会在任何自定义或默认配置脚本之前执行。执行完成后，该脚本会自动从设备中移除。如果脚本修改了 device-mode，设备会在执行后立即重启。**此功能需要 RouterOS 和 Netinstall 版本 7.22 或更高版本。** |
| **IP Address / Gateway / Baudrate** | Netinstall 会自动创建一个 Configure 脚本，其中包含用于通过 IPv4 连接或串口控制台进行设备初始配置的指定参数。此参数仅在安装到空配置时可用，也就是说，未指定其他配置选项。 |

>Configure 和 Mode 脚本为[常规导入文件](/docs/getting-started/configuration-management#configuration-export-and-import)，接受有效的 MikroTik RouterOS CLI 命令。

## 准备计算机网络 {#prepare-your-computer-network}

1. 禁用计算机上的所有网络接口（WiFi、Ethernet、LTE 或任何其他连接），但用于安装的 Ethernet 接口除外。Netinstall 仅在只有一个活动接口时才能正常工作。
    :::warning
    强烈建议停用所有其他网络接口，以确保 Netinstall 选择正确的网络接口。
    :::

2. 为 Ethernet 接口配置静态 IP 地址：

    - 打开 **开始**，然后选择 **设置**。

    ![](/img/e177e8b51de21f60.png)

    - 转到 **网络和 Internet**，然后选择 **更改适配器选项**。

    ![](/img/41f294009d807abb.png)
    ![](/img/a45897907aee8b35.png)

    - 右键单击 **Ethernet** 接口，然后选择 **属性**。

    ![](/img/8f42bc4977e9dc89.png)

    - 选择 **Internet Protocol Version 4 (TCP/IPv4)**，然后单击 **属性**。

    ![](/img/fb1a3c22a8a034d2.png)

    - 勾选 **使用下面的 IP 地址** 并配置：IP 地址 `192.168.88.1`，子网掩码 `255.255.255.0`。

    ![](/img/0c4b10ebe6db913b.png)

:::tip
Netinstall 也可以在本地网络中运行。在这种情况下，可以跳过设置静态 IP 地址，但如果你不熟悉 Netinstall，强烈建议设置静态 IP 地址。
:::

## 启动 Netinstall {#start-netinstall}

1. 将 Netinstall 的 `.zip` 文件解压到方便的位置。

   ![](/img/baa819290ebdda2c.png)
   ![](/img/dad9c0e9fbc429ef.png)

2. 确认以太网接口已连接，然后运行 `Netinstall.exe`。
   :::danger
   Netinstall 需要管理员权限。请接受权限提示，以便 Netinstall 正常工作。

   **提示：** 如果严格按照本指南操作，你的计算机此时应没有 Internet 连接。Windows 10 可能会显示关于验证应用的警告，点击 **Run** 继续。
   :::

3. 出现提示时，在 **Public** 网络中允许 Netinstall 访问。

   ![](/img/868d42c748b371f1.png)

4. 配置 **Net booting** 设置：
   - 设置 **Client IP** 地址（必须唯一，且不能被你网络中的任何其他设备使用，包括你的计算机）。
   - 使用与计算机静态 IP 处于同一子网、但与计算机地址不同的 IP 地址。

   ![](/img/3cb60e47476f22b8.png)

## 连接设备 {#connect-the-device}

1. 使用以太网线将设备直接连接到计算机（中间不要经过任何其他设备）。
2. 将以太网线插入设备的 **Ether1** 端口或标有 **BOOT** 的端口。
   :::danger
   Some computers (especially USB Ethernet adapters) may create extra link flaps, causing Netinstall to fail to detect a device in Etherboot mode. If this occurs, use a switch between your device and computer, or use a RouterOS-powered router in bridge mode. If using a router in bridge mode, disable any DHCP client on the bridge interface and disable the [Detect Internet](/docs/diagnostics-monitoring-and-troubleshooting/detect-internet) feature.

   Netinstall uses BOOTP packets, which use the same port numbers as DHCP packets. If using a switch, ensure the bridge port is not blocked by other network devices. If you have DHCP snooping enabled, enable "trusted" on the bridge port facing the Netinstall PC.
   :::

3. Power up your device and put it into Etherboot mode.

## Install RouterOS

1. Wait for the device to appear in Netinstall.

2. Select the device and click **Browse**. Navigate to your RouterOS packages location and press **OK**.

   ![](/img/cdce5835cc961661.png)

3. The **"Keep old configuration"** process downloads the configuration database from the router, reinstalls the router (including disk formatting), and uploads the configuration back. This process applies only to the configuration itself and does not affect files, including databases like User Manager database, Dude database, and others.

   ![](/img/3c8668518faad329.png)

4. The **"Keep branding"** option allows you to retain the device's already installed branding package without reinstalling it using Netinstall.

   ![](/img/a9503edb1445efa4.png)

   :::tip
   When using the **Configure script** option, it is recommended to introduce a [delay](/docs/getting-started/configuration-management#startup-delay) before configuration execution.
   :::

5. Select your desired RouterOS packages and press **Install**.

   ![](/img/0965aedf27576b5a.png)

6. Wait for the installation to complete. Depending on the Netinstall version and device, a manual reboot may be required.

   ![](/img/d57d515d46955d0e.png)
   :::warning
   If you downloaded RouterOS packages for multiple architectures, Netinstall will only display the appropriate architecture packages for your device after selecting it. Unsupported packages will not appear in the window.

   If the installation does not start (progress bar not moving or no status shown), try closing and reopening Netinstall, or put the device into Etherboot mode again. If the issue persists, try using Netinstall on a different computer.
   :::

## Post-Installation

After using Netinstall, the device resets to defaults (unless you specified not to apply the default configuration or Keep old configuration). For security reasons, some devices are not accessible through the **Ether1** port when using the default configuration. See [Default configuration](/docs/getting-started/configuration-management/default-configurations) for details.

## Complete Setup

Your device is now ready. Configure your device as needed and reconnect it to your network.

[First Time Configuration](/docs/getting-started/first-time-configuration)

:::tip
Looking for a different installation method? See the [**Linux**](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux) or [**Netinstall Package**](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-package) instructions.
:::
