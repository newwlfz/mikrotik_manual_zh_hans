---
title: "连接跟踪"
description: "MikroTik RouterOS 中的连接跟踪通过监视逻辑网络连接来实现有状态防火墙功能，并支持 NAT 和多种防火墙功能。它会将数据包归入 new、established、related、invalid 或 untracked 等状态，并通过 FastTrack 优化 TCP/UDP 数据包转发。"
tags:
  - 'connection-tracking'
  - 'firewall'
  - 'fasttrack'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/connection-tracking
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "连接跟踪"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

连接跟踪使内核能够跟踪所有逻辑网络连接或会话，从而将可能组成该连接的所有数据包关联起来。

NAT 依赖此信息，以相同方式转换所有相关数据包。

借助连接跟踪，即使使用 UDP 这类无状态协议，也能使用有状态防火墙功能。

### 受连接跟踪影响的防火墙功能 {#firewall-features-affected-by-connection-tracking}

- NAT
- 防火墙：
  - connection-bytes
  - connection-mark
  - connection-type
  - connection-state
  - connection-limit
  - connection-rate
  - layer7-protocol
  - new-connection-mark
  - tarpit

已跟踪连接的列表可在 IPv4 的 `/ip/firewall/connection` 和 IPv6 的 `/ipv6/firewall/connection` 中查看。

```text
      [admin@3C22-atombumba] /ip/firewall/connection> print
      Flags: S - seen-reply, A - assured
      #    PR.. SRC-ADDRESS           DST-ADDRESS           TCP-STATE   TIMEOUT
      0    udp  10.5.8.176:5678       255.255.255.255:5678              0s
      1    udp  10.5.101.3:646        224.0.0.2:646                     5s
      2    ospf 10.5.101.161          224.0.0.5                         9m58s
      3    udp  10.5.8.140:5678       255.255.255.255:5678              8s
      4 SA tcp  10.5.101.147:48984    10.5.101.1:8291       established 4m59s

```

```text
      [admin@3C22-atombumba] /ipv6/firewall/connection> print
      Flags: S - seen reply, A - assured
      #    PRO.. SRC-ADDRESS                 DST-ADDRESS                 TCP-STATE
      0    udp   fe80::d6ca:6dff:fe77:3698   ff02::1
      1    udp   fe80::d6ca:6dff:fe98:7c28   ff02::1
      2    ospf  fe80::d6ca:6dff:fe73:9822   ff02::5

```

## 连接状态 {#connection-states}

根据连接表条目，到达的数据包会被分配为以下连接状态之一：**new、invalid、established、related** 或 **untracked**。

当数据包被视为 **new** 时，有两种不同的判定方式。第一种适用于无状态连接（如 UDP），此时连接表中不存在对应的连接条目。另一种适用于有状态协议（TCP）。在这种情况下，发起新连接的新数据包始终是带有 *SYN* 标志的 TCP 数据包。

如果数据包不是 new,则它可能属于 ***established*** 或 ***related*** 连接,也可能不属于任何连接,此时该数据包为 ***invalid***。处于 ***established*** 状态的数据包(正如多数人所料)属于连接跟踪表中已存在的连接。***related*** 状态与之非常相似,区别在于该数据包所属的连接与某个已有连接相关,例如 ICMP 差错报文或 FTP 数据连接的数据包。

连接状态 **untracked** 是一种特殊情况：使用 **RAW** 防火墙规则将该连接从连接跟踪中排除。此规则会使所有转发的流量绕过连接跟踪，从而提高设备的数据包处理速度。

任何其他数据包均视为 ***invalid***，在大多数情况下应将其丢弃。

据此可设置一组基本过滤规则：接受 *established/related* 数据包、丢弃 *invalid* 数据包，并仅对 *new* 数据包执行更详细的过滤，从而加快数据包过滤并降低 CPU 负载。

```ros
/ip/firewall/filter
add chain=input connection-state=invalid action=drop comment="Drop Invalid connections"
add chain=input connection-state=established,related,untracked action=accept comment="Allow Established/Related/Untracked connections"
```

:::danger
不得将此类规则集应用于采用非对称路由的路由器，因为非对称路由的数据包可能被视为 invalid 并被丢弃。
:::

## FastTrack

IPv4 FastTrack 是一种特殊处理程序，可绕过 Linux 机制，从而加快数据包转发。该处理程序用于带有 `fasttrack-connection` 操作标记的 **TCP** 和 **UDP** 连接。IPv4 FastTrack 处理程序支持 NAT（SNAT、DNAT 或两者兼有）。

请注意，并非连接的所有数据包都能被 FastTrack 处理，因此即使连接已被标记为 FastTrack，仍可能看到部分数据包走慢速路径。这就是 **fasttrack-connection** 后面通常紧跟一条相同的 `action=accept` 规则的原因。

