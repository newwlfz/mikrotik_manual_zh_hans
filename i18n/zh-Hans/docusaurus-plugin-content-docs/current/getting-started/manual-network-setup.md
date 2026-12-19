---
sidebar_key: "getting-started/manual-network-setup"
sidebar_position: 2
title: "手动网络设置（无默认配置）"
description: "为没有默认配置的 MikroTik 路由器设置本地网络：从干净的配置开始，创建网桥，添加 LAN IP 地址并运行 DHCP Server 设置，可在 CLI 或 WinBox 和 WebFig 中完成。"
tags:
  - 'dhcp'
source: https://manual.mikrotik.com/docs/getting-started/manual-network-setup
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "手动网络设置（无默认配置）"
---

大多数 MikroTik 路由器出厂时都带有[默认配置](/docs/getting-started/configuration-management/default-configurations)，其中已包含网桥、LAN IP 地址、DHCP Server 和基本防火墙。如果保留默认配置，请跳过本页。

仅在设备**没有默认配置**，或已将其重置为干净状态时，才需执行以下步骤。完成后，计算机将从路由器获取 IP 地址，随后可继续参阅[首次配置](/docs/getting-started/first-time-configuration)中的互联网连接部分。

## 从空白配置开始 {#start-from-a-clean-configuration}

1. 保持网线未插：路由器此时还没有防火墙。稍后再将网线接入 **ether1** 端口。
2. 将计算机连接到其他任意 **Ethernet** 端口。
3. 打开 WinBox，通过邻居发现找到路由器。详情请参阅 [WinBox](/docs/management-tools/winbox) 页面。
4. 选择路由器的 MAC 地址，然后选择 **Connect**。以 `admin` 登录，密码为设备标签上的密码，详见 [Default Configuration Passwords](/docs/getting-started/configuration-management/default-configuration-passwords)。

如果路由器已有配置，请使用以下命令从完全干净的配置开始：

```ros
/system/reset-configuration no-defaults=yes skip-backup=yes
```

路由器重启后不再包含默认配置：无网桥、无 IP 地址、无 DHCP Server 且无防火墙规则。重启后，在 WinBox 中再次通过 MAC 地址连接。

在 WinBox 中，打开 **System > Reset Configuration**，选择 **No Default Configuration** 和 **Do Not Backup**，然后选择 **Reset Configuration**：

![WinBox System menu with Reset Configuration selected, and the Reset Configuration dialog with No Default Configuration and Do Not Backup selected and the Reset Configuration button](/img/36c689cf791cbd73.png)

## 创建网桥并分配 IP 地址 {#create-a-bridge-and-assign-an-ip-address}

通过 MAC 地址建立的连接仅在同一网段内有效，且可能不可靠，因此首要任务是实现 IP 连通性：

- 创建网桥接口，并将 LAN 端口添加到其中。
- 为网桥接口添加 IP 地址。
- 设置 DHCP Server。

<Tabs>
<TabItem value="cli" label="CLI" default>

创建网桥，向其添加以太网端口，并为网桥添加 IP 地址：

```ros
/interface/bridge/add name=bridge1
/interface/bridge/port/add interface=ether2 bridge=bridge1
/ip/address/add address=192.168.88.1/24 interface=bridge1
```

对要加入网桥的每个 LAN 端口重复执行第二条命令，例如 `ether3` 到 `ether5`。不要添加互联网端口（`ether1`）。请在网桥上设置 IP 地址，而不是在其端口上设置。

</TabItem>
<TabItem value="winbox" label="WinBox / WebFig">

1. 打开 **Bridge** 窗口，切换到 **Bridge** 选项卡。
   - 选择 <kbd>**New**</kbd> 或 <kbd>**+**</kbd> 打开新对话框。保留默认名称 **bridge1** 或输入自定义名称，然后选择 <kbd>**OK**</kbd>。

     ![WinBox Bridge window: New selected, and the new interface dialog with the name bridge1 and the OK button](/img/5e212f2237271f88.png)
