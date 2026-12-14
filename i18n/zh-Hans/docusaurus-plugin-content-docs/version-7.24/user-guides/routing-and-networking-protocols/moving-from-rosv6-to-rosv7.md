---
title: "Moving from ROSv6 to ROSv7"
description: 'This page documents the transition from RouterOS v6 to v7, highlighting key changes such as increased routing table limits, new `/routing/table` and `/routing/rule` menus, improved route processing speed, and differences in policy routing. It includes examples for configuring custom routing tables, multi-WAN setups, and troubleshooting mangle rule conflicts.'
tags:
  - 'ospf'
  - 'bgp'
  - 'rip'
  - 'routing'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T23:46:09.377Z"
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

## OSPF 配置 {#ospf-configuration}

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

## BGP 配置 {#bgp-configuration}

与 ROSv6 相比，BGP 配置经过了全面重新设计。第一个也是最大的区别是，不再有 `instance` 和 **`peer`** 配置菜单。取而代之的是 **`connection`**、**`template`** 和 **`session`** 菜单。
采用这种结构是为了严格区分负责连接的参数和 BGP 协议特有的参数。

先从 Template 开始。它包含所有与 BGP 协议相关的配置选项。它可以作为动态对等体的模板，也可用于将类似配置应用到一组对等体。请注意，这与 Cisco 设备上的对等体组不同：在 Cisco 设备上，组不仅仅是共同配置。

By default, there is a default template that requires you to set your own AS.

```ros
/routing/bgp/template/set default as=65533
```

:::info
Starting from v7.1beta4, template parameters are exposed in the "connection" configuration. This means that the template is not mandatory anymore, allowing for an easier basic BGP connection setup, similar to what it was in ROSv6.
:::

Most of the parameters are similar to ROSv6 except that some are grouped in the output and input sections making the config more readable and easier to understand whether the option is applied on input or output. If you are familiar with CapsMan, then the syntax is the same, for example, to specify the output selection chain you set `output.filter-chain=myBgpChain`.

You can even inherit template parameters from another template, for example:

```ros
/routing/bgp/template
add name=myAsTemplate as=65500 output.filter-chain=myAsFilter
set default template=myAsTemplate
```

Another important aspect of the new routing configuration is the global Router ID, which sets router-id and groups peers in one instance. RouterOS adds a default ID which picks instance-id from any interface's highest IP. The default BGP template by default is set to use the "default" ID.
If for any reason you need to tweak or add new instances, it can be done in the `/routing/id` menu.

Very interesting parameters are **`input.``affinity`** `and` **`output.affinity`**; they allow control over which process input and output of the active session will be processed:

- **alone** - input and output of each session are processed in its own process, most likely the best option when there are a lot of cores and a lot of peers.
- **afi, instance, vrf, remote-as** - Try to run input/output of a new session in a process with similar parameters.
- **main** - Run input/output in the main process (could potentially increase performance on single-core even possibly on multicore devices with a small amount of cores).
- **input** - Run output in the same process as input (can be set only for output affinity).

Now that we have parameters set for the template we can add BGP connections. A minimal set of parameters is `remote.address`, `template, connect`, `listen` and `local.role`

Connect and listen parameters specify whether peers will try to connect and listen to a remote address or just connect or just listen. It is possible that in setups where a peer uses the multi-hop connection, `local.address` must be configured too (as it was with `update-source` in ROSv6).

:::warning
It is not mandatory to specify a remote AS number. ROS v7 can determine the remote ASN from an open message. You should specify the remote AS only when you want to accept a connection from that specific AS.
:::

