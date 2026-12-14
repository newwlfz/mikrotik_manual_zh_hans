---
title: "User Manager"
description: 'User Manager in RouterOS provides centralized RADIUS authentication and authorization for services like DHCP, Hotspot, and PPP with support for multiple authentication methods. It includes customizable RADIUS attributes for tunnel configurations and session management, with licensing affecting active sessions.'
tags:
  - 'radius'
  - 'authentication'
  - 'authorization'
source: https://manual.mikrotik.com/docs/7.25/authentication-authorization-accounting/user-manager
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T13:01:00.499Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 概述 {#overview}

User Manager 是 RouterOS 中的 RADIUS 服务器实现，可为特定服务提供集中的用户身份验证和授权。集中式用户数据库可以更好地跟踪系统用户和客户。作为一个单独的软件包，User Manager 可在除 SMIPS 之外的所有架构上使用；不过，由于可用空间有限，使用时必须谨慎。它支持多种不同的身份验证方法，包括 PAP、CHAP、MS-CHAP、MS-CHAPv2、EAP-TLS、EAP-TTLS 和 EAP-PEAP。在 RouterOS 中，DHCP、Dot1x、Hotspot、IPsec、PPP 和 Wireless 是从 User Manager 获益最多的功能。每个用户都可以使用 WEB 界面查看自己的账户统计信息，并管理可用的配置文件。此外，用户可以使用最流行的支付网关 PayPal 购买自己的数据套餐（配置文件），这使其成为服务提供商的出色系统。可以生成自定义报告，以方便计费部门处理。User Manager 遵循 [RFC2865](https://tools.ietf.org/html/rfc2865) 和 [RFC3579](https://tools.ietf.org/html/rfc3579) 中定义的 RADIUS 标准。

User Manager 是 RouterOS 的功能之一，受 RouterOS 许可证级别限制。活动会话数将根据[许可证级别](/docs/getting-started/routeros-licensing/x86#routeros-license-key-levels)受到限制，每个用户的多条连接也计入其中（而非按唯一账户计算）。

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

| 属性 | 描述 |
| :-- | :-- |
| **comment** (*string*; Default: ) | 该限制的简短描述。 |
| **download-limit** (*integer*; Default: **0**) | 用户可下载的流量总量，单位为字节。 |
| **name** (*string*; Default: ) | 该限制的唯一名称。 |
| **rate-limit-burst-rx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-threshold-rx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-threshold-tx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-time-rx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-time-tx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-burst-tx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-min-rx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-min-tx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-priority** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-rx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **rate-limit-tx** () | *MT-Rate-Limit* RADIUS 属性的一部分。请参阅 [Queues#SimpleQueue](/docs/firewall-and-quality-of-service/queues)。 |
| **reset-counters-interval** (*hourly* \| *daily* \| *weekly* \| *monthly* \| *disabled*); Default: **disabled**) | 自 *reset-counters-start-time* 起计算的时间间隔，到达后清除所有关联用户的统计信息。 |
| **reset-counters-start-time** (*datetime*; Default: ) | 静态日期和时间值，*reset-counters-interval* 以此为基础计算。 |
| **transfer-limit** (*integer*; Default: **0**) | 聚合（下载 + 上传）流量总量，单位为字节。 |
| **upload-limit** (*integer*; Default: **0**) | 用户可上传的流量总量，单位为字节。 |
| **uptime-limit** (*time*; Default: **00:00:00**) | 用户可以保持活跃的总运行时间。 |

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

| 属性 | 描述 |
| :-- | :-- |
| **coa-port** (*integer:1..65535*; Default: **3799**) | CoA（Change of Authorization）通信的端口号。 |
| **address** (*IP/IPv6***;** Default: ) | RADIUS 客户端的 IP 地址。 |
| **comment** (*string*; Default: ) | NAS 的简短描述。 |
| **disabled** (*yes \| no*; Default: **no**) | 控制该条目当前是否启用。 |
| **name** (*string*; Default: ) | RADIUS 客户端的唯一名称。 |
| **protocol**(*radsec*\| *udp*;Default udp) | 用于与路由器通信的协议。 |
| **shared-secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于保障 RADIUS 服务器与 RADIUS 客户端之间通信的安全。 |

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

| Property | Description |
| :-- | :-- |
| **accounting-port** (*integer*; Default: **1813**) | Port to listen for RADIUS accounting requests. |
| **authentication-port**(*integer*; Default: **1812**) | Port to listen for RADIUS authentication requests. |
| ***certificate*** (*certificate*; Default: ) | [Certificate from certificate store](/docs/authentication-authorization-accounting/certificates) for use in EAP TLS-type authentication methods. |
| ***enabled*** (*yes \| no*; Default: **no**) | Whether the User Manager functionality is enabled. |
| **radsec-certificate**(certificate; Default:) | [Certificate from certificate store](/docs/authentication-authorization-accounting/certificates) for use with RadSec protocol. |
| **use-profiles**(*yes \| no*; Default: **no**) | Whether to use **Profiles** and **Limitations**. When set to *no,* only **User** configuration is required to run User Manager. |

### Advanced

**Sub-menu:** `/user-manager/advanced`

**Properties**

| Property | Description |
| :-- | :-- |
| **paypal-allow** (*yes \| no*; Default: **no**) | Whether to enable PayPal functionality for User Manager. |
| **paypal-currency** (*string*; Default: **USD**) | The currency related to the *price* setting in which users will be billed. |
| **paypal-password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | The password of your PayPal API account. |
| **paypal-signature** (*string*; Default: ) | The signature of your PayPal API account. |
| **paypal-use-sandbox** (*yes \| no*; Default: **no**) | Whether to use PayPal's sandbox environment for testing purposes. |
| **paypal-user** (*string*; Default: ) | The username of your PayPal API account. |
| **web-private-password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Password for accessing the */um/PRIVATE/* section over HTTP. |
| **web-private-username** (*string*; Default: ) | Username for accessing the */um/PRIVATE/* section over HTTP. |

## Users

**Sub-menu:** `/user-manager/user`

### Properties {#properties-5}

| Property | Description |
| :-- | :-- |
| **attributes** (*array of attributes*; Default: ) | Custom set of **Attributes** with their values that will additionally be added to Access-Accept messages. |
| **caller-id**(*string*; Default: ) | Allow user's authentication with a specific *Calling-Station-Id* value. |
| **comment** (*string*; Default: ) | Short description of the user. |
| **disabled** (*yes \| no*; Default: **no**) | Controls whether the user can be used or not. |
| **group** (*group*; Default: **default**) | Name of the **Group** the user is associated to. |
| **name** (*string*; Default: ) | Username for session authentication. |
| **otp-secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | A one-time password token that is attached to the password. |
| **password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | The password of the user for session authentication. |
| **shared-users** (*integer \| unlimited*; Default: **1**) | The total number of sessions the user can simultaneously establish. |

### Commands {#commands-2}

| Property | Description |
| :-- | :-- |
| **add-batch-users** () | The command can generate multiple user accounts based on various parameters. |
| **generate-voucher** () | Generates a file based on *voucher-template* that can be presented to the end user. |
| **monitor** () | Shows total statistics for a user. Stats include *total-uptime*, *total-download*, *total-upload*, *active-sessions*, *actual-profile*, *attributes-details*. |

## User Groups

**Sub-menu:** `/user-manager/user/group`

User groups define common characteristics of multiple users such as allowed authentication methods and RADIUS attributes. There are two groups already present in User Manager called *default* and *default-anonymous*.

### Properties {#properties-6}

| Property | Description |
| :-- | :-- |
| **attributes** (*array of attributes*; Default: ) | Custom set of **Attributes** with their values that will additionally be added to Access-Accept messages for users in this group. |
| **comment** (*string*; Default: ) | Short description of the group. |
| **inner-auths** (*list of auths*; Default: ) | List of allowed authentication methods for tunneled (outer) authentication methods. Supported inner authentication methods - *ttls-pap*, *ttls-chap*, *ttls-mschap1*, *ttls-mschap2*, *peap-mschap2*. |
| **name** (*string*; Default: ) | Unique name of the group. |
| **outer-auths** (*list of auths*; Default: ) | List of allowed authentication methods. Supported outer authentication methods - *pap*, *chap*, *mschap1*, *mschap2*, *eap-tls*, *eap-ttls*, *eap-peap*, *eap-mschap2*. |

## User Profiles

**Sub-menu:** `/user-manager/user-profile`

This menu assigns users a profile and tracks the status of the profile. A single user can have multiple profiles assigned; however, only one can be used at the same time. A user will seamlessly be switched to the next profile when the currently active profile expires without dropping the user's session.

### Properties {#properties-7}

| Property | Description |
| :-- | :-- |
| **profile** (*profile*; Default: ) | Name of the profile to assign to a user. |
| **user**(*user*; Default: ) | Name of the user to use a particular profile. |

### Read-only properties {#read-only-properties-1}

| Property | Description |
| :-- | :-- |
| **end-time** (*datetime*) | Date and time the **User Profile** will expire. |
| **state** (*running active* \| running \| *used*) | The current state of the **User Profile**. *Running active -* a currently used profile by the user. *Running* - a profile is ready to be used. *Used* - an expired profile that can no longer be activated. |

### Commands {#commands-3}

| Property | Description |
| :-- | :-- |
| **activate-user-profile** () | Makes a **User Profile** entry active immediately. |

## WEB Interface

Each user has access to his personal profile using a WEB interface. The WEB interface can be accessed by adding the "/um/" directory to the router's IP or domain, for example, `http://example.com/um/`. Note that the WEB interface is affected by IP Services "www" and "www-ssl". The WEB interface can be customized using CSS, JavaScript, and HTML.

### Customizable file reference

| File | Description |
| :-- | :-- |
| **css/login.css** | Cascading style sheet file used in the login prompt page. |
| **css/user.css** | Cascading style sheet file used in user's profile page. |
| **img/PayPal\_mark\_37x23.gif** | PayPal logo image. |
| **img/ajax-loader.gif** | Loading gif while processing page switching. |
| **img/mikrotik\_logo.png** | MikroTik logo that is displayed on all pages. |
| **js/generic.js** | Javascript file used on all pages. |
| **js/login.js** | Javascript file used in the login prompt page. |
| **js/user.js** | Javascript file used in user's profile page. |
| **user/login\_dynamic.html** | Layout of the login prompt page. |
| **user/user\_dynamic.html** | Layout of the user's profile page. |

## Application Guides

### Batch user creation

It is possible to create multiple new users with randomly generated usernames and passwords. For example, the following command will generate 3 new users with 6 lowercase symbols as the username and 6 lowercase letters, uppercase letters, and numbers as the password.

```ros
/user-manager/user
add-batch-users number-of-users=3 password-characters=lowercase,numbers,uppercase password-length=6 username-characters=lowercase username-length=6
```

The command-generated users can be seen by printing the users table:

```ros
/user-manager/user/print 
Flags: X - disabled 
 0   name="olsgkl" password="86a6zH" otp-secret="" group=default shared-users=1 attributes="" 

 1   name="lkbwss" password="jaKY5V" otp-secret="" group=default shared-users=1 attributes="" 

 2   name="cwxbwu" password="a62yZd" otp-secret="" group=default shared-users=1 attributes="" 

```

### Providing NAS with custom RADIUS attributes

It is possible to send additional RADIUS attributes during the authentication process to provide NAS with custom information about the session, such as what IP address should be assigned to the supplicant or what address pool to use for address assignment.

#### Static IP address for a user

To assign the end user a static IP address, the *Framed-IP-Address* attribute can be used. When using static IP address allocation, *shared-sessions* must be set to 1 to prevent cases when a user has multiple simultaneous sessions, but there is only one IP address. For example:

```ros
/user-manager/user
set [find name=username] shared-users=1 attributes=Framed-IP-Address:192.168.1.4
```

#### Specifying address pool for a group of users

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
