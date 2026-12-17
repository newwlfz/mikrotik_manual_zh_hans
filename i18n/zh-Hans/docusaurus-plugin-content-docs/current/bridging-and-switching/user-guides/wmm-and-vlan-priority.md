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
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T15:14:54.193Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "WMM 和 VLAN 优先级"
---

## WMM 的工作原理 {#how-wmm-works}

---

WMM 通过将流量划分为 4 个接入类别来工作：background、best effort、video、voice。QoS 策略（对接入类别采取不同的处理方式）作用于所发送的数据包，因此发送设备会对不同的数据包区别对待，例如 AP 无法控制客户端如何发送数据包，客户端也无法控制 AP 如何发送数据包。

MikroTik AP 和客户端根据数据包被赋予的优先级对其进行分类，分类依据下表（符合 WMM 规范）：1、2 - background；0、3 - best effort；4、5 - video；6、7 - voice。

若要使用多个 WMM 接入类别，而不只是默认优先级为 0 的所有数据包所进入的 best effort，就必须为这些数据包设置优先级。默认情况下，路由器内部的所有数据包（接收到的和本地生成的）优先级均为 0。

数据包的“更好”接入类别并不一定意味着它会先于所有“较差”接入类别的数据包通过空口发送。WMM 通过对介质访问执行 DCF 方法，并为每个接入类别使用不同设置（EDCF）来工作，这意味着“更好”的接入类别获得介质访问权的概率更高——启用 WMM 的站点可视为 4 个站点，每个接入类别一个；当所有站点都在竞争介质时，“更好”接入类别的站点使用的设置（通过更短的退避超时）使其更有可能获得发送机会。详情可参阅 802.11e 和 WMM 规范。

:::info
可使用 `wmm-support` 设置启用 WMM 支持。它仅适用于频段 B 和 G。其他频段无论此设置如何都会启用该功能。
:::

## VLAN 优先级的工作原理 {#how-vlan-priority-works}

---

VLAN 优先级是带 VLAN 标记的报头内一个称为优先级码点（PCP）的 3 位字段，取值范围为 0 到 7。它用于在网桥和交换机上实现 QoS。MikroTik 设备默认以优先级 0 发送 VLAN 数据包（本地生成或封装的）。RouterOS 网桥会原样转发带 VLAN 标记的数据包，这意味着接收到的具有特定 VLAN 优先级的带 VLAN 标记数据包将以相同的 VLAN 优先级离开网桥。唯一的例外是网桥去除数据包标签；在这种情况下，由于缺少 VLAN 报头，VLAN 优先级不会被保留。

更多细节可参阅 IEEE 802.1p 规范。

## 如何设置优先级 {#how-to-set-priority}

---

在 IP firewall mangle 规则或 bridge filter/nat 规则中，可以使用 `action=set-priority` 设置数据包的优先级。优先级既可以设置为特定值，也可以通过 `from-ingress` 设置从入口优先级中获取。若可用，入口优先级是传入数据包上检测到的优先级值。目前，入口优先级有 2 个来源：VLAN 报头中的优先级，以及通过无线接口接收的 WMM 数据包中的优先级。对于所有其他数据包，入口优先级为 0。

请注意，入口优先级值不会自动复制到 IP mangle `priority` 值。需要设置正确的规则才能完成此操作。

控制优先级有 2 种方式：通过带有特定匹配器（协议、地址等）的规则分配优先级，或者根据入口优先级进行设置。这两种方式都需要配置正确的规则。

这实质上意味着，如果无法或不希望按规则对数据包进行分类，那么网络配置必须确保路由器能够从入站帧中提取入口优先级。请记住，目前这有 2 个来源：数据包中的 VLAN 标签和收到的 WMM 数据包。

:::info
不要将队列的优先级与分配给数据包的优先级混为一谈。队列优先级独立工作，用于指定队列的“重要性”，并且仅在特定的队列设置中才有意义。可以将数据包优先级视为由规则附加到数据包上的某种标记。另外请注意，目前该标记仅用于通过启用了 WMM 的链路发送的出站数据包，以及发送带 VLAN 标签的数据包时（无论该数据包是在本地打标签还是经过桥接）。
:::

