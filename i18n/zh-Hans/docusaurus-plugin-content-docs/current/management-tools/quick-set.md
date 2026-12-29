---
sidebar_key: "management-tools/quick-set"
sidebar_position: 8
title: "快速设置"
description: "在 WinBox 中通过 Quick Set 配置 MikroTik 家用路由器：选择模式、配置 Wi-Fi、选择互联网连接类型，并结合带标注的截图检查本地网络设置。"
tags:
  - 'homeap'
  - 'quickset'
  - 'wireless'
source: https://manual.mikrotik.com/docs/management-tools/quick-set
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "快速设置"
---

## 摘要

**Quick Set** 将家庭路由器的主要设置集中在一页。在 WinBox 中，连接到路由器，然后在左侧菜单中选择 **Quick Set**。还可以通过路由器的 IP 地址在 Web 界面中使用 Quick Set，在默认配置下通常为 `192.168.88.1`。

Quick Set 适用于所有出厂时带有某种默认配置的设备。没有配置的设备必须手动配置。最常用且推荐的模式是 HomeAP（或 HomeAP dual，具体取决于设备）。该 Quick Set 模式提供最简单的术语和最常用的选项，适合家庭用户。

使用 Quick Set 对采用默认配置的路由器进行初始设置。如果已在其他 WinBox 菜单或 WebFig 中修改过配置，请改为继续在这些菜单中操作：Quick Set 可能会覆盖手动配置的设置。

使用 Quick Set 对采用默认配置的路由器进行初始设置。如果已在其他 WinBox 菜单或 WebFig 中更改过配置，请继续使用这些菜单：Quick Set 可能会覆盖手动配置的设置。

带编号的标注显示了 **Home AP Dual** 的主要区域：

1. **Mode** - 选择适用于路由器角色的预设。Home AP Dual 为 2.4 GHz 和 5 GHz 无线提供单独的网络名称。
2. **Wireless** - 设置网络名称和 Wi-Fi 密码。
3. **Internet** - 选择路由器获取互联网地址的方式。
4. **Local Network** - 检查 LAN 地址、DHCP Server 和 NAT 设置。
5. **System** - 检查更新、重启、重置配置或设置路由器密码。
6. **OK** - 核对配置后保存并关闭窗口。**Apply** 会保存配置但不关闭窗口，**Cancel** 会关闭窗口但不应用未保存的更改。

![WinBox Quick Set overview with numbered callouts for the mode, wireless settings, internet settings, local network, system controls, and save buttons](/img/7517d253ebe57556.webp)

:::note
这些屏幕截图显示的是现有路由器配置，而非出厂默认设置。网络名称、密码、设备标识符和客户端详细信息均已隐藏。在本示例中，防火墙、DHCP Server 和 NAT 处于关闭状态；对于将 LAN 连接到互联网的家庭路由器，请按照 Internet 和 Local Network 部分中所述的设置进行操作。可用模式和字段取决于路由器型号和已安装的无线软件包。
:::

## Modes

根据路由器型号的不同，Quick Set 下拉菜单中可用的 Quick Set 模式也有所不同：

- **CAP**：受控接入点，是由集中式 [CAPsMAN](../wireless/abgn/capsman.md) 服务器管理的 AP 设备。仅在已经设置好 CAPsMAN 服务器时使用。
- **CPE**：客户端设备，用于连接到接入点（AP）设备。提供扫描附近 AP 设备的选项。
- **HomeAP**：大多数家庭用户的默认接入点配置页面。提供较少的选项和简化的术语。
- **HomeAP dual**：双频设备（2GHz/5GHz）。大多数家庭用户的默认接入点配置页面。提供较少的选项和简化的术语。
- **Home Mesh**：用于构建更大的 WiFi 网络。启用路由器中的 CAPsMAN 服务器，并将本地 WiFi 接口置于 CAPsMAN 控制之下。按住复位按钮启动其他 MikroTik WiFi AP，它们便会加入此 HomeMesh 网络（详情请参阅其快速指南）。
- **PTP Bridge AP**：当需要将两个远程位置透明地互连到同一网络时，将一台设备设置为此模式，并将另一台设备设置为下一个模式（PTP Bridge CPE）。
- **PTP Bridge CPE**：当需要将两个远程位置透明地互连到同一网络时，将一台设备设置为此模式，并将另一台设备设置为上一个模式（PTP Bridge AP）。
- **WISP AP**：与 HomeAP 模式类似，但提供更多高级选项，并使用行业标准术语，例如 SSID 和 WPA。

