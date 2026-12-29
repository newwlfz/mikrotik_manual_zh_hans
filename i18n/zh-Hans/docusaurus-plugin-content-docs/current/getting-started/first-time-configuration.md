---
sidebar_key: "getting-started/first-time-configuration"
sidebar_position: 1
title: "首次配置"
description: "为家庭或办公室设置新的 MikroTik 路由器：连接并登录、设置密码、保留或替换默认配置、通过 DHCP、静态地址或 PPPoE 连接互联网、检查连接、设置 NAT 和端口转发以及 Wi-Fi，并提供 WinBox 和 CLI 操作步骤。"
tags:
  - 'dhcp'
  - 'firewall'
source: https://manual.mikrotik.com/docs/getting-started/first-time-configuration
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "首次配置"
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

- 图形界面：[WinBox](../management-tools/winbox.md) 或 [WebFig](../management-tools/webfig.md)。任务包含图形操作步骤时，这些步骤位于 **WinBox / WebFig** 选项卡中。
- 命令行接口（CLI）：代码块中的命令。可将其粘贴到 WinBox 或 WebFig 的 **New Terminal** 中，或粘贴到 SSH 会话中。本页面的大多数任务以 CLI 形式展示。

:::tip
每完成一个主要步骤后保存备份，以便可以恢复到可正常工作的配置。在 WinBox 中，打开 **Files**，选择 **Backup**，然后输入一个描述性的名称，例如 `after-internet-setup`。在 CLI 中：

```ros
[admin@MikroTik] > /system/backup/save name=after-internet-setup
Configuration backup saved
```

要恢复到备份，请在 **Files** 窗口中选择该文件，然后选择 **Restore**。路由器会加载备份并重启。详情请参阅 [备份](./configuration-management/backup.md) 页面。
:::

## 访问路由器 {#accessing-the-router}

大多数 MikroTik 路由器出厂时带有默认配置，可直接连接使用。部分专业设备（如 CCR 系列）出厂时仅带最小配置或不带配置。在这类设备上，请先按照[手动网络设置](./manual-network-setup.md)所述配置本地网络。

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

- 网页浏览器：打开 `http://192.168.88.1` 访问 [WebFig](../management-tools/webfig.md)。路由器采用默认配置时，此方式有效。
- [WinBox](../management-tools/winbox.md)，适用于 Windows、macOS 和 Linux 的桌面应用程序。它还能发现没有 IP 地址的路由器。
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

[WinBox](../management-tools/winbox.md) 页面提供了更多细节。

### 步骤 3：通过邻居发现查找路由器 {#step-3-find-your-router-using-neighbor-discovery}

1. 打开 WinBox。
2. 在 **Select from** 列表中选择 **Neighbors**。
3. 路由器会出现在 **Neighbors** 列表中。
4. 双击该路由器以连接。如果 IP 地址不可达或显示为 `0.0.0.0`，请使用 **MAC address**。
5. 登录：
   - **Username：**`admin`。
   - **Password：**设备标签上打印的密码。较旧型号没有密码：将该字段留空。[默认配置密码](./configuration-management/default-configuration-passwords.md) 页面说明了标签的位置。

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

