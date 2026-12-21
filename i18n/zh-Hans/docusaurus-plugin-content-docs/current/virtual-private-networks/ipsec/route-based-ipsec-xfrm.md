---
sidebar_key: "virtual-private-networks/ipsec/route-based-ipsec-xfrm"
sidebar_position: 4
title: "基于路由的 IPsec（XFRM）"
description: "在 RouterOS 中使用 XFRM 接口实现基于路由的 IPsec：将策略组绑定到接口，把流量路由到隧道，并在其上运行 OSPF。"
tags:
  - 'ipsec'
  - 'xfrm'
  - 'ospf'
source: https://manual.mikrotik.com/docs/virtual-private-networks/ipsec/route-based-ipsec-xfrm
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "基于路由的 IPsec（XFRM）"
---

基于策略的 IPsec 根据策略的源地址和目的地址选择流量。XFRM 接口增加了基于路由的模式：将策略组绑定到虚拟接口，路由到该接口的流量使用该组的策略。随后由路由表决定哪些流量进入隧道，并且可以在隧道上运行动态路由协议。

XFRM 接口的行为与其他接口相同：具有 IP 地址、MTU 和运行状态。在 [`/interface/xfrm`](/docs/cli-reference/interface/xfrm) 中配置。

适用场景：

- **通过 IPsec 实现动态路由。** 分支机构有多个网络，并会随时间增加新网络。使用基于策略的 IPsec 时，每对本地和远程网络都需要一条策略。使用 XFRM 接口时，分支机构通过隧道运行 OSPF，无需新增策略即可访问新网络。
- **多条 WAN 链路与策略路由。** 隧道是一条路由，因此路由标记或 VRF 可以将选定流量发送到其中，并且隧道可以在 WAN 链路之间迁移而无需更改策略。

在示例中，R1 拥有公网地址 203.0.113.1、LAN 192.168.51.0/28 和 XFRM 地址 192.168.50.1/24。R2 拥有 203.0.113.2、LAN 192.168.52.0/28 和 192.168.50.2/24。由 R1 发起连接，R2 应答。

## R1

添加 LAN 网桥、XFRM 接口及其地址：

```ros
/interface/bridge/add name=lan
/interface/xfrm/add name=xfrm1
/ip/address/add address=192.168.51.1/28 interface=lan
/ip/address/add address=192.168.50.1/24 interface=xfrm1
```

添加配置文件和提议。两台路由器上的配置必须相同：

```ros
/ip/ipsec/profile/add name=xfrm-example hash-algorithm=sha256 \
    enc-algorithm=aes-256 dh-group=modp2048
/ip/ipsec/proposal/add name=xfrm-example auth-algorithms=sha256 \
    enc-algorithms=aes-256-cbc pfs-group=none
```

添加策略组并将其绑定到接口。使用独立的策略组可将这些策略与该路由器上的其他 IPsec 策略分开：

```ros
/ip/ipsec/policy/group/add name=xfrm1-group interface=xfrm1
```

添加对端和标识。标识必须在 `policy-template-group` 中具有相同的组：

```ros
/ip/ipsec/peer/add name=xfrm-example address=203.0.113.2/32 \
    local-address=203.0.113.1 exchange-mode=ike2 \
    profile=xfrm-example
/ip/ipsec/identity/add peer=xfrm-example \
    auth-method=pre-shared-key secret=Example-psk-1 \
    generate-policy=port-strict policy-template-group=xfrm1-group
```

为 LAN 之间的流量添加策略，并通过接口路由远程 LAN：

```ros
/ip/ipsec/policy/add peer=xfrm-example group=xfrm1-group \
    tunnel=yes src-address=192.168.51.0/28 \
    dst-address=192.168.52.0/28 proposal=xfrm-example
/ip/route/add dst-address=192.168.52.0/28 gateway=xfrm1
```

## R2

R2 的配置相同，只是地址不同，其对端设置了 `passive=yes`：

```ros
/interface/bridge/add name=lan
/interface/xfrm/add name=xfrm1
/ip/address/add address=192.168.52.1/28 interface=lan
/ip/address/add address=192.168.50.2/24 interface=xfrm1
/ip/ipsec/profile/add name=xfrm-example hash-algorithm=sha256 \
    enc-algorithm=aes-256 dh-group=modp2048
/ip/ipsec/proposal/add name=xfrm-example auth-algorithms=sha256 \
    enc-algorithms=aes-256-cbc pfs-group=none
/ip/ipsec/policy/group/add name=xfrm1-group interface=xfrm1
/ip/ipsec/peer/add name=xfrm-example address=203.0.113.1/32 \
    local-address=203.0.113.2 exchange-mode=ike2 passive=yes \
    profile=xfrm-example
/ip/ipsec/identity/add peer=xfrm-example \
    auth-method=pre-shared-key secret=Example-psk-1 \
    generate-policy=port-strict policy-template-group=xfrm1-group
/ip/ipsec/policy/add peer=xfrm-example group=xfrm1-group \
    tunnel=yes src-address=192.168.52.0/28 \
    dst-address=192.168.51.0/28 proposal=xfrm-example
/ip/route/add dst-address=192.168.51.0/28 gateway=xfrm1
```

