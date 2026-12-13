---
title: "Quick Set"
description: 'Quickset is a simplified configuration wizard for MikroTik routers, offering quick setup via HomeAP, CPE, CAP, and other modes for home or enterprise use. It includes wireless networking, internet connectivity, local network settings, VPN options, and system management in a single interface.'
tags:
  - 'homeap'
  - 'quickset'
  - 'wireless'
source: https://manual.mikrotik.com/docs/7.24/management-tools/quick-set
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T18:29:08.857Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

### 摘要 {#summary}

**Quickset** 是一个简单的配置向导页面，只需几次点击即可完成路由器的配置。用户在浏览器中打开默认 IP 地址 192.168.88.1 时，首先看到的就是该页面。

Quickset 适用于所有出厂时带有某种默认配置的设备。没有默认配置的设备必须手动配置。最常用且推荐的模式是 HomeAP（视设备而定，也可能是 HomeAP dual）。该 Quickset 模式提供最简单的术语和最常用的选项，适合家庭用户。

### Modes

根据路由器型号的不同，Quickset 下拉菜单中可能提供不同的 Quickset 模式：

- **CAP**：受控接入点（Controlled Access Point），即由集中式 CAPsMAN 服务器管理的 AP 设备。仅在已搭建 CAPsMAN 服务器时使用。
- **CPE**：客户端设备，将连接到接入点（AP）设备。提供扫描周边 AP 设备的选项。
- **HomeAP**：面向大多数家庭用户的默认接入点配置页面。选项更少，术语更简化。
- **HomeAP dual**：双频设备（2GHz/5GHz）。面向大多数家庭用户的默认接入点配置页面。选项更少，术语更简化。
- **Home Mesh**：用于构建更大规模的 WiFi 网络。在路由器中启用 CAPsMAN 服务器，并将本地 WiFi 接口置于 CAPsMAN 管理之下。只需按住 reset 按钮启动其他 MikroTik WiFi AP，它们便会加入此 HomeMesh 网络（详情请参阅其快速指南）。
- **PTP Bridge AP**：当需要在同一网络中透明地互联两个远程位置时，将一台设备设为该模式，另一台设备设为下一个模式（PTP Bridge CPE）。
- **PTP Bridge CPE**：当需要在同一网络中透明地互联两个远程位置时，将一台设备设为该模式，另一台设备设为上一个模式（PTP Bridge AP）。
- **WISP AP**：与 HomeAP 模式类似，但提供更高级的选项，并使用业界标准术语，如 SSID 和 WPA。

### HomeAP

如需快速配置家庭接入点，请使用此模式。

#### 无线 {#wireless}

在此部分设置无线网络：

- **网络名称**：智能手机将如何看到你的网络？在此可设置任意名称。在 HomeAP dual 中，可将 2GHz（传统）和 5GHz（现代）网络设置为相同或不同的名称（参见 FAQ）。可使用任意格式的任意名称。
- **频率**：通常可保留“Auto”，这样路由器会扫描周围环境，并选择占用最少的频率信道（仅执行一次）。如需进行测试，可使用自定义选择。
- **频段**：通常保留默认值（2GHz b/g/n 和 5GHz A/N/AC）。
- **使用访问列表（ACL）**：如需根据用户的 MAC（硬件）地址限制可连接到 AP 的设备，请启用此项。要使用该选项，首先需要允许这些客户端连接，然后使用“Copy to ACL”下方的按钮。该操作会将选中的客户端复制到访问列表。构建访问列表（ACL）后，启用此选项即可禁止其他任何设备尝试连接你的设备。通常无需改动此项，因为无线密码已提供了所需的限制。
- **WiFi 密码**：此处最重要的选项。设置一个安全密码，同时也会加密你的无线通信，连接无线网络时需要用到。
- **接受 WPS**：使用此按钮可为支持 WPS 连接模式的特定设备授予访问权限。适用于打印机等难以输入密码的外设。先在客户端设备上启动 WPS 模式，然后在此处单击一次 WPS 按钮以允许该设备。该按钮仅在数秒内有效，并按客户端逐个生效。
- **访客网络**：适用于无需知道主 WiFi 密码的来访客人。在此选项中为其设置单独的密码。重要！访客用户将无法访问你局域网中的其他设备和其它访客设备。此模式会启用网桥过滤器以防止此类访问。
- **无线客户端**：此表显示当前已连接的客户端设备（其 MAC 地址、是否在访问列表中、最后使用的 IP 地址、连接时长、以 dBm 和条形图表示的信号强度）。

