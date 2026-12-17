---
title: "Moving from ROSv6 to ROSv7"
description: 'This page documents the transition from RouterOS v6 to v7, highlighting key changes such as increased routing table limits, new `/routing/table` and `/routing/rule` menus, improved route processing speed, and differences in policy routing. It includes examples for configuring custom routing tables, multi-WAN setups, and troubleshooting mangle rule conflicts.'
tags:
  - 'ospf'
  - 'bgp'
  - 'rip'
  - 'routing'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:14:55.594Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

默认情况下，所有路由都会像以前一样添加到“main”路由表。从配置角度来看，最大的区别在于路由表上限提高、路由表监控方式不同，以及路由如何添加到特定路由表（请参阅下一个示例）。
V7 引入了新的菜单 `/routing/route`，该菜单会显示所有地址族路由以及所有已过滤路由，并列出所有可能的路由属性。`/ip/route` 和 `/ipv6/route` 菜单用于添加静态路由，为简单起见，仅显示基本路由属性。

有关路由的更深入信息，请参阅这篇文章（[IP 路由](/docs/getting-started/networking-fundamentals)）。

另一项新变化是，最常见的路由打印请求由路由进程处理，与 v6 相比，这显著提升了速度。

## 路由表与策略路由的使用 {#use-of-routing-tables-and-policy-routing}

与 v6 的主要区别在于：路由表必须先添加到 `/routing/table` 菜单中，然后才能在配置的任何位置引用它。如果希望路由表将路由下发到 FIB，则还应指定 **fib** 参数。
路由规则的配置与之前相同，只是菜单位置不同（不再是 `/ip route rule`，现在是 `/routing/rule`）。

考虑一个基本示例：仅在名为 myTable 的路由表中将 8.8.8.8 解析到网关 172.16.1.1：

```ros
/routing/table/add name=myTable fib
/routing/rule/add dst-address=8.8.8.8 action=lookup-only-in-table table=myTable
/ip/route/add dst-address=8.8.8.8 gateway=172.16.1.1@main routing-table=myTable
```

除了路由规则，也可以像 ROSv6 那样，使用 Mangle 为数据包标记 routing-mark。

当使用 mangle 设置 routing-marks 时，请注意不要标记“local”流量。如果规则同时标记了本地流量，那么路由器的 IP 地址将不可达，因为默认情况下 mangle 位于列表首位，并会覆盖本地查找：

```routeros
[admin@CCR2004_2XS_111] /routing/rule> print
Flags: X - disabled, I - inactive; * - default
 0  * action=mangle

 1  * action=lookup vrf

 2  * action=unreachable vrf

 3  * action=lookup table=local

 4  * action=lookup table=main
```

例如，一个基本的多 WAN 配置：

```ros
/routing/table/add name=myTable fib
/ip/address
add address=192.168.1.1/24 interface=LAN
add address=1.1.1.2/24 interface=WAN1
add address=2.2.2.2/24 interface=WAN2
/ip/route
add gateway=1.1.1.1@main routing-table=myTable
add gateway=2.2.2.1
/ip/firewall/mangle/add in-interface=LAN action=mark-routing new-routing-mark=myTable
```

来自 LAN 接口、目的地址为 192.168.1.1 的数据包会被 Mangle 规则标记，并由 “myTable” 路由表处理。在该表中，到达 192.168.1.1 的唯一路由是默认路由，这意味着数据包将被转发到 1.1.1.1 网关。

有两种方法可以解决该问题：

- 在 Mangle 规则中添加 **`!dst-address-type=local`**，以将 local 排除在标记之外。
- 在 `/routing/rule` 菜单中，将第一条规则（action=mangle）移到（action=lookup table=local）下方。

采用哪种方法取决于配置的复杂程度。

## 下一跳查找 {#nexthop-lookup}

以 v6 中的一个示例为例：

```ros
/ip/route/add dst-address=10.0.1.0/24 gateway=10.0.0.1
    scope=50 target-scope=30 comment=A
/ip/route/add dst-address=10.0.2.0/24 gateway=10.0.0.1
    scope=30 target-scope=20 comment=B
/ip/route/add dst-address=10.0.0.0/24 scope=20 gateway=WHATEVER
    comment=C
```

