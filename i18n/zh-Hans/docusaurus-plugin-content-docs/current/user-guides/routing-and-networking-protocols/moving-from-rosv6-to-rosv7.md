---
sidebar_key: "user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7"
sidebar_position: 2
title: "从 ROSv6 迁移到 ROSv7"
description: "RouterOS v7 路由与 v6 相比的不同之处：路由表和规则、使用 mangle 的策略路由、nexthop 查找、OSPF、BGP（实例、连接、模板、网络、通告）、路由过滤器、RPKI 和 RIP，并附 v7 示例。"
tags:
  - 'ospf'
  - 'bgp'
  - 'rip'
  - 'routing'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "从 ROSv6 迁移到 ROSv7"
---

本页介绍 RouterOS v7 路由与 v6 相比有哪些不同之处，以及 v7 的配置形式。如需升级路由器并查看升级会自动转换哪些内容，请参阅
[Upgrading to RouterOS v7](/docs/getting-started/upgrading-to-v7)。

与 v6 一样，路由会进入 `main` 路由表。[`/routing/route`](/docs/cli-reference/routing/route)
菜单显示所有地址族的路由，包括被过滤器拒绝的路由，并显示其全部属性。
[`/ip/route`](/docs/cli-reference/ip/route) 和 `/ipv6/route` 菜单用于添加静态路由，仅显示基本属性。
[IP Routing](/docs/getting-started/networking-fundamentals) 页面介绍路由的一般知识。

## 路由表与策略路由 {#routing-tables-and-policy-routing}

在路由、规则或 mangle 规则引用某张路由表之前，该路由表必须已在 [`/routing/table`](/docs/cli-reference/routing/table) 中存在。路由引用了不存在的路由表会失败，并提示
`input does not match any value of routing-table`。当需要该表中的路由用于转发时，在表上设置 `fib`。

路由规则位于 [`/routing/rule`](/docs/user-guides/routing-and-networking-protocols/docs/cli-reference/routing/rule)（在 v6 中为 `/ip route rule`）。下面的示例将发往 8.8.8.8 的流量经由 ether4 发送到网关 10.0.12.2，而不是使用默认路由。`@main` 后缀用于在 `main` 表中解析网关：

```ros
/routing/table/add name=myTable fib
/routing/rule/add dst-address=8.8.8.8 action=lookup-only-in-table \
    table=myTable
/ip/route/add dst-address=8.8.8.8 gateway=10.0.12.2@main \
    routing-table=myTable
```

在新表中检查路由：

```ros
[admin@MikroTik] > /routing/route/print where routing-table=myTable
Flags: A - ACTIVE; s - STATIC
Columns: DST-ADDRESS, GATEWAY, AFI, ROUTING-TABLE, DISTANCE, SCOPE,
         TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS  GATEWAY    AFI  ROUTING-TABLE  D  SCOPE  TA  IMMEDIATE-GW
As 8.8.8.8/32   10.0.12.2  ip   myTable        1     30  10  10.0.12.2%ether4
```

### 使用 Mangle 标记路由 {#mark-routing-with-mangle}

Mangle 可以使用路由标记来标记数据包，与 v6 相同。不要标记发往路由器自身地址的流量：否则路由器不会应答该流量。例如，在具有两条互联网连接的路由器中：

```ros
/routing/table/add name=toWAN1 fib
/ip/address
add address=192.168.1.1/24 interface=LAN
add address=198.51.100.2/24 interface=WAN1
add address=203.0.113.2/24 interface=WAN2
/ip/route
add gateway=198.51.100.1@main routing-table=toWAN1
add gateway=203.0.113.1
/ip/firewall/mangle
add chain=prerouting in-interface=LAN action=mark-routing \
    new-routing-mark=toWAN1
```

从 LAN 发往路由器地址 192.168.1.1 的数据包会获得标记，并在 `toWAN1` 中查找。该表中唯一的路由是默认路由，因此路由器不会响应。请从 Mangle 规则中排除路由器自身的地址：

```ros
/ip/firewall/mangle
set [find new-routing-mark=toWAN1] dst-address-type=!local
```