### 基于特定匹配器设置 VLAN 或 WMM 优先级 {#set-vlan-or-wmm-priority-based-on-specific-matchers}

可以基于 IP mangle 或 bridge filter/nat 规则中的特定匹配器更改 VLAN 和 WMM 优先级。在此示例中，所有发出的 ICMP 数据包都将使用 IP mangle 规则以 VLAN 或 WMM 优先级发送：

```ros
/ip/firewall/mangle
add action=set-priority chain=output new-priority=2 protocol=icmp
```

### 自定义优先级映射 {#custom-priority-mapping}

有时需要将某些 VLAN 或 WMM 优先级更改或清除为默认值。可使用 IP mangle 或 bridge firewall/nat 规则中的 `ingress-priority` 匹配器仅筛选所需的优先级，并通过 `new-priority` 操作设置将其更改为其他值。例如，通过网桥转发的、带 VLAN 标记且优先级为 5 的数据包需要将优先级更改为 0。

```ros
/interface/bridge/filter
add action=set-priority chain=forward ingress-priority=5 new-priority=0
```

### 在网桥内将 WMM 优先级转换为 VLAN 优先级 {#translating-wmm-priority-to-vlan-priority-inside-a-bridge}

收到已设置 WMM 优先级的无线数据包时，RouterOS 网桥不会自动将其转换为 VLAN 头。这意味着，带有 WMM 优先级、随后被网桥打上 VLAN 标签的接收无线数据包，将以 VLAN 优先级 0 转发。不过，可以使用带 `from-ingress` 设置的网桥过滤规则，在 VLAN 数据包中保留该优先级。例如，我们希望经由 ether2 以 VLAN 10 头转发无线数据包，并保留已设置的 WMM 优先级（由无线客户端设置）。

```ros
/interface/bridge
add name=bridge1 vlan-filtering=yes
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=wlan2 pvid=10
/interface/bridge/vlan
add bridge=bridge1 tagged=ether2 vlan-ids=10

# translates WMM priority to VLAN priority 
/interface/bridge/filter
add action=set-priority chain=forward new-priority=from-ingress out-interface=ether2
```

当无线接口使用 `vlan-mode=use-tag` 和 `vlan-id` 设置为无线数据包打上 VLAN 标签时，情况同样如此。仍需使用相同的网桥过滤规则将 WMM 优先级转换为 VLAN 优先级：

```ros
/interface/wireless
set [ find default-name=wlan2 ] vlan-mode=use-tag vlan-id=10

/interface/bridge
add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=ether2
add bridge=bridge1 interface=wlan2

 # translates WMM priority to VLAN priority 
/interface/bridge/filter
add action=set-priority chain=forward new-priority=from-ingress out-interface=ether2
```

:::info
同样的原则反向也适用。RouterOS 不会自动将 VLAN 优先级转换为 WMM 优先级；可以使用 `new-priority=from-ingress` 规则完成该转换。

RouterOS 网桥会原样转发带 VLAN 标签的数据包，也就是说，这些数据包离开网桥时的优先级与进入时相同。唯一的例外是网桥为数据包移除 VLAN 标签，因为移除 VLAN 头后优先级信息会丢失。
:::

## 基于 DSCP 的优先级 {#priority-from-dscp}

---

设置 VLAN 或 WMM 优先级的另一种方法是使用 IP 头中的 DSCP 字段。这只能通过带有 `new-priority=``from-dscp` 或 `new-priority=from-dscp-high-3-bits` 设置以及 `set-priority` 动作属性的 IP firewall mangle 规则完成。请注意，IP 头中的 DSCP 值可以为 0-63，但优先级仅为 0-7。使用 `new-priority=``from-dscp` 设置时，优先级为 DSCP 值的低 3 位；而使用 `new-priority=from-dscp-high-3-bits` 时，优先级为 DSCP 值的高 3 位。

请记住，DSCP 只能在 IP 数据包上访问，并且 IP 头中的 DSCP 值应在某处设置（由客户端设备或 IP mangle 规则设置）。

