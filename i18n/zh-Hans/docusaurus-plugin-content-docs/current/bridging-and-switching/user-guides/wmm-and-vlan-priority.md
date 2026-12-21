---
sidebar_key: "bridging-and-switching/user-guides/wmm-and-vlan-priority"
sidebar_position: 10
title: "WMM 和 VLAN 优先级"
description: "本页说明 MikroTik RouterOS 如何为 QoS 实现 WMM（Wi-Fi MultiMedia）和 VLAN 优先级，详细介绍流量如何划分为接入类别（background、best effort、video、voice）、VLAN 优先级的处理方式，以及使用 IP firewall mangle 规则或网桥过滤器设置数据包优先级的方法。"
tags:
  - 'wmm'
  - 'vlan-priority'
  - 'qos'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "WMM 和 VLAN 优先级"
---

RouterOS 为每个数据包分配 0 到 7 的优先级。该优先级决定通过无线接口发送的数据包的 WMM 接入类别，以及带 VLAN 头的数据包的 VLAN 优先级（PCP）。本页介绍这两者，并说明如何设置优先级。

## WMM 的工作原理 {#how-wmm-works}

WMM 将流量划分为四个接入类别：背景、尽力而为、视频和语音。QoS 策略（对接入类别的不同处理方式）作用于发送的数据包，因此每台设备只决定自己如何发送：AP 无法控制客户端如何发送，客户端也无法控制 AP 如何发送。

MikroTik AP 和客户端按照 WMM 规范的定义，根据优先级对数据包进行分类：

| 优先级 | 接入类别 |
| :-- | :-- |
| 1, 2 | 背景 |
| 0, 3 | 尽力而为 |
| 4, 5 | 视频 |
| 6, 7 | 语音 |

要使用比 best effort（所有默认优先级为 0 的数据包所进入的类别）更多的访问类别，请为数据包设置优先级。默认情况下，路由器中的所有数据包（接收的和本地生成的）优先级均为 0。

“更好”的访问类别并不保证数据包一定先于“较差”类别的所有数据包通过无线发送。WMM 运行 DCF 介质访问方法，并为每个访问类别使用不同的设置（EDCF），因此更好的访问类别有更高的概率获得介质。一个 WMM 站点相当于四个站点（每个访问类别一个），在竞争介质时，更好的类别使用更短的回退超时。详情请参阅 802.11e 和 WMM 规范。

:::info
使用 wireless 软件包时，`wmm-support` 设置用于启用 WMM。它仅适用于 2.4 GHz 的 B 和 G 频段；其他频段无论该设置如何都会使用 WMM。

使用 WiFi 软件包时，[WiFi 配置](../../cli-reference/interface/wifi/configuration.md)中的 `qos-classifier` 用于选择访问类别是来自数据包优先级（默认）还是来自 DSCP 字段的高 3 位；802.11ac 芯片组不支持 DSCP 选项。
:::

## VLAN 优先级的工作原理 {#how-vlan-priority-works}

VLAN 优先级是 VLAN 头部中的 3 位字段，即优先级代码点（PCP），取值范围为 0 到 7。网桥和交换机将其用于 QoS。除非规则设置了其他优先级，否则 MikroTik 设备发送的 VLAN 数据包（本地生成的或封装的）优先级为 0。

RouterOS 网桥会原样转发带有 VLAN 标签的数据包，因此带标签的数据包离开网桥时，其 VLAN 优先级与接收时相同。例外情况是网桥会去除标签的数据包：它会随 VLAN 头部一起丢失优先级。

详情请参阅 IEEE 802.1p 规范。

## 设置优先级 {#set-the-priority}

在 IP 防火墙 mangle 规则中，或在网桥过滤规则和 NAT 规则中，使用 `action=set-priority` 设置优先级。`new-priority` 的取值为 0 到 7，或使用 `from-ingress` 以采用入站优先级，即接收到的数据包中所带的优先级。入站优先级有两个来源：VLAN 头部中的优先级，以及在无线接口上接收的数据包的 WMM 优先级。对于所有其他数据包，入站优先级为 0。

RouterOS 不会自行将入口优先级复制到数据包优先级。需要使用 `new-priority=from-ingress` 的规则才能实现这一点。

