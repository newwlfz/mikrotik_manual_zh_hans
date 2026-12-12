---
title: "User Manager"
description: 'User Manager in RouterOS provides centralized RADIUS authentication and authorization for services like DHCP, Hotspot, and PPP with support for multiple authentication methods. It includes customizable RADIUS attributes for tunnel configurations and session management, with licensing affecting active sessions.'
tags:
  - 'radius'
  - 'authentication'
  - 'authorization'
source: https://manual.mikrotik.com/docs/7.24/authentication-authorization-accounting/user-manager
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T18:06:28.864Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 概述 {#overview}

User Manager 是 RouterOS 中的 RADIUS 服务器实现，可为特定服务提供集中的用户身份验证和授权。集中式用户数据库可以更好地跟踪系统用户和客户。作为一个单独的软件包，User Manager 可在除 SMIPS 之外的所有架构上使用；不过，由于可用空间有限，使用时必须谨慎。它支持多种不同的身份验证方法，包括 PAP、CHAP、MS-CHAP、MS-CHAPv2、EAP-TLS、EAP-TTLS 和 EAP-PEAP。在 RouterOS 中，DHCP、Dot1x、Hotspot、IPsec、PPP 和 Wireless 是从 User Manager 获益最多的功能。每个用户都可以使用 WEB 界面查看自己的账户统计信息，并管理可用的配置文件。此外，用户可以使用最流行的支付网关 PayPal 购买自己的数据套餐（配置文件），这使其成为服务提供商的出色系统。可以生成自定义报告，以方便计费部门处理。User Manager 遵循 [RFC2865](https://tools.ietf.org/html/rfc2865) 和 [RFC3579](https://tools.ietf.org/html/rfc3579) 中定义的 RADIUS 标准。

User Manager 是受 RouterOS 许可证级别限制的 RouterOS 功能之一。取决于[许可证级别](/docs/getting-started/routeros-licensing/x86#routeros-license-key-levels)，活动会话数将受到限制，其中包括每个用户的多个连接（而非唯一账户）。

![](/img/074aaadffaa40983.webp)

## Attributes

**子菜单：** `/user-manager/attribute`

RADIUS 属性是用于在 RADIUS 服务器与客户端之间传递的授权、信息和配置参数。User Manager 允许发送在“attributes”菜单中定义的自定义属性。RouterOS 已内置一组预定义属性，如有必要也可以添加其他属性。预定义属性：

| 属性 | 厂商 ID | 类型 ID | 值类型 | 数据包类型 | 说明 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Framed-IP-Address | 0（标准） | 8 | ip address | Access-Accept | <a href="https://tools.ietf.org/html/rfc2865#section-5.8" target="_blank" rel="noopener noreferrer">RFC2865 第 5.8 节</a> |
| Framed-IP-Netmask | 0（标准） | 9 | <code>/ip/address</code> | Access-Accept | <a href="https://tools.ietf.org/html/rfc2865#section-5.9" target="_blank" rel="noopener noreferrer">RFC2865 第 5.9 节</a> |
| Session-Timeout | 0（标准） | 27 | integer（最大值：21474720） | Access-Accept, Access-Challenge | <a href="https://tools.ietf.org/html/rfc2865#section-5.27" target="_blank" rel="noopener noreferrer">RFC2865 第 5.27 节</a> |
| Idle-Timeout | 0（标准） | 28 | integer | Access-Accept, Access-Challenge | <a href="https://tools.ietf.org/html/rfc2865#section-5.28" target="_blank" rel="noopener noreferrer">RFC2865 第 5.28 节</a> |
| Tunnel-Type | 0（标准） | 64 |  | 值 | 说明 |
| 值 | 说明 |  |  |  |  |
| 1 | 点对点隧道协议（PPTP） |  |  |  |  |
| 2 | 二层转发（L2F） |  |  |  |  |
| 3 | 二层隧道协议（L2TP） |  |  |  |  |
| 4 | Ascend 隧道管理协议（ATMP） |  |  |  |  |
| 5 | 虚拟隧道协议（VTP） |  |  |  |  |
| 6 | 隧道模式下的 IP 认证头（AH） |  |  |  |  |
| 7 | IP-in-IP 封装（IP-IP） |  |  |  |  |
| 8 | 最小 IP-in-IP 封装（MIN-IP-IP） |  |  |  |  |
| 9 | 隧道模式下的 IP 封装安全载荷（ESP） |  |  |  |  |
| 10 | 通用路由封装（GRE） |  |  |  |  |
| 11 | Bay 拨号虚拟服务（DVS） |  |  |  |  |
| 12 | IP-in-IP 隧道 |  |  |  |  |
| 13 | 虚拟局域网 |  |  |  |  |
| Tunnel-Medium-Type | 0（标准） | 65 |  | 值 | 说明 |
| 值 | 说明 |  |  |  |  |
| 1 | IPv4（IP 版本 4） |  |  |  |  |
| 2 | IPv6（IP 版本 6） |  |  |  |  |
| 3 | NSAP |  |  |  |  |
| 4 | HDLC（8 位多点） |  |  |  |  |
| 5 | BBN 1822 |  |  |  |  |
| 6 | 802（包含所有 802 介质以及以太网“规范格式”） |  |  |  |  |
| 7 | E.163（POTS） |  |  |  |  |
| 8 | E.164（SMDS、帧中继、ATM） |  |  |  |  |
| 9 | F.69（电传） |  |  |  |  |
| 10 | X.121（X.25、帧中继） |  |  |  |  |
| 11 | IPX |  |  |  |  |
| 12 | Appletalk |  |  |  |  |
| 13 | Decnet IV |  |  |  |  |
| 14 | Banyan Vines |  |  |  |  |
| 15 | 带 NSAP 格式子地址的 E.164 |  |  |  |  |
| Tunnel-Private-Group-ID | 0（标准） | 81 | string | Access-Accept | <a href="https://tools.ietf.org/html/rfc2868#section-3.6" target="_blank" rel="noopener noreferrer">RFC2868 第 3.6 节</a> |
| Framed-Pool | 0（标准） | 88 | string | Access-Accept | <a href="https://tools.ietf.org/html/rfc2869#section-5.18" target="_blank" rel="noopener noreferrer">RFC2869 第 5.18 节</a> |
| Framed-IPv6-Prefix | 0（标准） | 97 | ipv6 prefix | Access-Accept | <a href="https://tools.ietf.org/html/rfc3162#section-2.3" target="_blank" rel="noopener noreferrer">RFC3162 第 2.3 节</a> |
| Framed-IPv6-Pool | 0（标准） | 100 | string | Access-Accept | <a href="https://tools.ietf.org/html/rfc3162#section-2.6" target="_blank" rel="noopener noreferrer">RFC3162 第 2.6 节</a> |
| Delegated-IPv6-Prefix | 0（标准） | 123 | ipv6 prefix | Access-Accept | <a href="https://tools.ietf.org/html/rfc4818" target="_blank" rel="noopener noreferrer">RFC4818</a> |
| Framed-IPv6-Address | 0（标准） | 168 | ip address | Access-Accept | <a href="https://tools.ietf.org/html/rfc6911#section-3.1" target="_blank" rel="noopener noreferrer">RFC6911 第 3.1 节</a> |
| Mikrotik-Recv-Limit | 14988（Mikrotik） | 1 | integer | Access-Accept | 客户端的接收总限制，以字节为单位。 |
| Mikrotik-Xmit-Limit | 14988（Mikrotik） | 2 | integer | Access-Accept | 客户端的发送总限制，以字节为单位。 |
| Mikrotik-Group | 14988（Mikrotik） | 3 | string | Access-Accept | 本地用户的用户组。 <br/> HotSpot 用户的 HotSpot 配置文件。 <br/> PPP 用户的 PPP 配置文件。 |
| Mikrotik-Wireless-Forward | 14988（Mikrotik） | 4 | integer | Access-Accept | 若该属性设置为“0”，则不将客户端的数据帧转发回无线基础设施（仅无线）。 |
| Mikrotik-Wireless-Skip-Dot1x | 14988（Mikrotik） | 5 | integer | Access-Accept | 若设置为非零值，则对特定无线客户端禁用 802.1x 认证（仅无线）。 |
| Mikrotik-Wireless-Enc-Algo | 14988（Mikrotik） | 6 |  | 值 | 说明 |
| 值 | 说明 |  |  |  |  |
| 0 | No-encryption |  |  |  |  |
| 1 | 40-bit-WEP |  |  |  |  |
| 2 | 104-bit-WEP |  |  |  |  |
| 3 | AES-CCM |  |  |  |  |
| 4 | TKIP |  |  |  |  |
| Mikrotik-Wireless-Enc-Key | 14988（Mikrotik） | 7 | string | Access-Accept | 客户端的 WEP 加密密钥（仅无线）。 |
| Mikrotik-Rate-Limit | 14988（Mikrotik） | 8 | string | Access-Accept | 客户端的速率限制。格式为：rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority] [rx-rate-min[/tx-rate-min]]]]，从路由器的角度出发（因此“rx”是客户端上传，“tx”是客户端下载）。所有速率都应为数字，可带 'k'（千）或 'M'（百万）后缀。若未指定 tx-rate，则也使用 rx-rate 作为 tx-rate。tx-burst-rate、tx-burst-threshold 和 tx-burst-time 同理。若 rx-burst-threshold 和 tx-burst-threshold 均未指定（但指定了 burst-rate），则使用 rx-rate 和 tx-rate 作为突发阈值。若 rx-burst-time 和 tx-burst-time 均未指定，默认使用 1s。优先级取值为 1..8，其中 1 表示最高优先级，8 表示最低优先级。若未指定 rx-rate-min 和 tx-rate-min，则使用 rx-rate 和 tx-rate 的值。rx-rate-min 和 tx-rate-min 的值不能超过 rx-rate 和 tx-rate 的值。 |
| Mikrotik-Realm | 14988（Mikrotik） | 9 | string | Access-Request | 若在 /radius 菜单中设置，则它会作为 Mikrotik-Realm 属性包含在每个 RADIUS 请求中。若未设置，则发送与 MS-CHAP-Domain 属性相同的值（若缺少 MS-CHAP-Domain，则也不包含 Realm）。 |
| Mikrotik-Host-IP | 14988（Mikrotik） | 10 | ip address | Access-Request | Universal Client 转换之前 HotSpot 客户端的 IP 地址（客户端的原始 IP 地址）。 |
| Mikrotik-Mark-Id | 14988（Mikrotik） | 11 | string | Access-Accept | 防火墙 Mangle 链名称（仅 HotSpot）。MikroTik RADIUS 客户端在收到该属性后，会创建一条动态防火墙 Mangle 规则，其 action=jump、chain=hotspot，jump-target 等于该属性的值。Mangle 链名称可带有 .in 或 .out 后缀，此时该规则只对入站或出站流量生效。可以提供多个 Mark-id 属性，但只使用入站和出站的最后一个。 |
| Mikrotik-Advertise-URL | 14988（Mikrotik） | 12 | string | Access-Accept | 应向客户端显示的广告页面的 URL。若指定了该属性，则自动启用广告，包括透明代理，即使在相应用户配置文件中已显式禁用。RADIUS 服务器可发送多个属性实例以指定其他 URL，这些 URL 按轮询方式选用。 |
| Mikrotik-Advertise-Interval | 14988（Mikrotik） | 13 | integer | Access-Accept | 两次相邻广告之间的时间间隔。RADIUS 服务器可发送多个属性实例以指定其他间隔。所有间隔值被视为一个列表，每次成功展示广告时依次取用一个。若到达列表末尾，则继续使用最后一个值。 |
| Mikrotik-Recv-Limit-Gigawords | 14988（Mikrotik） | 14 | integer | Access-Accept | 接收总限制的 4G（2^32）字节部分（第 32..63 位，第 0..31 位由 Mikrotik-Recv-Limit 传递）。 |
| Mikrotik-Xmit-Limit-Gigawords | 14988（Mikrotik） | 15 | integer | Access-Accept | 发送总限制的 4G（2^32）字节部分（第 32..63 位，第 0..31 位由 Mikrotik-Xmit-Limit 传递）。 |
| Mikrotik-Wireless-PSK | 14988（Mikrotik） | 16 | string | Access-Accept |  |
| Mikrotik-Total-Limit | 14988（Mikrotik） | 17 | integer | Access-Accept |  |
| Mikrotik-Total-Limit-Gigawords | 14988（Mikrotik） | 18 | integer | Access-Accept |  |
| Mikrotik-Address-List | 14988（Mikrotik） | 19 | string | Access-Accept |  |
| Mikrotik-Wireless-MPKey | 14988（Mikrotik） | 20 | string | Access-Accept |  |
| Mikrotik-Wireless-Comment | 14988（Mikrotik） | 21 | string | Access-Accept |  |
| Mikrotik-Delegated-IPv6-Pool | 14988（Mikrotik） | 22 | string | Access-Accept | 用于前缀委派的 IPv6 地址池。 |
| Mikrotik-DHCP-Option-Set | 14988（Mikrotik） | 23 | string | Access-Accept |  |
| Mikrotik-DHCP-Option-Param-STR1 | 14988（Mikrotik） | 24 | string | Access-Accept |  |
| Mikrotik-DHCP-Option-Param-STR2 | 14988（Mikrotik） | 25 | string | Access-Accept |  |
| Mikrotik-Wireless-VLANID | 14988（Mikrotik） | 26 | integer | Access-Accept | 客户端的 VLAN ID（仅无线）。 |
| Mikrotik-Wireless-VLANIDtype | 14988（Mikrotik） | 27 |  | 值 | 说明 |
| 值 | 说明 |  |  |  |  |
| 0 | 802.1q |  |  |  |  |
| 1 | 802.1ad |  |  |  |  |
| Mikrotik-Wireless-Minsignal | 14988（Mikrotik） | 28 | string | Access-Accept |  |
| Mikrotik-Wireless-Maxsignal | 14988（Mikrotik） | 29 | string | Access-Accept |  |
| Mikrotik-Switching-Filter | 14988（Mikrotik） | 30 | string | Access-Accept | 允许在使用 dot1x 服务器认证客户端时创建动态交换规则。 |

