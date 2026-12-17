---
sidebar_key: "bridging-and-switching/macvlan"
sidebar_position: 5
title: "MACVLAN"
description: "MACVLAN 在一个父接口上创建带有各自 MAC 地址的附加虚拟接口，用于在单个端口上承载多个 DHCP 或 PPPoE 会话。本页涵盖父接口要求、VLAN 优先级、private 与 bridge 模式、MTU 以及故障排查。"
tags:
  - 'macvlan'
  - 'arp'
source: https://manual.mikrotik.com/docs/bridging-and-switching/macvlan
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T13:42:36.384Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MACVLAN 接口在现有接口之上添加一个带有自身 MAC 地址的虚拟接口。它与父接口共享二层网段，且其帧不带标签。可用它让一个端口表现为多个主机：为每个 MAC 分配一个地址的 ISP、同一条链路上的两个 DHCP Client 会话，或各自具有独立 MAC 地址的多个 PPPoE 客户端会话。若要在同一端口上承载多个 VLAN，请使用 [VLAN](/docs/bridging-and-switching/vlan)；若要在二层连接网段，请使用[网桥](/docs/bridging-and-switching)。

MACVLAN 的配置方式与物理接口相同：分配地址和路由，或在其上运行 DHCP Client 或 PPPoE 客户端。未设置 `mac-address` 时，RouterOS 会自动生成 MAC 地址。

## MACVLAN 的工作原理 {#how-macvlan-works}

MACVLAN 通过父接口收发数据，因此对端看到的是 MACVLAN 自身的 MAC 地址。多个 MACVLAN 接口可共用同一个父接口，每个接口使用独立的 MAC 地址。

MACVLAN 接收广播流量、发往其自身 MAC 地址的流量以及有限数量的组播地址。它不接收该网段上发往其他 MAC 地址的单播流量。如果在父接口上配置了 VLAN 接口，则该 VLAN 接口会先接收 VLAN 的带标签流量，因此 MACVLAN 接收不到这些流量。

父接口可以是任何具有 MAC 地址的接口，例如以太网、VLAN 或 bond 接口。它不能用作活动的网桥端口：此时创建 MACVLAN 会失败并提示 `failed to create device`，系统日志会指出被占用的父接口：

```text
macvlan1 parent device is busy (code -16), please make sure other devices are not using the
same parent (ether5)
```

嵌套顺序为先 VLAN、后 MACVLAN：先在物理父接口上创建 VLAN 接口，当该网段需要另一个 MAC 地址时，再在 VLAN 接口上创建 MACVLAN。不能在 MACVLAN 上创建 VLAN 接口；RouterOS 不提供 MACVLAN 接口作为 VLAN 父接口。MACVLAN 可以作为端口加入网桥，但此时它会作为网桥端口工作，且无法在其上运行 DHCP Client。对于桥接以及涉及 VLAN 的复杂二层配置，请使用专用交换机。

MACVLAN 不支持 FastPath，因此其流量由 CPU 处理。

### 私有模式与网桥模式 {#private-and-bridge-mode}

`mode` 属性控制同一父接口上的 MACVLAN 接口之间的通信：

- `bridge` - 默认值。同一父接口上的 MACVLAN 接口可以相互通信。
- `private` - 不能相互通信。任一接口设置为 `private` 后，它们之间的通信就会停止。

两个 MACVLAN 接口之间的通信要求双方都处于 `bridge` 模式。只要任一接口设置为 `private`，通信就会停止。要隔离共享同一父接口的两个 MACVLAN 接口，请将两者都设置为 `private`（设置一个即可）：

```ros
/interface/macvlan/set macvlan1 mode=private
/interface/macvlan/set macvlan2 mode=private
```

以下命令假设同一父接口上有两个名为 `macvlan1` 和 `macvlan2` 的接口。

MTU 默认为 1500，且不能高于父接口的 MTU。要使用更低的值，请设置 `mtu`；如果父接口的 MTU 低于 1500，请在创建接口时设置 `mtu`，否则创建会失败并提示 `could not set mtu`。

## 同一端口上的两个 DHCP Client {#two-dhcp-clients-on-one-port}

本示例使用 ether5，该接口连接到上行链路，而该上行链路为每个 MAC 地址分配一个地址。ether5 不属于任何网桥；如果它是网桥端口，请先将其从网桥中移除。路由器需要两个地址，每个 MAC 地址对应一个。在该端口上创建 MACVLAN，并在两个接口上运行 DHCP Client：

```ros
/interface/macvlan/add interface=ether5 name=macvlan1
/ip/dhcp-client/add interface=ether5 name=dhcp-ether5 \
    add-default-route=no
/ip/dhcp-client/add interface=macvlan1 name=dhcp-macvlan1 \
    add-default-route=no
```

