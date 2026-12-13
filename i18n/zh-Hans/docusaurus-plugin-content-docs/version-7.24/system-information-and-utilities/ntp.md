---
title: "NTP"
description: "RouterOS 的 NTP 文档涵盖客户端和服务器配置，包括启用的模式、支持 IPv4/IPv6 的服务器列表、VRF 设置、认证密钥，以及频率漂移、已同步 stratum 等状态监控。文档还提醒在需要精确计时时使用本地时钟的风险，并列出 NTP 日志消息。"
tags:
  - 'ntp'
  - 'time-synchronization'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/ntp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T23:10:54.023Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 主软件包包含网络时间协议（NTP）客户端与服务器功能，该功能基于 RFC5905。

### NTP 客户端属性 {#ntp-client-properties}

客户端配置位于 `/system/ntp/client`

| 属性 | 说明 |
| :-- | :-- |
| **enabled** (*yes, no default: no*) | 启用 NTP 客户端进行时间同步 |
| **mode** (*broadcast, manycast, multicast, unicast*) | NTP 客户端的工作模式 |
| **NTP servers** | NTP 服务器列表。可以添加静态条目。<br/> 支持以下格式：<br/> - 可使用 FQDN（地址解析后，“Resolved Address”会显示在“Servers”窗口的相应列中）或 IP 地址。如果 DHCP-Client 属性为 <strong>use-peer-ntp=yes</strong>，则为由 <a href="/docs/network-management/dhcp">DHCP</a> 通告的动态条目<br/> - <em>ipv4</em><br/> - <em>ipv4</em><code>@</code><em>vrf</em><br/> - <em>ipv6</em><br/> - <em>ipv6</em><code>@</code><em>vrf</em><br/> - <em>ipv6-linklocal</em><code>%</code><em>interface</em> |
| **vrf** (*default: main*) | 虚拟路由转发 |
| **Servers** (*按钮/区域*) | 动态和静态添加的 NTP 服务器的详细表格（Address、Resolved address、Min Poll、Max Poll、iBurst、Auth. Key）<br/> 使用 FQDN 设置 NTP 服务器。每次发送 NTP 请求时都会解析该域名。路由器必须已配置 <em><code>/ip/dns</code></em>。 |
| **Peers** | 当前参数值<br/><code>[admin@ntp-example_v7] &gt; /system/ntp/monitor-peers</code><br/><code>type="ucast-client" address=x.x.x.x refid="y.y.y.y" stratum=3 hpoll=10 ppoll=10 root-delay=28.869 ms root-disp=50.994 ms</code><br/><code>offset=-0.973 ms delay=0.522 ms disp=15.032 ms jitter=0.521 ms</code><br/><code>-- [Q quit D dump C-z pause]</code> |
| **Keys** | NTP 对称密钥，用于 NTP 客户端与服务器之间的认证。密钥标识符（Key ID）——用于标识生成消息认证码所用密钥的整数。<br/> |

#### 状态 {#status}

- **synchronized, stopped, waiting, using-local-clock** - NTP 客户端的当前状态。
- **Frequency drift** - 单位时间内的相对频率漂移。
- **synced-server** - NTP 服务器的 IP 地址。
- **synced-stratum** - 每台服务器的精度由称为 stratum 的数字定义：最顶层（主服务器）为 1，层级中每向下一级（次级服务器）均比前一级大 1。
- **system-offset** - 带符号的定点数，表示 NTP 服务器时钟相对于本地时钟的偏移量，单位为秒。

### NTP Client Servers 属性 {#ntp-client-servers-properties}

客户端配置位于 `/system/ntp/client/servers`。

