---
sidebar_key: "network-management/cloud/back-to-home"
sidebar_position: 1
title: "Back To Home（远程回家）"
description: "Back To Home 可将 RouterOS 设备变为 WireGuard VPN 服务器，让你从任意位置都能访问，即使位于 NAT 之后，也可通过 MikroTik 中继访问。使用手机应用完成设置，与他人和计算机共享隧道，或在 RouterOS 中管理用户。"
tags:
  - 'cloud'
  - 'back-to-home'
  - 'vpn'
source: https://manual.mikrotik.com/docs/network-management/cloud/back-to-home
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "Back To Home（远程回家）"
---

:::info
Back To Home 适用于搭载 ARM、ARM64 或 TILE CPU 的设备，在 RouterOS 7.12 及更高版本中可用。
:::

Back To Home 可将路由器变为 WireGuard VPN 服务器，让你可从任意位置访问，即使路由器没有公网 IP 地址或位于 NAT 之后。使用 Back To Home 应用（[Android](https://play.google.com/store/apps/details?id=com.mikrotik.android.freevpn)、[iPhone](https://apps.apple.com/lv/app/mikrotik-back-to-home/id6450679198)）进行设置，该应用还可与其他人和计算机共享访问权限。

当路由器拥有公网 IP 地址时，手机直接连接到该地址。否则，连接将通过 MikroTik 中继服务器。无论哪种情况，连接都采用端到端加密，中继服务器无法读取流量（参见[路由器如何连接到云](/docs/network-management/cloud/docs/network-management/cloud#how-the-router-reaches-the-cloud)）。通过中继服务器时，速度可能较低。你的流量从路由器发往互联网，因此网站看到的是你家庭网络的地址。

Back To Home 旨在实现对家庭网络的简单访问，而非用于匿名。如需更精细地控制 VPN 访问，请自行配置 [WireGuard](/docs/virtual-private-networks/wireguard)。

## 使用 App 设置 Back To Home {#set-up-back-to-home-with-the-app}

需要一部已安装 Back To Home App 的手机，并将其连接到路由器的本地网络，例如路由器的 Wi-Fi。

1. 将手机连接到路由器的 Wi-Fi 网络。
2. 打开 Back To Home App。
3. 选择 **Create new**。
4. 输入路由器的本地 IP 地址（默认配置下为 `192.168.88.1`）以及路由器的用户名和密码，然后选择 **Connect**。
5. 输入隧道的名称，然后选择 **Create tunnel**。
6. 允许手机添加 VPN 配置。

隧道已就绪。断开路由器的 Wi-Fi 连接，然后在 App 中选择 **Connect**，即可从其他任意网络（例如移动数据）打开该隧道。

| ![Back To Home 应用启动界面，带有 Create new 按钮](/img/6264d45373704811.webp) | ![创建隧道界面，包含路由器地址、用户名和密码字段](/img/006392895dc00a62.webp) | ![应用已连接到路由器并请求输入隧道名称](/img/f410b5c8e4fbc964.webp) | ![手机请求允许添加 VPN 配置](/img/94e9738b947cb3f5.webp) | ![错误提示：此设备不支持 Back To Home](/img/8e9ea14b99f4ed8b.webp) |
| :-- | :-- | :-- | :-- | :-- |
| 选择 **Create new** | 输入路由器地址和凭据 | 为隧道命名 | 允许该 VPN 配置 | 在不支持 Back To Home 的设备上出现的错误 |

### 在家时禁用 VPN {#disable-vpn-when-home}

应用通过在本地网络中查找路由器来判断手机是否在家。使用 **Create new** 创建隧道时，应用会读取路由器唯一的 RouterOS 标识符，并将其保存到隧道配置文件中。手机每次连接到 Wi-Fi 网络时，应用都会运行 MikroTik 发现，这与 WinBox 使用的发现机制相同。如果找到具有已保存标识符的路由器，就认为手机在家，并暂停隧道。

该选项不适用于通过二维码或分享链接导入的隧道，因为这些配置文件不包含路由器的标识符。检查仅在手机连接到 Wi-Fi 时运行，因此该选项不会在移动数据下暂停隧道。此外，路由器必须在该网络上可被 MikroTik 发现检测到。

## 与他人共享隧道 {#share-the-tunnel-with-other-people}

您可以为朋友和家人创建访客隧道，并设置到期日期。对于每个访客隧道，您可以选择对方是能访问您的家庭网络，还是只能通过您的路由器使用互联网。对方需要安装 Back To Home 应用。

1. 连接到您自己的隧道。
2. 在隧道旁选择 **...**，然后选择 **Manage shares**。
3. 输入路由器的用户名和密码。应用会更改路由器配置。
4. 选择 **Create**。
5. 输入访客隧道的名称，例如对方的姓名。
6. 设置到期日期。
7. 如果对方需要访问您的本地网络，请开启 **Home network access**。若仅需访问互联网，则保持关闭。
8. 选择 **Create tunnel**。手机的系统分享面板将打开。
9. 发送邀请链接，例如通过聊天应用。

当对方打开链接时，Back To Home 应用会打开并添加隧道，或提示对方先安装应用。若要当面邀请他人，请在共享旁选择 **...**，再选择 **View QR invite**。

| ![包含 Edit 和 Manage shares 项的隧道菜单](/img/5fce1b68f8bd3617.webp) | ![要求输入路由器用户名和密码的 Manage shares 界面](/img/dfc12b470552db23.webp) | ![没有共享隧道的共享管理器](/img/17067b05d75b75d9.webp) | ![包含隧道名称、到期日期和家庭网络访问权限的共享表单](/img/e704286c66e6d80a.webp) | ![用于 Back To Home 邀请链接的手机分享面板](/img/0d880c6b7748a1a5.webp) | ![粘贴到聊天应用中的邀请链接](/img/033a2e958683c724.webp) |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 选择 **Manage shares** | 输入路由器凭据 | 选择 **Create** | 为共享命名并设置访问权限 | 出现分享面板 | 发送邀请链接 |

## 使用 WireGuard 应用连接计算机 {#connect-a-computer-with-the-wireguard-app}

Back To Home 应用仅适用于手机。在计算机上，请使用 [WireGuard 应用](https://www.wireguard.com/install/)，并配合你为自己创建的共享：

1. 按照上一节的说明，为该计算机创建共享。
2. 选择新共享旁的 **...**，然后选择 **Share WireGuard config file**。
3. 将该文件发送到计算机，例如使用 AirDrop 或作为电子邮件附件发送。
4. 在计算机上的 WireGuard 应用中，选择 **Import Tunnel(s) from File**，然后选择该文件。

| ![共享管理器，包含一个共享和 Create 按钮](/img/21ec3eec4ca50857.webp) | ![计算机的共享表单，无到期日期并允许家庭网络访问](/img/ff48e9c096c9478d.webp) | ![共享管理器，包含两个共享](/img/4bcd0e68045654ed.webp) | ![共享菜单，包含 Share URL invite、View QR invite 和 Share WireGuard config file 项](/img/667f7d8123a9bebb.webp) | ![手机的共享面板，用于 WireGuard 配置文件](/img/4dec0d84ce122d79.webp) | ![macOS 上的 WireGuard 应用，包含 Import Tunnel(s) from File 菜单项](/img/96cd7f04a76dc084.webp) |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 选择 **Create** | 命名共享并设置其访问权限 | 列表中的新共享 | 选择 **Share WireGuard config file** | 将文件发送到计算机 | 在 WireGuard 应用中导入该文件 |

## 在 RouterOS 中管理 Back To Home {#manage-back-to-home-in-routeros}

使用该应用时，无需在 RouterOS 中进行任何配置。如果不使用应用，例如仅连接一台计算机，请先启用 Back To Home：

```ros
/ip/cloud/set back-to-home-vpn=enabled
```

等待 `/ip/cloud/print` 显示 `vpn-status: running`，这需要几秒钟。在此之前，添加用户会失败并提示 `back-to-home vpn not enabled`。然后添加用户并打印其配置：

```ros
/ip/cloud/back-to-home-user/add name=laptop allow-lan=yes
/ip/cloud/back-to-home-user/show-client-config [find name=laptop]
```

最后一条命令会打印该用户的 WireGuard 配置及其二维码。在设备上的 [WireGuard app](https://www.wireguard.com/install/) 中导入：

```text
 # Name = laptop
 # CloudDDNS = hf1234abcd5.sn.mynetname.net
 [Interface]
 PrivateKey = <private key of the user>
 Address = 192.168.216.3/32, fc00:0:0:216::3/128
 MTU = 1420
 [Peer]
 PublicKey = <vpn-public-key of the router>
 AllowedIPs = 0.0.0.0/0, ::/0
 Endpoint = hf1234abcd5.vpn.mynetname.net:24957
 PersistentKeepalive = 30
 [Peer]
 PublicKey = //////////////////////////////////////////8=
 AllowedIPs = 0.0.0.0/32
 Endpoint = hf1234abcd5.sn.mynetname.net:24957
 PersistentKeepalive = 15
```

第一个对端是路由器。第二个对端使用占位密钥，不承载任何流量。

每个用户都是一个独立的 WireGuard 客户端，拥有自己的密钥和地址：

- `allow-lan=no` 为默认值，用户只能通过路由器访问互联网。设置为 `yes` 后，用户还可以访问本地网络。
- `client-allowed-address` 限制客户端通过隧道发送的流量，例如 `client-allowed-address=192.168.88.0/24` 表示仅允许访问本地网络。默认情况下，客户端通过隧道发送所有流量。
- `client-dns` 设置客户端配置中的 DNS 服务器。
- `expires` 接受 `never`、日期或时间间隔（如 `7d`）。创建用户后无法更改该值：请重新创建用户。

## 关闭 Back To Home {#turn-off-back-to-home}

应用会将隧道添加到手机的 VPN 设置中。要从手机中移除隧道，请在手机的 VPN 设置中将其删除。这不会更改路由器。

要在路由器上关闭 Back To Home：

```ros
/ip/cloud/set back-to-home-vpn=revoked-and-disabled
```

路由器会删除所有 Back To Home 用户并吊销密钥。再次启用 Back To Home 时，路由器会创建新的密钥和新端口，因此需要重新配置每部手机和每台电脑。

## 技术细节 {#technical-details}

### Back To Home 为路由器添加的内容 {#what-back-to-home-adds-to-the-router}

在应用中使用 `/ip/cloud/set back-to-home-vpn=enabled` 启用 Back To Home 后，RouterOS 会添加：

- 一个名为 `back-to-home-vpn` 的 WireGuard 接口，它监听 `/ip/cloud` 中 `vpn-port` 所显示的 UDP 端口。
- 该接口上的地址 192.168.216.1/24 和 fc00:0:0:216::1/64。每个客户端会从这些网络中获取下一个可用地址。
- 针对 IPv4 和 IPv6 的动态防火墙规则：一条接受 WireGuard 端口的 input 规则，一条用于隧道流量的 masquerade 规则，以及一条丢弃来自受限用户发往 `LAN` 接口列表流量的 forward 规则。
- DNS 名称 `<serial number>.vpn.mynetname.net`，客户端将其用作端点。该名称解析为路由器的公网地址，或路由器所使用的中继地址。在默认的 `ddns-enabled=auto` 下，DDNS 也会一并开启。

IPv6 地址 fc00:0:0:216::1/64 以 `advertise=yes` 创建。路由器是否在该隧道接口上为其发送路由器通告，取决于 `/ipv6/nd` 设置。

仅可使用互联网的用户（`allow-lan=no`）位于动态地址列表 `back-to-home-lan-restricted-peers` 中。该限制依赖默认配置中的 `LAN` 接口列表，因此请将本地接口保留在该列表中。

撤销操作会删除 `back-to-home-vpn` 接口及其对等端、地址和防火墙规则，删除所有用户，并请求云服务器删除 `vpn.mynetname.net` 名称。

### 直接连接和中继连接 {#direct-and-relayed-connections}

`/ip/cloud` 中的 `vpn-relay-ipv4-status` 和 `vpn-relay-ipv6-status` 显示客户端如何连接到路由器。当值为 `reachable directly` 时，`vpn.mynetname.net` 名称解析到路由器的公网地址，客户端直接连接到路由器本身。当值为 `reachable via relay` 时，该名称解析到中继，由中继转发加密流量。File Share 会单独判断：当 Back To Home 直接连接时，它仍可使用中继，例如当 `www-ssl` 使用 TCP 端口 443 时（参见 [File Share](/docs/network-management/cloud/file-share)）。

Back To Home 应用创建的隧道是 `/ip/cloud/back-to-home-user` 中的用户。该应用将 `name` 设置为手机的型号标识符，例如 `iPhone18,1`，并将注释设置为应用中显示的隧道名称。

### 客户端配置 {#client-configuration}

以 `#` 开头的行是注释，因为 WireGuard 配置没有用于隧道名称的字段。`# Name` 携带用户的注释；当用户没有注释时，则携带其名称。Back To Home 应用在导入配置时会将其用作隧道名称。其他 WireGuard 客户端会忽略这些行，因此同一配置可在任何 WireGuard 应用中使用。

客户端配置中的第二个对等端具有占位密钥和 `AllowedIPs = 0.0.0.0/32`，因此不承载任何流量。客户端没有它也能连接，同样通过中继。

`/ip/cloud` 还在 `vpn-wireguard-client-config` 和 `vpn-wireguard-client-config-qrcode` 中内置了客户端配置。它一次只能在一台设备上工作，因为 WireGuard 通过密钥来识别客户端。如需用于更多设备，请为每台设备分别添加一个用户。

### 与云服务器通信 {#contact-with-the-cloud-server}

启用 Back To Home 需要几秒钟，期间路由器会联系云服务器：`vpn-status` 从 `checking rtt` 变为 `running`。

撤销会立即删除路由器上的所有内容，即使云服务器没有响应（`/ip/cloud` 中的 `status` 显示 `failed to connect`）也是如此。此后，`vpn.mynetname.net` 和 `sn.mynetname.net` 名称会一直保持注册状态，直到云服务器收到删除请求。要删除它们，请在路由器能够访问云服务器时启用 Back To Home 并再次撤销。

有关所有属性，请参阅 CLI 参考中的 [`/ip/cloud`](/docs/network-management/cloud/docs/cli-reference/ip/cloud) 和 [`/ip/cloud/back-to-home-user`](/docs/cli-reference/ip/cloud/back-to-home-user)。