**Properties**

| 属性 | 说明 |
| :-- | :-- |
| **name**（*string*；默认值：） | 属性的名称。 |
| **packet-types**（*string*；默认值：**access-accept**） | <ul><li>access-accept - 在 RADIUS Access-Accept 消息中使用该属性</li><li>access-challenge - 在 RADIUS Access-Challenge 消息中使用该属性</li></ul> |
| **type-id**（*integer:1..255*；默认值：） | 特定厂商属性数据库中的属性标识号。 |
| **value-type**（*string*；默认值：） | <ul><li>hex</li><li>ip-address - IPv4 或 IPv6 IP 地址</li><li>ip6-prefix - IPv6 前缀</li><li>macro</li><li>string</li><li>uint32</li></ul> |
| **vendor-id**（*integer*；默认值：**0**） | IANA 分配的特定企业标识号。 |

## Database

**子菜单：** `/user-manager/database`

所有与 RADIUS 相关的信息都存储在独立的 User Manager 数据库中，可在“database”子菜单下配置。“Enabled”和“db-path”是仅有的不存储在 User Manager 数据库中、而是存储在 RouterOS 主配置表中的参数，这意味着这些参数会受到 RouterOS 配置重置的影响。其余配置、会话和支付数据存储在设备 FLASH 存储器上的独立 SQLite 数据库中。对数据库执行任何操作时，建议在操作前后均进行备份。

