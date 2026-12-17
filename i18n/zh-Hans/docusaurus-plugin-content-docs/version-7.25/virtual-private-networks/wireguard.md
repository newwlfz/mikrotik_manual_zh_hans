---
title: "WireGuard"
description: 'WireGuard is a modern VPN solution offering fast, secure encryption across platforms with detailed configuration options including private/public keys, VRF routing, and peer management for establishing encrypted tunnels between devices.'
tags:
  - 'wireguard'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.25/virtual-private-networks/wireguard
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T10:10:18.654Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

WireGuard 是一种简单、快速且现代的 VPN，采用先进的密码学技术。与 IPsec 相比，它力求更快、更简单、更精简，并且性能显著高于 OpenVPN。WireGuard 是一种通用 VPN，既面向嵌入式接口，也面向超级计算机，适用于多种不同场景。它最初面向 Linux 内核发布，现已跨平台（Windows、macOS、BSD、iOS、Android），并可广泛部署。

## 导入和导出 WireGuard {#importing-and-exporting-wireguard}

可通过多种方式完成配置。示例文件可供下载：[wireguard1.conf](pathname:///assets/wireguard1.conf)。使用前，请替换其中的示例密钥和端点。

### 导入 WireGuard 配置 {#importing-a-wireguard-configuration}

[`/interface/wireguard/wg-import`](/docs/cli-reference/interface/wireguard/wg-import) 接受标准 WireGuard 格式的配置（`[Interface]` / `[Peer]` 段）。最小可用文件：

```ini
[Interface]  
Address =192.168.88.3/24  
ListenPort = 13533  
PrivateKey = UBLqJEFZZf9wszZSUF2BPWa9dsMX99RbEcxlNfxWffk=
```

将文件保存到设备（例如通过 WebFig/WinBox 的 Files 菜单），然后使用以下命令导入：

```ros
/interface/wireguard/wg-import config-file=wireguard1.conf
```

同一配置也可以不使用文件，直接通过 `config-string` 参数导入：

```ros
/interface/wireguard/wg-import config-string="
[Interface]
Address = 192.168.88.3/24
ListenPort = 13533
PrivateKey = UBLqJEFZZf9wszZSUF2BPWa9dsMX99RbEcxlNfxWffk=

[Peer]
PublicKey = EoF7HlFu3fbOnuYbyGqLMJkPZgQk9n3WwONZuJZ6qWc=
Endpoint = 192.0.2.10:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25"
```

### 导出客户端配置 {#exporting-client-configurations}

客户端配置（用于手机、笔记本电脑和其他对等设备）按对等体生成，使用 [`/interface/wireguard/peers/show-client-config`](/docs/cli-reference/interface/wireguard/peers/show-client-config) —— 可以输出为文本（`conf` 输出，或通过 `file` 参数保存到文件），也可以输出为二维码（`qr` 输出），供 WireGuard 客户端应用扫描。

生成的配置由对等体的 `client-*` 属性构建（请参阅 [`/interface/wireguard/peers`](/docs/cli-reference/interface/wireguard/peers)）。如果对等体的 `client-address` 留空，则生成的配置中使用默认地址 `192.168.177.2/24`。

:::note
生成的客户端配置中的“**AllowedIPs**”值为 `0.0.0.0/0, ::/0`。自 RouterOS 7.21 起，可通过对等体的 `client-allowed-address` 属性调整该值；在更早的版本中该值固定不变，只能在远端对等体软件中修改。
:::

### 导出 WireGuard 接口 {#exporting-a-wireguard-interface}

[`/interface/wireguard/wg-export`](/docs/cli-reference/interface/wireguard/wg-export) 将所选接口及其对等体以标准 WireGuard 配置格式写入：

```ros
/interface/wireguard/wg-export [find name=wireguard1] \
    file=wireguard1.conf
```

使用 `wg-import` 导入此文件。导出内容包含 `[Interface]` 和 `[Peer]` 部分，但不包含接口的 IP 地址，也不包含 RouterOS 路由和防火墙规则。请在目标路由器上单独配置这些内容。

如需获取 RouterOS 配置脚本，请改用常规的 `/interface/wireguard/export` 命令。请将包含私钥的导出内容和生成的客户端配置视为机密。

:::note
当应答流量的源地址不正确时，通过 NAT 将数据包源地址转换为环回接口地址是一种常见的变通方法。当数据包通过网络路由返回时，此方法有助于确保源地址一致且正确。
:::

## 应用示例 {#application-examples}

### 站点到站点 WireGuard 隧道 {#site-to-site-wireguard-tunnel}

考虑下图所示的设置。两台远程办公室路由器连接到互联网，办公工作站位于 NAT 之后。每个办公室都有自己的本地子网：Office1 为 10.1.202.0/24，Office2 为 10.1.101.0/24。两个远程办公室都需要建立到路由器后方本地网络的安全隧道。

![Two office LANs connected through a WireGuard tunnel between their routers](/img/e82d4ebd9d1188e7.webp)

#### WireGuard 接口配置 {#wireguard-interface-configuration}

首先，在两个站点上配置 WireGuard 接口，以自动生成私钥和公钥。两台路由器的命令相同：

```ros
/interface/wireguard
add listen-port=13231 name=wireguard1
```

在每台路由器上读取公钥，并且仅交换公钥。

:::warning
远端设备永远不需要私钥——这也是它被称为“私钥”的原因。
:::

**Office1**

```ros
:put [/interface/wireguard/get [find name=wireguard1] public-key]
```

**Office2**

```ros
:put [/interface/wireguard/get [find name=wireguard1] public-key]
```

#### 对端配置 {#peer-configuration}

对等端配置用于定义谁可以使用 WireGuard 接口，以及可以通过该接口发送何种流量。要识别远程对等端，必须将其公钥与已创建的 WireGuard 接口一同指定。将 Office1 上的 `<Office2-public-key>` 替换为在 Office2 上读取到的密钥，并将 Office2 上的 `<Office1-public-key>` 替换为在 Office1 上读取到的密钥。

**Office1**

```ros
/interface/wireguard/peers
add allowed-address=10.1.101.0/24,10.255.255.2/32 \
    endpoint-address=192.168.80.1 endpoint-port=13231 \
    interface=wireguard1 \
    public-key="<Office2-public-key>"
```

**Office2**

```ros
/interface/wireguard/peers
add allowed-address=10.1.202.0/24,10.255.255.1/32 \
    endpoint-address=192.168.90.1 endpoint-port=13231 \
    interface=wireguard1 \
    public-key="<Office1-public-key>"
```

#### IP 和路由配置 {#ip-and-routing-configuration}

最后，必须配置 IP 和路由信息，以允许流量通过隧道发送。

**Office1**

```ros
/ip/address
add address=10.255.255.1/30 interface=wireguard1
/ip/route
add dst-address=10.1.101.0/24 gateway=wireguard1
```

**Office2**

```ros
/ip/address
add address=10.255.255.2/30 interface=wireguard1
/ip/route
add dst-address=10.1.202.0/24 gateway=wireguard1
```

#### 防火墙注意事项 {#firewall-considerations}

默认的 RouterOS 防火墙会阻止隧道正常建立。必须在两个站点的任何 drop 规则之前，在 `input` 链中放行该流量。这些命令会在对应链中第一条现有规则之前插入规则。如果链为空，请省略 `place-before`。

**Office1**

```ros
/ip/firewall/filter
add chain=input action=accept \
    dst-port=13231 protocol=udp src-address=192.168.80.1 \
    place-before=([find chain=input]->0)
```

**Office2**

```ros
/ip/firewall/filter
add chain=input action=accept \
    dst-port=13231 protocol=udp src-address=192.168.90.1 \
    place-before=([find chain=input]->0)
```

“forward” 链也可能限制子网之间的通信，因此这类流量也应在任何 drop 规则之前放行。

**Office1**

```ros
/ip/firewall/filter
add chain=forward action=accept \
    dst-address=10.1.202.0/24 src-address=10.1.101.0/24 \
    place-before=([find chain=forward]->0)
add chain=forward action=accept \
    dst-address=10.1.101.0/24 src-address=10.1.202.0/24 \
    place-before=([find chain=forward]->0)
```

**Office2**

```ros
/ip/firewall/filter
add chain=forward action=accept \
    dst-address=10.1.101.0/24 src-address=10.1.202.0/24 \
    place-before=([find chain=forward]->0)
add chain=forward action=accept \
    dst-address=10.1.202.0/24 src-address=10.1.101.0/24 \
    place-before=([find chain=forward]->0)
```

## RoadWarrior WireGuard tunnel

### RouterOS configuration

添加新的 WireGuard 接口，并为其分配 IP 地址。

```ros
/interface/wireguard
add listen-port=13231 name=wireguard1
/ip/address
add address=192.168.100.1/24 interface=wireguard1
```

添加新的 WireGuard 接口会自动生成一对私钥和公钥。请在远程设备上配置公钥。要获取公钥值，请运行：

```ros
:put [/interface/wireguard/get [find name=wireguard1] public-key]
```

在接下来的步骤中，请获取远程设备的公钥。获取后，通过指定远程设备的公钥以及允许通过 WireGuard 隧道访问的地址，添加新的对等端。

```ros
/interface/wireguard/peers
add allowed-address=192.168.100.2/32 interface=wireguard1 \
    public-key="<paste public key from remote device here>"
```

### 防火墙注意事项 {#firewall-considerations-1}

如果已配置默认防火墙或严格防火墙，则需要允许远程设备与你的设备建立 WireGuard 连接。

```ros
/ip/firewall/filter
add chain=input action=accept \
    comment="allow WireGuard" dst-port=13231 protocol=udp \
    place-before=([find chain=input]->0)
```

要允许远程设备连接 RouterOS 服务（例如请求 DNS），请在 input 链中允许 WireGuard 子网。

```ros
/ip/firewall/filter
add chain=input action=accept \
    comment="allow WireGuard traffic" in-interface=wireguard1 \
    src-address=192.168.100.0/24 \
    place-before=([find chain=input]->0)
```

或者，将 WireGuard 接口添加到 `LAN` 接口列表。这样，VPN 对等端就能获得匹配该列表的规则所授予你的 LAN 的访问权限；如果 VPN 对等端应拥有更少的访问权限，请使用单独的防火墙规则。

```ros
/interface/list/member
add interface=wireguard1 list=LAN
```

### iOS configuration

从 App Store 下载 WireGuard 应用。打开该应用，并从零开始创建新配置。

![WireGuard on iOS with the Create from scratch option selected](/img/e4c782efd1e4a573.webp)

首先，为连接填写 `Name`，并选择 `Generate a keypair`。生成的 `Public key` 是 RouterOS 侧配置对端时所必需的。

![New iOS WireGuard configuration with keypair, address and DNS fields](/img/595359132947760c.webp)

在 `Addresses` 字段中指定一个与 RouterOS 侧所配置子网相同的 IP 地址。该地址用于通信。在本示例中，RouterOS 侧使用 `192.168.100.1/24`。此处可以使用 `192.168.100.2/24`。

如有必要，请配置 `DNS servers`。如果在 RouterOS 侧的 `/ip/dns` 下将 `allow-remote-requests` 设置为 `yes`，则可在此处指定远程 WireGuard IP 地址。

![iOS WireGuard address 192.168.100.2 and DNS server 192.168.100.1](/img/e2f9bce3143b113d.webp)

选择 `Add peer` 以显示更多参数。

`Public key` 值是在 RouterOS 侧的 WireGuard 接口上生成的公钥值。

`Endpoint` 是 RouterOS 设备的 IP 或 DNS（含端口号），iOS 设备可通过互联网与该设备通信。

`Allowed IPs` 设置为 `0.0.0.0/0`，以允许所有流量通过 WireGuard 隧道发送。

![iOS peer settings with the router endpoint and Allowed IPs set to 0.0.0.0/0](/img/ff125611431949f1.webp)

如果 RouterOS 设备位于另一台 NAT 路由器之后，请在该上游路由器上配置端口转发，将 WireGuard UDP 端口转发到 RouterOS 设备。如果上游路由器运行 RouterOS：

```ros
/ip/firewall/nat
add chain=dstnat action=dst-nat \
    protocol=udp dst-port=13231 in-interface=WAN \
    to-addresses=192.168.1.2 to-ports=13231
```

将 `WAN`、`192.168.1.2` 和 `13231` 替换为相应的上游接口名称、RouterOS 设备在上游网络中的 IP 地址以及 WireGuard 监听端口。

### Windows 配置 {#windows-configuration}

从 [WireGuard](https://www.wireguard.com/install/) 下载 WireGuard 安装程序，并以管理员身份运行。

按 <kbd>Control</kbd>+<kbd>N</kbd> 添加一个新的空隧道。为接口添加名称——公钥应会自动生成。将其复制到 RouterOS 对等端配置中。  
将其添加到服务器配置中。完整配置应如下所示（将自动生成的 `PrivateKey` 保留在 `[Interface]` 部分中）：

```ini
[Interface]
PrivateKey = your_autogenerated_private_key=
Address = 192.168.100.2/24
DNS = 192.168.100.1

[Peer]
PublicKey = your_MikroTik_public_KEY=
AllowedIPs = 0.0.0.0/0
Endpoint = example.com:13231
```

保存配置并选择 `Activate`。

## WireGuard 上下文中的 vrf 参数 {#the-vrf-parameter-in-the-wireguard-context}

`vrf` 参数**不**适用于 WireGuard 接口本身（例如 `wg0`、`wg1`），而是适用于传输加密数据包所用的 **UDP 套接字**。

WireGuard 的运行分为两个不同的层次：

1. **WireGuard 接口** — 一个处理普通（未加密）IP 数据包的虚拟网络设备。进入该接口的出站数据包由 WireGuard 加密，并通过 UDP 套接字发送；入站的加密 UDP 数据包由 WireGuard 解密，并作为普通 IP 数据包通过该接口传递。
2. **UDP 套接字** — 处理加密的 WireGuard 流量，从网络接收加密数据包，并向网络发送加密数据包。

`vrf` 参数与 **UDP 套接字层**（第 2 种情况）相关。它指定套接字应使用**哪个路由表（VRF）**来确定加密数据包的发送或接收方式。  
这可确保加密流量遵循正确的路由路径并使用正确的源 IP，避免数据包可能从错误的接口或路由发出的问题。  

### 示例 {#example}

> 假设接口 `eth1` 属于 VRF `foo`。  
> 如果希望 WireGuard 通过 `eth1` 收发加密数据包，请为 WireGuard 配置 `vrf=foo`。  
> WireGuard 接口（`wg0`）本身所处的 VRF 不同于内部 UDP 套接字所用 `vrf` 参数指定的 VRF，这是正常现象。

## Multi-WAN setup

对 WireGuard 而言，并不存在固有的服务器-客户端关系。两端都可以作为 endpoint；只要各自的配置中定义了 endpoint，两端就会相互发送 UDP 握手消息。可在 peer 设置中启用“responder”选项来模拟服务器-客户端行为：此时“服务器” peer 仅回复来自“客户端” peer 的握手消息，自身不会主动发送握手消息。  
由于这种隧道建立行为，来自 WireGuard 隧道不同 endpoint 的握手消息会被视为两个独立连接。  
在存在多条路径通向“客户端” peer 的部署中，需要考虑这一点，因为这可能导致“服务器”通过不同路由（而非入站路由）回复“客户端”。  
下面的配置示例处理了该行为，并确保“服务器”使用入站路由回复“客户端”。

### 配置示例 {#configuration-example}

本示例不包含 WireGuard 接口配置，因为它同时适用于 [RoadWarrior](/docs/virtual-private-networks#roadwarrior-wireguard-tunnel) 和 [Site to Site](/docs/virtual-private-networks#site-to-site-wireguard-tunnel) 两种设置，例如带有两条 WAN 连接的 [PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier) 设置。
`wan2` 和 `wan3` 路由表必须已存在，且各自包含一条通过对应 WAN 到达对端的路由。请根据你的配置替换接口和表名称。输出规则匹配本地 WireGuard 源端口，因为远端对等端可能使用不同的端口。

为使这些规则按预期工作，你需要在 WireGuard 对等端设置中启用“responder”选项，因为路由未被标记时，“server”可能会通过错误的接口发送握手包。

```ros
/ip/firewall/mangle
add chain=prerouting action=add-src-to-address-list \
    address-list=WAN2_WireGuard_clients address-list-timeout=1m \
    dst-port=13231 in-interface=ether2 protocol=udp \
    comment="Track WireGuard peers on WAN2"
add chain=output action=mark-connection \
    dst-address-list=WAN2_WireGuard_clients src-port=13231 \
    new-connection-mark=wan2 protocol=udp \
    comment="Mark WireGuard replies"
add chain=output action=mark-routing \
    connection-mark=wan2 src-port=13231 new-routing-mark=wan2 \
    protocol=udp \
    comment="Route WireGuard replies through WAN2"
add chain=prerouting action=add-src-to-address-list \
    address-list=WAN3_WireGuard_clients address-list-timeout=1m \
    dst-port=13231 in-interface=ether3 protocol=udp \
    comment="Track WireGuard peers on WAN3"
add chain=output action=mark-connection \
    dst-address-list=WAN3_WireGuard_clients src-port=13231 \
    new-connection-mark=wan3 protocol=udp \
    comment="Mark WireGuard replies"
add chain=output action=mark-routing \
    connection-mark=wan3 src-port=13231 new-routing-mark=wan3 \
    protocol=udp \
    comment="Route WireGuard replies through WAN3"
 
/ip/firewall/nat
add chain=srcnat action=masquerade \
    protocol=udp src-port=13231 out-interface=ether2 \
    comment="Use the WAN2 source address"
add chain=srcnat action=masquerade \
    protocol=udp src-port=13231 out-interface=ether3 \
    comment="Use the WAN3 source address"
```

第一条 mangle 规则通过匹配传入 WireGuard 握手包的目标端口来捕获源 IP 地址，并将其添加到列表中，该列表随后用于标记传出的 WireGuard 握手包。超时时间确保同一源 IP 地址稍后可以通过不同的 WAN 接口建立 WireGuard 隧道。  
第二条 mangle 规则标记用于路由标记的连接，并确保在 IP 地址从地址列表中移除且隧道建立后，该标记仍保留在连接上。  
第三条 mangle 规则强制数据包使用第二个 WAN 接口的正确路由表。  
最后一条 NAT 规则确保数据包以正确的源 IP 发出，因为它不会被 mangle 规则调整。没有此规则，数据包可能会根据设置不同而具有不同的源 IP。
针对 WAN3 重复这些规则，以确保 WAN3 接口也能与 WireGuard 一起使用。  

该规则集确保 WireGuard 隧道在接收到传入握手包的接口上建立。

## 2FA setup

[HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal) services can be bound to WireGuard interfaces in RouterOS v7. This allows administrators to combine WireGuard's high-performance encryption with the HotSpot's captive portal features, supporting additional user-level authentication through a local database, User Manager, or RADIUS. The OTP feature strengthens security further.

### Configuration example {#configuration-example-1}

Make sure the WireGuard interface `wg1` is configured on your device.

Set up HotSpot on the WireGuard interface:

```ros
/ip/hotspot/setup
```

Select `wg1` when prompted for the HotSpot interface. To create the server without the interactive setup, configure a HotSpot profile and use:

```ros
/ip/hotspot/add interface=wg1
```

After HotSpot setup, once a WireGuard peer is connected, an additional login to the portal is required to proceed. Regular HotSpot username/password authorization can be used. For better security, configure `otp-secret` in `/ip/hotspot/user` or `/user-manager/user`. Generate a unique Base32 secret for each user and add it to the authenticator app. Replace the example secret before use:

```ros
/ip/hotspot/user/add name=peer1 \
    otp-secret=HVR4CFHAFOWFGGFAGSA5JVTIMMPG6GMT
```

You can find multiple open-source totp generator tools that can provide you with an appropriate key and necessary options to import it into your "authenticator" app.

After setup is complete, launch WireGuard on your device. Open the HotSpot login page through the tunnel and enter the HotSpot username and the six-digit time-based one-time password (TOTP) from the authenticator app. WireGuard authenticates the peer key; the HotSpot login authorizes user traffic separately.

You should use an HTTPS login page for HotSpot and make sure the WireGuard peer can verify the login page certificate.
