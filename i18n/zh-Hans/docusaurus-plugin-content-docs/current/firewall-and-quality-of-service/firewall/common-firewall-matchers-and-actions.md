---
sidebar_key: "firewall-and-quality-of-service/firewall/common-firewall-matchers-and-actions"
sidebar_position: 2
title: "常用防火墙匹配器与动作"
description: "RouterOS 的防火墙 filter、NAT、Mangle 和 RAW 表中通用的命令和规则：查看和重置规则计数器、显示或隐藏动态规则，以及规则中各匹配项的检查顺序。"
tags:
  - 'firewall'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/common-firewall-matchers-and-actions
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "常用防火墙匹配器与动作"
---

防火墙表 [filter](/docs/firewall-and-quality-of-service/firewall/filter)、[NAT](/docs/firewall-and-quality-of-service/firewall/nat)、[Mangle](/docs/firewall-and-quality-of-service/firewall/mangle) 和 [RAW](/docs/firewall-and-quality-of-service/firewall/raw) 有若干共同点。每条规则都会统计其匹配到的数据包。显示和重置这些计数器使用的是相同的命令。路由器按固定顺序检查规则的匹配条件。

本页示例使用 IPv4 filter 表。计数器命令在其他表以及 IPv6 防火墙中相同，例如 `/ip/firewall/nat/print stats` 或 `/ipv6/firewall/filter/print stats`。

## 查看规则计数器 {#view-the-rule-counters}

每条防火墙规则都会统计其匹配到的数据包和字节数。要查看计数器，请使用 `print stats`。该命令显示 `forward` 链中的静态规则：

```ros
/ip/firewall/filter/print stats static where chain=forward
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION                BYTES  PACKETS
;;; defconf: accept in ipsec policy
0 forward  accept                    0        0
;;; defconf: accept out ipsec policy
1 forward  accept                    0        0
;;; defconf: fasttrack
2 forward  fasttrack-connection  2 457       15
;;; defconf: accept established,related, untracked
3 forward  accept                2 457       15
;;; defconf: drop invalid
4 forward  drop                      0        0
;;; defconf: drop all from WAN not DSTNATed
5 forward  drop                    112        2
```

`PACKETS` 是该规则已匹配的数据包数量，`BYTES` 是这些数据包的总大小。每条规则上方的行是该规则的注释。

要查看特定规则的计数器，可按其注释进行选择。该命令显示注释中包含“drop invalid”的规则：

```ros
/ip/firewall/filter/print stats where comment~"drop invalid"
```

使用计数器检查新规则是否生效：发送该规则应当匹配的流量，然后查看其计数器。如果计数器不增长，说明该规则未匹配该流量，或者数据包未到达该规则：链中更早的规则已接受或丢弃这些数据包，或者由 [FastTrack](/docs/firewall-and-quality-of-service/connection-tracking#fasttrack) 处理该连接。在默认配置中，已建立的连接会在 `forward` 链开头被 FastTrack 处理并接受，因此其后的规则看不到这些连接的大部分数据包。

## 重置计数器 {#reset-the-counters}

要将一条或多条规则的计数器重置为零，请对 `find` 选中的规则使用 `reset-counters`。该命令会重置注释中包含 “WAN” 的规则：

```ros
/ip/firewall/filter/reset-counters [find comment~"WAN"]
```

要重置表中所有规则的计数器，请使用 `reset-counters-all`：

```ros
/ip/firewall/filter/reset-counters-all
```

这两个命令都只作用于单个表：`/ip/firewall/filter/reset-counters-all` 不会更改 NAT、mangle 和 RAW 规则的计数器。每个表都有各自的命令，例如 NAT 表：

```ros
/ip/firewall/nat/reset-counters-all
```

## 显示或隐藏动态规则 {#show-or-hide-dynamic-rules}

表中可以包含动态规则，以 `D` 标志标记。这些规则由路由器自行添加。例如，注释为 "special dummy rule to show fasttrack counters" 的规则：它不处理任何数据包，其计数器显示的是 FastTrack 所处理的流量。无法更改或删除该规则。

在 IPv4 表中，`print` 会列出静态规则和动态规则，`print all` 也是如此。要仅列出其中一种，请添加 `static` 或 `dynamic`：

```ros
/ip/firewall/filter/print dynamic
```

```text
Flags: D - DYNAMIC
0 D ;;; special dummy rule to show fasttrack counters
    chain=forward action=passthrough
```

`/ip/firewall/filter/print static` 仅列出配置中的规则。输出中的规则编号属于该命令所打印的列表，因此在 `print` 和 `print static` 之间会有所不同。在 IPv6 防火墙中，只有 NAT 表具有 `static` 和 `dynamic` 开关。IPv6 filter、mangle 和 RAW 表没有这些开关。

## 匹配项的顺序 {#order-of-the-matchers}

当规则的所有匹配条件都匹配时，该规则才会匹配数据包。路由器按固定顺序检查规则的各个匹配条件，该顺序与您编写它们的先后顺序无关。

对于自带计数或状态的匹配条件（如 `nth`、`limit` 和 `dst-limit`），顺序很重要：它们只能看到已通过其前面所有匹配条件的数据包。例如，在同时包含 `protocol=icmp` 和 `limit` 的规则中，只有 ICMP 数据包会消耗限额：`protocol` 匹配条件不在这些列表中，路由器会在 `limit` 之前检查它。在同时包含 `nth` 和 `limit` 的规则中，限制只统计 `nth` 已选中的数据包。超出限额的数据包不匹配该规则，由链中的下一条规则处理。`log` 排在最后：只有当数据包匹配规则的所有匹配条件时，规则才会写入日志条目。

### 适用于 IPv4 {#for-ipv4}

1. 源 MAC 地址
2. 入接口和出接口
3. 入接口列表和出接口列表
4. IP 范围
5. 地址类型
6. 地址列表
7. TTL
8. DSCP
9. 长度
10. TLS
11. IPv4 选项
12. 目标端口
13. 源端口
14. 任意端口
15. TCP 选项
16. TCP MSS
17. ICMP 代码
18. 入站优先级
19. 优先级
20. 数据包标记
21. Realm（路由表）
22. HotSpot
23. 连接标记
24. 连接状态
25. 连接 NAT 状态
26. 连接字节数
27. 连接限制
28. 连接速率
29. IPsec 策略
30. Helper
31. 字符串（content）
32. PSD
33. Layer7
34. 随机
35. Nth
36. PCC
37. 限制
38. 目标限制
39. 日志

### 适用于 IPv6 {#for-ipv6}

1. 地址类型
2. 地址列表
3. 源 MAC 地址
4. 入接口和出接口
5. 入接口列表和出接口列表
6. 跳数限制
7. DSCP
8. 长度
9. TLS
10. IPv6 头部
11. 目标端口
12. 源端口
13. 任意端口
14. TCP 选项
15. TCP MSS
16. ICMPv6 代码
17. 入站优先级
18. 优先级
19. 数据包标记
20. 连接标记
21. 连接状态
22. 连接 NAT 状态
23. 连接字节数
24. 连接限制
25. 连接速率
26. IPsec 策略
27. Helper
28. 字符串（content）
29. 随机
30. Nth
31. PCC
32. 限制
33. 目标限制
34. 日志

匹配器的属性在各表的 CLI 参考中说明，例如 [`/ip/firewall/filter`](/docs/firewall-and-quality-of-service/firewall/filter) 和 [`/ipv6/firewall/filter`](/docs/firewall-and-quality-of-service/firewall/filter)。