### 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **db-path** (*string*; Default: ) | 用于存储数据库文件的位置路径。 |

### 只读属性 {#read-only-properties}

| 属性 | 说明 |
| :-- | :-- |
| **db-size** | 数据库的当前大小。 |
| **free-disk-space** | 存储数据库所在磁盘的剩余可用空间。 |

### 命令 {#commands}

| 属性 | 说明 |
| :-- | :-- |
| **load** (*name*) | 还原先前创建的 .umb 格式备份文件。 |
| **migrate-legacy-db** (*database-path; overwrite*) | 将旧版 User Manager（RouterOS v6 或更早版本）转换为新标准。可以覆盖当前数据库。 |
| **optimize-db** () |  |
| **save** (name; overwrite) | 保存 User Manager 数据库的当前状态。 |

## Limitations

**子菜单：** `/user-manager/limitation`

配置文件使用限制，并通过 Profile-Limitations 将限制关联在一起。必须启用 RADIUS 计费和 Interim 更新，以便在多个限制之间无缝切换，或在达到 *download-limit*、*upload-limit* 或 *uptime-limit* 时断开活动会话。

要从 User Manager 断开已处于活动状态的会话，必须在 RADIUS 客户端一侧将 *accept* 设置为 *yes*。如果并发会话限制并非无限制（shared-users），且已达到允许的最大数量，则路由器会先尝试断开较旧的用户会话。