网关 10.0.0.1 通过 C 进行递归解析，使用最小的引用作用域（来自路由 B 的 scope 20），并且两条路由均处于活动状态。现在同时更改 A 和 B：

```ros
/ip/route/set A target-scope=10
```

突然，对路由 A 应用更新会导致路由 B 的网关变为非活动状态。这是因为在 v6 中，每个地址只有一个网关对象。

v7 中每个地址保留多个网关对象，每个作用域与网关检查的组合对应一个对象。

当更改某条路由的 `target-scope` 或网关检查时，ROS v7 ***不会影响其他路由***，而 v6 则会。在 v7 中，target-scope 和网关检查是内部附加到网关而非路由的属性。

## OSPF Configuration

OSPFv3 和 OSPFv2 现已合并到单个菜单 `/routing/ospf` 中。撰写本文时，尚无默认实例和区域。
要启动 OSPFv2 和 OSPF v3 实例，首先需要为二者分别创建实例，然后为每个实例添加区域。

```ros
/routing/ospf/instance
add name=v2inst version=2 router-id=1.2.3.4
add name=v3inst version=3 router-id=1.2.3.4
/routing/ospf/area
add name=backbone_v2 area-id=0.0.0.0 instance=v2inst
add name=backbone_v3 area-id=0.0.0.0 instance=v3inst
```

此时即可在网络接口上启动 OSPF。对于 IPv6，可以添加要运行 OSPF 的接口（与 ROSv6 相同），也可以添加 IPv6 网络。在第二种情况下，OSPF 将自动检测接口。以下是一些接口配置示例：

```ros
/routing/ospf/interface-template
add network=192.168.0.0/24 area=backbone_v2
add network=2001:db8::/64 area=backbone_v3
add network=ether1 area=backbone_v3
```

ROSv7 使用模板将接口与模板匹配，并应用匹配模板中的配置。OSPF 菜单 `interface` 和 `neighbor` 包含只读条目，仅用于状态监控。

RouteOS 允许通过路由过滤器直接控制路由的重分发，而无需 `redistribute` 参数。这样就可以更灵活地决定要从哪些协议重分发哪些路由。
例如，假设只想重分发 192.168.0.0/16 网段中的静态 IPv4 路由。

**Option 1:**

```ros
/routing/ospf/instance
set v2inst out-filter-chain=ospf_out redistribute=static
```

```ros
/routing/filter/rule/add chain=ospf_out rule="if (dst in 192.168.0.0/16) {accept}"
```

**Option 2:**

```ros
/routing/filter/rule/add chain=ospf_out rule="if (protocol static && dst in 192.168.0.0/16) {accept}"
```

:::warning
路由过滤链的默认动作是“reject”
:::

## BGP Configuration

与 ROSv6 相比，BGP 配置经过了全面重新设计。第一个也是最大的区别是，不再有 `instance` 和 **`peer`** 配置菜单。取而代之的是 **`connection`**、**`template`** 和 **`session`** 菜单。
采用这种结构是为了严格区分负责连接的参数和 BGP 协议特有的参数。

先从 Template 开始。它包含所有与 BGP 协议相关的配置选项。它可以作为动态对等体的模板，也可用于将类似配置应用到一组对等体。请注意，这与 Cisco 设备上的对等体组不同：在 Cisco 设备上，组不仅仅是共同配置。

默认情况下，有一个默认模板，你需要自行设置 AS。

```ros
/routing/bgp/template/set default as=65533
```

:::info
从 v7.1beta4 开始，模板参数会显示在“connection”配置中。这意味着模板不再是必需的，从而可以更轻松地完成基本 BGP 连接设置，与 ROSv6 中的情况类似。
:::

大多数参数与 ROSv6 类似，不同之处在于部分参数被归入 output 和 input 部分，使配置更易读，也更容易理解该选项是应用于 input 还是 output。如果你熟悉 CapsMan，那么语法是相同的，例如，要指定输出选择链，可设置 `output.filter-chain=myBgpChain`。

