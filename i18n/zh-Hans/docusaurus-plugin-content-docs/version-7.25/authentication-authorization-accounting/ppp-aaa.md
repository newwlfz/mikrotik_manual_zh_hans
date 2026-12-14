---
title: "PPP AAA"
description: "MikroTik RouterOS PPP AAA 功能通过本地和 RADIUS 支持提供身份验证、授权和计费。PPP 配置文件为用户访问记录定义默认设置，包括网桥配置、速率限制以及加密和压缩等安全选项。"
tags:
  - 'ppp'
  - 'aaa'
  - 'radius'
source: https://manual.mikrotik.com/docs/7.25/authentication-authorization-accounting/ppp-aaa
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T14:31:44.398Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

**子菜单：** `/ppp`

MikroTik RouterOS 提供可扩展的认证、授权和计费（AAA）功能。

本地认证通过用户数据库和配置文件数据库完成。特定用户的实际配置由以下内容组合而成：用户数据库中的对应用户记录、配置文件数据库中的关联项，以及配置文件数据库中为该用户正在进行认证的特定服务设为默认的项。配置文件数据库中的默认配置文件设置优先级最低，而用户数据库中的用户访问记录设置优先级最高；唯一的例外是，在 local-address 和 remote-address 设置中，特定 IP 地址优先于 IP 地址池，这将在后文说明。

支持 RADIUS 认证使 ISP 或网络管理员能够通过一台服务器在大型网络中管理 PPP 用户的访问和计费。MikroTik RouterOS 具有 [RADIUS 客户端](/docs/authentication-authorization-accounting/radius)，可为 PPP、[PPPoE](/docs/virtual-private-networks/pppoe)、[PPTP](/docs/virtual-private-networks/pptp)、[L2TP](/docs/virtual-private-networks/l2tp)、[OpenVPN](/docs/virtual-private-networks/openvpn) 和 ISDN 连接进行认证。从 RADIUS 服务器收到的属性会覆盖默认配置文件中设置的属性；但如果未收到某些参数，则从相应的默认配置文件中获取。

## 用户配置文件 {#user-profiles}

**子菜单：** `/ppp/profile`

PPP 配置文件用于为存储在 `/ppp/secret` 子菜单下的用户接入记录定义默认值。`/ppp/secret` User Database 中的设置会覆盖 `/ppp/profile` 中对应的设置，但当 local-address 或 remote-address 参数指定为单个 IP 地址时，单个 IP 地址始终优先于 IP 地址池。