User-Manager 会尝试在接受新用户之前断开一个活动会话（前提是设置了相应限制）。因此，在此类设置中，建议将 `/radius/client/timeout` 设置为 1s。

:::danger
RouterOS 中的 IPsec 服务不支持速率限制。
:::

## 属性 {#properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **comment** (*string*; Default: ) | 该限制的简短说明。 |
| **download-limit** (*integer*; Default: **0**) | 用户可下载的流量总量，单位为字节。 |
| **name** (*string*; Default: ) | 该限制的唯一名称。 |
| **rate-limit-burst-rx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-threshold-rx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-threshold-tx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-time-rx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-time-tx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-tx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-min-rx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-min-tx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-priority** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-rx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-tx** () | 是 *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **reset-counters-interval** (*hourly* \| *daily* \| *weekly* \| *monthly* \| *disabled*); Default: **disabled**) | 清除所有关联用户统计数据的间隔，自 *reset-counters-start-time* 起计算。 |
| **reset-counters-start-time** (*datetime*; Default: ) | 用于计算 *reset-counters-interval* 的静态日期时间值。 |
| **transfer-limit** (*integer*; Default: **0**) | 聚合（下载 + 上传）流量总量，单位为字节。 |
| **upload-limit** (*integer*; Default: **0**) | 用户可上传的流量总量，单位为字节。 |
| **uptime-limit** (*time*; Default: **00:00:00**) | 用户可保持活动状态的总运行时长。 |

## Payments

**子菜单：** `/user-manager/payment`

本节提供所有已收到付款的信息。

**只读属性**

| 属性 | 描述 |
| :-- | :-- |
| **currency** (*string*) | 交易使用的货币。 |
| **method** (*string*) | 用于交易的服务（目前仅支持 PayPal）。 |
| **price** (*decimal*) | 用户支付的金额。 |
| **profile** (*profile*) | 用户购买的 profile 名称。 |
| **trans-end** (*datetime*) | 交易结束的日期和时间。 |
| **trans-start** (*datetime*) | 交易开始的日期和时间。 |
| **trans-status** (*string*) | 交易状态。可能的状态：*started*、*pending*、*approved*、*declined*、*error*、*timeout*、*aborted*、*user approved*。只有 *approved* 才应视为交易完成。 |
| **user** (*string*；默认：) | 执行该交易的用户的名称。 |
| **user-message** (*string*；默认：) |  |

## Profiles

**子菜单：** `/user-manager/profile`

### 属性 {#properties-2}

| 属性 | 说明 |
| :-- | :-- |
| **comment**（*string*；默认值：） | 条目的简短说明。 |
| **name**（*string*；默认值：） | 配置文件的唯一名称。 |
| **name-for-users**（*string*；默认值：） | 在网页上向用户显示的配置文件名称。 |
| **override-shared-users**（*decimal \| off \| unlimited*；默认值：**off**） | 是否允许同一用户名建立多个会话。此设置会覆盖 *shared-users* 设置。 |
| **price**（*decimal*；默认值：**0.00**） |  |
| **starts-when**（*assigned \| first-auth*；默认值：**assigned**） | 配置文件变为活动状态的时间。*Assigned*：创建 User Profile 条目后立即生效。*First-auth*：收到用户的首次认证请求时生效。 |
| **validity**（*time \| unlimited*；默认值：**unlimited**） | 用户可使用此配置文件的总时长。 |

## 配置文件限制 {#profile-limitations}

**子菜单：** `/user-manager/profile-limitation`

Profile-Limitations 表将 Limitations 与 Profiles 关联起来，并定义其有效期。当同一 Profile 被分配多个 Limitations 时，用户必须遵守所有 Limitations 才能建立会话。这样可以创建更复杂的设置，例如分别设置每月和每日带宽限制。

### 属性 {#properties-3}