Peer role is now a mandatory parameter. For basic setups, you can just use ibgp, ebgp (more information on available roles can be found in the corresponding [RFC draft]( https://datatracker.ietf.org/doc/draft-ietf-idr-bgp-open-policy/?include_text=1)). Keep in mind that at the moment capabilities, communities, and filtering described in the draft are not implemented.

Very basic iBGP setup to listen on the whole local network for connections:

```ros
/routing/bgp/connection
add remote.address=10.155.101.0/24 listen=yes template=default local.role=ibgp
```

Now you can monitor the status of all connected and disconnected peers from `/routing/bgp/session` menu.

Other great debugging information on all routing processes can be monitored from the `/routing/stats` menu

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

Route filtering differs a bit from ROSv6. In the BGP template, you can now specify output.filter-chain, output.filter-select, input.filter as well as several input.accept-\* options.

Now input.accept-\* allows filtering incoming messages directly before they are even parsed and stored in memory, that way significantly reducing memory usage. The regular input filter chain can only reject prefixes, which means that it will still eat memory and will be visible in the `/routing/route` table as "not active, filtered".

A very basic example of a BGP input filter to accept prefixes from 192.168.0.0/16 subnet without modifying any attributes. For other prefixes subtract 1 from the received local pref value and set IGP metric to value from OSPF ext. Additionally, we will accept only specific prefixes from the address list to reduce memory usage.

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
If the routing filter chain is not specified, BGP will try to advertise every active route it can find in the routing table
:::

:::info
The default action of the routing filter chain is `reject`.
:::

### Monitoring Advertisements

RouterOS v7 by default disables monitoring of the BGP output. This allows significantly reducing resource usage on setups with large routing tables.

To be able to see output advertisements several steps should be taken:

- Enable "output.keep-sent-attributes" in the BGP connection configuration.
- Run "dump-saved-advertisements" from the BGP session menu.
- View saved output from the `/routing/stats/pcap` menu.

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

Lastly, you might notice that the **`network`** menu is missing and are probably wondering how to advertise your own networks. Now networks are added to the firewall address-list and referenced in the BGP configuration.
The following is the ROSv6 network configuration:

```ros
/routing bgp network add network=192.168.0.0/24 synchronize=yes
/ip route add dst-address=192.168.0.0/24 type=blackhole
```

would translate to v7 as:

```ros
/ip/firewall/address-list
add list=bgp-networks address=192.168.0.0/24

/ip/route
add dst-address=192.168.0.0/24 blackhole

/routing/bgp/connection
set peer_name output.network=bgp-networks
```

It is also possible to automatically create a blackhole route for each BGP network:

```ros
/routing/bgp/connection
set peer_name output.network-blackhole=yes
```

There is more configuration to be done when adding just one network, but it offers simplicity when you have to deal with a large number of networks. v7 even allows specifying for each BGP connection its own set of networks.

:::warning
In v7 it is not possible to turn off synchronization with IGP routes (the network will be advertised only if the corresponding IGP route is present in the routing table).
:::

## Routing Filters

Starting from ROSv7.1beta4, the routing filter configuration is changed to a script-like configuration. The rule now can have "if .. then" syntax to set parameters or apply actions based on conditions from the "if" statement.

Multiple rules without action are stacked in a single rule and executed in order like a firewall, the reason is that the "set" parameter order is important and writing one "set" per line allows for an easier understanding from top to bottom on what actions were applied.

For example, matching a static default route and applying action accept can be written in one config rule:

```ros
/routing/filter/rule
add chain=ospf_in rule="if (dst==0.0.0.0/0 && protocol static) { accept }"
```

For example, the ROSv6 rule `/routing/filter/add chain=ospf_in prefix=172.16.0.0/16 prefix-length=24 protocol=static action=accept` converted to ROSv7 would be:

```ros
/routing/filter/rule
add chain=ospf_in rule="if (dst in 172.16.0.0/16 && dst-len==24 && protocol static) { accept }"
```

Another example is to match prefixes from the 172.16.0.0/16 range with prefix length equal to 24 and set BGP med and prepend values

```ros
/routing/filter/rule
add chain=BGP_OUT rule="if (dst-len==24 && dst in 172.16.0.0/16) { \n
    set bgp-med 20; set bgp-path-prepend 2; accept }"
```

It is also possible to match a prefix length range like this

```ros
/routing/filter/rule
add chain=BGP_OUT rule="if (dst-len>13 && dst-len<31 && dst in 172.16.0.0/16) { accept }"
```

Filter rules now can be used to match or set communities,  large communities, and extended communities from the community list:

```ros
/routing/filter/rule
add chain=bgp_in rule="set bgp-large-communities 200001:200001:10 "
```

If there are a lot of community sets that need to be applied in multiple rules, then it is possible to define community sets and use them to match or set:

```ros
/routing/filter/large-community-set
add set=myLargeComSet communities=200001:200001:10

/routing/filter/rule
add chain=bgp_in rule="append bgp-large-communities myLargeComSet "
```

Since route-target is encoded in the extended community attribute to change or match RT you need to operate on the extended community attribute, for example:

```ros
/routing/filter/rule
add chain=bgp_in rule="set bgp-ext-communities rt:327824:20 "
```

## RPKI

RouterOS implements an RTR client. You connect to the server which will send route validity information. This information then can be used to validate routes in route filters against a group with "rpki-validate" and further in filters "match-rpki" can be used to match the exact state.

For more info refer to the [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) documentation.

## RIP Configuration

To start RIP, the instance should be configured. There you should select which routes will be redistributed by RIP and if it will redistribute the default route.

```ros
/routing/rip/instance
add name=instance1 originate-default=never redistribute=connected,static
```

Then the interface-template should be configured. There is no need to define networks in ROS version 7 as it was in version 6.

```ros
/routing/rip/interface-template
add interfaces=ether1 instance=instance1
```

Now the basic configuration is completed on one router. The RIP neighbor router should be configured in a similar way.

In ROS v7 the neighbors will appear only when there are routes to be sent and/or to be received.

Prefix lists from ROSv6 are deprecated, now all the filtering must be done by the routing filters.