在 CLI 中，密码中的每个 `$`、`"` 和 `\` 前面都要加反斜杠。例如，`password="Abc-123\$xyz"` 会将密码设置为 `Abc-123$xyz`。不加反斜杠时，`$` 会开始一个变量名。如果后面跟的是字母或数字，路由器会把 `$` 和变量名替换为变量的值（通常为空），并设置一个更短的密码，且不报错。如果后面跟的是其他字符，命令会因语法错误而失败。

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

首次连接到 MikroTik 路由器时，可能会显示有关[默认配置](./configuration-management/default-configurations.md)的提示：

- **对于初学者：** 保留默认配置。它提供基本安全性和必要的服务。
- **包含内容：** 在家庭路由器上，包括防火墙、用于本地网络的 DHCP Server、位于互联网端口上的 DHCP Client、NAT 以及 Wi-Fi 安全设置（无线型号）。
- **可以更改：** 逐步自定义配置，并将其结构保留为基础。

![The RouterOS Default Configuration window: the welcome text with five steps to secure the router, the router mode summary, the LAN and Wi-Fi settings, and the Remove Configuration and OK buttons](/img/37a911aa919894e3.png)

:::danger
删除默认配置会移除所有内置安全规则和服务。仅当您计划自行配置路由器时才执行此操作。
:::

要恢复默认配置，请按照 [RouterOS 配置重置](./configuration-management/routeros-configuration-reset.md) 中所述重置配置。

如果设备**没有默认配置**，或者将其重置为干净状态，请先按照 [手动网络设置](./manual-network-setup.md) 中的说明设置网桥、LAN IP 地址和 DHCP Server，然后再继续此处操作。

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

### 静态 IP {#static-ip}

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
使用 PPPoE 时，互联网接口是 **pppoe-out1**，而不是 **ether1**。在之后所有涉及互联网端口的设置中（例如 NAT 和防火墙规则），都要使用 `pppoe-out1`。如果使用了 `WAN` 接口列表（默认配置中就是这样），请将 `pppoe-out1` 添加到该列表中，否则本地设备无法通过 PPPoE 连接访问互联网：

```ros
/interface/list/member/add list=WAN interface=pppoe-out1
```
:::

## 验证互联网连接 {#verify-internet-connectivity}

检查路由器本身是否能访问互联网。首先 Ping 一个公网 IP 地址，例如 Google 公共 DNS 服务器 `8.8.8.8`：

```ros
[admin@MikroTik] > /ping 8.8.8.8 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 8.8.8.8                                    56 116 1ms105us
    1 8.8.8.8                                    56 115 1ms885us
    2 8.8.8.8                                    56 115 1ms972us
    sent=3 received=3 packet-loss=0% min-rtt=1ms105us avg-rtt=1ms654us
   max-rtt=1ms972us
```

然后 Ping 一个域名，这也会测试 DNS：

```ros
[admin@MikroTik] > /ping google.com count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 142.251.13.101                             56 113 1ms536us
    1 142.251.13.101                             56 113 1ms615us
    2 142.251.13.101                             56 113 1ms610us
    sent=3 received=3 packet-loss=0% min-rtt=1ms536us avg-rtt=1ms587us
   max-rtt=1ms615us
```

不使用 `count` 时，Ping 会持续运行，直到按 <kbd>Ctrl</kbd>+<kbd>C</kbd>。

如果 IP 地址有响应但域名没有响应，说明连接正常，但 DNS 未正确配置。如果两者都有响应，说明路由器的互联网连接正常。如果 IP 地址没有响应，请参阅本页末尾的故障排除章节。

本地网络中的设备还需要 NAT 规则才能访问互联网，具体内容将在下一节介绍。

## NAT 配置 {#nat-configuration}

:::note
家用路由器的**默认配置**已经为互联网端口配置了源 NAT（masquerade）规则，因此本地设备无需额外操作即可访问互联网，可以跳过本节。本节步骤适用于**无默认配置**或自定义设置的路由器。
:::

本地设备使用私有地址，这些地址无法在互联网上路由：互联网上的服务器无法将响应回复给它们。因此，路由器会将本地设备发出数据包的私有源地址替换为自己的公有地址。在互联网端口上配置动作为 `masquerade` 的源 NAT 规则即可实现这一点：

```ros
/ip/firewall/nat
add chain=srcnat out-interface=ether1 action=masquerade
```

:::warning
如果互联网连接使用的是 PPPoE、LTE 或其他接口类型，请将 `out-interface` 设置为该接口，例如 `pppoe-out1`。
:::

接口列表使规则更易于维护，因为规则引用的是列表，只需更改列表成员。默认配置使用名为 `WAN` 的列表。创建该列表并将互联网端口加入其中：

```ros
/interface/list/add name=WAN
/interface/list/member/add list=WAN interface=ether1
```

然后在 NAT 规则中使用该列表。添加此规则以替代使用 `out-interface` 的规则，而不是在其之外额外添加：

```ros
/ip/firewall/nat
add chain=srcnat out-interface-list=WAN ipsec-policy=out,none \
    action=masquerade