| 属性 | 描述 |
| :-- | :-- |
| **comment** (*string*; 默认： ) | 条目的简短描述。 |
| **from-time** (*time*; 默认： **00:00:00**) | 限制应开始的时间。 |
| **limitation** (*limitation*; 默认： ) | 已创建的 **Limitation** 的名称。 |
| **profile** (*profile*; 默认： ) | 已创建的 **Profile** 的名称。 |
| **till-time** (*time*; 默认： **23:59:59**) | 限制应结束的时间。 |
| **weekdays** (*day of week*; 默认： **Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday**) | 限制应处于活动状态的星期几。 |

## Routers

**子菜单：** `/user-manager/router`

此处可定义可将 User Manager 用作 RADIUS 服务器的 NAS 设备。

### 属性 {#properties-4}

| 属性 | 说明 |
| :-- | :-- |
| **coa-port** (*integer:1..65535*；默认值：**3799**) | CoA（Change of Authorization）通信的端口号。 |
| **address** (*IP/IPv6*；默认值：) | RADIUS 客户端的 IP 地址。 |
| **comment** (*string*；默认值：) | NAS 的简短描述。 |
| **disabled** (*yes \| no*；默认值：**no**) | 控制该条目当前是否启用。 |
| **name** (*string*；默认值：) | RADIUS 客户端的唯一名称。 |
| **protocol** (*radsec* \| *udp*；默认值：udp) | 与路由器通信所使用的协议。 |
| **shared-secret** (*string*；默认值：) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于保护 RADIUS 服务器与 RADIUS 客户端之间的通信。 |

### 命令 {#commands-1}

| 属性 | 说明 |
| :-- | :-- |
| **reset-counters** () | 清除特定 RADIUS 客户端的全部统计信息。 |

## Sessions

**子菜单：** `/user-manager/session`

仅当 NAS 上启用了计费时，才会记录会话。

**只读属性**

| 属性 | 描述 |
| :-- | :-- |
| **acct-session-id** (*string*) | 计费会话的唯一标识。 |
| **active** (*yes \| no*) | 该会话当前是否正在使用。 |
| **calling-station-id** (*string*) | 用户的标识符，通常为 IP 地址或 MAC 地址。 |
| **download** (*Bytes*) | 已下载的流量。 |
| **ended** (*datetime*) | 会话关闭的日期和时间。活动会话为空。 |
| **last-accounting-packet** (*datetime*) | 收到最后一次计费更新的日期和时间。 |
| **nas-ip-address** (*IP address*) | NAS 的 IP 地址。 |
| **nas-port-id** (*string*) | 正在对用户进行认证的 NAS 端口的标识符。 |
| **nas-port-type** (*string*) | 正在对用户进行认证的端口类型（*physical* 或 *virtual*）。 |
| **started** (*datetime*) | 会话建立的日期和时间。 |
| **status** (*list of statuses*) | 会话可能的状态：*start* - 已收到计费消息 *Start*，*stop* - 已收到计费消息 *Stop*，*interim* - 已收到 *Interim update*，*close-acked* - 会话已成功关闭，*expired*。 |
| **terminate-cause** (*string*) | 会话关闭的原因。 |
| **upload** (*Bytes*) | 已上传的流量。 |
| **uptime** (*time*) | 会话记录的总运行时间。 |
| **user** (*string*) | 用户名。 |
| **user-address** (*IP address*) | 分配给用户的 IP 地址。 |

## 设置 {#settings}

**子菜单：** `/user-manager`

**Properties**

| 属性 | 说明 |
| :-- | :-- |
| **accounting-port**（*integer*；默认：**1813**） | 用于监听 RADIUS 计费请求的端口。 |
| **authentication-port**（*integer*；默认：**1812**） | 用于监听 RADIUS 认证请求的端口。 |
| ***certificate***（*certificate*；默认：） | 用于 EAP TLS 类型认证方法的证书。 |
| ***enabled***（*yes \| no*；默认：**no**） | 是否启用 User Manager 功能。 |
| **radsec-certificate**（certificate；默认：） | 用于 RadSec 协议的证书。 |
| **use-profiles**（*yes \| no*；默认：**no**） | 是否使用 **Profiles** 和 **Limitations**。设置为 *no* 时，仅需配置 **User** 即可运行 User Manager。 |

### Advanced

**子菜单：** `/user-manager/advanced`

**Properties**