如需验证，请从 LAN 中的设备 ping 路由器的 LAN 地址 192.168.1.1。

## 下一跳查找 {#nexthop-lookup}

在 v6 中，路由器会为每个网关地址保留一个网关对象。以下 v6 示例展示了这一效果：

```ros
/ip route add dst-address=10.0.1.0/24 gateway=10.0.0.1 scope=50 \
    target-scope=30 comment=A
/ip route add dst-address=10.0.2.0/24 gateway=10.0.0.1 scope=30 \
    target-scope=20 comment=B
/ip route add dst-address=10.0.0.0/24 gateway=WHATEVER scope=20 \
    comment=C
```

网关 10.0.0.1 通过路由 C 进行递归解析，其引用作用域最小（来自路由 B 的 scope 20），并且两条路由均处于活动状态。将路由 A 改为 `target-scope=10` 后，路由 B 的网关变为非活动状态。

在 v7 中，路由器会为每个地址保留多个网关对象，每个作用域与网关检查的组合对应一个对象。更改某条路由的 `target-scope` 或网关检查不会影响其他路由。同样的示例在 v7 中，以 10.0.12.2 作为直连网关：

```ros
/ip/route
add dst-address=10.0.0.0/24 gateway=10.0.12.2 scope=20 comment=C
add dst-address=10.0.1.0/24 gateway=10.0.0.1 scope=50 target-scope=30 \
    comment=A
add dst-address=10.0.2.0/24 gateway=10.0.0.1 scope=30 target-scope=20 \
    comment=B
set [find comment=A] target-scope=10
```

路由 A 变为非活动状态，因为作用域为 20 的路由 C 对于 target scope 10 来说不可达。路由 B 保持活动状态：

```ros
[admin@MikroTik] > /ip/route/print where comment~"^[ABC]\$"
Flags: I - INACTIVE, A - ACTIVE; s - STATIC
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#    DST-ADDRESS  GATEWAY    ROUTING-TABLE  DISTANCE
;;; C
3 As 10.0.0.0/24  10.0.12.2  main                  1
;;; A
4 Is 10.0.1.0/24  10.0.0.1   main                  1
;;; B
5 As 10.0.2.0/24  10.0.0.1   main                  1
```

## OSPF

OSPFv2 和 OSPFv3 在同一个菜单 [`/routing/ospf`](/docs/cli-reference/routing/ospf/instance) 中配置。新路由器没有 OSPF 实例或区域。为每个版本创建实例，并在每个实例中创建区域，然后创建将接口加入区域的接口模板。模板按名称（`interfaces=`）或按网络（`networks=`）选择接口：

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=10.255.255.1
add name=v3inst version=3 router-id=10.255.255.1
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
add name=backbone_v3 area-id=0.0.0.0 instance=v3inst
/routing/ospf/interface-template
add networks=192.168.0.0/24 area=backbone_v2
add networks=2001:db8::/64 area=backbone_v3
add interfaces=ether1 area=backbone_v3
```

RouterOS 根据模板在 `/routing/ospf/interface` 中创建动态条目。邻居显示在 `/routing/ospf/neighbor` 中。虚拟链路在 `/routing/ospf/interface` 中添加。

`redistribute` 选择 OSPF 作为外部路由通告的路由，`out-filter-chain` 中的路由过滤器可以拒绝这些路由或更改其属性。例如，仅通告来自 192.168.0.0/16 的静态路由：

```ros
/routing/ospf/instance
set v2inst redistribute=static out-filter-chain=ospf_out
/routing/filter/rule
add chain=ospf_out rule="if (dst in 192.168.0.0/16) {accept}"
```

链会拒绝没有任何规则接受的所有路由。当设置了 `out-filter-chain` 而未设置 `redistribute` 时，过滤器会获取路由器的所有活动路由，包括直连路由。在这种情况下，请在过滤器中匹配协议：

```ros
/routing/ospf/instance
set v2inst !redistribute
/routing/filter/rule
add chain=ospf_out \
    rule="if (protocol static && dst in 192.168.0.0/16) {accept}"