```

`ipsec-policy=out,none` 会排除 IPsec 策略通过隧道发送的数据包，使其保留原始源地址。

要检查该规则，请从本地网络中的计算机 Ping 一个公网地址，然后查看路由器上该规则的计数器。`PACKETS` 计数器会随着每个新连接而增长：

```ros
[admin@MikroTik] > /ip/firewall/nat/print stats
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION      BYTES  PACKETS
0 srcnat  masquerade     56        1
```

源 NAT 仅更改出站连接及其回复。它并不是防火墙：在采用默认配置的路由器上，防火墙会丢弃来自互联网、发往本地设备的新连接，但经 `dst-nat` 规则转换的连接除外。

### 端口转发 {#port-forwarding}

有时，本地设备需要通过互联网上的特定端口访问。

:::warning
转发的端口对互联网上的所有人开放。只转发加密连接、要求密码且会获得安全更新的服务。不要转发远程桌面、文件共享或设备的管理页面。要从外部访问这些服务，请使用 VPN 连接到你的网络，例如 [Back To Home（远程回家）](../network-management/cloud/back-to-home.md) 或 [WireGuard](../virtual-private-networks/wireguard.md)。
:::

端口转发需要路由器具有公网地址。在 `/ip/address/print` 中查看互联网接口的地址。如果地址以 `10.`、`192.168.`、`172.16.` 到 `172.31.`，或 `100.64.` 到 `100.127.` 开头，则路由器前面还有另一个 NAT，仅靠这条规则不够。还需要在该设备上转发端口，或向你的提供商申请公网地址。

为设备分配一个[静态 DHCP 租约](../network-management/dhcp/server.md#give-a-device-a-fixed-address)，使其地址不会变化。例如，地址为 `192.168.88.254` 的 Web 服务器应接受 HTTPS 连接，该协议使用 TCP 端口 443。目标 NAT 规则将这些连接转发到该服务器：

```ros
/ip/firewall/nat/add chain=dstnat action=dst-nat protocol=tcp \
    dst-port=443 in-interface-list=WAN to-addresses=192.168.88.254 \
    to-ports=443
```

如果只有特定地址需要访问，请在规则中添加 `src-address=`，并填入客户端的地址或网络。

`in-interface-list=WAN` 将规则限制为来自互联网的连接。若不设置，规则还会捕获本地设备连接到互联网上任意服务器的 443 端口，并将它们转发到 `192.168.88.254`。默认配置包含 `WAN` 列表。如果路由器没有该列表，请改用互联网接口，例如 `in-interface=ether1` 或 `in-interface=pppoe-out1`。

`dst-port` 是路由器公网地址上的端口，`to-ports` 是设备上的端口，因此两者可以不同。例如，使用 `dst-port=8443` 时，互联网上的客户端连接到端口 8443，并访问 `192.168.88.254` 上的端口 443。

从网络外部测试该规则，例如使用移动数据的手机：打开 `https://` 后跟路由器的公网地址。当互联网上的客户端连接到路由器的 443 端口时，规则的计数器会增加：

```ros
[admin@MikroTik] > /ip/firewall/nat/print stats
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION      BYTES  PACKETS
0 srcnat  masquerade      0        0
1 dstnat  dst-nat        60        1
```