### 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **address-list** (*string*; Default: ) | [Address list](/docs/firewall-and-quality-of-service/firewall/address-lists) 名称，ppp 分配的地址（在服务器上）或接收的地址（在客户端上）将添加到该地址列表。 |
| **remote-ipv6-prefix-reuse** (*no \| yes*; Default: **no**) | 如果指定了“remote-ipv6-prefix-pool”并且其中包含单个“/64”前缀，则该前缀只能用于单个 PPP 客户端进行 RADVD 配置。当此选项设置为“yes”时，同一前缀可在此 PPP 配置文件的所有客户端之间复用。 |
| **bridge** (*string*; Default: ) | [网桥](/docs/bridging-and-switching) 接口的名称，ppp 接口将作为从端口添加到该网桥。隧道两端（服务器和客户端）都必须位于该网桥中才能正常工作，详情请参阅网桥手册。 |
| **bridge-horizon** (*integer 0..429496729*; Default: ) | 用于动态创建的网桥端口的 split-horizon 值。可用于防止网桥环路并隔离流量。为一组端口设置相同的值，以防止它们向具有相同 horizon 值的端口发送数据。 |
| **bridge-learning** (*default \| no \| yes*; Default: **default**) | 更改动态创建的网桥端口上的 MAC 学习行为：<ul><li>yes - 启用 MAC 学习</li><li>no - 禁用 MAC 学习</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 yes 相同</li></ul> |
| **bridge-path-cost** (*integer 1..200000000*; Default: ) | 用于动态创建的网桥端口的路径开销，STP/RSTP 用它确定最佳路径，MSTR 用它确定区域之间的最佳路径。当网桥的 protocol-mode 设置为 none 时，此属性无效。 |
| **bridge-port-priority** (*integer 0..240*; Default: ) | 用于动态创建的网桥端口的优先级，STP/RSTP 用它确定根端口，MSTP 用它确定区域之间的根端口。当网桥的 protocol-mode 设置为 none 时，此属性无效。 |
| **bridge-port-vid** (*integer 1..4094*; Default: **1**) | 用于为动态创建的接口分配 PVID 参数。仅当网桥的 vlan-filtering 设置为 yes 时，此属性才生效。 |
| **bridge-port-trusted**(*no \| yes*;Default: **no**) | 用于将动态创建的接口设置为 DHCP 受信任接口。 |
| **change-tcp-mss** (*yes \| no \| default*; Default: **no**) | 修改连接的 MSS 设置（仅适用于 IPv4）：<ul><li>yes - 调整连接的 MSS 值</li><li>no - 不调整连接的 MSS 值</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li></ul> |
| **comment** (*string*; Default: ) | 配置文件注释 |
| **dhcpv6-lease-time** (*string*; Default: ) | 租约时间可从 7.20ab202 起设置，默认时间为 1d。 |
| **dhcpv6-pd-pool** (*string*; Default: ) | [IPv6 pool](/docs/cli-reference/ipv6/pool) 的名称，客户端连接时动态创建的 [DHCPv6 server](/docs/network-management/dhcp/dhcpv6-server) 将使用该地址池。 [`Read more >>`](/docs/virtual-private-networks/pppoe/ipv6-pd-over-ppp) |
| **dhcpv6-use-radius** (*no \| yes*; Default: **no**) | 指定为动态生成的 DHCPv6 PD 服务器所选的“use-radius”选项的值。 |
| **dns-server** (*IP*; Default: ) | 提供给 PPP 客户端的 DNS 服务器的 IP 地址 |
| **idle-timeout** (*time*; Default: ) | 指定在无活动的情况下，经过多长时间后终止链路。默认不设置超时 |
| **incoming-filter** (*string*; Default: ) | 用于入站数据包的防火墙链名称。指定的链将控制来自客户端的每个数据包。应手动添加 ppp 链，并将 action=jump jump-target=ppp 的规则添加到其他相关链，此功能才能生效。详情请参阅“示例”部分。 |
| **insert-queue-before** (*bottom \| first \| queue name* ; Default: ) | 将新队列插入为最后一个、第一个，或插入到指定队列之前 |
| **interface-list** (*interface list name*; Default: ) | 指定要将配置文件接口添加到的接口列表 |
| **local-address** (*IP address \| pool*; Default: ) | 隧道地址，或 [pool](/docs/cli-reference/ip/pool) 的名称，将从中为本地 ppp 接口分配地址 |
| **name** (*string*; Default: ) | PPP 配置文件名称 |
| **on-up** (*script*; Default: ) | 在用户登录事件时执行脚本。以下变量可供事件脚本访问：<ul><li>user</li><li>local-address</li><li>remote-address</li><li>caller-id</li><li>called-id</li><li>interface</li></ul> <em>interface</em> 变量将返回接口 ID 值，而不是接口名称。 |
| **on-down** (*script*; Default: ) | 在用户注销时执行脚本。详情请参阅 ***on-up*** |
| **only-one** (*yes \| no \| default*; Default: **default**) | 定义是否允许用户同时拥有多个 ppp 会话<ul><li>yes - 不允许用户同时拥有多个 ppp 会话</li><li>no - 允许用户同时拥有多个 ppp 会话</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li></ul> |
| **outgoing-filter** (*string*; Default: ) | 用于出站数据包的防火墙链名称。指定的链将控制发往客户端的每个数据包。应手动添加 PPP 链，并将 action=jump jump-target=ppp 的规则添加到其他相关链，此功能才能生效。详情请参阅“示例”部分。 |
| **parent-queue** (*none* \| *queue name*; Default: ) | 指定父队列 |
| **queue-type** (*default \| ethernet-default \| wireless-default \| synchronous-default \|* *hotspot-default \| pcq-upload-default \| pcq-download-default \| only-hardware-queue \| multi-queue-ethernet-default \| default-small \| custom queue type name* ; Default: ) | 指定队列类型。从 7.19 起，可以为客户端的“upload”和“download”分别指定 rx/tx 队列类型。使用 / 配置单独的队列类型，第一个是 rx 队列类型，然后是 tx 队列类型。 |
| **rate-limit** (*string*; Default: ) | 以 **rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority] [rx-rate-min[/tx-rate-min]]]]** 形式表示的速率限制，从路由器的角度而言（因此“rx”是客户端上传，“tx”是客户端下载）。所有速率均以比特每秒为单位，除非带有可选的 'k' 后缀（千比特每秒）或 'M' 后缀（兆比特每秒）。如果未指定 tx-rate，则 rx-rate 也用作 tx-rate。这同样适用于 tx-burst-rate、tx-burst-threshold 和 tx-burst-time。如果 rx-burst-threshold 和 tx-burst-threshold 均未指定（但指定了 burst-rate），则使用 rx-rate 和 tx-rate 作为突发阈值。如果 rx-burst-time 和 tx-burst-time 均未指定，则默认使用 1s。Priority 取值为 1..8，其中 1 表示最高优先级，8 表示最低优先级。如果未指定 rx-rate-min 和 tx-rate-min，则使用 rx-rate 和 tx-rate 的值。rx-rate-min 和 tx-rate-min 的值不能超过 rx-rate 和 tx-rate 的值。 |
| **remote-address** (*IP*; Default: ) | 隧道地址，或 [pool](/docs/cli-reference/ip/pool) 的名称，将从中为远程 ppp 接口分配地址。 |
| **remote-ipv6-prefix-pool** (*string \| none*; Default: **none**) | 从 IPv6 地址池向客户端分配前缀，并安装相应的 IPv6 路由。 |
| **session-timeout** (*time*; Default: ) | 连接可以保持的最长时间。默认不设置时间限制。 |
| **use-compression** (*yes \| no \| default*; Default: **default**) | 指定是否使用数据压缩。<ul><li>yes - 启用数据压缩</li><li>no - 禁用数据压缩</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li></ul>此设置不影响 OVPN 隧道。 |
| **use-encryption** (*yes \| no \| default \| require*; Default: **default**) | 指定是否使用数据加密。<ul><li>yes - 启用数据加密</li><li>no - 禁用数据加密</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li><li>require - 显式要求加密</li></ul>此设置对 OVPN 和 SSTP 隧道无效。 |
| **use-ipv6** (*yes \| no \| default \| require*; Default: **default**) | 指定是否允许 IPv6。默认情况下，如果安装了 IPv6 软件包，则启用。<ul><li>yes - 启用 IPv6 支持</li><li>no - 禁用 IPv6 支持</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li><li>require - 显式要求 IPv6 支持</li></ul> |
| **use-mpls** (*yes \| no \| default \| require*; Default: **default**) | 指定是否允许在 PPP 上使用 MPLS。<ul><li>yes - 启用 MPLS 支持</li><li>no - 禁用 MPLS 支持</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同</li><li>require - 显式要求 MPLS 支持</li></ul> |
| **use-upnp** (*yes \| no \| default*; Default: **default**) | 指定是否允许 UPnP：<ul><li>yes - 启用 UPnP。</li><li>no - 禁用 UPnP。</li><li>default - 从接口默认配置文件中派生此值；如果这是接口默认配置文件，则与 no 相同。</li></ul> |
| **wins-server** (*IP address*; Default: ) | 提供给 Windows 客户端的 WINS 服务器的 IP 地址 |