```

[OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) 章节包含完整配置、默认路由、区域类型和故障排除。

## BGP

在 v7 中，BGP 通过四个菜单进行配置，取代了 v6 的 `instance` 和 `peer` 菜单：

- [`/routing/bgp/instance`](/docs/cli-reference/routing/bgp/instance) 保存 AS 号和路由器 ID。如果不设置 `router-id`，该实例将使用 [`/routing/id`](/docs/cli-reference/routing/id) 中 `main` 条目的 ID，即路由器的某个地址。
- [`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection) 保存对端地址、角色以及单个连接的设置。
- [`/routing/bgp/template`](/docs/cli-reference/routing/bgp/template) 保存多个连接共享的设置。新路由器带有模板 `default`，其中不含 AS 号。
- [`/routing/bgp/session`](/docs/cli-reference/routing/bgp/session) 显示正在运行的会话。

连接至少需要实例、远端地址和本地角色。如果连接缺少 `instance` 或 `local.role`，则会失败并报错 `missing value(s) of argument(s) instance local.role`。远端 AS 为可选项：不设置时，RouterOS 会从邻居的 OPEN 消息中获知 AS。仅在需要仅接受来自该 AS 的连接时才设置 `remote.as`。

```ros
/routing/bgp/instance
add name=bgp1 as=65002 router-id=10.0.12.1
/routing/bgp/connection
add name=to-isp instance=bgp1 remote.address=10.0.12.2 \
    local.role=ebgp
```