经 FastTrack 处理的数据包会绕过：

- 防火墙。
- 连接跟踪。
- 简单队列。
- *parent=global* 的队列树。
- IP accounting。
- IPSec。
- Hotspot 通用客户端。
- VRF 分配。

管理员需确保 FastTrack 不会干扰其他配置。

### 要求 {#requirements}

满足以下条件时，IPv4 FastTrack 生效：

- 没有 mesh、metarouter 接口配置。
- Sniffer、torch 或流量生成器未运行。
- 未在使用 *`/tool/mac-scan`*。
- 未在使用 *`/tool/ip-scan`*。
- 在 *IP/Settings* 下启用了 FastPath 和 Route cache。

### 示例 {#example}

例如，对于采用出厂默认配置的 SOHO 路由器，可以将这一条规则放在 Firewall Filter 的顶部，对所有 LAN 流量进行 FastTrack。还需要相同的 accept 规则：

```ros
/ip/firewall/filter/add chain=forward action=fasttrack-connection connection-state=established,related
/ip/firewall/filter/add chain=forward action=accept connection-state=established,related
```

:::tip

- 连接会一直保持 FastTrack 状态，直到连接关闭、超时或路由器重启。
- 只有在删除或禁用 FastTrack 防火墙规则并重启路由器后，Dummy 规则才会消失。
- 当设备上同时启用 FastPath 和 FastTrack 时，同一时间只能有一个处于活动状态。

**警告：** 队列（以接口为父级的 Queue Trees 除外）、防火墙过滤器和 Mangle 规则不会应用于经过 FastTrack 的流量。
:::

## 连接跟踪设置 {#connection-tracking-settings}

连接跟踪设置通过 `/ip/firewall/connection/tracking` 菜单进行管理。