| 属性 | 说明 |
| :-- | :-- |
| **paypal-allow**（*yes \| no*；默认：**no**） | 是否为 User Manager 启用 PayPal 功能。 |
| **paypal-currency**（*string*；默认：**USD**） | 与 *price* 设置相关的货币，用户将按此货币计费。 |
| **paypal-password**（*string*；默认：） *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | PayPal API 账户的密码。 |
| **paypal-signature**（*string*；默认：） | PayPal API 账户的签名。 |
| **paypal-use-sandbox**（*yes \| no*；默认：**no**） | 是否使用 PayPal 的沙盒环境进行测试。 |
| **paypal-user**（*string*；默认：） | PayPal API 账户的用户名。 |
| **web-private-password**（*string*；默认：） *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于通过 HTTP 访问 */um/PRIVATE/* 区域的密码。 |
| **web-private-username**（*string*；默认：） | 用于通过 HTTP 访问 */um/PRIVATE/* 区域的用户名。 |

## Users

**子菜单：** `/user-manager/user`

### 属性 {#properties-5}

| 属性 | 说明 |
| :-- | :-- |
| **attributes**（*array of attributes*；默认值：） | 自定义的一组 **Attributes** 及其值，这些属性将额外添加到 Access-Accept 报文中。 |
| **caller-id**（*string*；默认值：） | 允许用户使用特定的 *Calling-Station-Id* 值进行认证。 |
| **comment**（*string*；默认值：） | 用户的简短说明。 |
| **disabled**（*yes \| no*；默认值：**no**） | 控制该用户是否可用。 |
| **group**（*group*；默认值：**default**） | 该用户所关联的 **Group** 名称。 |
| **name**（*string*；默认值：） | 用于会话认证的用户名。 |
| **otp-secret**（*string*；默认值：）*[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 附加到密码上的一次性密码令牌。 |
| **password**（*string*；默认值：）*[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于会话认证的用户密码。 |
| **shared-users**（*integer \| unlimited*；默认值：**1**） | 该用户可同时建立的会话总数。 |

### 命令 {#commands-2}

| 属性 | 说明 |
| :-- | :-- |
| **add-batch-users**（） | 该命令可根据各种参数生成多个用户账户。 |
| **generate-voucher**（） | 根据 *voucher-template* 生成文件，该文件可呈现给最终用户。 |
| **monitor**（） | 显示某个用户的总体统计数据。统计项包括 *total-uptime*、*total-download*、*total-upload*、*active-sessions*、*actual-profile*、*attributes-details*。 |

## 用户组 {#user-groups}

**子菜单：** `/user-manager/user/group`

用户组用于定义多个用户的共同特征，例如允许的认证方式和 RADIUS 属性。User Manager 中已预置两个组，分别为 *default* 和 *default-anonymous*。

### 属性 {#properties-6}

| 属性 | 描述 |
| :-- | :-- |
| **attributes**（*属性数组*；默认值：） | 自定义的 **Attributes** 集合及其值，这些内容会额外添加到该组用户的 Access-Accept 消息中。 |
| **comment**（*字符串*；默认值：） | 该组的简短描述。 |
| **inner-auths**（*认证方式列表*；默认值：） | 隧道（外部）认证方式所允许的认证方式列表。支持的内层认证方式：*ttls-pap*、*ttls-chap*、*ttls-mschap1*、*ttls-mschap2*、*peap-mschap2*。 |
| **name**（*字符串*；默认值：） | 该组的唯一名称。 |
| **outer-auths**（*认证方式列表*；默认值：） | 允许的认证方式列表。支持的外部认证方式：*pap*、*chap*、*mschap1*、*mschap2*、*eap-tls*、*eap-ttls*、*eap-peap*、*eap-mschap2*。 |

## 用户配置文件 {#user-profiles}

**子菜单：** `/user-manager/user-profile`

该菜单为用户分配配置文件并跟踪配置文件的状态。单个用户可分配多个配置文件；但同一时间只能使用一个。当前活动配置文件过期时，用户将无缝切换到下一个配置文件，而不会断开用户会话。

### 属性 {#properties-7}

| 属性 | 说明 |
| :-- | :-- |
| **profile** (*profile*; Default: ) | 要分配给用户的 profile 的名称。 |
| **user**(*user*; Default: ) | 要使用特定 profile 的用户的名称。 |

### 只读属性 {#read-only-properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **end-time** (*datetime*) | **User Profile** 的过期日期和时间。 |
| **state** (*running active* \| running \| *used*) | **User Profile** 的当前状态。*Running active* - 用户当前正在使用的配置。*Running* - 配置已就绪，可供使用。*Used* - 已过期且无法再激活的配置。 |

### 命令 {#commands-3}

| 属性 | 说明 |
| :-- | :-- |
| **activate-user-profile** () | 立即激活 **User Profile** 条目。 |

## WEB 界面 {#web-interface}

每个用户都可以通过 WEB 界面访问自己的个人资料。在路由器的 IP 地址或域名后添加“/um/”目录即可访问 WEB 界面，例如 `http://example.com/um/`。请注意，WEB 界面受 IP Services 中“www”和“www-ssl”的影响。WEB 界面可使用 CSS、JavaScript 和 HTML 进行自定义。

### 可自定义文件参考 {#customizable-file-reference}

| 文件 | 说明 |
| :-- | :-- |
| **css/login.css** | 登录提示页面使用的层叠样式表文件。 |
| **css/user.css** | 用户资料页面使用的层叠样式表文件。 |
| **img/PayPal\_mark\_37x23.gif** | PayPal 标志图像。 |
| **img/ajax-loader.gif** | 处理页面切换时显示的加载 GIF。 |
| **img/mikrotik\_logo.png** | 在所有页面上显示的 MikroTik 标志。 |
| **js/generic.js** | 所有页面使用的 JavaScript 文件。 |
| **js/login.js** | 登录提示页面使用的 JavaScript 文件。 |
| **js/user.js** | 用户资料页面使用的 JavaScript 文件。 |
| **user/login\_dynamic.html** | 登录提示页面的布局。 |
| **user/user\_dynamic.html** | 用户资料页面的布局。 |

## 应用指南 {#application-guides}

### 批量创建用户 {#batch-user-creation}

可以创建多个新用户，其用户名和密码随机生成。例如，以下命令将生成 3 个新用户，用户名为 6 个小写符号，密码为 6 个小写字母、大写字母和数字。

```ros
/user-manager/user
add-batch-users number-of-users=3 password-characters=lowercase,numbers,uppercase password-length=6 username-characters=lowercase username-length=6
```

打印用户表即可查看命令生成的用户：

```ros
/user-manager/user/print 
Flags: X - disabled 
 0   name="olsgkl" password="86a6zH" otp-secret="" group=default shared-users=1 attributes="" 

 1   name="lkbwss" password="jaKY5V" otp-secret="" group=default shared-users=1 attributes="" 

 2   name="cwxbwu" password="a62yZd" otp-secret="" group=default shared-users=1 attributes="" 

```

### 为 NAS 提供自定义 RADIUS 属性 {#providing-nas-with-custom-radius-attributes}

在认证过程中可以发送额外的 RADIUS 属性，向 NAS 提供有关会话的自定义信息，例如应为申请者分配哪个 IP 地址，或使用哪个地址池进行地址分配。

#### 为用户分配静态 IP 地址 {#static-ip-address-for-a-user}

要为终端用户分配静态 IP 地址，可以使用 *Framed-IP-Address* 属性。使用静态 IP 地址分配时，必须将 *shared-sessions* 设置为 1，以避免出现用户有多个并发会话但只有一个 IP 地址的情况。例如：

```ros
/user-manager/user
set [find name=username] shared-users=1 attributes=Framed-IP-Address:192.168.1.4
```

#### 为一组用户指定地址池 {#specifying-address-pool-for-a-group-of-users}

We can group up multiple similar users and assign RADIUS attributes to all of them at once. First of all, create a new group:

```ros
/user-manager/user/group
add name=location1 outer-auths=chap,eap-mschap2,eap-peap,eap-tls,eap-ttls,mschap1,mschap2,pap \
inner-auths=peap-mschap2,ttls-chap,ttls-mschap1,ttls-mschap2,ttls-pap attributes=Framed-Pool:pool1
```

The next step is to assign a user to the group:

```ros
/user-manager/user
 set [find name=username] group=location1
```

In this case, an IP address from *pool1* will be assigned to the user upon authentication - make sure *pool1* is created on the NAS device.

### Using TOTP (time-based one-time password) for user authentication

User Manager supports time-based authentication token addition to the user's password field that is regenerated every 30 seconds.

:::danger
OTP depends on the clock, so make sure time settings are configured correctly.

:::

TOTP works by having a shared secret on the supplicant (client) and the authentication server (User Manager). To configure TOTP on RouterOS, simply set the *otp-secret* for the user. For example:

```ros
/user-manager/user
set [find name=username] password=mypass otp-secret=mysecret

```

To calculate the TOTP token on the supplicant side, many widely available applications can be used, for example, Google Authenticator or [https://totp.app/](https://totp.app/). Adding mysecret to the TOTP token generator will provide a new unique 6-digit code that must be added to the user password.

![](/img/41241175d691e7c4.webp)

The following example will accept the user's authentication with a calculated TOTP token added to the common password until a new TOTP token is generated.

```text
User-Name=username
User-Password=mypass620872
```

### Exporting user credentials

#### **Printable login credentials for a single user**

To generate a single user's printable voucher card, simply use the *generate-voucher* command. Specify the RouterOS ID number of the user or use the *find* command to specify a username. A template is already included in User Manager's installation available in the Files section of your device. You can customize the template for your needs.

```ros
/user-manager/user
generate-voucher voucher-template=printable_vouchers.html [find where name=username]
```

The generated voucher card is available by accessing the router using a WEB browser and navigating to */um/PRIVATE/GENERATED/vouchers/gen\_printable\_vouchers.html*

