---
sidebar_key: "getting-started/first-time-configuration"
sidebar_position: 1
title: "First Time Configuration"
description: 'Set up a new MikroTik router for a home or office: connect and log in, set a password, keep or replace the default configuration, connect to the internet with DHCP, a static address or PPPoE, check the connection, set up NAT and port forwarding, and Wi-Fi, with WinBox and CLI steps.'
tags:
  - 'dhcp'
  - 'firewall'
source: https://manual.mikrotik.com/docs/getting-started/first-time-configuration
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:45:46.251Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本页介绍如何将一台新的 MikroTik 路由器设置为家庭或办公网络的网关：在 `ether1` 上配置互联网连接，在其他端口和 Wi-Fi 上配置本地网络，并配置地址转换（NAT）以使本地设备能够访问互联网。

## 开始之前 {#before-you-begin}

### 前提条件 {#prerequisites}

需要准备：

- 一台 MikroTik 路由器。
- 一台带以太网端口的计算机（推荐）。如果路由器带有无线接入点，通过 Wi-Fi 配置同样可行。
- 一根以太网线。
- 来自互联网服务提供商（ISP）的有效互联网连接。
- 30 到 60 分钟不被打断的时间。

### 关键概念 {#key-concepts}

- **默认配置**：路由器出厂时的设置。可将其更改为适合您的网络。
- **网桥**：将多个物理端口连接为一个网段的虚拟接口。
- **DHCP**：自动为设备分配 IP 地址的协议。
- **NAT**：网络地址转换，使多台设备可以共享一个公网 IP 地址。
- **防火墙**：控制和过滤网络流量的一组规则。

### 选择配置方法 {#choose-your-configuration-method}

本指南介绍配置 RouterOS 的两种方式：

- 图形界面：[WinBox](/docs/management-tools/winbox) 或 [WebFig](/docs/management-tools/webfig)。任务包含图形操作步骤时，这些步骤位于 **WinBox / WebFig** 选项卡中。
- 命令行接口（CLI）：代码块中的命令。可将其粘贴到 WinBox 或 WebFig 的 **New Terminal** 中，或粘贴到 SSH 会话中。本页面的大多数任务以 CLI 形式展示。

:::tip
每完成一个主要步骤后保存备份，以便可以恢复到可正常工作的配置。在 WinBox 中，打开 **Files**，选择 **Backup**，然后输入一个描述性的名称，例如 `after-internet-setup`。在 CLI 中：

```ros
[admin@MikroTik] > /system/backup/save name=after-internet-setup
Configuration backup saved
```

要恢复到备份，请在 **Files** 窗口中选择该文件，然后选择 **Restore**。路由器会加载备份并重启。详情请参阅 [Backup](/docs/getting-started/configuration-management/backup) 页面。
:::

## 访问路由器 {#accessing-the-router}

大多数 MikroTik 路由器出厂时带有默认配置，可直接连接使用。部分专业设备（如 CCR 系列）出厂时仅带最小配置或不带配置。在这类设备上，请先按照[手动网络设置](/docs/getting-started/manual-network-setup)所述配置本地网络。

### 步骤 1：物理连接 {#step-1-physical-connection}

1. 将 ISP 线缆连接到 **ether1**，默认配置将其用作互联网（WAN）端口。
2. 将计算机连接到路由器的任意其他以太网端口。
3. 打开路由器电源，等待约一分钟，直至其完成启动。

```mermaid
flowchart LR
  ISP["Internet (ISP)"] --- E1["ether1"]
  subgraph R["MikroTik router"]
    E1
    LAN["ether2 to ether5, Wi-Fi"]
  end
  LAN --- PC["Computer, switch and other devices"]
  LAN -.- WIFI["Wi-Fi clients"]
```

### 步骤 2：连接到路由器 {#step-2-connect-to-the-router}

使用以下工具之一：