你甚至可以从另一个模板继承模板参数，例如：

```ros
/routing/bgp/template
add name=myAsTemplate as=65500 output.filter-chain=myAsFilter
set default template=myAsTemplate
```

新路由配置的另一个重要方面是全局 Router ID，它用于设置 router-id，并将对等体归组到同一个实例中。RouterOS 会添加一个默认 ID，该 ID 从任意接口的最高 IP 中选取 instance-id。默认 BGP 模板默认设置为使用 “default” ID。
如果出于任何原因需要调整或添加新实例，可以在 `/routing/id` 菜单中完成。

非常值得关注的参数是 **`input.``affinity`** `and` **`output.affinity`**；它们可控制活动会话的输入和输出由哪个进程处理：

- **alone**：每个会话的输入和输出都在其各自的进程中处理，当核心和对等体数量很多时，这很可能就是最佳选项。
- **afi, instance, vrf, remote-as**：尝试在具有相似参数的进程中运行新会话的输入/输出。
- **main**：在主进程中运行输入/输出（在单核设备上可能提升性能，甚至在核心数较少的多核设备上也可能提升性能）。
- **input**：在与输入相同的进程中运行输出（仅可为 output affinity 设置）。

现在已为模板设置好参数，可以添加 BGP 连接了。最小参数集为 `remote.address`、`template, connect`、`listen` 和 `local.role`

connect 和 listen 参数用于指定对等体是尝试连接并监听远端地址，还是仅连接或仅监听。在对等体使用多跳连接的部署中，可能还需要配置 `local.address`（与 ROSv6 中的 `update-source` 相同）。

:::warning
不必指定远端 AS 号。ROS v7 可以从 open 报文中确定远端 ASN。仅当需要接受来自特定 AS 的连接时，才应指定远端 AS。
:::