如果计数器保持为 0，说明连接未到达路由器。如果计数器增加但页面未打开，检查服务器是否运行、是否具有规则中的地址，以及其自身防火墙是否接受该连接。要在本地网络内打开公网地址，还需要一条 [hairpin NAT](../firewall-and-quality-of-service/firewall/nat.md#hairpin-nat) 规则。

:::tip
如果防火墙默认丢弃转发流量，那么它还必须接受这些转发连接。默认配置会接受由 `dst-nat` 规则转换后的连接。
:::

## 设置无线 / WiFi {#setting-up-wireless--wifi}

无线配置方式取决于设备的无线驱动程序：

- **WiFi**（`/interface/wifi`）：使用较新 WiFi 驱动程序的设备。无线接口命名为 `wifi1`、`wifi2`。
- **Legacy wireless**（`/interface/wireless`）：使用较旧无线驱动程序的设备。无线接口命名为 `wlan1`、`wlan2`。

`/interface/print` 显示设备具有哪些接口名称。请从通过网线连接的计算机配置 Wi-Fi：对射频的更改会中断无线连接。

本指南设置基本的安全接入点：带有 WPA2/WPA3 密码的 SSID。更多内容（Wi-Fi 6 和 7、多链路操作、多个射频、CAPsMAN、中继器），请参阅 [Wireless](/docs/getting-started/docs/wireless) 章节。

:::note
示例使用国家 `Latvia`、SSID `MikroTik-12345`，在设备支持时使用 WPA2/WPA3，并禁用 WPS。请设置自己的国家：它将决定路由器可使用的信道和发射功率。
:::

<Tabs>
<TabItem value="wifi" label="WiFi (/interface/wifi)" default>

创建安全配置文件：

```ros
/interface/wifi/security
add name=myProfile authentication-types=wpa2-psk,wpa3-psk \
  passphrase="YOUR_STRONG_PASSWORD"
```

配置射频。对于只有一个射频的设备，仅使用第一条命令：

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

创建安全配置文件：

```ros
/interface/wireless/security-profiles
add name="myProfile" authentication-types=wpa2-psk mode=dynamic-keys \
wpa2-pre-shared-key="YOUR_STRONG_PASSWORD"
```

配置射频。对于只有一个射频的设备，仅使用第一条命令：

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

### 将无线接口添加到网桥 {#add-the-wireless-interface-to-the-bridge}

为本地网络提供服务的每个无线接口都必须是 LAN 网桥的端口。否则，无线客户端可以连接到 Wi-Fi 网络，但无法从 DHCP Server 获取地址，也无法访问本地网络或互联网。

:::note
在**默认配置**下，无线接口已经是 LAN 网桥（名为 `bridge`）的端口，可以跳过此步骤。只有在[手动网络设置](./manual-network-setup.md)之后才需要执行此步骤，该设置会将网桥命名为 `bridge1`。
:::

```ros
/interface/bridge/port
add interface=wifi1 bridge=bridge1
add interface=wifi2 bridge=bridge1
```

对于旧版无线，请改用 `wlan` 接口名称（例如 `wlan1` 和 `wlan2`）。

## 配置完成 {#configuration-complete}

路由器现已：

- 为本地设备提供互联网访问。
- 通过 DHCP 为本地设备分配 IP 地址。
- 使用默认防火墙丢弃从互联网到本地设备的新连接。
- 提供 Wi-Fi（无线型号）。

可以继续配置 VPN、VLAN、路由、监控和网络管理。

## 下一步：加固路由器安全 {#next-secure-your-router}

在将路由器投入生产环境之前，请保护其免受未经授权的访问：使用强密码和自定义的用户名，保留默认防火墙规则，限制管理服务，并禁用不使用的功能。

[保护路由器安全](./securing-your-router.md) 提供了完整检查清单：针对互联网端口的防火墙规则、MAC 访问和邻居发现限制、管理服务端口，以及 SSH 强加密。

## 故障排除 {#troubleshooting}

RouterOS 提供多种排障工具：Ping、Traceroute、Torch、数据包嗅探器、带宽测试等。本页前面已使用 Ping 工具验证互联网连接。

### ping 失败时如何排查 {#troubleshoot-if-ping-fails}

Ping 只能告诉你目标**不可达**，而不能说明原因。如果路由器后面的计算机无法访问 `www.google.com`，请按以下顺序检查最常见的错误：

![Flowchart for a computer that cannot reach www.google.com: check ping from the router, then from the computer to the router, then from the computer to the internet, the ISP gateway, DNS, source NAT and traceroute](/img/b7cb6bca84393134.jpg)

1. 路由器能否 Ping 通 `www.google.com`？如果不能，请检查路由器的 IP 地址、默认路由和 DNS 设置。
2. 计算机能否 Ping 通路由器的 IP 地址？如果不能，请检查计算机的 IP 地址、默认路由以及网线。
3. 计算机能否 Ping 通 `www.google.com`？如果能，说明连接正常。
4. 如果不能，请检查 DNS：计算机需要可用的 DNS 服务器，或者路由器必须应答 DNS 请求（在 [`/ip/dns`](../cli-reference/ip/dns.md) 中设置 `allow-remote-requests=yes`）。然后检查路由器是否具有源 NAT（masquerade）规则。
5. 如果 DNS 和 NAT 均正常，计算机能否 Ping 通 ISP 的网关？如果不能，请返回第 2 步。
6. 如果能，请对目标运行 `/tool/traceroute`。如果跟踪在 ISP 网络中超时，请联系你的 ISP。

更多检查，以及连接可用但速度慢的情况，请参阅 [Internet is slow or down](/docs/diagnostics-monitoring-and-troubleshooting/internet-slow-or-down)。

:::tip
如果不确定如何配置路由器，MikroTik [顾问](https://mikrotik.com/consultants)可以提供帮助。
:::
