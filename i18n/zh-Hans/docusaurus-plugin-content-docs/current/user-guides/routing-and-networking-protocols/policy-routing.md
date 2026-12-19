---
sidebar_key: "user-guides/routing-and-networking-protocols/policy-routing"
sidebar_position: 4
title: "策略路由"
description: "RouterOS 中的策略路由允许根据条件将流量引导至特定网关，并使用自定义路由表和规则。它支持通过防火墙 Mangle 标记或基本路由规则配置做出动态路由决策，以实现流量控制。"
tags:
  - 'routing'
  - 'policy-routing'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/policy-routing
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "策略路由"
---

策略路由将匹配条件的流量引导至指定网关。使用它可强制选定的客户或协议（例如 HTTP 流量）始终使用特定网关。它还可以让本地和海外流量通过不同的网关进行路由。

RouterOS 为策略路由提供以下组件：

- 路由表。
- 路由规则。
- 防火墙 mangle 标记。

## 路由表 {#routing-tables}

路由器可以有多个路由表，每个路由表都有各自的路由，可指向同一目标但使用不同的网关。

在 [`/routing/table`](/docs/cli-reference/routing/table) 菜单中查看和配置表。

默认情况下，RouterOS 只有 **main** 路由表：

```ros
[admin@MikroTik] > /routing/table/print
Flags: D - DYNAMIC
0  D name="main" fib
```

在其他配置中使用自定义路由表之前，请先在此菜单中定义它。

以两个网关 172.16.1.1 和 172.16.2.1 为例。**main** 表通过 172.16.1.1 到达 8.8.8.8，路由表 **myTable** 通过 172.16.2.1 到达 8.8.8.8：

```ros
/routing/table/add name=myTable fib
/ip/route/add dst-address=8.8.8.8 gateway=172.16.1.1
/ip/route/add dst-address=8.8.8.8 gateway=172.16.2.1@main \
    routing-table=myTable
```

用户表中的路由网关通过 **main** 表解析，同样无需后缀，因此 172.16.2.1 只需在 **main** 中可达即可。`@main` 后缀用于显式声明这一点。查看新表中的路由：

```ros
[admin@MikroTik] > /routing/route/print where routing-table=myTable
Flags: A - ACTIVE; s - STATIC
Columns: DST-ADDRESS, GATEWAY, AFI, ROUTING-TABLE, DISTANCE, SCOPE,
         TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS  GATEWAY     AFI  ROUTING-TABLE  D  SCOPE  TA  IMMEDIATE-GW
As 8.8.8.8/32   172.16.2.1  ip   myTable        1     30  10  172.16.2.1%ether2
```

仅凭上述配置不会将任何流量发送到新表。RouterOS 提供两个选项：

- Firewall Mangle 可对用于引导流量的条件进行更多控制，例如按连接或按数据包进行均衡。示例请参阅 [Firewall Marking](/docs/firewall-and-quality-of-service/firewall/mangle)。
- 路由规则提供一组基本参数，可快速引导流量。本示例使用路由规则。

不要同时使用这两种方法，除非确有需要。如果同时使用 mangle 和路由规则，在默认 [`policy-rules`](/docs/cli-reference/routing/settings) 顺序下 mangle 的优先级更高：被 mangle 规则标记为某个能够解析它的表的流量不会到达路由规则。该顺序可以[更改](/docs/user-guides/routing-and-networking-protocols/routing-decision#routing-table-lookup)。

:::warning
路由表数量限制为 4096 个唯一表。
:::

## 路由规则 {#routing-rules}

路由规则根据源地址、目标地址、in-interface 等基本参数引导流量。

在此示例中，选择发往 8.8.8.8 的流量，并阻止其回退到 **main** 表：

```ros
/routing/rule/add dst-address=8.8.8.8 action=lookup-only-in-table \
    table=myTable
```

如果某个客户端连接到 ether4，并且只有该客户端应将 8.8.8.8 路由到特定网关，请在规则中添加 `interface`：

```ros
/routing/rule/add dst-address=8.8.8.8 action=lookup-only-in-table \
    table=myTable interface=ether4
```

如果表中的路由变为非活动状态，例如当 `check-gateway` 发现网关不可用时，查找将失败，目标将变得不可达。在主备设置中，可通过将动作从 `lookup-only-in-table` 更改为 `lookup`，允许流量回退到 **main** 表。

路由规则也可以充当基本的防火墙。例如，要阻止 ether4 上的客户访问 192.168.1.0/24：

```ros
/routing/rule/add dst-address=192.168.1.0/24 interface=ether4 \
    action=drop
```

## 示例：通过第二个 WAN 发送单个设备 {#example-send-one-device-through-a-second-wan}

路由器有两条互联网连接：ether1 上的 WAN1，其默认路由来自 DHCP Client；ether2 上的 WAN2，网关为 10.20.0.1。LAN 192.168.88.0/24 中的所有设备都使用 WAN1，只有 192.168.88.50 例外，它必须使用 WAN2。为该设备分配固定地址，使规则能持续匹配它（请参阅[为设备分配固定地址](/docs/network-management/dhcp/server#give-a-device-a-fixed-address)）。

1. 创建包含经由 WAN2 的默认路由的路由表。使用 `check-gateway=ping` 时，网关停止应答后该路由会变为非活动状态：

   ```ros
   /routing/table/add name=to-wan2 fib
   /ip/route/add dst-address=0.0.0.0/0 gateway=10.20.0.1 \
       routing-table=to-wan2 check-gateway=ping
   ```

2. 将该设备的流量发送到该路由表：

   ```ros
   /routing/rule/add src-address=192.168.88.50/32 action=lookup \
       table=to-wan2
   ```

   使用 `action=lookup` 时，当经由 WAN2 的路由处于非活动状态，设备会回退到 WAN1。要避免其走 WAN1，请使用 `lookup-only-in-table`。

3. 对从 WAN2 离开的流量执行 masquerade，与 WAN1 相同：

   ```ros
   /ip/firewall/nat/add chain=srcnat out-interface=ether2 \
       action=masquerade
   ```

该规则会将设备的所有流量发送到该表，包括发往路由器上其他网络的流量，例如访客 LAN 或 WAN1 调制解调器所在网络。要直接访问此类网络，请在第一条规则之前为其添加一条规则：

```ros
/routing/rule/add dst-address=192.168.1.0/24 \
    action=lookup-only-in-table table=main place-before=0
```

在添加该规则之前设备已打开的连接可以继续使用 WAN1，直到连接结束。要检查路径，请在设备上运行 Traceroute：路由器之后的下一跳是 WAN2 网关。