`role` 是必需的：`ebgp` 或 `ibgp`，或者更具体的角色，例如 `ebgp-customer` 和 `ebgp-provider`（[RFC 9234](https://datatracker.ietf.org/doc/html/rfc9234)）。`connect` 和 `listen` 决定路由器是主动发起连接、接受连接，还是两者兼有。将网络作为远端地址并使用 `listen=yes` 时，该连接会接受来自该网络中所有地址的会话，例如来自子网 10.0.13.0/24 中所有 iBGP 邻居的会话：

```ros
/routing/bgp/connection
add name=ibgp-peers instance=bgp1 remote.address=10.0.13.0/24 \
    listen=yes local.role=ibgp
```

每个会话都会以其连接的名称加上编号命名，例如 `ibgp-peers-1`。多跳会话可能需要 `local.address`，正如 v6 中使用 `update-source` 那样。

连接和模板设置分为 `input.` 和 `output.` 参数，例如 `output.filter-chain=myBgpChain`。模板可以通过 `templates` 继承另一个模板的设置：

```ros
/routing/bgp/template
add name=myAsTemplate as=65500 output.filter-chain=myAsFilter
set default templates=myAsTemplate
```

`input.affinity` 和 `output.affinity` 决定由哪个路由进程处理会话的输入和输出，例如 `alone`（每个会话一个进程，适用于具有多核心和大量对等体的路由器）或 `main`。[connection](/docs/cli-reference/routing/bgp/connection) 参考列出了可选值。

在启用了默认防火墙的路由器上，当邻居发起连接时，接受来自该邻居的 TCP 端口 179。请参阅[允许路由协议](/docs/firewall-and-quality-of-service/firewall/filter#allow-routing-protocols)。

### BGP 路由过滤器 {#routing-filters-for-bgp}

在连接或模板上设置过滤器：`output.filter-chain` 和 `output.filter-select` 用于发布的路由，`input.filter` 用于接收的路由。`input.accept-*` 参数（`input.accept-nlri`、`input.accept-communities` 等）会在前缀被存储之前丢弃不需要的前缀。被 `input.filter` 拒绝的路由仍保留在内存中，并在 `/routing/route` 中显示为 filtered。修改 `input.accept-nlri` 之前已存储的路由会一直保留，直到会话重启。

以下过滤器原样接受来自 192.168.0.0/16 的前缀。对于其他前缀，它会把本地优先级降低 1，并根据 OSPF 外部度量值设置 IGP 度量值。该连接还仅接受地址列表 `bgp_list` 中的前缀：

```ros
/ip/firewall/address-list
add list=bgp_list address=192.168.1.0/24
add list=bgp_list address=192.168.0.0/24
add list=bgp_list address=172.16.0.0/24
/routing/filter/rule
add chain=bgp_in rule="if (dst in 192.168.0.0/16) {accept}"
add chain=bgp_in \
    rule="set bgp-local-pref -1; set bgp-igp-metric ospf-ext-metric; accept"
/routing/bgp/connection
set to-isp input.filter=bgp_in input.accept-nlri=bgp_list
```

链会拒绝所有未被任何规则接受的路由。

未配置 `output.network` 和 `output.redistribute` 时，连接不会通告任何路由。

:::warning
未设置 `output.filter-chain` 时，`output.redistribute` 会通告所选类型的所有路由。当 `output.redistribute=connected` 时，会包括管理网络等网络。设置输出过滤器，使其仅接受要通告的路由。
:::

### Networks

v7 中没有 `network` 菜单。将要通告的网络放入地址列表，并在 `output.network` 中填写该列表的名称。在 v6 中：

```ros
/routing bgp network add network=192.168.0.0/24 synchronize=yes
/ip route add dst-address=192.168.0.0/24 type=blackhole
```

在 v7 中：

```ros
/ip/firewall/address-list
add list=bgp-networks address=192.168.0.0/24
/ip/route
add dst-address=192.168.0.0/24 blackhole
/routing/bgp/connection
set to-isp output.network=bgp-networks
```

仅当路由器具有指向某个网络的活动路由时，才会发布该网络。使用 `output.network-blackhole=yes` 时，RouterOS 会为列表中的每个网络添加一条黑洞路由，因此不需要 `/ip/route` 行：

```ros
/routing/bgp/connection
set to-isp output.network-blackhole=yes
```

每个连接都可以发布自己的网络列表。

### 监控 BGP {#monitor-bgp}

`/routing/bgp/session/print` 显示每个会话的状态。连接发布的路由会列在 [`/routing/bgp/advertisements`](/docs/cli-reference/routing/bgp/advertisements) 中，会话名称位于 `PEER` 列：

```ros
[admin@MikroTik] > /routing/bgp/advertisements/print
Columns: DST, PEER, AFI, NEXTHOP
DST             PEER      AFI  NEXTHOP
192.168.0.0/24  to-isp-1  ip   10.0.12.1
```

要保留所发布路由的属性，请在连接上设置 `output.keep-sent-attributes=yes` 并重启该连接。对于在该设置之前启动的会话，`dump-saved-advertisements` 会失败并提示 `output.keep-sent-attributes not enabled`：

```ros
/routing/bgp/connection
set to-isp output.keep-sent-attributes=yes
disable to-isp
enable to-isp
```

会话重新建立后，`dump-saved-advertisements` 会将通告写入 `/file` 中的 pcap 文件：

```ros
/routing/bgp/session
dump-saved-advertisements [find] save-to=bgp-out.pcap
```

[`/routing/stats/process`](/docs/cli-reference/routing/stats/process) 显示路由进程及其内存使用情况，包括 BGP 会话：

```ros
[admin@MikroTik] > /routing/stats/process/print
Columns: TASKS, PRIVATE-MEM-BLOCKS, SHARED-MEM-BLOCKS, PSS, RSS
 # TASKS                         PRIVATE-M  SHARED-ME  PSS       RSS
 0 routing tables                1280.0KiB  2048.0KiB  783.0KiB  3908.0KiB
   rib
 1 fib                           256.0KiB   0          685.0KiB  3732.0KiB
 2 routing policy configuration  768.0KiB   512.0KiB   698.0KiB  3560.0KiB
 3 configuration and reporting   512.0KiB   1024.0KiB  737.0KiB  3832.0KiB
 4 BFD service                   256.0KiB   0          633.0KiB  3480.0KiB
 5 ospf                          1280.0KiB  768.0KiB   789.0KiB  3772.0KiB
 6 pimsm                         256.0KiB   0          645.0KiB  3492.0KiB
 7 ldp                           256.0KiB   256.0KiB   678.0KiB  3656.0KiB
 8 rip                           768.0KiB   512.0KiB   705.0KiB  3680.0KiB
 9 BGP service                   256.0KiB   256.0KiB   676.0KiB  3596.0KiB
10 fantasy                       256.0KiB   0          632.0KiB  3472.0KiB
11 isis                          512.0KiB   768.0KiB   701.0KiB  3616.0KiB
12 evpn                          256.0KiB   0          632.0KiB  3472.0KiB
13 bgp-IP-10.0.12.2              512.0KiB   512.0KiB   850.0KiB  3908.0KiB
   bgp-output-10.0.12.2
```

`bgp-IP-10.0.12.2` 和 `bgp-output-10.0.12.2` 行属于与 10.0.12.2 的会话。

## 路由过滤器 {#routing-filters}

[`/routing/filter/rule`](/docs/cli-reference/routing/filter/rule) 中的路由过滤规则使用类脚本语法。规则可以采用“if .. then”形式，在条件匹配时设置属性或应用动作。不拒绝也不接受路由的规则会将该路由传递给链中的下一条规则，因此多条规则的更改会按顺序叠加，类似防火墙规则。每条规则写入一个 `set`，可使更改顺序清晰可见。

要接受静态默认路由：

```ros
/routing/filter/rule
add chain=ospf_in rule="if (dst==0.0.0.0/0 && protocol static) { accept }"
```

v6 规则 `/routing filter add chain=ospf_in prefix=172.16.0.0/16 prefix-length=24 protocol=static
action=accept` 在 v7 中为以下规则：

```ros
/routing/filter/rule
add chain=ospf_in \
    rule="if (dst in 172.16.0.0/16 && dst-len==24 && protocol static) { accept }"
```

要为来自 172.16.0.0/16 的 /24 前缀设置 MED 并前置 AS 路径：

```ros
/routing/filter/rule
add chain=BGP_OUT \
    rule="if (dst-len==24 && dst in 172.16.0.0/16) { set bgp-med 20; set bgp-path-prepend 2; accept }"
```

匹配前缀长度范围：

```ros
/routing/filter/rule
add chain=BGP_OUT \
    rule="if (dst-len>13 && dst-len<31 && dst in 172.16.0.0/16) { accept }"
```

过滤规则匹配并设置 communities、large communities 和 extended communities：

```ros
/routing/filter/rule
add chain=bgp_in rule="set bgp-large-communities 200001:200001:10"
```

当多条规则使用相同的 communities 时，只需在列表中定义一次
（[`community-list`](/docs/cli-reference/routing/filter/community-list)、
[`community-large-list`](/docs/cli-reference/routing/filter/community-large-list) 或
[`community-ext-list`](/docs/cli-reference/routing/filter/community-ext-list)），然后使用列表名称：

```ros
/routing/filter/community-large-list
add list=myLargeComSet communities=200001:200001:10
/routing/filter/rule
add chain=bgp_in rule="append bgp-large-communities myLargeComSet"
```

route target 是 extended community，因此通过 extended communities 匹配或更改它：

```ros
/routing/filter/rule
add chain=bgp_in rule="set bgp-ext-communities rt:327824:20"
```

[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)页面介绍了规则语法。

## RPKI

RouterOS 是 RTR 客户端：它连接到 RPKI 验证器并接收路由起源数据。路由过滤器使用 `rpki-verify` 对照 RPKI 组检查路由，并使用 `rpki` 匹配结果，例如 `if (rpki invalid) { reject }`。[RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) 页面包含配置说明。

## RIP

创建 RIP 实例，指定其重分发的路由以及是否通告默认路由，然后为 RIP 运行的接口创建接口模板。v7 不需要 `network` 条目：

```ros
/routing/rip/instance
add name=instance1 originate-default=never redistribute=connected,static
/routing/rip/interface-template
add interfaces=ether1 instance=instance1
```

以相同方式配置邻居路由器。在使用默认防火墙的路由器上，在 RIP 接口上接受 UDP 端口 520，详情请参阅[允许路由协议](/docs/firewall-and-quality-of-service/firewall/filter#allow-routing-protocols)。

v7 没有 prefix lists。使用 routing filters 过滤 RIP 路由。
