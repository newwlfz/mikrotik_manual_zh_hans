---
sidebar_key: "firewall-and-quality-of-service/firewall/address-lists"
sidebar_position: 1
title: "地址列表"
description: "地址列表将 IP 地址、前缀、范围和 DNS 名称归入同一名称下，供防火墙规则使用。条目可以是静态条目、由带超时的规则添加的条目，或从名称解析得到的条目。"
tags:
  - 'address-lists'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/address-lists
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "地址列表"
---

地址列表是按名称命名的 IP 地址和前缀集合，对于 IPv4 还包括地址范围。Filter、NAT、mangle 和 raw 规则通过 `src-address-list` 和 `dst-address-list` 匹配地址列表，在名称前使用 `!` 可匹配不在列表中的所有地址。一条规则即可覆盖多个地址；修改列表（而非规则）即可更改其适用对象。

条目有三个来源：手动添加、防火墙规则通过 `add-src-to-address-list` 和 `add-dst-to-address-list` 动作添加，以及路由器解析你放入列表的 DNS 名称。IPv4 列表位于 `/ip/firewall/address-list`，IPv6 列表位于 `/ipv6/firewall/address-list`。两者相互独立，即使两个列表同名也是如此。

## 阻止来自地址列表中地址的流量 {#block-traffic-from-a-list-of-addresses}

丢弃所有来自 WAN 且目标地址为 `blocked` 列表中地址的数据包。`WAN` 是默认配置中包含 Internet 端口的接口列表：

```ros
/ip/firewall/address-list/add list=blocked address=203.0.113.0/24 \
    comment="Abuse reports"
/ip/firewall/address-list/add list=blocked address=198.51.100.7
/ip/firewall/raw/add chain=prerouting action=drop \
    in-interface-list=WAN src-address-list=blocked \
    comment="Drop traffic from blocked addresses"
```

```ros
[admin@MikroTik] > /ip/firewall/address-list/print where list=blocked
Columns: LIST, ADDRESS, CREATION-TIME
# LIST     ADDRESS         CREATION-TIME
;;; Abuse reports
0 blocked  203.0.113.0/24  2026-10-01 08:50:12
1 blocked  198.51.100.7    2026-10-01 08:50:12
```

`/ip/firewall/raw` 中的规则在 [连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking) 之前运行，因此该规则会丢弃经由 WAN 到达且来自这些地址的所有数据包：到路由器的新连接、到转发服务的新连接，以及 LAN 中主机向这些地址发起的连接的回复。若要阻止更多地址，请稍后将这些地址添加到列表中。

要一次添加多个条目，请在终端中粘贴几行 `add` 命令，或将这些命令放入 `.rsc` 文件并使用 `/import` 导入。`203.0.113.77/24` 和 `203.0.113.0/24` 为同一条目，因此第二次执行 `add` 会失败并返回 `failure: already have such entry`，导入也会在此处停止。

IPv6 地址应放入 IPv6 列表中，并在 `/ipv6/firewall/raw` 中使用相同的丢弃规则：

```ros
/ipv6/firewall/address-list/add list=blocked address=2001:db8:bad::/48
/ipv6/firewall/raw/add chain=prerouting action=drop \
    in-interface-list=WAN src-address-list=blocked \
    comment="Drop traffic from blocked addresses"
```

IPv6 主机可以在其 /64 内更改地址。对于 IPv6，请列出完整的前缀（/64 或更大），而不是单个地址。

## 根据名称允许动态地址访问 {#allow-access-from-a-dynamic-address-by-name}

远程办公室或家庭连接的地址通常会变化。将该连接的 DNS 名称放入列表，例如办公室路由器的 DDNS 名称，并允许 SSH 和 WinBox 从该名称访问（SSH 使用 TCP 端口 22，WinBox 使用 TCP 端口 8291）：