peer role 现在是必填参数。对于基础配置，直接使用 ibgp、ebgp 即可（可用角色的更多信息请参阅相应的 [RFC draft]( https://datatracker.ietf.org/doc/draft-ietf-idr-bgp-open-policy/?include_text=1)）。请注意，该草案中描述的 capabilities、communities 和 filtering 目前尚未实现。

用于监听整个本地网络连接的最基本 iBGP 配置：

```ros
/routing/bgp/connection
add remote.address=10.155.101.0/24 listen=yes template=default local.role=ibgp
```

现在，可以从 `/routing/bgp/session` 菜单监控所有已连接和已断开对等体的状态。

还可以从 `/routing/stats` 菜单监控所有路由进程的其他重要调试信息。

```text
[admin@v7_ccr_bgp] /routing/stats/process> print interval=1
Columns: TASKS, PRIVATE-MEM-BLOCKS, SHARED-MEM-BLOCKS, PSS, RSS, VMS, RETIRED, ID, PID, RPID, PROCESS-TIME, KERNEL-TIME, CUR-B>
# TASKS PRIVATE-M SHARED-ME PSS RSS VMS RET ID PID R PROCESS-TI KERN>
0 routing tables 12.2MiB 20.0MiB 18.7MiB 42.2MiB 83.4MiB 8 main 319 0 19s750ms 8s50>
rib >
connected networks >
1 fib 512.0KiB 0 7.4MiB 30.9MiB 83.4MiB fib 384 1 5s160ms 22s5>
2 ospf 1024.0KiB 1024.0KiB 5.9MiB 25.9MiB 83.4MiB 382 ospf 388 1 1m42s170ms 1m31>
connected networks >
3 fantasy 512.0KiB 0 2061.0KiB 5.9MiB 83.4MiB fantasy 389 1 1s410ms 870m>
4 configuration and reporting 40.0MiB 512.0KiB 45.0MiB 64.8MiB 83.4MiB static 390 1 12s550ms 1s17>
5 rip 768.0KiB 0 5.3MiB 24.7MiB 83.4MiB rip 387 1 1s380ms 1s20>
connected networks >
6 /routing/policy/configuration 512.0KiB 256.0KiB 2189.0KiB 6.0MiB 83.4MiB policy 385 1 1s540ms 1s20>
7 BGP service 768.0KiB 0 2445.0KiB 6.2MiB 83.4MiB bgp 386 1 6s170ms 9s38>
8 BGP Input 10.155.101.217 8.8MiB 6.0MiB 15.6MiB 38.5MiB 83.4MiB 20 21338 1 25s170ms 3s23>
BGP Output 10.155.101.217 >
9 Global memory 256.0KiB global 0 0 >
-- [Q quit|D dump|C-z pause|right]
```

路由过滤与 ROSv6 略有不同。在 BGP 模板中，现在可以指定 output.filter-chain、output.filter-select、input.filter，以及多个 input.accept-\* 选项。

现在，input.accept-\* 允许在传入消息甚至尚未被解析并存入内存之前直接对其进行过滤，从而显著降低内存占用。常规输入过滤链只能拒绝前缀，这意味着它仍会占用内存，并会在 `/routing/route` 表中显示为“not active, filtered”。

这是一个非常基础的 BGP 输入过滤器示例，用于接受来自 192.168.0.0/16 子网的前缀，且不修改任何属性。对于其他前缀，将接收到的 local pref 值减 1，并将 IGP 度量值设置为来自 OSPF ext 的值。此外，仅接受地址列表中的特定前缀，以减少内存占用。

```ros
/ip/firewall/address-list
add list=bgp_list address=192.168.1.0/24
add list=bgp_list address=192.168.0.0/24
add list=bgp_list address=172.16.0.0/24

/routing/bgp/template
set default input.filter=bgp_in .accept-nlri=bgp_list

```

```ros
/routing/filter/rule
add chain=bgp_in rule="if (dst in 192.168.0.0/16) {accept}"
add chain=bgp_in rule="set bgp-local-pref -1; set bgp-igp-metric ospf-ext-metric; accept"
```

:::danger
如果未指定路由过滤链，BGP 会尝试通告它在路由表中能找到的每条活动路由
:::

:::info
路由过滤链的默认操作是 `reject`。
:::

### 监控通告 {#monitoring-advertisements}

RouterOS v7 默认禁用对 BGP 输出的监控。这可以显著降低大型路由表环境中的资源占用。

要查看输出通告，需要执行以下步骤：

- 在 BGP 连接配置中启用“output.keep-sent-attributes”。
- 从 BGP 会话菜单中运行“dump-saved-advertisements”。
- 从 `/routing/stats/pcap` 菜单查看已保存的输出。

```ros
[admin@arm-bgp] /routing/bgp/connection>  set 0 output.keep-sent-attributes=yes
[admin@arm-bgp] /routing/bgp/session> print
Flags: E - established
 0 E remote.address=10.155.101.183 .as=444 .id=192.168.44.2 .refused-cap-opt=no .capabilities=mp,rr,gr,as4
     .afi=ip,ipv6 .messages=4 .bytes=219 .eor=""
     local.address=10.155.101.186 .as=456 .id=10.155.255.186 .capabilities=mp,rr,gr,as4 .afi=ip,ipv6
     .messages=1 .bytes=19 .eor=""
     output.procid=66 .filter-chain=bgp_out .network=bgp-nets .keep-sent-attributes=yes
     input.procid=66 ebgp
     hold-time=3m keepalive-time=1m uptime=4s30ms

[admin@arm-bgp] /routing/bgp/session> dump-saved-advertisements 0 save-to=test_out.pcap

```

### Networks

最后，您可能会注意到 **`network`** 菜单已缺失，并可能想知道如何通告自己的网络。现在，网络会被添加到防火墙 address-list，并在 BGP 配置中引用。
以下是 ROSv6 的网络配置：

```ros
/routing bgp network add network=192.168.0.0/24 synchronize=yes
/ip route add dst-address=192.168.0.0/24 type=blackhole
```

转换为 v7 后如下：

```ros
/ip/firewall/address-list
add list=bgp-networks address=192.168.0.0/24

/ip/route
add dst-address=192.168.0.0/24 blackhole

/routing/bgp/connection
set peer_name output.network=bgp-networks
```

也可以为每个 BGP 网络自动创建黑洞路由：

```ros
/routing/bgp/connection
set peer_name output.network-blackhole=yes
```

仅添加一个网络时，需要做的配置更多，但在需要处理大量网络时，这种方式更简单。v7 甚至允许为每个 BGP 连接指定各自的网络集合。

:::warning
在 v7 中无法关闭与 IGP 路由的同步（仅当路由表中存在对应的 IGP 路由时，才会通告该网络）。
:::

## 路由过滤器 {#routing-filters}

从 ROSv7.1beta4 开始，路由过滤器配置改为类似脚本的配置。规则现在可以使用“if .. then”语法，根据“if”语句中的条件设置参数或执行动作。

多个不带动作的规则会叠加成一条规则，并像防火墙一样按顺序执行；这是因为“set”参数的顺序很重要，每行写一个“set”可以更便于自上而下理解应用了哪些动作。

例如，匹配一条静态默认路由并应用 accept 动作，可以写为一条配置规则：

```ros
/routing/filter/rule
add chain=ospf_in rule="if (dst==0.0.0.0/0 && protocol static) { accept }"
```

例如，将 ROSv6 规则 `/routing/filter/add chain=ospf_in prefix=172.16.0.0/16 prefix-length=24 protocol=static action=accept` 转换为 ROSv7 后如下：

```ros
/routing/filter/rule
add chain=ospf_in rule="if (dst in 172.16.0.0/16 && dst-len==24 && protocol static) { accept }"
```

另一个示例是匹配 172.16.0.0/16 范围中前缀长度为 24 的前缀，并设置 BGP med 与 prepend 值。

```ros
/routing/filter/rule
add chain=BGP_OUT rule="if (dst-len==24 && dst in 172.16.0.0/16) { \n
    set bgp-med 20; set bgp-path-prepend 2; accept }"
```

也可以像这样匹配前缀长度范围。

```ros
/routing/filter/rule
add chain=BGP_OUT rule="if (dst-len>13 && dst-len<31 && dst in 172.16.0.0/16) { accept }"
```

过滤规则现在可用于从 community 列表中匹配或设置 communities、large communities 和 extended communities：

```ros
/routing/filter/rule
add chain=bgp_in rule="set bgp-large-communities 200001:200001:10 "
```

如果需要将大量团体集合应用于多条规则，则可以定义团体集合，并将其用于匹配或设置：

```ros
/routing/filter/large-community-set
add set=myLargeComSet communities=200001:200001:10

/routing/filter/rule
add chain=bgp_in rule="append bgp-large-communities myLargeComSet "
```

由于 route-target 编码在扩展团体属性中，要更改或匹配 RT，需要操作扩展团体属性，例如：

```ros
/routing/filter/rule
add chain=bgp_in rule="set bgp-ext-communities rt:327824:20 "
```

## RPKI

RouterOS 实现了 RTR 客户端。连接到服务器，该服务器将发送路由有效性信息。随后，该信息可用于在路由过滤器中使用“rpki-validate”针对组验证路由，还可进一步在过滤器中使用“match-rpki”匹配确切状态。

更多信息请参阅 [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) 文档。

## RIP Configuration

要启动 RIP，应先配置实例。在其中选择 RIP 将重分发哪些路由，以及是否重分发默认路由。

```ros
/routing/rip/instance
add name=instance1 originate-default=never redistribute=connected,static
```

然后配置 interface-template。在 ROS 版本 7 中，不再像版本 6 那样需要定义网络。

```ros
/routing/rip/interface-template
add interfaces=ether1 instance=instance1
```

现在一台路由器上的基本配置已完成。RIP 邻居路由器应按类似方式配置。

在 ROS v7 中，仅当存在要发送和/或接收的路由时，邻居才会出现。

ROSv6 中的前缀列表已弃用，现在所有过滤都必须由路由过滤器完成。