检查接口和租约：

```ros
/interface/macvlan/print
Flags: R - RUNNING
Columns: NAME, MTU, INTERFACE, MAC-ADDRESS, MODE
#   NAME       MTU  INTERFACE  MAC-ADDRESS        MODE  
0 R macvlan1  1500  ether5     56:97:C6:D3:58:D5  bridge

/ip/dhcp-client/print where name~"dhcp-"
Columns: NAME, INTERFACE, USE-PEER-DNS, ADD-DEFAULT-ROUTE, STATUS, ADDRESS
# NAME           INTERFACE  USE-PEER-DNS  AD  STATUS  ADDRESS          
3 dhcp-ether5    ether5     yes           no  bound   198.51.100.117/24
4 dhcp-macvlan1  macvlan1   yes           no  bound   198.51.100.120/24
```

每个客户端都已绑定，并使用各自接口的 MAC 地址：`dhcp-ether5` 使用父接口的 MAC，`dhcp-macvlan1` 使用生成的 MAC。索引编号取决于路由器上已配置的客户端。每个租约都会作为地址添加到其接口，因此 `/ip/address/print` 会同时列出两者。

生成的 MAC 地址保存在配置中，因此重启后保持不变。设置 `mac-address` 可使用特定地址，例如提供商已注册的地址。

示例中的两个客户端都忽略默认路由。对于应提供默认路由的客户端，删除 `add-default-route=no`。

## 故障排除 {#troubleshooting}

### 无法创建 MACVLAN {#the-macvlan-cannot-be-created}

- **父接口是网桥端口。** MACVLAN 不能使用正在转发流量的网桥端口。命令会失败并显示 `failed to create device`，日志中会显示 `parent device is busy (code
  -16), please make sure other devices are not using the same parent (<interface>)`。从网桥中移除该端口，或改用其他接口作为父接口。
- **父接口的 MTU 低于 1500。** 创建会失败并显示 `could not set mtu`。使用匹配的 `mtu` 创建接口，例如 `/interface/macvlan/add interface=ether5 name=macvlan1
  mtu=1400`。

### MACVLAN 已运行但收不到流量 {#the-macvlan-runs-but-receives-no-traffic}

- **父接口上存在 VLAN。** 同一父接口上的 VLAN 接口会处理该 VLAN 的带标签流量；MACVLAN 不会接收这些流量。如果 MACVLAN 必须在该 VLAN 内工作，请改为在 VLAN 接口上创建它。
- **发往其他 MAC 地址的流量。** MACVLAN 会接收广播流量、发往自身 MAC 地址的流量以及受限组播。发往同一网段上其他 MAC 地址的单播流量不会到达该 MACVLAN。
- **上行链路仅允许一个 MAC 地址。** 某些 ISP 每个端口只接受一个 MAC 地址，并会丢弃来自第二个 MAC 地址的流量。添加 MACVLAN 前，请检查运营商的策略。

### DHCP client 无法获取租约 {#a-dhcp-client-does-not-obtain-a-lease}

停留在 `searching` 状态的客户端收不到 DHCP 应答。请检查该客户端是否运行在 MACVLAN 接口上，以及提供商是否允许在该端口上使用第二个 MAC 地址。`/interface/macvlan/print` 显示每个 MACVLAN 的 MAC 地址。

### DHCP client 或 VLAN 接口无法工作 {#a-dhcp-client-or-vlan-interface-does-not-work}

- **网桥端口上的 DHCP client。** 如果 MACVLAN 已加入网桥，该客户端将无效，并带有注释 `DHCP client can not run on slave or passthrough interface!`。请从网桥中移除 MACVLAN，或改为在父接口上运行客户端。
- **MACVLAN 上的 VLAN。** 不支持。请改为在父接口上创建 VLAN 接口。

## 技术细节 {#technical-details}

MACVLAN 由 Linux MACVLAN 驱动程序实现。一个父接口可以承载多个 MACVLAN 接口；每个接口都有自己的 MAC 地址，并且只接收驱动程序传递给它的流量。RouterOS 提供 `private` 和 `bridge` 两种模式。在 `bridge` 模式下，驱动程序在同一个父接口上的 MACVLAN 接口之间本地传递帧；在 `private` 模式下，则会丢弃这些帧。

由于这些接口共享父接口的广播域，MACVLAN 不能替代 VLAN：VLAN 接口会添加 802.1Q 标签并分隔广播域，而 MACVLAN 只是向同一网段添加一个 MAC 地址。

菜单及其参数在 [`/interface/macvlan`](/docs/bridging-and-switching/macvlan) CLI 参考中有说明。