### 备注 {#notes}

两个默认配置无法删除：

```ros
[admin@rb13] /ppp/profile> print
Flags: * - default
 0 * name="default" use-compression=no use-encryption=no only-one=no
     change-tcp-mss=yes
 1 * name="default-encryption" use-compression=default use-encryption=yes
     only-one=default change-tcp-mss=default
[admin@rb13] /ppp/profile>
```

*incoming-filter* 和 *outgoing-filter* 参数会向链 *ppp* 添加动态跳转规则，其中 jump-target 参数将等于配置文件中的 *incoming-filter* 或 *outgoing-filter* 参数。因此，在更改这些参数之前，应手动添加链 *ppp*。

如果使用 RADIUS 认证，则忽略 only-one 参数。

PPP 隧道使用 LCP 协议进行 MTU 协商，该过程在连接建立时立即发生。不支持 Framed MTU 属性，因为它仅在通过 Radius 认证后才发送。

## 用户数据库 {#user-database}

**子菜单：** `/ppp/secret`

PPP 用户数据库存储 PPP 用户的访问记录，并为每个用户分配 PPP 用户配置文件。

## 属性 {#properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **caller-id** (*string*; Default: ) | 对于 [PPTP](/docs/virtual-private-networks/pptp) 和 [L2TP](/docs/virtual-private-networks/l2tp)，它表示客户端必须从其连接的 IP 地址。对于 [PPPoE](/docs/virtual-private-networks/pppoe)，它表示客户端必须从其连接的 MAC 地址（以大写字母书写）。对于 ISDN，它是主叫号码（可能由运营商提供，也可能不提供），客户端可通过该号码拨入 |
| **comment** (*string*; Default: ) | 用户的简短说明。 |
| **disabled** (*yes \| no*; Default: **no**) | 是否使用此 secret。 |
| **limit-bytes-in** (*integer*; Default: **0**) | 客户端在一个会话中可上传的最大字节数。 |
| **limit-bytes-out** (*integer*; Default: **0**) | 客户端在一个会话中可下载的最大字节数。 |
| **local-address** (*IP address*; Default: ) | 将在 ppp 接口上本地设置的 IP 地址。 |
| **name** (*string*; Default: ) | 用于认证的名称 |
| **password** (*string*; Default: ) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于认证的密码 |
| **profile** (*string*; Default: **default**) | 要使用的[用户配置文件](#user-profiles) |
| **remote-address** (*IP*; Default: ) | 将分配给远程 ppp 接口的 IP 地址。 |
| **remote-ipv6-prefix** (*IPv6 prefix*; Default: ) | 分配给 ppp 客户端的 IPv6 前缀。该前缀会添加到 [ND 前缀列表](/docs/system-information-and-utilities/neighbor-discovery)，从而在 ppp 接口上启用[无状态](/docs/getting-started/networking-fundamentals/ipv6-neighbor-discovery#stateless-address-autoconfiguration)地址自动配置。 |
| **routes** (*string*; Default: ) | 客户端连接时在服务器上显示的路由。路由格式为：dst-address gateway metric（例如，10.1.0.0/ 24 10.0.0.1 1）。其他语法不可接受，因为可能表示不正确。可以指定多条路由，并用逗号分隔。对于 [OpenVPN](/docs/virtual-private-networks/openvpn)，将忽略此参数。 |
| **service** (*any \| async \| isdn \| l2tp \| pppoe \| pptp \| ovpn \| sstp*; Default: **any**) | 指定特定用户能够使用的服务。 |

## 活动用户 {#active-users}

**子菜单：** `/ppp/active`

该子菜单用于监控活动（已连接）用户。

`/ppp/active/print` 命令将显示所有当前已连接的用户。

该 `/ppp/active/print stats` 命令将显示接收/发送的字节数和数据包数

## 属性 {#properties-2}

| 属性 | 说明 |
| :-- | :-- |
| **address** (*IP address*) | 客户端从服务器获取的 IP 地址 |
| **bytes** (*integer*) | 通过此连接传输的字节数。第一个数值表示从路由器角度看发送的流量，第二个数值表示接收的流量。 |
| **caller-id** (*string*) | 对于 [PPTP](/docs/virtual-private-networks/pptp) 和 [L2TP](/docs/virtual-private-networks/l2tp)，它表示客户端连接时所使用的 IP 地址。对于 [PPPoE](/docs/virtual-private-networks/pppoe)，它表示客户端连接时所使用的 MAC 地址。 |
| **encoding** (*string*) | 显示此连接中使用的加密和编码（非对称时以“/”分隔） |
| **limit-bytes-in** (*integer*) | 允许用户发送到路由器的最大字节数。 |
| **limit-bytes-out** (*integer*) | 允许用户发送到客户端的最大字节数。 |
| **name** (*string*) | 在认证阶段提供的用户名 |
| **packets** (*integer/integer*) | 通过此连接传输的数据包数量。第一个数值表示从路由器角度看发送的流量，第二个数值表示接收的流量 |
| **service** (*async \| isdn \| l2tp \| pppoe \| pptp \| ovpn \| sstp*) | 用户正在使用的服务类型。 |
| **session-id** (*string*) | 显示唯一的客户端标识符。 |
| **uptime** (*time*) | 用户在线时间 |

## 远程 AAA {#remote-aaa}

**子菜单：** `/ppp/aaa`

此子菜单中的设置可用于配置 RADIUS 计费和认证。请注意，仅当本地用户数据库中不存在所需的用户名时，才会查询 RADIUS 用户数据库。

## 属性 {#properties-3}

| 属性 | 描述 |
| :-- | :-- |
| **accounting**（*yes \| no*；默认值：**yes**） | 启用 RADIUS 计费 |
| **interim-update**（*time*；默认值：**0s**） | Interim-Update 时间间隔 |
| **use-radius**（*yes \| no*；默认值：**no**） | 启用通过 RADIUS 进行的用户认证。如果本地密钥数据库中不存在相应条目，则客户端将通过 RADIUS 进行认证。 |
| **enable-ipv6-accounting**（*yes \| no*；默认值：**no**） | 启用 IPv6 独立计费。默认情况下，PPP 服务向 RADIUS 服务器报告网络使用统计信息时，会合并统计 Layer2、IPv4 和 IPv6 数据。如果需要区分 IPv4 和 IPv6 流量，则可启用此选项。要使其生效，前提是必须通过 PPP 服务向客户端分配前缀，并且必须提供 rate-limit。动态创建的队列统计信息将用作 IPv6 数据的计数器，这些统计信息随后将作为单独的 IPv6 统计属性包含在计费数据包中。对于由动态创建的 DHCPv6 server 分配的前缀，此功能将无法生效，原因在于前缀来自所提供的前缀池或 PPP/Profile 配置。此时，前缀分配由 DHCP 服务处理，而不是 PPP，因此 PPP 服务无法管理计费。 |

## 示例 {#examples}

#### 添加新配置文件 {#add-new-profile}

要添加配置文件 ex，让路由器自身获得 10.0.0.1 地址，并把 ex 地址池中的地址分配给客户端，同时通过 mypppclients 链过滤来自客户端的流量：

```ros
[admin@rb13] /ppp/profile> add name=ex local-address=10.0.0.1 remote-address=ex incoming-filter=mypppclients
[admin@rb13] /ppp/profile> print
Flags: * - default
 0 * name="default" use-compression=no use-vj-compression=no use-encryption=no only-one=no
     change-tcp-mss=yes
 1   name="ex" local-address=10.0.0.1 remote-address=ex use-compression=default
     use-vj-compression=default use-encryption=default only-one=default change-tcp-mss=default
     incoming-filter=mypppclients
 2 * name="default-encryption" use-compression=default use-vj-compression=default use-encryption=yes
     only-one=default change-tcp-mss=default
[admin@rb13] /ppp/profile>
```

#### 添加新用户 {#add-new-user}

要添加用户“ex”（密码为“lkjrht”，配置文件为“ex”，且仅可用于 PPTP 服务），请输入以下命令：

```ros
[admin@rb13] /ppp/secret> add name=ex password=lkjrht service=pptp profile=ex
[admin@rb13] /ppp/secret> print
Flags: X - disabled
 #   NAME                SERVICE CALLER-ID         PASSWORD          PROFILE            REMOTE-ADDRESS
 0   ex                  pptp                      lkjrht            ex                 0.0.0.0
[admin@rb13] /ppp/secret>
```