```ros
/ip/firewall/address-list/add list=trusted address=office.example.com \
    comment="Office router"
/ip/firewall/filter/add chain=input action=accept protocol=tcp \
    dst-port=22,8291 src-address-list=trusted \
    comment="Allow SSH and WinBox from trusted addresses" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

该规则应放在默认的 `drop all not coming from LAN` 规则之前。直接执行 `add` 会将其放在丢弃规则之后，从而永远不会匹配。

路由器解析该名称，并将地址作为动态条目添加，其注释为该名称：

```ros
[admin@MikroTik] > /ip/firewall/address-list/print where list=trusted
Flags: D - DYNAMIC
Columns: LIST, ADDRESS, CREATION-TIME
#   LIST     ADDRESS             CREATION-TIME
;;; Office router
4   trusted  office.example.com  2026-10-01 08:52:00
;;; office.example.com
5 D trusted  198.51.100.20       2026-10-01 08:52:00
```

当 DNS 记录过期时，路由器会重新解析该名称，并替换已变更的地址，使该规则跟随办公室地址的变化。

:::warning
该规则会向具有该名称所解析地址的每个主机开放 SSH 和 WinBox。使用仅由您控制的名称。访问取决于路由器的 DNS 服务器的响应，因此请使用您信任的 DNS 服务器，并保留 VPN 等其他访问方式。如果 `/ip/service` 通过 `available-from` 限制 WinBox 或 SSH，则该地址也必须在该处获准（参见 [限制可使用服务的地址](/docs/system-information-and-utilities/services#limit-who-can-use-a-service)）。
:::

## 阻止探测已关闭端口的主机 {#block-hosts-that-probe-a-closed-port}

尝试在您的 WAN 地址上连接 Telnet 的主机通常是在扫描安全防护薄弱的设备。将此类主机加入列表一天，并丢弃其全部流量，包括转发到 LAN 的服务的流量：

```ros
/ip/firewall/raw/add chain=prerouting action=add-src-to-address-list \
    in-interface-list=WAN protocol=tcp dst-port=23 \
    src-address-list=!trusted \
    address-list=port-scanners address-list-timeout=1d \
    comment="List hosts that probe the Telnet port"
/ip/firewall/raw/add chain=prerouting action=drop \
    in-interface-list=WAN src-address-list=port-scanners \
    comment="Drop listed hosts"
```

第一条规则将源地址添加到 `port-scanners`，并将数据包传递到下一条规则。此后，第二条规则将丢弃该主机发出的每个数据包，直到超时结束。每次新的探测都会将超时重置为一天。

一个数据包就足以将源地址列入列表，且数据包的源地址可以伪造。将所依赖的地址（例如 DNS 服务器、VPN 对端和办公室地址）纳入上一节的 `trusted` 列表：`src-address-list=!trusted` 使第一条规则跳过这些地址。

```ros
[admin@MikroTik] > /ip/firewall/address-list/print where list=port-scanners
Flags: D - DYNAMIC
Columns: LIST, ADDRESS, CREATION-TIME, TIMEOUT
#   LIST           ADDRESS        CREATION-TIME        TIMEOUT
2 D port-scanners  198.51.100.23  2026-10-01 08:50:30  23h59m55s
```

带超时的条目为动态条目（`D`）：不会保存在配置中，重启后即被清除。扫描器会再次出现，列表将再次填满。`address-list-timeout=none-static` 可在重启后保留条目，但列表将随每个扫描器不断增大，直到删除条目为止，且每个新条目都会更改已保存的配置。

对于仅在多次尝试后才将主机加入列表的规则，请参阅 [SSH 暴力破解防护](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention) 和 [端口敲门](/docs/firewall-and-quality-of-service/user-guides/port-knocking)，后者仅在一系列秘密的连接尝试后才打开端口。

## 查看、移除和导出条目 {#view-remove-and-export-entries}

显示列表，或仅统计其条目数：

```ros
/ip/firewall/address-list/print where list=port-scanners
/ip/firewall/address-list/print count-only where list=port-scanners
```

移除单个条目：

```ros
/ip/firewall/address-list
remove [find list=port-scanners address=198.51.100.23]
```

要将列表复制到另一台路由器，请将其导出到文件。将 `file=` 写在 `where` 之前，因为 `where` 会把命令行剩余部分作为条件。如果 `file=` 写在其后，导出内容只会打印到终端，而不会写入文件。

```ros
/ip/firewall/address-list/export file=blocked where list=blocked
```

文件 `blocked.rsc` 包含该列表的静态条目。动态条目不会被导出。

```ros
/ip firewall address-list
add address=203.0.113.0/24 comment="Abuse reports" disabled=no dynamic=no \
    list=blocked
