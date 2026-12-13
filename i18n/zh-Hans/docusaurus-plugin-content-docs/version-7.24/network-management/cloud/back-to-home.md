---
title: "Back To Home（远程回家）"
description: 'Back To Home enables secure VPN access from anywhere to your router, even if it lacks a public IP or is behind NAT. It uses MikroTik relay servers for indirect connections, ensuring end-to-end encryption without exposing keys. The feature supports both smartphone apps and manual RouterOS configuration, including sharing tunnels with guests or via WireGuard for computers.'
tags:
  - 'cloud'
  - 'back-to-home'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.24/network-management/cloud/back-to-home
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T20:07:27.085Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "Back To Home"
---

**子菜单：** `/ip/cloud` **所需软件包：** `routeros`  
**所需 RouterOS 版本：** v7.12 及更高版本  
**硬件要求：** ARM/ARM64/TILE 架构设备

Back To Home 是一项便捷功能，可将您的设备配置为从世界任何位置通过安全 VPN 访问您的路由器和网络，即使路由器没有公网 IP 地址，或位于 NAT 或防火墙之后。

使用 MikroTik Back to Home 应用（[Android](https://play.google.com/store/apps/details?id=com.mikrotik.android.freevpn)、[iPhone](https://apps.apple.com/lv/app/mikrotik-back-to-home/id6450679198)）完成配置。

如果 VPN 服务器（您的家用路由器）具有公网 IP 地址，VPN 应用将在手机与路由器之间建立直接的 VPN 连接。但是，如果无法从互联网直接访问路由器，则连接将通过 MikroTik 中继服务器建立。连接始终为端到端加密。中继服务器或任何其他设备均无权访问加密密钥。本质上，中继仅帮助您的设备连接到路由器。连接将显示为从您的路由器发出，而不是从中继发出。*如果通过中继连接，速度可能会受到限制。*

此功能提供了一种便捷方式，可在部分内容不可用的地区访问家庭网络，或查看您所在国家/地区可用的内容。该功能并非用于匿名，而是用于一键轻松访问家庭网络。如需更精细的安全控制，建议使用 RouterOS 的高级选项手动配置 VPN 连接并保障其安全。

#### Enabling BTH using the app

要设置 Back to Home，您需要一部装有 BTH 应用的智能手机，并位于家中，且已连接到路由器的 WiFi 网络。

- 使用手机连接到路由器的 Wi-Fi。
- 打开 Back to Home 应用（[Android](https://play.google.com/store/apps/details?id=com.mikrotik.android.freevpn)，[iPhone](https://apps.apple.com/lv/app/mikrotik-back-to-home/id6450679198)）。
- 点击“Create new”。
- 输入路由器的本地 IP 地址（通常为 `192.168.88.1`）、用户名和密码，然后点击“Connect”。
- 为隧道命名，然后点击“Create tunnel”。
- 手机会请求添加新 VPN 设置的权限。使用手机 PIN 码批准。
- 设置完成。现在，您可以断开与路由器 Wi-Fi 的连接，连接到其他任意网络（例如 LTE/5G），或直接离家。
- 点击 Connect 按钮，切换所选隧道的连接状态。

| ![](/img/92c286a69409ae4a.png) | ![](/img/f76d4d2890e0ad03.png) | ![](/img/c031432eb344d15d.png) | ![](/img/058c3ee8a44419ef.png) | ![](/img/a6ecd2514c3ab975.png) |
| :-- | :-- | :-- | :-- | :-- |
| 点击“Create new” | 提供路由器凭据 | 连接已建立 | 允许添加 VPN | 如果设备不受支持，将显示错误 |

#### 与另一位手机用户共享 BTH 连接 {#sharing-the-bth-connection-with-another-phone-user}

可以为朋友和家人创建访客隧道。你还可以指定这些人是否也能访问你的本地网络，或者是否应限制为仅通过你的路由器使用互联网。创建共享隧道后，你可以通过手机上的任意聊天应用发送邀请链接，或当面给朋友展示二维码（这两种情况下，朋友也需要安装 BTH 应用）。如果要从另一部手机或电脑通过 WireGuard(TM) 应用连接到你的路由器，也可以。只需选择共享 WireGuard(TM) 配置文件，然后在 WireGuard(TM) 应用中打开该文件。

| ![](/img/e232bdab9ab338c9.png) | ![](/img/6421c4b61331555b.png) | ![](/img/353315d345096ef1.png) | ![](/img/b4c0f951101195d7.png) | ![](/img/738264b205e8ebef.jpg) | ![](/img/6a5bfecaf09f48b8.jpg) |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 管理共享 | 先连接到你的隧道 | 连接后创建共享 | 提供名称和访问级别 | 共享面板打开 | 通过 WhatsApp、Signal 等发送邀请链接 |

要与他人共享隧道：

- 以所有者身份连接到你的 BTH 隧道。
- 点击隧道旁的“...”图标，然后点击“Manage shares”。
- 输入路由器的管理员密码，因为你将修改路由器配置。
- 在“Shares manager”中点击“Create”。
- 在“Tunnel name”中输入好友的名称，因为这会给对方新建一个隧道。
- 指定这个新访客隧道的到期日期。
- 指定该用户是否需要访问你家的内部网络。如果他们只想使用此隧道访问互联网，请不要勾选此项。
- 点击“Create tunnel”后，手机会打开分享面板。选择发送邀请链接的方式。
- 对方点击此链接后，要么会被引导安装 BTH 应用，要么 BTH 应用会打开，并允许其在手机上设置这个新的访客隧道。

#### 通过 WireGuard(TM) 应用与电脑共享 BTH 隧道 {#sharing-the-bth-tunnel-with-a-computer-via-the-wireguardtm-app}

由于 PC 上没有 BTH 应用，你可以使用 [WireGuard(TM) 应用](https://www.wireguard.com/install/) 连接到共享隧道。你甚至可以“邀请”你的电脑连接，从而将连接共享给自己。

这次为你自己新建一个共享，以便从 PC 使用。

| ![](/img/9d365f253bf85b29.png) | ![](/img/843740bbf52b8610.png) | ![](/img/ba48cd0759804581.png) | ![](/img/22b3243b2607de84.png) | ![](/img/22b3243b2607de84.png) | ![](/img/89fd75da1cb0724b.png) |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 创建 | 指定名称和访问级别 | 你现在已有两个共享 | 单击“...”发送邀请 | 选择“Share WireGuard config  file” | 通过 AirDrop 发送到你的 macOS，或通过电子邮件发送该文件 |

在计算机上安装 WireGuard 应用，然后单击“Import Tunnel from file”。

![](/img/7b87bb190f4a06d9.jpg)

---

#### 在 RouterOS 中手动配置 BTH（可选，适用于没有智能手机的情况） {#configuring-bth-manually-in-routeros-optional-if-no-smartphone-is-available-to-you}

:::info
重要提示

需要注意，**使用 Back To Home 无需在 RouterOS 中进行任何配置**。只需使用 BTH 应用（见上文）即可启用。Back To Home 的核心目的就是避免使用 WinBox 或命令行。以下说明仅供调试或经验丰富的管理员参考。
:::

1. 连接到路由器
2. 启用 DDNS Cloud 服务：``/ip/cloud/set ddns-enabled=yes``
3. 启用 Back To Home：``/ip/cloud/set back-to-home-vpn=enabled``
4. 打印隧道配置：``/ip/cloud/print``
5. 扫描二维码（``vpn-wireguard-client-config-qrcode``）或复制配置（``vpn-wireguard-client-config``），并填入首选的 WireGuard® 客户端。同一时间仅有一个客户端可使用此配置。  

   :::warning
配置 Back To Home 后，将自动生成一个额外的 peer 条目，运行命令 *`/ip/cloud/print`* 即可查看。该条目用于在设备无法访问公网 IP 地址、并选择通过 MikroTik 的中继服务器建立连接的情况下，保证 VPN 正常工作。  
   如果设备可以访问公网 IP 地址，则生成的 peer 条目将被忽略：

   ```
   [Peer]
   PublicKey = //////////////////////////////////////////8=
   AllowedIPs = 0.0.0.0/32
   Endpoint = example.com:12345
   PersistentKeepalive = 15 
   ```
   :::

#### 删除和禁用连接 {#removing-and-disabling-connections}

在智能手机应用中，VPN 配置会被添加到系统的 VPN 设置中。因此，Back to Home 应用仅充当向导。它向操作系统提供所需的配置（这也是 iPhone 会警告你正在更改系统配置的原因）。

要删除已创建的连接，请进入智能手机的设置应用，并在其中移除该 VPN 连接。

在 MikroTik 路由器一侧，你应当在 Wireguard 菜单中手动删除已添加的 Peers。请注意，“revoke-and-disable”按钮无法用于“暂停” Back to Home 功能的使用。一旦你在 RouterOS 中执行了 revoke-and-disable，所有 Peers 都会与 Cloud / Relay 服务器解除关联，你将不得不从智能手机应用重新创建连接。因此，一旦你在 RouterOS IP Cloud 菜单中使用了“revoke-and-disable”选项，还需要同时从 Wireguard 菜单中删除 Peers，因为它们无法被重复使用。

## 属性参考 {#property-reference}

### IP Cloud

**子菜单：** `/ip/cloud`

Back to Home 与 IP Cloud 共用该菜单。Back to Home 参数：

| 属性 | 说明 |
| :-- | :-- |
| **back-to-home-vpn** (*enabled \| revoked-and-disabled*; 默认：**revoked-and-disabled**) | 启用或撤销并禁用 Back to Home 服务。若要使 BTH 正常工作，ddns-enabled 不能设置为 no。 |
| **vpn-dns-name** (*read-only: string*) | 显示分配给设备的 DNS 名称。该名称由产品序列号后接 *.vpn.mynetname.net* 组成。只有至少成功完成一次 ddns-request 后，此字段才可见。 |
| **vpn-port** (*read-only: integer*) | BTH VPN 使用的端口。 |
| **vpn-status** (*read-only: string*) | 包含描述当前 BTH 状态的文本字符串。 |
| **vpn-relay-rtts** (*read-only;* "region (ip4: time(**ms**), ip6: time (**ms)**") | 每个可用中继的往返时间（毫秒），同时显示 IPv4 和 IPv6 的数值。 |
| **vpn-relay-ipv4-status** (*read-only: string*) | 与中继的连接状态以及中继的详细信息 |
| **vpn-relay-ipv6-status**(*read-only: string*) | 与中继的连接状态以及中继的详细信息 |
| **vpn-relay-regions** (*read-only: string*) | 可用的 VPN 中继区域，可在 vpn-prefer-relay-code 中引用。此处将显示所有可用的中继。 |
| **vpn-relay-addressess**(*read-only: string*) | 中继的 IPv4 地址 |
| **vpn-relay-addressess-ipv6** (*read-only: string*) | 中继的 IPv6 地址 |
| **vpn-private-key** (*read-only: string*) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | BTH 的私钥 |
| **vpn-public-key** (*read-only: string*) | BTH 的公钥 |
| **vpn-peer-private-key**(*read-only: string*) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 对等方私钥 |
| **vpn-peer-public-key** (*read-only: string*) | 对等方公钥 |
| **vpn-prefer-relay-code** (*string;*) | 可以输入首选中继代码用于 BTH 连接；如果未设置，将选择 RTT 最小的中继。 |
| **vpn-interface** (*read-only: string*) | 为 Back to Home WireGuard® 隧道创建的接口名称。 |
| **vpn-wireguard-client-config** (*read-only: string*) | 可在首选的 WireGuard® 客户端中输入的配置。同一时间只有一个客户端可使用此配置。 |
| **vpn-wireguard-client-config-qrcode** (*read-only*) | 供首选的 WireGuard® 客户端扫描的二维码。同一时间只有一个客户端可使用此配置。 |

:::info
When using vpn-wireguard-client-config or vpn-wireguard-client-config-qrcode, both options are equal; you only need to import one of these into your WireGuard client device.
:::

### Back to Home users

**Sub-menu:** `/ip/cloud/back-to-home-user`

Since RouterOS 7.14 there is a new back to home specific user manager available in the menu `/ip/cloud/back-to-home-user` where you can see all the users that are added by the Back to Home mobile app, change their firewall preference and also add new ones.

```
[boss@mikrotik-ax] /ip/cloud/back-to-home-user> print detail   
Flags: X - disabled; A - active   
  
 0  A name="user1" slot=3 expires=never client-address=192.168.216.3/32,fc00:0:0:216::3/128 allow-lan=no   
      private-key="OHqR2BZXJp0N6//3JzzoJhBJVb0rrSxV0dxQL/2UdXY=" public-key="Na7oEq9XLdeK8ouCUX+tC4FIM51vEnZ7mLiFqG9xiUQ="   
  
[boss@mikrotik-ax] /ip/cloud/back-to-home-user>
```

When adding users in this menu, you can view their Wireguard config and QR code with this command `/interface/wireguard/peers/show-client-config user1`

`Allow-lan=no` will add the users into a firewall address list that only allows internet access, but blocks the users from accessing your internal network. Note that expiry date can't be changed, once a user has been added.

| Property | Description |
| :-- | :-- |
| **name** (*string*) | Informative name of BTH user |
| <strong>expires</strong>(string; never &#124; date: <em>"YYYY-MM-DD HH:MM:SS";</em><br/> Default: <strong>never</strong>*)* | Expiration time and date for user. Cannot be changed once user is created |
| **client-address**(string: IPv4 \| IPv6) | Client address. If not specified, one will be made automatically |
| **allow-lan**(string: yes \| no; Default: **no**) | Will add the user into a firewall address list that only allows internet access, but blocks the user from accessing your internal network |
| **private-key**(string;) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Private key for user, if not set manually, it will be generated by the system |
| **public-key**(string;) | Public key for user, if not set manually, it will be generated by the system |