- 网页浏览器：打开 `http://192.168.88.1` 访问 [WebFig](/docs/management-tools/webfig)。路由器采用默认配置时，此方式有效。
- [WinBox](/docs/management-tools/winbox)，适用于 Windows、macOS 和 Linux 的桌面应用程序。它还能发现没有 IP 地址的路由器。
- 适用于 iOS 和 Android 的 MikroTik 移动应用。

获取 WinBox：针对你的操作系统[下载](https://mt.lv/winbox)：

- **Windows：**包含 `WinBox.exe` 的 ZIP 压缩包。
- **Linux：**包含二进制可执行文件的 ZIP 压缩包。
- **macOS：**DMG 安装包。

WinBox 无需安装：

1. 解压或打开下载的安装包。
2. 启动 WinBox：
   - Windows：运行 `WinBox.exe`。
   - Linux：为二进制文件添加可执行权限并运行。
   - macOS：打开 `.dmg` 并启动 WinBox。

[WinBox](/docs/management-tools/winbox) 页面提供了更多细节。

### 步骤 3：通过邻居发现查找路由器 {#step-3-find-your-router-using-neighbor-discovery}

1. 打开 WinBox。
2. 在 **Select from** 列表中选择 **Neighbors**。
3. 路由器会出现在 **Neighbors** 列表中。
4. 双击该路由器以连接。如果 IP 地址不可达或显示为 `0.0.0.0`，请使用 **MAC address**。
5. 登录：
   - **Username：**`admin`。
   - **Password：**设备标签上打印的密码。较旧型号没有密码：将该字段留空。[Default Configuration Passwords](/docs/getting-started/configuration-management/default-configuration-passwords) 页面说明了标签的位置。

### 步骤 4：保护路由器 {#step-4-protecting-the-router}

在能够访问路由器后，立即对其进行保护，防止未经授权的访问：

1. **设置强管理员密码。** 空密码会让网络中的任何人都能完全访问路由器。
2. **保留防火墙。** 大多数 MikroTik 路由器出厂时都带有默认防火墙，可阻止互联网上最常见的攻击。不要禁用其规则；仅在需要时添加新规则。
3. **不要向互联网开放管理访问。** 这一点在没有默认防火墙的设备上尤为重要。如需远程访问，请使用 **WireGuard** 或 **IPsec** 等 VPN，而不要开放管理端口。

### 用户密码管理 {#user-password-management}

选择一个符合以下条件的密码：

- 至少包含 12 个字符。
- 混合使用大写字母、小写字母、数字和符号。
- 不是字典单词或简单规律。

:::danger
请记住密码。密码丢失后无法找回：必须重置路由器或重新安装 RouterOS。
:::

在 CLI 中设置 `admin` 用户的密码：

```ros
/user/set admin password="Replace-With-Your-Own-Password"
```

在 CLI 中，引号内的 `$` 会开始一个变量名，命令将因语法错误而失败。请在密码中的每个 `$` 前加一个反斜杠，例如 `password="Abc-123\$xyz"` 将密码设置为 `Abc-123$xyz`。

或者更改当前登录用户的密码。`/password` 命令会要求输入旧密码，并两次输入新密码：

```ros
[admin@MikroTik] > /password
old-password: ***************
new-password: ****************
confirm-new-password: ****************
```

`/password` 命令中的 `$` 前不需要反斜杠。

用户可在 [`/user`](/docs/getting-started/docs/cli-reference/user) 菜单中管理。以下命令添加一个使用其自身名称的管理员：

```ros
/user/add name=myname group=full \
    password="Replace-With-Your-Own-Password"
```

:::tip
使用强密码创建自己的管理员账户，用该账户登录以确认其正常工作，然后禁用或删除默认的 `admin` 用户：

```ros
/user/remove admin
```
:::

## 了解默认配置 {#understanding-default-configuration}

首次连接到 MikroTik 路由器时，可能会显示有关[默认配置](/docs/getting-started/configuration-management/default-configurations)的提示：

- **对于初学者：** 保留默认配置。它提供基本安全性和必要的服务。
- **包含内容：** 在家庭路由器上，包括防火墙、用于本地网络的 DHCP Server、位于互联网端口上的 DHCP Client、NAT 以及 Wi-Fi 安全设置（无线型号）。
- **可以更改：** 逐步自定义配置，并将其结构保留为基础。

![The RouterOS Default Configuration window: the welcome text with five steps to secure the router, the router mode summary, the LAN and Wi-Fi settings, and the Remove Configuration and OK buttons](/img/37a911aa919894e3.png)

:::danger
删除默认配置会移除所有内置安全规则和服务。仅当您计划自行配置路由器时才执行此操作。
:::

要恢复默认配置，请按照 [RouterOS configuration reset](/docs/getting-started/configuration-management/routeros-configuration-reset) 中所述重置配置。

如果设备**没有默认配置**，或者将其重置为干净状态，请先按照 [手动网络设置](/docs/getting-started/manual-network-setup) 中的说明设置网桥、LAN IP 地址和 DHCP Server，然后再继续此处操作。

## 配置互联网连接（WAN） {#configuring-the-internet-connection-wan}

要连接路由器到互联网，先确认 ISP 使用的连接类型。咨询 ISP，或对照以下说明：

- **DHCP（动态 IP）**：大多数电缆调制解调器和许多光纤连接。插入网线后，路由器会自动获取地址。
- **静态 IP**：企业连接和部分家庭光纤。ISP 已向你提供 IP 地址、网关和 DNS 服务器。
- **PPPoE**：DSL 连接和部分光纤提供商。ISP 已向你提供用户名和密码。

:::tip
如果不确定，请先尝试 DHCP：这是家庭连接中最常见的连接类型。
:::

### DHCP / 动态 IP（最常见） {#dhcp--dynamic-ip-most-common}

路由器在互联网端口上运行 DHCP Client，从 ISP 获取 IP 地址、DNS 服务器和默认路由。家用路由器的默认配置已在 `ether1` 上启用该客户端。要自行添加：

```ros
/ip/dhcp-client/add disabled=no interface=ether1
```

检查该客户端是否已获取地址且状态为 `bound`：

```ros
[admin@MikroTik] > /ip/dhcp-client/print where interface=ether1
Columns: NAME, INTERFACE, USE-PEER-DNS, ADD-DEFAULT-ROUTE, STATUS, ADDRESS
# NAME     INTERFACE  USE-PEER-DNS  ADD  STATUS  ADDRESS
0 client2  ether1     yes           yes  bound   203.0.113.100/24
```

### Static IP

如果 ISP 提供了固定的网络设置，请使用静态地址，例如：

- IP 地址：`203.0.113.100/24`
- 网关：`203.0.113.1`
- DNS 服务器：`8.8.8.8`

在默认配置下，路由器会在 `ether1` 上运行 DHCP Client。请将其禁用，以免它自行添加地址和默认路由：

```ros
/ip/dhcp-client/disable [find interface=ether1]
```

然后为互联网端口添加 IP 地址，通过网关添加默认路由，并设置 DNS 服务器：

```ros
/ip/address/add address=203.0.113.100/24 interface=ether1
/ip/route/add gateway=203.0.113.1
/ip/dns/set servers=8.8.8.8
```

然后按照“验证互联网连接”中所述检查连接。

### PPPoE

当 ISP 向您提供了用户名和密码（DSL 中常见）时，请使用 PPPoE。PPPoE 客户端会获取动态 IP 地址，并且可以添加 ISP 的默认路由和 DNS 服务器。

<Tabs>
<TabItem value="cli" label="CLI" default>

将用户名和密码替换为 ISP 提供的用户名和密码：

```ros
/interface/pppoe-client
add disabled=no interface=ether1 user="ISP-USERNAME" \
    password="ISP-PASSWORD" \
    add-default-route=yes use-peer-dns=yes
```

检查客户端已连接，并已从 ISP 获取地址：

```ros
[admin@MikroTik] > /ip/address/print where interface=pppoe-out1
Flags: D - DYNAMIC
Columns: ADDRESS, NETWORK, INTERFACE, VRF
#   ADDRESS            NETWORK       INTERFACE   VRF
1 D 198.51.100.100/32  198.51.100.1  pppoe-out1  main
```

</TabItem>
<TabItem value="winbox" label="WinBox / WebFig">

1. 打开 **PPP** 窗口，进入 **Interface** 标签页。
2. 选择 <kbd>**New**</kbd> 或 <kbd>**+**</kbd> 添加接口。
3. 在列表中选择 **PPPoE Client**。
4. 保留或修改名称（`pppoe-out1`），并选择 **ether1** 作为接口。

   ![WinBox PPP window: New, PPPoE Client chosen in the list, and the new interface dialog with the name pppoe-out1 and the interface ether1](/img/edf9954b4e4acb7b.png)
5. On the **Dial Out** tab, enter the username and password from your ISP.
6. Set any other parameters your ISP requires.
7. Select <kbd>**OK**</kbd> to save the settings.

   ![WinBox PPPoE client Dial Out tab with the user me, a password, Add Default Route selected, and the OK button](/img/b58b7f7c04d8c45d.png)

</TabItem>
</Tabs>

:::warning
With PPPoE, the internet interface is **pppoe-out1**, not **ether1**. Use `pppoe-out1` in every later setting that refers to the internet port, for example in NAT and firewall rules. If you use the `WAN` interface list (the default configuration does), add `pppoe-out1` to it, otherwise local devices cannot reach the internet through the PPPoE connection:

```ros
/interface/list/member/add list=WAN interface=pppoe-out1
```

:::

## Verify Internet Connectivity

Check that the router itself reaches the internet. First ping a public IP address, for example the Google public DNS server `8.8.8.8`:

```ros
[admin@MikroTik] > /ping 8.8.8.8 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 8.8.8.8                                    56 116 1ms105us
    1 8.8.8.8                                    56 115 1ms885us
    2 8.8.8.8                                    56 115 1ms972us
    sent=3 received=3 packet-loss=0% min-rtt=1ms105us avg-rtt=1ms654us
   max-rtt=1ms972us
```

Then ping a domain name, which also tests DNS:

```ros
[admin@MikroTik] > /ping google.com count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 142.251.13.101                             56 113 1ms536us
    1 142.251.13.101                             56 113 1ms615us
    2 142.251.13.101                             56 113 1ms610us
    sent=3 received=3 packet-loss=0% min-rtt=1ms536us avg-rtt=1ms587us
   max-rtt=1ms615us
```

Without `count`, ping runs until you press <kbd>Ctrl</kbd>+<kbd>C</kbd>.

If the IP address answers but the domain name does not, the connection works but DNS is not set up correctly. If both answer, the internet connection of the router works. If the IP address does not answer, see the troubleshooting section at the end of this page.

Devices in the local network also need a NAT rule before they can reach the internet, as described in the next section.

## NAT Configuration

:::note
The **default configuration** of a home router already has a source NAT (masquerade) rule for the internet port, so local devices reach the internet without more steps, and you can skip this section. The steps here are for a router with **no default configuration** or a custom setup.
:::

Local devices use private addresses, which are not routed on the internet: a server on the internet could not send its replies back to them. The router therefore replaces the private source address of their outgoing packets with its own public address. A source NAT rule with the `masquerade` action does this on the internet port:

```ros
/ip/firewall/nat
add chain=srcnat out-interface=ether1 action=masquerade
```

:::warning
If the internet connection is PPPoE, LTE or another interface type, set `out-interface` to that interface, for example `pppoe-out1`.
:::

An interface list makes the rules easier to maintain, because the rules refer to the list and you only change its members. The default configuration uses a list named `WAN`. Create the list and add the internet port to it:

```ros
/interface/list/add name=WAN
/interface/list/member/add list=WAN interface=ether1
```

Then use the list in the NAT rule. Add this rule instead of the rule with `out-interface`, not in addition to it:

```ros
/ip/firewall/nat
add chain=srcnat out-interface-list=WAN ipsec-policy=out,none \
    action=masquerade
```

`ipsec-policy=out,none` leaves out the packets that an IPsec policy sends through a tunnel, so they keep their original source address.

To check the rule, ping a public address from a computer in the local network, then look at the counters of the rule on the router. The `PACKETS` counter grows with each new connection:

```ros
[admin@MikroTik] > /ip/firewall/nat/print stats
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION      BYTES  PACKETS
0 srcnat  masquerade     56        1
```

Source NAT changes only the outgoing connections and the replies to them. It is not a firewall: on a router with the default configuration, the firewall drops new connections from the internet to local devices, except those that a `dst-nat` rule translated.

### Port Forwarding

Sometimes a local device must be reachable from the internet on a specific port. Give the device a [static DHCP lease](/docs/network-management/dhcp/server#give-a-device-a-fixed-address), so that its address does not change. For example, a computer with the address `192.168.88.254` should accept Remote Desktop (RDP) connections, which use TCP port 3389. A destination NAT rule sends these connections to the computer:

```ros
/ip/firewall/nat/add chain=dstnat action=dst-nat protocol=tcp \
    dst-port=3389 in-interface-list=WAN to-addresses=192.168.88.254 \
    to-ports=3389
```

`in-interface-list=WAN` limits the rule to connections that come in from the internet. Without it, the rule also catches local devices that connect to port 3389 of any server on the internet and sends them to `192.168.88.254` instead. If you did not create the `WAN` list, use `in-interface=ether1`.

`dst-port` is the port on the public address of the router, and `to-ports` is the port on the device, so they can differ. For example, with `dst-port=13389`, RDP clients on the internet connect to port 13389 and reach port 3389 on `192.168.88.254`.

When a client on the internet connects to port 3389 of the router, the counter of the rule grows:

```ros
[admin@MikroTik] > /ip/firewall/nat/print stats
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION      BYTES  PACKETS
0 srcnat  masquerade     56        1
1 dstnat  dst-nat        60        1
```

:::tip
If your firewall drops forwarded traffic by default, it must also accept the forwarded connections. The default configuration accepts connections that a `dst-nat` rule translated.
:::

## Setting up Wireless / WiFi

How you configure wireless depends on the wireless driver of your device:

- **WiFi** (`/interface/wifi`): devices with the newer WiFi driver. The wireless interfaces are named `wifi1`, `wifi2`.
- **Legacy wireless** (`/interface/wireless`): devices with the older wireless driver. The wireless interfaces are named `wlan1`, `wlan2`.

`/interface/print` shows which names your device has. Configure Wi-Fi from a computer that is connected with a cable: changes to the radios interrupt wireless connections.

This guide sets up a basic secured access point: an SSID with a WPA2/WPA3 password. For more (Wi-Fi 6 and 7, multi-link operation, several radios, CAPsMAN, repeaters), see the [Wireless](/docs/getting-started/docs/wireless) section.

:::note
The examples use the country `Latvia`, the SSID `MikroTik-12345`, WPA2/WPA3 where the device supports it, and WPS disabled. Set your own country: it decides which channels and transmit power the router may use.
:::

<Tabs>
<TabItem value="wifi" label="WiFi (/interface/wifi)" default>

Create a security profile:

```ros
/interface/wifi/security
add name=myProfile authentication-types=wpa2-psk,wpa3-psk \
  passphrase="YOUR_STRONG_PASSWORD"
```

Configure the radios. On a device with one radio, use only the first command:

```ros
/interface wifi
set [ find default-name=wifi1 ] configuration.country=Latvia \
  .mode=ap .ssid="MikroTik-12345" .hide-ssid=no \
  channel.width=20mhz disabled=no \
  security=myProfile security.wps=disable

set [ find default-name=wifi2 ] configuration.country=Latvia \
  .mode=ap .ssid="MikroTik-12345" .hide-ssid=no \
  channel.width=20mhz disabled=no \
  security=myProfile security.wps=disable
```

![WinBox settings of wifi1 and wifi2 side by side: Enabled, SSID MikroTik-12345, country Latvia, security profile myProfile with WPA2 PSK and WPA3 PSK selected, and the OK button](/img/1cb7c0cf6e4760c3.png)

</TabItem>
<TabItem value="legacy" label="Legacy wireless (/interface/wireless)">

Create a security profile:

```ros
/interface/wireless/security-profiles
add name="myProfile" authentication-types=wpa2-psk mode=dynamic-keys \
wpa2-pre-shared-key="YOUR_STRONG_PASSWORD"
```

Configure the radios. On a device with one radio, use only the first command:

```ros
/interface wireless
set [ find default-name=wlan1 ] band=2ghz-b/g/n \
  channel-width=20/40mhz-Ce distance=indoors \
  mode=ap-bridge ssid=MikroTik-12345 wireless-protocol=802.11 \
  security-profile=myProfile frequency-mode=regulatory-domain \
  country=latvia antenna-gain=3

set [ find default-name=wlan2 ] band=5ghz-a/n/ac \
  channel-width=20/40mhz-Ce distance=indoors \
  mode=ap-bridge ssid=MikroTik-12345 wireless-protocol=802.11 \
  security-profile=myProfile frequency-mode=regulatory-domain \
  country=latvia antenna-gain=3
```

<video controls width="600">
  <source src="/videos/wireless-setup_video.mp4" type="video/mp4" />
</video>

</TabItem>
</Tabs>

### Add the wireless interface to the bridge

Every wireless interface that serves the local network must be a port of the LAN bridge. Otherwise wireless clients can connect to the Wi-Fi network, but they get no address from the DHCP server and cannot reach the local network or the internet.

:::note
With the **default configuration**, the wireless interfaces are already ports of the LAN bridge (named `bridge`), and you can skip this step. It is needed after a [manual network setup](/docs/getting-started/manual-network-setup), which names the bridge `bridge1`.
:::

```ros
/interface/bridge/port
add interface=wifi1 bridge=bridge1
add interface=wifi2 bridge=bridge1
```

For legacy wireless, use the `wlan` interface names instead (for example `wlan1` and `wlan2`).

## Configuration Complete

The router now:

- Gives local devices access to the internet.
- Gives local devices their IP addresses with DHCP.
- With the default firewall, drops new connections from the internet to local devices.
- Provides Wi-Fi (on wireless models).

You can continue with VPNs, VLANs, routing, monitoring and network management.

## Next: Secure Your Router

Before you put the router into production, protect it against unauthorized access: use a strong password and your own username, keep the default firewall rules, limit the management services, and disable the features you do not use.

[Securing your router](/docs/getting-started/securing-your-router) has the full checklist: firewall rules for the internet port, MAC access and neighbor discovery limits, management service ports, and SSH strong cryptography.

## Troubleshooting

RouterOS has several troubleshooting tools: ping, traceroute, torch, the packet sniffer, the bandwidth test and others. The ping tool was used earlier on this page to verify the internet connection.

### Troubleshoot if ping fails

Ping only tells you that a destination is **unreachable**, not why. If a computer behind the router cannot reach `www.google.com`, check the most common mistakes in this order:

![Flowchart for a computer that cannot reach www.google.com: check ping from the router, then from the computer to the router, then from the computer to the internet, the ISP gateway, DNS, source NAT and traceroute](/img/b7cb6bca84393134.jpg)

1. Can the router ping `www.google.com`? If not, check the IP address of the router, its default route and its DNS settings.
2. Can the computer ping the IP address of the router? If not, check the IP address and default route of the computer, and the Ethernet cable.
3. Can the computer ping `www.google.com`? If yes, the connection works.
4. If not, check DNS: the computer needs a working DNS server, or the router must answer DNS requests (`allow-remote-requests=yes` in [`/ip/dns`](/docs/cli-reference/ip/dns)). Then check that the router has a source NAT (masquerade) rule.
5. If DNS and NAT are in order, can the computer ping the gateway of the ISP? If not, go back to step 2.
6. If it can, run `/tool/traceroute` to the destination. If the trace times out in the network of the ISP, contact your ISP.

:::tip
If you are not sure how to configure your router, MikroTik [consultants](https://mikrotik.com/consultants) can help.
:::