#### Internet

- **端口**：选择连接到 ISP（互联网）调制解调器的端口。通常为 Eth1。
- **地址获取**：选择 ISP 为你分配 IP 地址的方式。请向服务提供商咨询此项及其他选项（IP 地址、子网掩码、网关）。
- **MAC 地址**：通常不应更改，除非 ISP 将你锁定到特定 MAC 地址，并且你已将路由器更换为新设备。
- **防火墙路由器**：为路由器和网络启用安全防火墙。务必确保勾选此项，以免从互联网端口访问你的设备。
- **MAC server / MAC Winbox**：允许从 LAN 端口一侧以 MAC 地址模式使用 [Winbox 工具](https://mt.lv/winbox)连接。适用于 IP 模式不可用时的调试和恢复。仅供高级用户使用。
- **发现**：允许其他 RouterOS 设备按型号名称识别该设备。

#### 本地网络 {#local-network}

- **IP address**: Mostly can stay at the default 192.168.88.1 unless your router is behind another router. To avoid an IP conflict, change to 192.168.89.1 or similar.
- **Netmask**: In most situations you can leave 255.255.255.0.
- **Bridge all LAN ports**: Allows your devices to communicate with each other, even if, say, your TV is connected via Ethernet LAN cable, but your PC is connected via WiFi.
- **DHCP server**: Normally, you would want automatic IP address configuration in your home network, so leave the DHCP settings ON and on their defaults.
- **NAT**: Turn this off ONLY if your ISP has provided a public IP address for both the router and the local network. If not, leave NAT on.
- **UPnP**: This option enables automatic port forwarding ("opening ports to the local network" as some call it) for supported programs and devices, like your NAS disks and peer-to-peer utilities. Use with care, as this option can sometimes expose internal devices to the internet without your knowledge. Enable only if specifically needed.

#### VPN

If you want to access your local network (and your router) from the internet, use a secure VPN tunnel. This option gives you a domain name to connect to, and enables PPTP and L2TP/IPsec (the second one is recommended). The username is 'vpn' and you can specify your own password. All you need to do is enable it here, and then provide the address, username and password on your laptop or phone, and when connected to the VPN, you will have a securely encrypted connection to your home network. It is also useful when travelling - you will be able to browse the internet through a secure line, as if connecting from your home. This also helps to avoid geographical restrictions that are set up in some countries.

#### System

- **Check for updates**: Always make sure your device is up-to-date with this button. It checks if an updated RouterOS release is available, and installs it.
- **Password**: It sets the password for the device config page itself. Make sure nobody can access your router config page and change the settings.

### FAQ

#### Q: How is Quickset different from the Webfig tab, where a bunch of new menus appear?

A: QuickSet is for new users who only need their device up and running in no time. It provides the most commonly used options in one place. If you need more options, do not use any QuickSet settings at all; click on "Webfig" to open the advanced configuration interface. The full functionality is unlocked.

#### Q: Can I use Quickset and Webfig together?

A: If you are going to use Quickset, use only Quickset and vice versa. While settings that are not conflicting can be configured this way, it is not recommended to mix up these menus. What is the difference between Router and Bridge mode? Bridge mode adds all interfaces to the bridge, allowing forwarding of Layer2 packets (acts as a hub/switch). In Router mode, packets are forwarded in Layer3 by using IP addresses and IP routes (acts as a router).

#### Q: In HomeAP mode, should the 2GHz and 5GHz network names be the same, or different?

A: If you prefer that all your client devices, like TVs, phones, game consoles, would automatically select the best preferred network, set the names identical. If you would like to force a client device to use the faster 5GHz 802.11ac connection, set the names unique.

#### Q: Can I create an AP without security settings - no password or connect to such AP while using QuickSet?

A: QuickSet uses WPA2 pre-shared key by default. It means that the minimal password length is 8 symbols and the device can only connect to a WPA2 secured AP or serve as an AP itself. For configurations with no security settings, you need to configure them manually using WinBox, Webfig, or console.

#### QuickSet interface

![Screenshot from 2026-04-28 11-14-11.png](/img/5211b87ad786380b.webp)