因此，控制优先级有两种方式，且两种方式都需要规则：使用匹配流量的规则（协议、地址等）来设置优先级，或从入口优先级中获取优先级。如果无法或不想用规则对数据包进行分类，请规划网络，使路由器在帧中接收到优先级：位于 VLAN 标头中，或作为 WMM 优先级。

:::info
不要将队列的优先级与数据包的优先级混淆。队列优先级用于设置队列的重要程度，仅在一个队列配置内部有意义。数据包优先级是规则附加到数据包上的标记。RouterOS 仅将其用于通过启用 WMM 的链路发送的数据包，以及其发出的带 VLAN 标签的数据包，无论标签是由其自身添加还是通过网桥转发。
:::

要在规则中匹配入口优先级，请使用 `ingress-priority` 匹配器。

### 基于特定匹配器设置 VLAN 或 WMM 优先级 {#set-vlan-or-wmm-priority-based-on-specific-matchers}

IP mangle、bridge filter 和 NAT 规则可以为匹配到的数据包设置 VLAN 和 WMM 优先级。在此示例中，路由器为其自身发出的所有 ICMP 数据包设置 VLAN 或 WMM 优先级 2，该设置由一条 IP mangle 规则完成：

```ros
/ip/firewall/mangle
add action=set-priority chain=output new-priority=2 protocol=icmp
```

### 自定义优先级映射 {#custom-priority-mapping}

有时需要将某些 VLAN 或 WMM 优先级更改或清除为默认值。在 IP mangle 或 bridge filter 和 NAT 规则中使用 `ingress-priority` 匹配器匹配这些数据包，并用 `new-priority` 设置不同的值。例如，将通过网桥转发的 VLAN 标记数据包的优先级从 5 更改为 0：

```ros
/interface/bridge/filter
add action=set-priority chain=forward ingress-priority=5 new-priority=0
```

### 在网桥中将 WMM 优先级转换为 VLAN 优先级 {#translate-wmm-priority-to-vlan-priority-in-a-bridge}

RouterOS 网桥不会将收到的无线数据包的 WMM 优先级转换为 VLAN 标头。带有 WMM 优先级且被网桥打标签的无线数据包会以 VLAN 优先级 0 转发。使用 `new-priority=from-ingress` 的 bridge filter 规则可将该优先级保留在 VLAN 标头中。在此示例中，网桥通过 `ether2` 转发无线数据包，添加 VLAN 10 标头，并保留无线客户端设置的 WMM 优先级：

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=wlan2 pvid=10
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 vlan-ids=10

# 将 WMM 优先级转换为 VLAN 优先级
/interface/bridge/filter
add action=set-priority chain=forward new-priority=from-ingress \
    out-interface=ether2
```

当无线软件包的无线接口自身为数据包添加 VLAN 标记时（`vlan-mode=use-tag` 和 `vlan-id`），上述规则同样适用。相同的网桥过滤规则会将 WMM 优先级转换为 VLAN 优先级：

```ros
/interface/wireless
set [ find default-name=wlan2 ] vlan-mode=use-tag vlan-id=10

/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=wlan2

# 将 WMM 优先级转换为 VLAN 优先级
/interface/bridge/filter
add action=set-priority chain=forward new-priority=from-ingress \
    out-interface=ether2