| 属性 | 说明 |
| :-- | :-- |
| **enabled** (*yes \| no; Default: yes*) | 启用 NTP 客户端服务。 |
| **comment** (*string;* Default: ) | 条目的描述性名称。 |
| **address** (IPv4 address [IPv4]*, IPv6 address [IPv6],* Domain name; Default: ) | NTP 服务器的 IP 地址或域名。 |
| **resolved-address** (IPv4 address [IPv4]*, IPv6 address [IPv6]; Default:* ) | 域名解析后获得的 NTP 服务器实际 IP 地址。 |
| **min-poll** (*integer:* 3..17; Default: 6) | 确定 NTP 查询之间的最短间隔（以秒为单位，取 2 的幂）。详情请参阅 [RFC5905](https://www.rfc-editor.org/rfc/rfc5905.html)。 |
| **max-poll** (*integer*: 3..17; Default: 10) | 确定 NTP 查询之间的最长间隔（以秒为单位，取 2 的幂）。详情请参阅 [RFC5905](https://www.rfc-editor.org/rfc/rfc5905.html)。 |
| **iburst**(*yes \| no; Default: yes*) | 确定初始突发是禁用还是启用。IBurst 告知 NTP 客户端仅在启动时发送快速的数据包突发。详情请参阅 [RFC5905](https://www.rfc-editor.org/rfc/rfc5905.html)。 |
| **auth-key** (default value: *none*) | NTP 对称密钥，用于 NTP 客户端与服务器之间的身份验证。密钥标识符（Key ID）：用于标识生成消息认证码所用加密密钥的整数。 |

### NTP 服务器设置 {#ntp-server-settings}

服务器配置位于 `/system/ntp/server`

| 属性 | 说明 |
| :-- | :-- |
| **enabled** (*yes* or *no*; default value: *no*) | 启用 NTP 服务器 |
| **broadcast** (*yes* or *no*; default value: *no*) | 启用某种 NTP 服务器模式；要使此模式生效，必须设置 broadcast-addresses 字段 |
| **multicast** (*yes* or *no*; default value: *no*) | 启用某种 NTP 服务器模式 |
| **manycast** (*yes* or *no*; default value: *no*) | 启用某种 NTP 服务器模式 |
| **broadcast-addresses** (*IP address*; default value: ) | 设置 NTP 服务器广播模式使用的广播地址 |
| **vrf** (*default: main*) | 虚拟路由转发 |
| **use-local-clock** (*yes* or *no*; default value: *no*) | 如果其他时间源不可用，服务器将提供其本地系统时间作为有效时间。 |
| **local-clock-stratum** | 如果 **use-local-clock=yes**，则手动设置 stratum |
| **auth-key** (default value: *none*) | NTP 对称密钥，用于 NTP 客户端与服务器之间的身份验证。密钥标识符（Key ID）：用于标识生成消息认证码所用加密密钥的整数。 |

:::danger
如果使用 use-local-clock，请注意：路由器内部的 CPU 时钟并非用于精确计时操作的可靠时间源，因为其频率可能因电源管理、温度条件和硬件差异而变化，即使在相同型号之间也不例外。这种变化是预期内的，不会影响路由器的正常运行。如需精确计时，建议使用基于网络的时间同步，例如 NTP（Network Time Protocol）。
:::

### 日志消息 {#log-messages}

SNTP 客户端可能生成以下日志消息。有关如何设置日志记录以及如何查看日志，请参阅“[log](/docs/diagnostics-monitoring-and-troubleshooting/log)”一文。

- **ntp**、**debug** 按 *OFFS* 逐步调整。
- **ntp**、**debug** 按 *OFFS* 立即调整。
- **ntp**、**debug** 发送下一条消息前等待 *N* 秒。
- **ntp**、**debug** 重启前等待 *N* 秒。
- **ntp**、**debug**、**packet** 接收数据包时出错，正在重启。
- **ntp**、**debug**、**packet** 已接收 *PKT*。
- **ntp**、**debug**、**packet** 忽略接收到的 *PKT*。
- **ntp**、**debug**、**packet** 向 *IP* 发送时出错，正在重启。
- **ntp**、**debug**、**packet** 正在向 *IP* 发送 *PKT*。

#### 日志消息字段说明 {#explanation-of-log-message-fields}

- *OFFS* - 两个 NTP 时间戳值之差，以十六进制表示。
- *PKT* - NTP 数据包的转储。如果数据包短于最小长度 48 字节，则以十六进制字符串形式转储。否则，数据包以字段名和值的列表形式转储，每行日志一项。字段名遵循 RFC4330。
- *IP* - 远程 IP 地址。

**注意**：上述日志记录规则仅适用于内置 SNTP 客户端；单独的 NTP 软件包不具备任何日志记录功能。