最好在某个边界路由器（例如用于连接互联网的主路由器）上，根据流量类型设置数据包 IP 头中的 DSCP 值，例如，将从互联网传来且属于 SIP 连接的数据包的 DSCP 值设为 7，其余设为 0。这样，只需在一个位置标记数据包。然后，网络中的所有 AP 都只需一条规则即可根据 DSCP 值设置数据包优先级。

### 从 DSCP 设置 VLAN 或 WMM 优先级 {#set-vlan-or-wmm-priority-from-dscp}

在本示例中，当数据包经无线接口路由时，AP 设备将根据 DSCP 设置 WMM 优先级。

```ros
/ip/firewall/mangle
add action=set-priority chain=forward new-priority=from-dscp out-interface=wlan2
```

:::info
当数据包通过网桥转发时，可以在网桥设置下配置 `use-ip-firewall=yes`，让数据包经过 IP mangle 规则。
:::

## 根据优先级设置 DSCP {#dscp-from-priority}

---

同样，如果接收到的数据包包含 VLAN 或 WMM 优先级，也可以设置 DSCP 值。这可以通过 IP mangle 规则实现：使用 `new-dscp=from-priority` 或 `new-dscp=from-priority-to-high-3-bits` 设置以及 `change-dscp` 动作属性。请注意，VLAN 或 WMM 数据包中的优先级取值可为 0-7，而 IP 头部中的 DSCP 取值为 0-63。使用 `new-dscp=from-priority` 设置时，优先级的值将写入 DSCP 的低 3 位；而使用 `new-dscp=from-priority-to-high-3-bits` 时，优先级的值将写入 DSCP 的高 3 位。

但是，该设置无法直接使用收到的 VLAN 或 WMM 数据包中的入口优先级。需要先用 IP mangle 或 bridge filter/nat 规则设置优先级（此时可以使用入口优先级），然后再应用 DSCP 规则。

### 根据 VLAN 或 WMM 优先级设置 DSCP {#set-dscp-from-vlan-or-wmm-priority}

在本示例中，AP 设备需要在数据包被路由时根据 WMM 优先级设置 DSCP。首先添加一条用于设置优先级的规则。DSCP 规则需要借助该规则才能正确修改 DSCP 值。该规则可以从入口获取优先级。然后添加 DSCP 规则以修改其值。

```ros
/ip/firewall/mangle
add action=set-priority chain=prerouting in-interface=wlan2 new-priority=from-ingress
add action=change-dscp chain=prerouting in-interface=wlan2 new-dscp=from-priority
```

:::info
当数据包通过网桥转发时，可以在网桥设置下配置 `use-ip-firewall=yes`，让数据包经过 IP mangle 规则。
:::

## 结合优先级设置与处理方案 {#combining-priority-setting-and-handling-solutions}

---

复杂的网络和不同的场景，可以通过组合上述“构建模块”中的不同方式来携带优先级信息，从而在保证 QoS 的同时优化资源使用。以下是一些建议：

- 整个网络中的过滤规则越少越好（速度越快）。只在必要时对数据包进行分类，并尽量在快速路由器上完成分类，因为这样做很可能需要启用连接跟踪（connection tracking）。
- 在网络中转发的 IP 数据包里，使用 DSCP 携带优先级信息。这样在需要时可以随时使用这些信息。
- 在必要时使用 VLAN，因为 VLAN 也会携带优先级信息。请确认沿途的以太网网桥和交换机不会清除 VLAN 标签中的优先级信息。
- 请记住，QoS 并不会提升链路的吞吐量；它只是区别对待不同的数据包。另外，无线链路上的 WMM 流量会在空口上区分普通流量。

## 另请参阅 {#see-also}

---

- [Packet Flow in RouterOS](/docs/firewall-and-quality-of-service/packet-flow-in-routeros)
- [IP mangle](/docs/firewall-and-quality-of-service/firewall/mangle)
- [Bridge firewall](/docs/bridging-and-switching#bridge-firewall)