#### 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| <strong>enabled</strong> (<em>yes &#124; no &#124; auto</em>；默认值：<strong>auto</strong>) | 允许禁用或启用连接跟踪。禁用连接跟踪后，上述防火墙功能将停止工作。如果设置为“auto”，则连接跟踪会保持禁用，直到至少添加一条防火墙规则。 |
| <strong>liberal-tcp-tracking</strong> (<em>yes &#124; no;</em> 默认值：<strong>no</strong>) | 通过切换内核参数 <code>nf_conntrack_tcp_be_liberal</code> 来启用或禁用宽松的 TCP 连接跟踪。设置为 <strong>yes</strong> 时，系统仅将窗口外的 RST 报文段标记为 INVALID。<br/><br/><strong>注意：</strong>启用此设置可能会允许原本会被防火墙的 <code>connection-state</code> 匹配器视为 <code>invalid</code> 的畸形数据包通过。这可能会增加受到某些规避技术影响的风险。仅在排查故障或规避已知问题时才应启用此属性。<br/> |
| <strong>loose-tcp-tracking</strong> (*yes &#124; no*；默认值：<strong>yes</strong>) |
| <strong>tcp-syn-sent-timeout</strong> (<em>time</em>；默认值：<strong>5s</strong>) | TCP SYN 超时。 |
| <strong>tcp-syn-received-timeout</strong> (<em>time</em>；默认值：<strong>5s</strong>) | TCP SYN 超时。 |
| <strong>tcp-established-timeout</strong> (<em>time</em>；默认值：<strong>1d</strong>) | 已建立的 TCP 连接在此时间后超时。 |
| <strong>tcp-fin-wait-timeout</strong> (<em>time</em>；默认值：<strong>10s</strong>) |  |
| <strong>tcp-close-wait-timeout</strong> (<em>time</em>；默认值：<strong>10s</strong>) |  |
| <strong>tcp-last-ack-timeout</strong> (<em>time</em>；默认值：<strong>10s</strong>) |  |
| <strong>tcp-time-wait-timeout</strong> (<em>time</em>；默认值：<strong>10s</strong>) |  |
| <strong>tcp-close-timeout</strong> (<em>time</em>；默认值：<strong>10s</strong>) |  |
| <strong>udp-timeout</strong> (<em>time</em>；默认值：<strong>30s</strong>) | 指定在一个方向上观察到数据包的 UDP 连接的超时时间 |
| <strong>udp-stream-timeout</strong> (<em>time</em>；默认值：<strong>3m</strong>) | 指定在两个方向上均观察到数据包的 UDP 连接的超时时间 |
| <strong>icmp-timeout</strong> (<em>time</em>；默认值：<strong>10s</strong>) | ICMP 连接超时 |
| <strong>generic-timeout</strong> (<em>time</em>；默认值：<strong>10m</strong>) | 所有其他连接条目的超时时间 |
| tcp-max-retrans-timeout |  |
| tcp-unacked-timeout |  |

**只读属性**

| 属性 | 描述 |
| :-- | :-- |
| **max-entries** (*integer*) | 连接跟踪表可容纳的最大条目数。该值取决于已安装的 RAM 容量。<br/> 请注意，系统启动时不会创建最大规模的连接跟踪表；如果情况需要且系统仍有空闲 RAM，该表可能会增大，但规模不会超过 1048576 |
| **total-entries** (*integer*) | 连接表当前保存的连接数 |
| active-ipv4  | |
| active-ipv6  | |
| total-ip4-entries  | |
| total-ip6-entries  | |

## 连接列表 {#connection-list}

已跟踪连接的列表可在 IPv4 的 `/ip/firewall/connection` 和 IPv6 的 `/ipv6/firewall/connection` 中查看。

### 属性 {#properties-1}

连接列表中的所有属性均为只读。

| 属性 | 说明 |
| :-- | :-- |
| **assured** (*yes \| no*) | 表示该连接已获保证：即使达到最大可跟踪连接数，也不会被清除。 |
| **confirmed** (*yes \| no*) | 连接已确认，并且已从设备发出数据包。 |
| **connection-mark** (*string*) | 由 Mangle 规则设置的连接标记。 |
| **connection-type** (*pptp \| ftp*) | 连接类型；如果连接跟踪无法确定预定义的连接类型，则该属性为空。 |
| **dst-address** (*ip*) | 目标地址。 |
| **dst-port**(*integer*) | 目标端口。 |
| **dstnat** (*yes \| no*) | 该连接已经过 DST-NAT（例如端口转发）。 |
| **dying** (*yes \| no*) | 该连接因连接超时即将失效。 |
| **expected** (*yes \| no*) | 该连接通过连接助手（预定义的服务规则）建立。 |
| **fasttrack** (*yes \| no*) | 该连接是否经过 FastTrack 处理。 |
| **gre-key** (*integer*) | GRE Key 字段的内容。 |
| **gre-protocol** (*string*) | 封装负载的协议。 |
| **gre-version** (*string*) | 该连接中使用的 GRE 协议版本。 |
| **hw-offload**(*yes \| no*) | 已进行硬件卸载的连接。 |
| **icmp-code** (*string*) | ICMP 代码字段。 |
| **icmp-id** (*integer*) | 包含 ICMP ID。 |
| **icmp-type** (*integer*) | ICMP 类型编号。 |
| **orig-bytes** (*integer*) | 通过该连接从源地址发送的字节数。 |
| **orig-fasttrack-bytes** (*integer*) | 通过该连接从源地址发送的经 FastTrack 处理的字节数。 |
| **orig-fasttrack-packets** (*integer*) | 通过该连接从源地址发送的经 FastTrack 处理的数据包数。 |
| **orig-packets** (*integer*) | 通过该连接从源地址发送的数据包数。 |
| **orig-rate** (*integer*) | 通过该连接从源地址发送数据包的数据速率。 |
| **protocol** (*string*) | IP 协议类型。 |
| **repl-bytes** (*integer*) | 通过该连接从目标地址接收的字节数。 |
| **repl-fasttrack-bytes** (*integer*) | 通过该连接从目标地址接收的经 FastTrack 处理的字节数。 |
| **repl-fasttrack-packets** (*integer*) | 通过该连接从目标地址接收的经 FastTrack 处理的数据包数。 |
| **repl-packets** (*integer*) | 通过该连接从目标地址接收的数据包数。 |
| **repl-rate** (*string*) | 通过该连接从目标地址接收数据包的数据速率。 |
| **reply-dst-address** (*ip*) | 返回数据包预期的目标地址。 |
| **reply-dst-port**(*integer*) | 返回数据包预期的目标端口。 |
| **reply-src-address** (*ip*) | 返回数据包预期的源地址。 |
| ****reply-src-port**** (*integer*) | 返回数据包预期的源端口。 |
| **seen-reply** (*yes \| no*) | 目标地址已对源地址作出应答。 |
| **src-address** (*ip*) | 源地址。 |
| **src-port**(*integer*) | 源端口。 |
| **srcnat** (*yes \| no*) | 该连接正在经过 SRC-NAT，包括通过 NAT 伪装的数据包。 |
| **tcp-state** (*string*) | TCP 连接的当前状态：<ul><li>"established"</li><li>"time-wait"</li><li>"close"</li><li>"syn-sent"</li><li>"syn-recv"</li><li>"fin-wait"</li><li>"close-wait"</li><li>"last-ack"</li><li>"listen"</li></ul> |
| **timeout** (*time*) | 经过该时间后，连接将从连接列表中移除。 |
| **uses-helper**(*yes \| no*) | “IP/Firewall/Service Port”助手已应用于该特定连接。 |