## HomeAP

要快速配置家庭接入点，请使用此模式。

### 无线 {#wireless}

先设置截图中标记的两个控件：

1. 在 **Network Name** 中输入设备应显示的名称。例如，两个射频都使用 `Home`，或使用 `Home` 和 `Home-5GHz` 以区分两者。
2. 在 **WiFi Password** 中输入 Wi-Fi 密码。手机和计算机使用该密码加入网络；它与 **System** 中的路由器管理员密码不同。

![WinBox Quick Set wireless settings with arrows to the 2GHz Network Name and WiFi Password, the existing names and password are hidden](/img/65b5f53b28ef0314.webp)

更改网络名称或密码后，应用配置时 Wi-Fi 客户端会断开连接。初始设置时，请用以太网线将计算机连接到 LAN 端口，以便在不丢失 Wi-Fi 连接的情况下完成配置。

在此部分设置无线网络：

- **Network Name**：智能手机如何识别你的网络？可在此设置任意名称。在 HomeAP dual 中，可将 2GHz（传统）和 5GHz（现代）网络设为相同或不同的名称（参见常见问题）。可使用任意名称，格式不限。
- **Frequency**：通常可保留“Auto”，这样路由器会扫描环境并选择占用最少的信道（仅执行一次）。如需进行实验，请使用自定义选择。
- **Band**：通常保留默认值（2GHz b/g/n 和 5GHz A/N/AC）。
- **Use Access List (ACL)**：如果要根据用户的 MAC（硬件）地址限制谁可以连接到你的 AP，请启用此选项。要使用此选项，请先允许这些客户端连接，然后使用“Copy to ACL”按钮。此操作会将所选客户端复制到 Access List。建立 Access List（ACL）后，可启用此选项以禁止其他任何人尝试连接你的设备。通常可保持此项不变，因为无线密码已提供必要的限制。
- **WiFi Password**：此处最重要的选项。用于设置安全密码，该密码还会加密无线通信；连接无线网络时需要此密码。
- **WPS accept**：使用此按钮可授予支持 WPS 连接模式的特定设备访问权限。适用于打印机及其他难以输入密码的外设。先在客户端设备中启动 WPS 模式，然后在此处单击一次 WPS 按钮以允许该设备。该按钮会生效数秒，并针对每个客户端单独操作。
- **Guest network**：适用于无需知道主 WiFi 密码的家中访客。可在此选项中为访客设置单独的密码。访客用户无法访问 LAN 中的其他设备以及其他访客设备。此模式会启用网桥过滤器来阻止此类访问。
- **Wireless clients**：此表显示已连接的客户端设备（包括其 MAC 地址、是否位于 Access List 中、上次使用的 IP 地址、连接时长，以及以 dBm 和柱状图表示的信号电平）。

### Internet

使用标注区分互联网连接与本地网络：

1. **Address Acquisition** - 如果提供商通过 DHCP 提供地址，请选择 **Automatic**；如果提供固定地址详细信息，请选择 **Static**；如果提供 PPPoE 用户名和密码，请选择 **PPPoE**。请填写提供商给出的信息；不要从截图中复制地址。
2. **Firewall Router** - 对于将家庭网络连接到互联网的路由器，请启用此选项。
3. **Local Network > IP Address** - 这是路由器在 LAN 中的地址，与 **Internet** 部分中的地址不同。
4. **DHCP Server / NAT** - 对于典型的家庭路由器，请启用 DHCP Server 以为 LAN 客户端分配地址，并启用 NAT 以让它们共享互联网连接。