By default, the printable card looks like this:

![](/img/f77afb5d13302de9.webp)

:::warning
To access the PRIVATE path of the /um/ directory by the WEB browser, *private-username* and *private-password* must be configured. See **Settings** section.

:::

It is possible to use different variables when generating vouchers. Currently, supported variables are:

$(username) - Represents the User Manager username  
$(password) - Password of the username  
$(userprofname) - Profile that is active for the particular user  
$(userprofendtime) - Profile validity end time if specified

#### Multiple user credential export

It is possible to generate a CSV or XML file with multiple or all user credentials at once by using the *export.xml* or *export.csv* as a *voucher-template*.

```ros
/user-manager/user
generate-voucher voucher-template=export.xml [find]
```

The command generates an XML file *um5files/PRIVATE/GENERATED/vouchers/gen\_export.xml* which can either be accessible by the WEB browser or by any other file access tools.

```text
<?xml version="1.0" encoding="UTF-8"?>
<users>
    <user>
        <username>olsgkl</username>
        <password>86a6zH</password>
    </user>
    <user>
        <username>lkbwss</username>
        <password>jaKY5V</password>
    </user>
    <user>
        <username>cwxbwu</username>
        <password>a62yZd</password>
    </user>
    <user>
        <username>username</username>
        <password>secretpassword</password>
    </user>

</users>
```

### Generating usage report

