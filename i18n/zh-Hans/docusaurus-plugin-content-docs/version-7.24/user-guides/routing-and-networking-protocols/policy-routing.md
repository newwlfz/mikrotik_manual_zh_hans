---
title: "Policy Routing"
description: 'Policy routing in RouterOS allows steering traffic based on criteria to specific gateways, using custom routing tables and rules. It supports dynamic routing decisions with firewall mangle marking or basic routing rule configurations for traffic control.'
tags:
  - 'routing'
  - 'policy-routing'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/policy-routing
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T00:15:52.874Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

策略路由将匹配条件的流量引导至指定网关。使用它可强制选定的客户或协议（例如 HTTP 流量）始终使用特定网关。它还可以让本地和海外流量通过不同的网关进行路由。

RouterOS 为策略路由提供以下组件：

- 路由表。
- 路由规则。
- 防火墙 mangle 标记。

## 路由表 {#routing-tables}

路由器可以有多个路由表，每个路由表都有各自的路由，可指向同一目标但使用不同的网关。

在 `/routing/table` 菜单中查看并配置路由表。

默认情况下，RouterOS 只有 **main** 路由表：

```text
[admin@rack1_b33_CCR1036] /routing/table> print
Flags: D - dynamic; X - disabled, I - invalid; U - used
0 D name="main" fib

```

在其他配置中使用自定义路由表之前，请先在此菜单中定义它。

考虑一个基本示例：有两个网关 172.16.1.1 和 172.16.2.1，并在名为 **myTable** 的路由表中有一条通往 8.8.8.8 的路由，该路由使用网关 172.16.2.1：

```ros
/routing/table/add name=myTable fib
/ip/route/add dst-address=8.8.8.8 gateway=172.16.1.1
/ip/route/add dst-address=8.8.8.8 gateway=172.16.2.1@main routing-table=myTable
```

:::tip
要让用户创建的表能够解析目标地址，main 路由表也必须能够解析该目标地址。
:::

在此示例中，**main** 路由表也应包含一条通往 8.8.8.8 的路由，或至少包含一条默认路由。由于 DHCP 会动态添加默认路由作为保障，请将 8.8.8.8 显式添加到 main 表。

```text
[admin@rack1_b33_CCR1036] /ip/route> print detail Flags: D - dynamic; X - disabled, I - inactive, A - active;
c - connect, s - static, r - rip, b - bgp, o - ospf, d - dhcp, v - vpn, m - modem, y - cop
y;
H - hw-offloaded; + - ecmp
   DAd   dst-address=0.0.0.0/0 routing-table=main pref-src="" gateway=172.16.1.1
         immediate-gw=172.16.1.1%ether8 distance=1 scope=30 target-scope=10
         vrf-interface=ether8 suppress-hw-offload=no

 0  As   dst-address=8.8.8.8/32 routing-table=main pref-src="" gateway=172.16.1.1
         immediate-gw=172.16.1.1%ether8 distance=1 scope=30 target-scope=10 suppress-hw-offload=no

    DAc   dst-address=172.16.1.0/24 routing-table=main gateway=ether8 immediate-gw=ether8
         distance=0 scope=10 suppress-hw-offload=no local-address=172.16.1.2%ether8

    DAc   dst-address=172.16.2.0/24 routing-table=main gateway=ether7 immediate-gw=ether7
         distance=0 scope=10 suppress-hw-offload=no local-address=172.16.2.2%ether7

 1  As   dst-address=8.8.8.8/32 routing-table=myTable pref-src="" gateway=172.16.2.1
         immediate-gw=172.16.2.1%ether7 distance=1 scope=30 target-scope=10 suppress-hw-offload=no

```

上述配置还不够。你需要一种强制流量使用新表的方法。RouterOS 提供两种选项：

- firewall mangle - gives more control over the criteria used to steer traffic, such as per connection or per packet balancing. For examples, see [Firewall Marking](/docs/firewall-and-quality-of-service/firewall/mangle).
- routing rules - a basic set of parameters for quickly steering traffic. This example uses routing rules.

Do not use both methods at the same time unless necessary. If mangle and routing rules are used together, mangle by default has higher priority. If mangle-marked traffic can be resolved in the table, routing rules never see that traffic. The order of execution can be [changed](/docs/user-guides/routing-and-networking-protocols/routing-decision#routing-table-lookup).

:::warning
Routing table count is limited to 4096 unique tables.
:::

## Routing Rules

Routing rules steer traffic based on basic parameters such as source address, destination address, in-interface, and others.

In this example, select traffic destined for 8.8.8.8 and prevent fallback to the **main** table:

```ros
/routing/rule/add dst-address=8.8.8.8 action=lookup-only-in-table table=myTable
```

If a customer is connected to ether4 and only that customer should route 8.8.8.8 to a specific gateway, use this rule:

```ros
/routing/rule/add dst-address=8.8.8.8 action=lookup-only-in-table table=myTable interface=ether4
```

If the gateway used in the table goes down, the lookup fails and the destination becomes unreachable. In active-backup setups, allow traffic to fall back to the **main** table by changing the action from `lookup-only-in-table` to `lookup`.

Routing rules can also act as a basic firewall. For example, to block a customer on ether4 from accessing 192.168.1.0/24:

```ros
/routing/rule/add dst-address=192.168.1.0/24 interface=ether4 action=drop
```