![WinBox Quick Set Internet and Local Network settings with arrows to Address Acquisition, Firewall Router, the LAN IP address, and DHCP Server and NAT](/img/ac3ae884f0c552e9.webp)

截图中已选择 **Automatic**，因此互联网 IP 地址、子网掩码和网关由上游 DHCP Server 提供。未勾选的选项属于此现有配置，并非针对家庭路由器的建议设置。

- **端口**：选择连接到 ISP（互联网）调制解调器的端口。通常为 Eth1。
- **地址获取**：选择 ISP 为你分配 IP 地址的方式。请向服务提供商咨询此项及其他选项（IP 地址、子网掩码、网关）。
- **MAC 地址**：通常不应更改，除非 ISP 将你锁定到特定 MAC 地址，并且你已将路由器更换为新设备。
- **防火墙路由器**：为路由器和网络启用安全防火墙。务必确保勾选此项，以免从互联网端口访问你的设备。
- **MAC server / MAC Winbox**：允许从 LAN 端口一侧以 MAC 地址模式使用 [Winbox 工具](https://mt.lv/winbox)连接。适用于 IP 模式不可用时的调试和恢复。仅供高级用户使用。
- **发现**：允许其他 RouterOS 设备按型号名称识别该设备。

### 本地网络 {#local-network}

- **IP 地址**：除非路由器位于另一台路由器之后，否则多数情况下可保留默认的 192.168.88.1。为避免 IP 冲突，请改为 192.168.89.1 或类似地址。
- **子网掩码**：多数情况下保留 255.255.255.0 即可。
- **桥接所有 LAN 端口**：让各设备之间可以互相通信，例如电视通过以太网 LAN 网线连接、而电脑通过 WiFi 连接时也能互通。
- **DHCP server**：家庭网络通常需要自动分配 IP 地址，因此请保持 DHCP 设置处于开启状态并使用默认值。
- **NAT**：仅当 ISP 同时为路由器和本地网络提供公网 IP 地址时才关闭。否则请保持 NAT 开启。
- **UPnP**：该选项可为受支持的程序和设备（如 NAS 磁盘和点对点工具）自动执行端口转发（有人称之为“向本地网络开放端口”）。请谨慎使用，因为该选项有时会在您不知情的情况下将内部设备暴露到互联网。仅在确有需要时启用。

### VPN

如果要从互联网访问本地网络（以及路由器），请使用 VPN 隧道。此选项会提供一个用于连接的域名，并启用 [PPTP](../virtual-private-networks/pptp.md) 和 [L2TP/IPsec](../virtual-private-networks/l2tp.md)。请使用 L2TP/IPsec：PPTP 不安全。可以使用 `/interface/pptp-server/server/set enabled=no` 关闭 PPTP 服务器。用户名为 'vpn'，可自行指定密码。只需在此处启用它，然后在笔记本电脑或手机上提供地址、用户名和密码；使用 L2TP/IPsec 连接后，即可与家庭网络建立加密连接。旅行时也很有用——可以像从家中连接一样，通过安全线路浏览互联网。这也有助于避开某些国家设置的地理限制。

### 系统 {#system}

- **Check For Updates**：打开 RouterOS 更新对话框以检查是否有较新版本，并选择安装时机。
- **Password...**：设置路由器的管理员密码。该密码用于保护对路由器配置的访问，并与 **WiFi Password** 相互独立。

查看无线、互联网和 LAN 设置后，选择 **OK** 保存并关闭 Quick Set，或选择 **Apply** 保存并保持窗口打开。更改 LAN IP 地址可能会断开基于 IP 的 WinBox 会话；请使用新地址重新连接路由器。更改 Wi-Fi 后，请使用新的网络名称和密码重新连接无线设备。

在常规配置过程中，请勿改动 **Reset Configuration**：它会重置路由器配置，而不是保存你的修改。

## hAP be³ Media 上的 Home AP {#home-ap-on-hap-be-media}

在 hAP be³ Media 上，Quick Set 只有一种模式 **Home AP**，没有模式选择器。标题下方的徽标在路由器为默认配置时显示 **INACTIVE**，使用 Quick Set 应用配置后显示 **ACTIVE**。选择 **Apply Configuration** 保存更改。

**Wireless** 部分包含以下字段：

- **Network Name**：三个频段（2.4 GHz、5 GHz 和 6 GHz）上主网络使用同一个名称。
- **Country**：使用路由器的国家。
- **WiFi Password**：主网络的密码。
- **WPS Accept**：允许处于 WPS 模式的设备加入网络。
- **Guest Network**：为访客添加一个独立网络，具有自己的名称和密码。Quick Set 会根据主网络名称建议一个名称，并在访客网络上启用客户端隔离。
- **IoT Network** 和 **IoT WiFi Password**：仅位于 2.4 GHz 频段上的独立网络，使用 WPA2。
- **Local Clients**：已连接的设备及其名称、MAC 地址、运行时间和信号强度。

Quick Set 会将 Wi-Fi 设置保存为 `/interface/wifi/network` 菜单中的条目，并带有注释 `quickset: main`、`quickset: iot` 和 `quickset: guest`。有关该菜单，请参阅 [Network](../wireless/wifi.md#network)；有关在终端中完成相同设置的方法，请参阅 [hAP be³ Media 入门指南](../wireless/wifi/first-steps-hap-be3-media.md)。

**Internet**、**Local Network**、**VPN** 和系统控制项具有为 HomeAP 描述的字段，但存在以下差异：**Internet** 没有 **Port**、**MAC server** 和 **Discovery** 字段，而 **Local Network** 增加了 **DHCP Server Range** 和 **Port Mapping**。

**VPN Access** 启用带 IPsec 的 L2TP 服务器和用户 `vpn`，并开启 **VPN Address** 中显示的 DDNS 名称。PPTP 保持禁用。Quick Set 还会添加允许来自 Internet 的 L2TP/IPsec 连接的防火墙规则（UDP 端口 500、1701 和 4500），VPN 客户端则从 `192.168.89.0/24` 获取地址。

## FAQ

### 问：Quick Set 与 Webfig 选项卡有何不同？在 Webfig 选项卡中会出现许多新菜单。 {#q-how-is-quick-set-different-from-the-webfig-tab-where-a-bunch-of-new-menus-appear}

答：Quick Set 面向只需快速让设备正常运行的新用户，它将最常用的选项集中在一处。如需更多选项，请完全不要使用任何 Quick Set 设置；选择“Webfig”以打开高级配置界面，即可使用全部功能。

### 问：能否同时使用 Quick Set 和 Webfig？ {#q-can-i-use-quick-set-and-webfig-together}

答：如果要使用 Quick Set，就只使用 Quick Set，反之亦然。虽然以这种方式可以配置互不冲突的设置，但不建议混用这些菜单。

### 问：Router 模式和 Bridge 模式有什么区别？ {#q-what-is-the-difference-between-router-and-bridge-mode}

答：Bridge 模式将所有接口添加到网桥中，从而允许转发 Layer2 数据包（相当于 hub/switch）。在 Router 模式下，数据包通过 IP 地址和 IP 路由在 Layer3 中进行转发（相当于路由器）。

### 问：在 HomeAP 模式下，2GHz 和 5GHz 的网络名称应该相同还是不同？ {#q-in-homeap-mode-should-the-2ghz-and-5ghz-network-names-be-the-same-or-different}

答：如果希望所有客户端设备（如电视、手机、游戏主机）自动选择最合适的网络，请将名称设置为相同。如果希望强制某台客户端设备使用更快的 5GHz 802.11ac 连接，请将名称设置为不同。

### Q: 使用 Quick Set 时，能否创建无安全设置（无密码）的 AP，或连接到此类 AP？ {#q-can-i-create-an-ap-without-security-settings---no-password-or-connect-to-such-ap-while-using-quick-set}

A: Quick Set 默认使用 WPA2 预共享密钥。这意味着密码的最小长度为 8 个字符，且设备只能连接到受 WPA2 保护的 AP，或自身作为 AP 提供服务。对于无安全设置的配置，需要使用 WinBox、Webfig 或命令行手动进行配置。
