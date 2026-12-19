---
sidebar_key: "firewall-and-quality-of-service/firewall"
title: "防火墙"
description: "RouterOS 防火墙概述：filter、NAT、mangle 和 RAW 表及其预定义链，链中规则的处理方式，以及如何在自定义链中对规则进行分组。"
tags:
  - 'firewall'
  - 'packet-flow'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:45:58.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "防火墙"
---

![A local network behind a router with a firewall: authorized access to and from the internet passes, unauthorized access from the internet is stopped](/img/f4625aee0e2b1d17.webp)

防火墙管理发往路由器、从路由器发出以及穿过路由器的数据流。它可以根据连接状态或无视连接状态来过滤数据包：[连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking)为防火墙提供每个连接的状态。结合网络地址转换（NAT），防火墙可防止对路由器后方网络以及路由器本身的未授权访问，并且能够过滤出站流量。

每当网络互连时，外部人员就可能试图入侵你的网络，窃取、更改或破坏数据。防火墙可防止或降低连接其他网络所带来的安全风险。

RouterOS 防火墙可按以下方式对流量进行分类：

- 源 MAC 地址。
- IP 地址，以网络或地址列表的形式给出，以及地址类型（broadcast、local、multicast、unicast）。
- 端口或端口范围。
- IP 协议。
- 协议选项：ICMP type 和 code、TCP flags、IP options 和 MSS。
- 数据包到达或离开时所经过的接口。
- 数据包标记和连接标记。
- DSCP 字段。
- 数据包内容，包括 Layer 7 协议检测。
- 数据包的到达速率及其顺序。
- 数据包大小。
- 数据包到达的时间。

## 防火墙表 {#firewall-tables}

防火墙包含四个表。在 IPv4 中，每个表都是 `/ip/firewall` 下的一个菜单；在 IPv6 中，则是 `/ipv6/firewall` 下的一个菜单：

- [Filter](/docs/firewall-and-quality-of-service/firewall/filter) 根据策略接受或丢弃数据包。
- [RAW](/docs/firewall-and-quality-of-service/firewall/raw) 在连接跟踪处理数据包之前将其丢弃或排除在连接跟踪之外，从而节省资源。
- [Mangle](/docs/firewall-and-quality-of-service/firewall/mangle) 标记数据包、连接和路由决策，设置优先级并修改 IP 首部字段。
- [NAT](/docs/firewall-and-quality-of-service/firewall/nat) 转换地址、重定向连接并转发端口。

[地址列表](/docs/firewall-and-quality-of-service/firewall/address-lists) 保存地址组，所有表的规则都可以匹配这些地址组。[通用防火墙匹配条件和操作](/docs/firewall-and-quality-of-service/firewall/common-firewall-matchers-and-actions) 介绍了各表的共同点：规则计数器以及匹配条件的顺序。

## Chains

每个表规则按链分组。每个表都有预定义的链，这些链在 [数据包流程](/docs/firewall-and-quality-of-service/packet-flow-in-routeros) 的固定点处理数据包：

- **raw**: `prerouting`, `output`.
- **filter**: `input`, `forward`, `output`.
- **mangle**: `prerouting`, `input`, `forward`, `output`, `postrouting`.
- **nat**: `srcnat`, `dstnat`, `input`, `output`.

路由器按照规则在链中的排列顺序从上到下依次匹配。当数据包匹配某条规则时，路由器执行该规则的动作，并且不再处理该链中的后续规则。例外情况是 `passthrough` 动作以及其他不会终止处理的动作，例如 filter 表中的 `fasttrack-connection` 和部分 [mangle](/docs/firewall-and-quality-of-service/firewall/mangle) 动作：执行这些动作后，路由器继续处理下一条规则。未匹配链中任何规则的数据包将被接受。

### 自定义链 {#chains-of-your-own}

可以添加自定义链，并使用 `action=jump` 将数据包发送到这些链。添加某条链的第一条规则时即创建该链。这样就能一次性匹配某个通用条件，并将详细规则放入单独的链中。

在此示例中，办公室公网地址 198.51.100.7 的规则被归入链 `office`。跳转规则匹配源地址和接口，而该链中的规则只匹配端口，无需重复匹配它们：

```ros
/ip/firewall/filter
add chain=input action=jump jump-target=office \
    src-address=198.51.100.7 in-interface-list=WAN \
    comment="Rules for the office address" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=office action=accept protocol=tcp dst-port=22 \
    comment="SSH from the office"
add chain=office action=accept protocol=tcp dst-port=8291 \
    comment="WinBox from the office"
```

如果数据包不匹配 `office` 链中的任何规则，就会返回 `input` 链，并继续执行跳转规则之后的规则。在默认防火墙中，这条规则会丢弃不是来自本地网络的数据包。

```ros
/ip/firewall/filter/print stats where chain=office or jump-target=office
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION  BYTES  PACKETS
;;; Rules for the office address
0 input   jump      300        5
;;; SSH from the office
1 office  accept     60        1
;;; WinBox from the office
2 office  accept     60        1
```