## 检查 {#check}

当某个 SA 使用该接口后，接口会带有标志 `R`。在此之前，接口上的 IP 地址会显示为无效。

```ros
[admin@R1] > /interface/xfrm/print detail
Flags: R - RUNNING
0  R name="xfrm1" mtu=1400
```

策略处于活动状态，并显示该接口：

```ros
[admin@R1] > /ip/ipsec/policy/print detail where peer=xfrm-example
Flags: A - ACTIVE
0 A peer=xfrm-example tunnel=yes group=xfrm1-group src-address=192.168.51.0/28
    src-port=any dst-address=192.168.52.0/28 dst-port=any protocol=all
    action=encrypt level=require ipsec-protocols=esp sa-src-address=203.0.113.1
    sa-dst-address=203.0.113.2 proposal=xfrm-example active-interface=xfrm1
    ph2-count=1 ph2-state=established
```

从一侧 LAN 的地址向另一侧测试隧道：`/ping 192.168.52.1 src-address=192.168.51.1`。

:::warning
如果已建立 SA，但接口未获得标志 `R` 且没有流量通过，请重新创建接口或重启路由器。
:::

- 一个策略组只能绑定到一个 XFRM 接口。
- `mtu` 是该接口的第 3 层 MTU。默认值 1400 字节为 ESP 开销预留了空间。更改 `mtu` 会立即生效，`/interface/print detail` 中的 `actual-mtu` 显示当前使用的值。如果 `actual-mtu` 与配置的值不一致，请重新设置 `mtu`。
- 该示例使用预共享密钥。在生产环境中请使用证书。
- 使用默认防火墙时，XFRM 接口不在 `LAN` 接口列表中，因此路由器会丢弃通过该接口到达路由器自身的数据（例如 OSPF 数据包）。请将该接口添加到列表中，或为其添加 accept 规则。

## 基于 XFRM 的 OSPF {#ospf-over-xfrm}

OSPF 可以在 XFRM 接口上运行，其路由会替代第一个示例中的静态路由。此时策略也必须匹配 OSPF 数据包，包括组播 hello 数据包，因此请将 LAN 到 LAN 的策略替换为针对 XFRM 组中所有地址的策略。该策略仅适用于被路由到该接口的流量。

在 R1 上：

```ros
/ip/route/remove [find gateway=xfrm1]
/ip/ipsec/policy/remove [find peer=xfrm-example]
/ip/ipsec/policy/add peer=xfrm-example group=xfrm1-group \
    tunnel=yes src-address=0.0.0.0/0 dst-address=0.0.0.0/0 \
    proposal=xfrm-example
/routing/ospf/instance/add name=xfrm-ospf version=2 \
    router-id=192.168.50.1
/routing/ospf/area/add name=backbone instance=xfrm-ospf \
    area-id=0.0.0.0
/routing/ospf/interface-template
add interfaces=xfrm1 area=backbone type=ptp
add networks=192.168.51.0/28 area=backbone
```

在 R2 上执行相同的操作，使用其 router ID 和 LAN：

```ros
/ip/route/remove [find gateway=xfrm1]
/ip/ipsec/policy/remove [find peer=xfrm-example]
/ip/ipsec/policy/add peer=xfrm-example group=xfrm1-group \
    tunnel=yes src-address=0.0.0.0/0 dst-address=0.0.0.0/0 \
    proposal=xfrm-example
/routing/ospf/instance/add name=xfrm-ospf version=2 \
    router-id=192.168.50.2
/routing/ospf/area/add name=backbone instance=xfrm-ospf \
    area-id=0.0.0.0
/routing/ospf/interface-template
add interfaces=xfrm1 area=backbone type=ptp
add networks=192.168.52.0/28 area=backbone
```

邻居进入 `Full` 状态，并且每台路由器都将对方的 LAN 学习为 OSPF 路由（`/ip/route/print where ospf`）：

```ros
[admin@R1] > /routing/ospf/neighbor/print
Flags: D - DYNAMIC
0 D instance=xfrm-ospf area=backbone interface=xfrm1 address=192.168.50.2
    router-id=192.168.50.2 state="Full" state-changes=5 adjacency=45s
    timeout=35s
```

两台路由器上的 XFRM 接口 MTU 必须相同。如果取值不同，OSPF 邻居会一直处于 `ExStart` 状态。在两台路由器上使用 `/interface/print detail` 检查 `actual-mtu`。

## 阅读更多 {#read-more}

- [IPsec](/docs/virtual-private-networks/ipsec)：IKE 的工作方式、菜单和算法
- [站点到站点隧道](/docs/virtual-private-networks/ipsec/site-to-site)
- [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf)
- [故障排查](/docs/virtual-private-networks/ipsec/troubleshooting)