```

:::info
相同的原理在反向也适用。RouterOS 不会自行将 VLAN 优先级转换为 WMM 优先级；需要由 `new-priority=from-ingress` 规则完成转换。

RouterOS 网桥会原样转发带 VLAN 标记的数据包，因此它们离开网桥时保持接收时的优先级。例外情况是网桥去除标记的数据包，因为优先级会随 VLAN 标头一起丢失。
:::

## 基于 DSCP 的优先级 {#priority-from-dscp}

IP 标头的 DSCP 字段也可以设置 VLAN 或 WMM 优先级。使用带有 `action=set-priority` 和 `new-priority=from-dscp` 或 `new-priority=from-dscp-high-3-bits` 的 IP 防火墙 Mangle 规则。DSCP 的取值为 0 到 63，而优先级仅为 0 到 7：

- `from-dscp` - 优先级取 DSCP 值的低 3 位（DSCP 46 对应优先级 6）。
- `from-dscp-high-3-bits` - 优先级取 DSCP 值的高 3 位（DSCP 46 对应优先级 5）。

DSCP 仅存在于 IP 数据包中，且必须由某一方来设置：客户端设备或 IP Mangle 规则。

在边界路由器（例如连接 Internet 的主路由器）上按流量类型设置 DSCP 值：例如，对来自 Internet 的 SIP 连接数据包设置 DSCP 7，其余数据包设置为 0。这样数据包只需在一处被标记，网络中的每个 AP 即可通过一条规则根据 DSCP 设置数据包优先级。

### 从 DSCP 设置 VLAN 或 WMM 优先级 {#set-vlan-or-wmm-priority-from-dscp}

在此示例中，AP 对它从无线接口路由出去的数据包根据 DSCP 设置 WMM 优先级：

```ros
/ip/firewall/mangle
add action=set-priority chain=forward new-priority=from-dscp \
    out-interface=wlan2
```

:::info
通过网桥转发的数据包，在网桥设置中启用了 `use-ip-firewall=yes` 时才会经过 IP Mangle 规则。
:::

## 根据优先级设置 DSCP {#dscp-from-priority}

在另一个方向上，可以根据数据包优先级设置 DSCP 值。使用 IP mangle 规则，设置 `action=change-dscp` 和 `new-dscp=from-priority` 或 `new-dscp=from-priority-to-high-3-bits`。优先级的取值范围为 0 到 7，而 DSCP 的取值范围为 0 到 63：

- `from-priority` - 优先级设置 DSCP 值的低 3 位（优先级 5 得到 DSCP 5）。
- `from-priority-to-high-3-bits` - 优先级设置 DSCP 值的高 3 位（优先级 5 得到 DSCP 40）。

这些设置使用数据包优先级，而不是所接收的 VLAN 或 WMM 数据包的入口优先级。如果没有设置优先级的规则，DSCP 将变为 0。先使用 IP mangle、网桥过滤器或 NAT 规则设置优先级（`new-priority=from-ingress` 采用入口优先级），然后再更改 DSCP。

### 根据 VLAN 或 WMM 优先级设置 DSCP {#set-dscp-from-vlan-or-wmm-priority}

在此示例中，当数据包被路由时，AP 需要根据 WMM 优先级设置 DSCP。首先添加一条从入口优先级中提取优先级并设置它的规则；DSCP 规则需要该优先级才能正确更改 DSCP 值。然后添加 DSCP 规则：

```ros
/ip/firewall/mangle
add action=set-priority chain=prerouting in-interface=wlan2 \
    new-priority=from-ingress
add action=change-dscp chain=prerouting in-interface=wlan2 \
    new-dscp=from-priority
```

:::info
当网桥设置中启用 `use-ip-firewall=yes` 时，经网桥转发的数据包会通过 IP Mangle 规则。
:::

## 结合优先级设置与处理 {#combine-priority-setting-and-handling}

结合这些构建模块，在更复杂的网络中传递优先级信息，以确保 QoS 并合理利用资源。以下是一些建议：

- 整个网络中的过滤规则越少越好（越快）。仅在必要时对数据包进行分类，最好在快速路由器上进行，因为分类很可能需要连接跟踪。
- 使用 DSCP 在您的网络中转发的 IP 数据包中携带优先级信息。这样，在任何需要的地方都可以使用该信息。
- 在必要时使用 VLAN，因为它们同样携带优先级信息。确保路径上的以太网网桥和交换机不会清除 VLAN 头中的优先级。
- QoS 不会提高链路的吞吐量；它只是以不同方式处理数据包。无线链路上的 WMM 流量也会占用常规流量的空口时间。

## 另请参阅 {#see-also}

- [RouterOS 中的数据包流程](../../firewall-and-quality-of-service/packet-flow-in-routeros.md)
- [IP mangle](../../firewall-and-quality-of-service/firewall/mangle.md)
- [网桥防火墙](../../bridging-and-switching.md#bridge-firewall)
- [交换机芯片 QoS](../quality-of-service.md)，用于 Marvell Prestera 交换机芯片上的硬件优先级处理