2. Open the **Ports** tab and select <kbd>**New**</kbd> or <kbd>**+**</kbd> to open another dialog.
   - Select **ether2** as the interface and **bridge1** as the bridge, and select <kbd>**OK**</kbd>. Repeat this step for each port you want in the bridge.

     ![WinBox Bridge window, Ports tab: New selected, and the Bridge Port dialog with the interface ether2, the bridge bridge1 and the OK button](/img/a838eb33fc38a49c.png)
   - Close the Bridge window.
3. Open **IP > Addresses**.
   - Select <kbd>**New**</kbd> or <kbd>**+**</kbd> to open a new dialog.
   - Enter the address **`192.168.88.1/24`** and select **bridge1** as the interface.

     ![WinBox IP menu with Addresses selected, and the new address dialog with the address 192.168.88.1/24, the interface bridge1 and the OK button](/img/895805f4eba17159.png)
   - Select <kbd>**OK**</kbd>.

</TabItem>
</Tabs>

## 配置 DHCP Server {#set-up-a-dhcp-server}

<Tabs>
<TabItem value="cli" label="CLI" default>

setup 命令会提出几个问题，并根据网桥的地址为其中大部分问题给出建议答案。在接口处输入 `bridge1`，在 `send dns` 处输入 `yes`，然后按 <kbd>Enter</kbd> 接受其他值：

```ros
[admin@MikroTik] > /ip/dhcp-server/setup
Select interface to run DHCP server on

dhcp server interface: bridge1
Select network for DHCP addresses

dhcp address space: 192.168.88.0/24
Select gateway for given network

gateway for dhcp network: 192.168.88.1
Select pool of ip addresses given out by DHCP server

addresses to give out: 192.168.88.2-192.168.88.254
Select whether the DHCP server sends DNS servers to clients

send dns: yes
Select DNS servers (leave empty to use servers from DNS settings)

dns servers:
Select lease time

lease time: 1800s
```

在 `dns servers` 处，setup 会建议路由器当时使用的 DNS 服务器。将该字段留空：DHCP 服务器随后会把路由器本身从 [DNS](/docs/network-management/dns) 设置中使用的 DNS 服务器提供给客户端。设置好互联网连接后，这些通常就是 ISP 的 DNS 服务器。

</TabItem>
<TabItem value="winbox" label="WinBox / WebFig">

DHCP 服务器设置也可在 [WinBox](/docs/management-tools/winbox) 和 [WebFig](/docs/management-tools/webfig) 中进行：

- 打开 **IP > DHCP Server**，在 **DHCP** 选项卡中。
- 选择 <kbd>**DHCP Setup**</kbd> 打开设置对话框。

  ![WinBox IP menu with DHCP Server selected, the DHCP Setup button, and the DHCP Setup dialog with the DHCP Server Interface bridge1 and the Next button](/img/bc007e09d5e538fa.png)

- 选择 **bridge1** 作为 **DHCP Server Interface**，然后选择 <kbd>**Next**</kbd>。
- 按照 CLI 选项卡中的方式回答设置过程中的其他问题。

</TabItem>
</Tabs>

## 检查连接 {#check-the-connection}

现在，计算机自动从路由器获取 IP 地址，范围为 `192.168.88.2` 到 `192.168.88.254`。在路由器上，租约中会显示计算机获取到的地址：

```ros
[admin@MikroTik] > /ip/dhcp-server/lease/print
Flags: D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS
#   ADDRESS         MAC-ADDRESS
0 D 192.168.88.254  42:54:43:1C:5A:D9
```

关闭 WinBox，然后再次通过路由器的 IP 地址 **`192.168.88.1`** 连接到路由器。

当 IP 连接正常后，继续执行 [配置互联网连接](/docs/getting-started/first-time-configuration#configuring-the-internet-connection-wan) 以及首次配置的其余部分。路由器目前尚未设置防火墙：在将网线连接到 `ether1` 之前，请按照 [保护路由器安全](/docs/getting-started/securing-your-router) 中的说明进行设置。