add address=198.51.100.7 disabled=no dynamic=no list=blocked
```

使用 WinBox 中的 **Files**（参见 [在 WinBox 中管理文件](/docs/system-information-and-utilities/files#manage-files-in-winbox)）或使用 `scp`，将该文件复制到另一台路由器，然后导入：

```ros
/import blocked.rsc
```

该文件仅包含条目：同时在另一台路由器上添加 drop 规则。导入在遇到列表中已存在的首个地址时停止，并显示 `failure: already have such entry`。以后如需更新另一台路由器上的列表，先删除其条目（该列表不包含 DNS 名称），然后导入新文件：

```ros
/ip/firewall/address-list/remove [find list=blocked]
/import blocked.rsc
```

要清空包含 DNS 名称的列表，请分两步删除：

```ros
/ip/firewall/address-list/remove [find list=trusted !dynamic]
/ip/firewall/address-list/remove [find list=trusted]
```

第一条命令删除静态条目；删除名称时，还会删除其解析到的地址。第二条命令删除规则添加的动态条目。单条 `remove [find list=trusted]` 命令同样会选中该名称的地址，并在名称删除后因 `no such item` 而停止。

## 条目的行为 {#how-entries-behave}

### 静态条目和动态条目 {#static-and-dynamic-entries}

| 条目的创建方式 | 标志 | 是否保存到配置和导出 | 重启后 |
| :-- | :-- | :-- | :-- |
| 不带 `timeout` 的 `add` | | 是 | 保留 |
| 带 `address-list-timeout=none-static` 的规则 | | 是 | 保留 |
| 带 `timeout` 或 `dynamic=yes` 的 `add` | `D` | 否 | 消失 |
| 带时间值或 `address-list-timeout=none-dynamic` 的规则 | `D` | 否 | 消失 |
| 从 DNS 名称解析的地址 | `D` | 否，名称条目会保存 | 名称条目保留 |

静态条目在重启后仍保留其 `creation-time`。DNS 和 DHCP Server 添加的条目也是动态条目。

### Timeouts

最长超时时间为 `35w3d13h13m56s`。设置更长的值会返回错误 `value of timeout is out of range (00:00:00 .. 35w3d13:13:56)`。

若规则匹配的地址已在列表中，则重置该条目的超时时间。若该地址已是列表中的静态条目，则该条目保持静态且不设置超时时间。

### 地址、前缀和范围 {#addresses-prefixes-and-ranges}

- 带有前缀长度的地址按其网络地址存储：`203.0.113.77/24` 转换为 `203.0.113.0/24`。
- 恰好对应一个前缀的 IPv4 地址范围按该前缀存储：`198.51.100.0-198.51.100.255` 转换为 `198.51.100.0/24`。其他范围保持为范围，例如 `198.51.100.10-198.51.100.20`。
- 已存在于列表中的条目将被拒绝，并返回 `failure: already have such entry`。重叠条目会被接受，例如 /24 前缀与其内部的地址。
- IPv6 列表接受地址和前缀，但不接受范围：`failure: 2001:db8::1-2001:db8::5 is not a valid dns name`。未指定前缀长度的 IPv6 地址按 /128 存储。

:::note
任何无效地址都会存储为 DNS 名称，且不会返回错误。简写范围（例如 `203.0.113.1-254`）会转换为一个永远无法解析的名称，该条目不会匹配任何地址。范围须完整书写：`203.0.113.1-203.0.113.254`。
:::

### 域名 {#domain-names}

- 路由器使用自身的 DNS 设置（`/ip/dns`）解析名称，并为每个应答地址添加一个动态条目，注释中填写该名称。IPv4 列表获取 A 记录，IPv6 列表获取 AAAA 记录。
- 动态条目不显示超时时间。DNS 记录过期后，路由器会再次解析该名称：发生变化的地址将被替换，其他地址保持不变。
- 列表保存路由器 DNS 服务器返回的内容。过滤 DNS 服务器对某个名称返回 `0.0.0.0` 时，列表中将包含 `0.0.0.0`。向其他 DNS 服务器查询的设备可能获取同一名称的其他地址。
- 由 CDN 提供服务或使用轮询 DNS 的名称在每次查询时可能返回不同的地址，因此根据名称构建的列表可能遗漏设备使用的地址。当设备将路由器用作 DNS 服务器时，带有 `address-list` 的静态 DNS `FWD` 条目会恰好添加路由器返回给设备的地址（参见[在防火墙规则中使用域名](/docs/network-management/dns#use-domain-names-in-firewall-rules)）。
- 包含名称的条目会在 `ADDRESS` 中显示该名称。名称可解析时，其后会出现注释为该名称的动态条目。名称条目没有这些动态条目即表示无法解析；简写范围转换为名称后正是这种情况。
- 删除名称条目会同时删除其解析得到的地址。

## 其他添加条目的功能 {#other-features-that-add-entries}

- DNS：带有 `address-list` 的静态 DNS 条目会添加路由器为该名称应答的地址，请参阅[在防火墙规则中使用域名](/docs/network-management/dns#use-domain-names-in-firewall-rules)。
- DHCP Server：服务器或租约上的 `address-lists` 会添加已绑定租约的地址，请参阅[`/ip/dhcp-server`](/docs/cli-reference/ip/dhcp-server)和[`/ip/dhcp-server/lease`](/docs/cli-reference/ip/dhcp-server/lease)。
- IPv6 地址池：IPv6 地址池上的 `address-lists` 会将地址池前缀添加到选定的 IPv6 防火墙地址列表中。对于设置了 `from-pool` 的地址池，仅当获取到该地址池时才会添加前缀，请参阅[`/ipv6/pool`](/docs/cli-reference/ipv6/pool)。
- PPP：PPP 配置文件中的 `address-list` 会添加服务器分配的地址或客户端收到的地址，请参阅 [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)。

有关所有参数，请参阅 [`/ip/firewall/address-list`](/docs/cli-reference/ip/firewall/address-list) 和 [`/ipv6/firewall/address-list`](/docs/cli-reference/ipv6/firewall/address-list) 的 CLI 参考。
