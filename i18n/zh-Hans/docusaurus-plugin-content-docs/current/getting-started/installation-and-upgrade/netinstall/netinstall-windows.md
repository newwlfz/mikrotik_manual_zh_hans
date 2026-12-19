---
sidebar_key: "getting-started/installation-and-upgrade/netinstall/netinstall-windows"
sidebar_position: 1
title: "Windows 版 Netinstall"
description: "在 Windows 上使用 Netinstall 安装或重新安装 RouterOS：为计算机配置静态 IP 地址，启动 Netinstall，以 Etherboot 模式连接设备，选择软件包和保留旧配置、branding 及脚本等选项，以及安装完成后的后续步骤。"
tags:
  - 'netinstall'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "Windows 版 Netinstall"
---

本指南说明如何在 Windows 计算机上使用 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 在 MikroTik 设备上安装 RouterOS。

## 前提条件 {#prerequisites}

:::tip
在运行 netinstall 工具之前，请确保已为计算机的接口设置静态 IP 地址。
:::

- 从[下载页面](https://mikrotik.com/download)下载 **Netinstall** 工具（Stable、Testing 或 Development 版本）。
- 从[下载页面](https://mikrotik.com/download)下载 RouterOS **System Package** 以及所需或设备要求的额外软件包（例如 `wireless`、`wifi-qcom` 或 `container`）。

:::tip
选择标记为 **Long-term** 或 **Stable** 的 RouterOS 版本。选择设备架构（例如 ARM64、ARM、MIPSBE 或 TILE）。如果不确定，请下载所有架构的 RouterOS 软件包：Netinstall 仅显示与所选设备匹配的软件包。
:::

该工具要求目标设备以 BOOTP 模式启动，才能检测并访问该设备。

### 可用操作和参数 {#available-actions-and-parameters}

| Control/Action | Description |
| :-- | :-- |
| **Net booting** | Enables, disables, and configures IP addressing for Netinstall's built-in BOOTP and TFTP server. This is required for netbooting a MikroTik device using the Netinstall client. |
| **Shutdown** | Shuts down the selected MikroTik device that is booted in Netinstall mode. |
| **Reboot** | Reboots the selected MikroTik device that is booted in Netinstall mode. |
| **Install** | Performs a RouterOS installation on the selected MikroTik device using the specified options. |
| **Cancel** | Cancels the current in-progress installation. |
| **Routers/Drives** | Displays devices available for installation. A device appears in this list only after it has been started in Netinstall mode. |
| **Packages** | Allows selection of the directory containing RouterOS package files and creation of package sets for use in subsequent installations. |

### Netinstall 参数 {#netinstall-parameters}

| 参数 | 说明 |
| :-- | :-- |
| **Auto Reboot** | 定义设备安装成功完成后执行的操作。 |
| **Software ID** | 显示当前设备的 Software ID。 |
| **Key** | 允许在安装期间指定并安装新的许可证密钥。默认情况下，Netinstall 会保留从设备检测到的许可证密钥。 |
| **Keep Old Configuration** | 指示 Netinstall 在安装后读取并恢复设备核心配置（/export；/users）。该选项不会保留用户文件、Container 或类似数据。 |
| **Keep Branding** | 指示 Netinstall 在设备上存在品牌包时保留该品牌包。<br/>出厂安装的品牌包无法丢弃，且始终会被保留。 |
| **Apply Default Config** | 如果启用，设备将在安装并重启后应用默认配置脚本。请参阅 `/system/default-configuration/script/print`。 |
| **Configure Script** | 允许在安装期间在设备上安装自定义默认配置脚本。该脚本会替换 RouterOS 提供的默认配置脚本。请参阅 `/system/default-configuration/custom-script/print`。该脚本在 RouterOS 更新期间会保留，并在后续配置重置后使用，直到使用新脚本重新安装设备或移除该脚本。该脚本可以从只读变量 `$defconfPassword` 和 `$defconfWifiPassword` 读取出厂设置的密码。 |
| **Mode Script** | 指定一次性自定义脚本，在安装后设备首次启动时运行。使用此脚本可在设备部署期间配置 **device‑mode**、**protected‑routerboot** 和其他设置。模式脚本会在任何自定义或默认配置脚本之前执行。完成后，脚本会自动从设备中删除。如果该脚本修改了 device-mode，设备将在执行后立即重启。 |
| **IP Address / Gateway / Baudrate** | Netinstall 会自动创建一个 Configure 脚本，其中包含指定参数，用于通过 IPv4 连接或串行控制台进行设备初始配置。该参数仅在安装到空配置时可用，即未指定其他配置选项。 |

Configure 脚本和 Mode 脚本是[导入文件](/docs/getting-started/configuration-management#import-a-configuration)：包含 RouterOS 命令的文本文件。

## 准备计算机的网络 {#prepare-your-computer-network}

1. 禁用计算机上的所有网络接口（WiFi、Ethernet、LTE 或任何其他连接），但用于安装的 Ethernet 接口除外。Netinstall 仅在只有一个活动接口时才能正常工作。
    :::warning
    强烈建议停用所有其他网络接口，以确保 Netinstall 选择正确的网络接口。
    :::

2. 为 Ethernet 接口配置静态 IP 地址：

    - 打开 **开始**，然后选择 **设置**。

    ![Windows Start menu with arrows to the Start button and the Settings gear](/img/e177e8b51de21f60.png)

    - 转到 **网络和 Internet**，然后选择 **更改适配器选项**。

    ![Windows Settings with an arrow to Network & Internet](/img/41f294009d807abb.png)
    ![Network & Internet Status page with an arrow to Change adapter options](/img/a45897907aee8b35.png)

    - 右键单击 **Ethernet** 接口，然后选择 **属性**。

    ![Network Connections with the context menu of the Ethernet adapter and an arrow to Properties](/img/8f42bc4977e9dc89.png)

    - 选择 **Internet Protocol Version 4 (TCP/IPv4)**，然后单击 **属性**。

    ![Ethernet Properties with Internet Protocol Version 4 (TCP/IPv4) selected](/img/fb1a3c22a8a034d2.png)

    勾选 **Use the following IP address**，然后配置：IP address 为 `192.168.88.2`，Subnet mask 为 `255.255.255.0`。Netinstall 不需要默认网关和 DNS 服务器，截图中将它们设为 `192.168.88.1`，但也可以留空。

    ![IPv4 Properties with the static address 192.168.88.2/24, gateway and DNS server 192.168.88.1](/img/0c4b10ebe6db913b.png)

:::tip
Netinstall 也可以在本地网络中运行。在这种情况下，可以跳过设置静态 IP 地址，但如果你不熟悉 Netinstall，强烈建议设置静态 IP 地址。
:::

## 启动 Netinstall {#start-netinstall}

1. 将 Netinstall 的 `.zip` 文件解压到方便的位置。

   ![File Explorer Downloads folder with the context menu of the Netinstall zip file and an arrow to Extract All](/img/baa819290ebdda2c.png)
   ![Extract Compressed Folders dialog with the destination folder and an arrow to Extract](/img/dad9c0e9fbc429ef.png)

2. 确认以太网接口已连接，然后运行 `Netinstall.exe`。
   :::danger
   Netinstall 需要管理员权限。请接受权限提示，以便 Netinstall 正常工作。

   如果已按照本指南操作，计算机将没有 Internet 连接，并且 Windows 可能会显示有关验证应用的警告。单击 **Run** 继续。
   :::

3. 出现提示时，在 **Public** 网络中允许 Netinstall 访问。

   ![Windows Defender Firewall alert for netinstall.exe with Public networks selected and an arrow to Allow access](/img/868d42c748b371f1.png)

4. 选择 **Net booting** 并配置相关设置：
   - 选择 **Boot Server enabled**。
   - 设置 **Client IP** 地址（该地址必须唯一，且未被网络中的其他设备使用，包括你的计算机）。
   - 使用与计算机静态 IP 处于同一子网、但与计算机地址不同的 IP 地址。
   - 点击 **OK**。

   ![Netinstall with the Network Booting Settings dialog: Boot Server enabled and Client IP address 192.168.88.3](/img/3cb60e47476f22b8.png)

## 连接设备 {#connect-the-device}

1. 使用以太网线将设备直接连接到计算机（中间不要经过任何其他设备）。
2. 将以太网线插入设备的 **Ether1** 端口或标有 **BOOT** 的端口。
   :::danger
   某些计算机（尤其是 USB 以太网适配器）可能会产生额外的链路抖动，导致 Netinstall 无法检测到处于 Etherboot 模式的设备。如果出现这种情况，请在设备与计算机之间使用交换机，或使用一台处于网桥模式、运行 RouterOS 的路由器。如果使用处于网桥模式的路由器，请禁用网桥接口上的任何 DHCP Client，并禁用 [Detect Internet](/docs/diagnostics-monitoring-and-troubleshooting/detect-internet) 功能。

   Netinstall 使用 BOOTP 数据包，其使用的端口号与 DHCP 数据包相同。如果使用交换机，请确保网桥端口未被其他网络设备阻塞。如果启用了 DHCP snooping，请在面向 Netinstall PC 的网桥端口上启用“trusted”。
   :::

3. 启动设备并使其进入 Etherboot 模式。

## Install RouterOS

1. 等待设备出现在 Netinstall 中。

2. 选择该设备并单击 **Browse**。转到 RouterOS 软件包所在位置，然后按 **OK**。

   ![Netinstall with the device selected, the Browse button and the routeros and wifi-qcom packages selected in the list](/img/cdce5835cc961661.png)

3. **“Keep old configuration”** 过程会从路由器下载配置数据库，重新安装路由器（包括格式化磁盘），然后将配置上传回去。该过程仅适用于配置本身，不会影响文件，包括 User Manager 数据库、Dude 数据库等。

   ![Netinstall with Keep old configuration selected for the device](/img/3c8668518faad329.png)

4. **“Keep branding”** 选项允许保留设备已安装的 branding 包，而无需使用 Netinstall 重新安装该包。

   ![Netinstall with Keep branding selected for the device](/img/a9503edb1445efa4.png)

   :::tip
   使用 **Configure script** 选项时，建议在执行配置前添加[延迟](/docs/getting-started/configuration-management#startup-delay)。
   :::

5. 选择所需的 RouterOS 软件包，然后按 **Install**。

   ![Netinstall with the device and two packages selected and the Install button marked](/img/0965aedf27576b5a.png)

6. 等待安装完成。取决于 Netinstall 版本和设备，可能需要手动重启。

   ![Netinstall with the device status Done and the message Installation finished successfully](/img/d57d515d46955d0e.png)
   :::warning
   如果下载了适用于多种架构的 RouterOS 软件包，Netinstall 只会在选择设备后显示适合该设备架构的软件包。不受支持的软件包不会显示在窗口中。

   如果安装未启动（进度条不动或未显示状态），请尝试关闭并重新打开 Netinstall，或再次将设备置于 Etherboot 模式。如果问题仍然存在，请尝试在另一台计算机上使用 Netinstall。
   :::

## 安装之后 {#after-the-installation}

使用 Netinstall 后，设备会重置为默认配置（除非指定不应用默认配置或 Keep old configuration）。出于安全原因，使用默认配置时，部分设备无法通过 **Ether1** 端口访问。详情请参阅 [默认配置](/docs/getting-started/configuration-management/default-configurations)。

## 完成设置 {#complete-setup}

设备现已就绪。请按需配置设备，然后将其重新连接到网络。

[First Time Configuration](/docs/getting-started/first-time-configuration)

:::tip
需要其他安装方式？请参阅 [Netinstall for Linux](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux) 或 [Netinstall package](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-package)。
:::