In cases where presentable network usage information is required by company's billing or legal team, an automated session export can be created using the *generate-report* command. The command requires an input of the report template - an example of the template is available in *um5files/PRIVATE/TEMPLATES/reports/report\_default.html*. Example of the report generation:

```ros
/user-manager
generate-report report-template=report_default.html columns=username,uptime,download,upload
```

The generated report is available by accessing the router using a WEB browser and navigating to */um/PRIVATE/GENERATED/reports/gen\_report\_default.html*

*![](/img/1a6f9e70c884c21f.webp)*

### Purchasing a profile

After logging into the user's private profile by accessing the router's */um/* directory using a WEB browser, for example, http://example.com/um/, he will be able to see all available **Profiles** in the respective menu. Profiles that have specified *price* values will have a *Buy this Profile* button available.

![](/img/a947415d24d11d74.webp)

After pressing the *Buy this Profile* button, the user will be asked to choose from available transaction service providers (currently only PayPal is available) and later redirected to PayPal's payment processing page.

![](/img/368b0af05bc7f389.webp)

When the payment is completed, the User Manager will ask PayPal to approve the transaction. After approval, the profile is assigned to the user and is ready to use.![](/img/39c330686cc9db0e.webp)

### Migrating from RouterOS v6

When you upgrade your User Manager router from RouterOS v6 to the v7, the new User Manager will work with new database files and configuration. To continue using the old user, router, profile, etc. configuration, you must manually execute the migrate command. To do so you must have files from the old User Manager server folder "user-manager" present. The folder can be renamed, but all the contents from the old installation must be transferred to the new v7 installation (you can move the old configuration from one router to another router with v7, but you must copy the "user-manager" folder). After that, all you need to do is execute this command - `/user-manager/database/migrate-legacy-db database-path=<path_to_old_user_manager_folder>`.

The import process will try to convert such configuration - users, profiles, user-profiles, limitations, profile-limitations, user-counters, routers, and sessions.

## Application Examples

### Basic L2TP/IPsec server with User Manager authentication

![](/img/5cb98b1471afb086.webp)

#### User Manager configuration

Start off by enabling User Manager functionality.

```ros
/user-manager
set enabled=yes
```

Allow receiving RADIUS requests from localhost (the router itself).

```ros
/user-manager/router
add address=127.0.0.1 comment=localhost name=local shared-secret=test
```

Next, add users and their credentials that clients will use to authenticate to the server.

```ros
/user-manager/user
add name=user1 password=password
```

#### Configuring RADIUS client

For the router to use the RADIUS server for user authentication, it is required to add a new RADIUS client that has the same shared secret that we already configured on User Manager.

```ros
/radius
add address=127.0.0.1 secret=test service=ipsec
```

#### L2TP/IPsec server configuration

Configure the IP pool from which IP addresses will be assigned to the users and assign it to the PPP Profile.

```ros
/ip/pool
add name=vpn-pool range=192.168.99.2-192.168.99.100

/ppp/profile
set default-encryption local-address=192.168.99.1 remote-address=vpn-pool
```

Enable the use of RADIUS for PPP authentication.

```ros
/ppp/aaa
set use-radius=yes
```

Enable the L2TP server with IPsec encryption.

```ros
/interface/l2tp-server/server
set enabled=yes use-ipsec=required ipsec-secret=mySecret
```

That is it. Your router is now ready to accept L2TP/IPsec connections and authenticate them to the internal User Manager.

### Two factor authentication for RouterOS user login (MFA/2FA)

As User-Manager supports TOTP (time-based-one-time password), it is possible to setup so-called MFA authentication for different services. Here we will look into RouterOS user authentication over User Manager (radius) with time-based password that is changed every 30 seconds.

**Here are the necessary configuration options on your MikroTik router.**

Enable use of RADIUS for /user menu, and set default-group from `/user/group` menu. Keep in mind that local /user database is checked first, and then RADIUS is contacted.

```
/user/aaa/set use-radius=yes default-group=full
```

Enable the radius client for the login service. As we run User Manager on the same router, 127.0.0.1 is used,

```
/radius/add address=127.0.0.1 service=login secret=mystrongsecret
```

**Here are the configuration steps for User Manager**,

Make sure you have added your managed devices to the "Routers" menu,

```
/user-manager/router/add name=myrouter address=127.0.0.1 shared-secret=mystrongsecret
```

Add a user to the User-Manager user table with OTP secret parameter. A few more steps are required for proper OTP configuration.  
Pick an OTP-secret name and convert it to base32 format (there are plenty of online converters from utf-8 to base32 format). For my configuration, I use "mysupersecret", which in base32 would be NV4XG5LQMVZHGZLDOJSXI===

```
/user-manager/user/add name=mikrotik password=mysuperpassword otp-secret="NV4XG5LQMVZHGZLDOJSXI==="
```

Note that in your favorite authenticator app, you will need to set this key for the user manually "NV4XG5LQMVZHGZLDOJSXI===", when adding a new time password instance.

To login to your MikroTik device, open Winbox/Console and connect to your router address, and use login:mikrotik and password:mysuperpasswordxxxxxx, where xxxxxx is a 6 digit code from your favorite authentication app.

The password is changed every 30 seconds and it is available from your favorite app.

![](/img/73454df958b000d2.jpg)
