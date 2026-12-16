---
title: "Address lists"
description: 'Address lists group IP addresses, prefixes, ranges and DNS names under one name for firewall rules. Entries can be static, added by rules with a timeout, or resolved from names.'
tags:
  - 'address-lists'
source: https://manual.mikrotik.com/docs/7.25/firewall-and-quality-of-service/firewall/address-lists
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T04:34:40.398Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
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

## View, remove and export entries

Show a list, or only count its entries:

```ros
/ip/firewall/address-list/print where list=port-scanners
/ip/firewall/address-list/print count-only where list=port-scanners
```

Remove one entry:

```ros
/ip/firewall/address-list
remove [find list=port-scanners address=198.51.100.23]
```

To copy a list to another router, export it to a file. Write `file=` before `where`, because `where` takes the rest of the command line as its condition. With `file=` after it, the export prints to the terminal and writes no file.

```ros
/ip/firewall/address-list/export file=blocked where list=blocked
```

The file `blocked.rsc` holds the static entries of the list. Dynamic entries are not exported.

```ros
/ip firewall address-list
add address=203.0.113.0/24 comment="Abuse reports" disabled=no dynamic=no \
    list=blocked
add address=198.51.100.7 disabled=no dynamic=no list=blocked
```

Copy the file to the other router, with **Files** in WinBox (see [Manage files in WinBox](/docs/system-information-and-utilities/files#manage-files-in-winbox)) or with `scp`, and import it:

```ros
/import blocked.rsc
```

The file holds only the entries: add the drop rule on the other router as well. The import stops at the first address that is already in the list, with `failure: already have such entry`. To update the list on the other router later, remove its entries first (the list holds no DNS names) and import the new file:

```ros
/ip/firewall/address-list/remove [find list=blocked]
/import blocked.rsc
```

To empty a list that holds a DNS name, remove it in two steps:

```ros
/ip/firewall/address-list/remove [find list=trusted !dynamic]
/ip/firewall/address-list/remove [find list=trusted]
```

The first command removes the static entries; removing the name also removes the addresses it resolved to. The second removes the dynamic entries that rules added. A single `remove [find list=trusted]` also selects the name's addresses, and it stops with `no such item` after the name is gone.

## How entries behave

### Static and dynamic entries

| How the entry is created | Flag | Saved in the configuration and export | After a reboot |
| :-- | :-- | :-- | :-- |
| `add` without `timeout` | | Yes | Kept |
| A rule with `address-list-timeout=none-static` | | Yes | Kept |
| `add` with `timeout` or `dynamic=yes` | `D` | No | Gone |
| A rule with a time or `address-list-timeout=none-dynamic` | `D` | No | Gone |
| An address resolved from a DNS name | `D` | No, the name entry is | The name entry is kept |

Static entries keep their `creation-time` after a reboot. The entries that DNS and the DHCP server add are dynamic too.

### Timeouts

The longest timeout is `35w3d13h13m56s`. A longer one fails with `value of timeout is out of range (00:00:00 .. 35w3d13:13:56)`.

When a rule matches an address that is already in the list, it resets the entry's timeout. When the address is already a static entry in that list, the entry stays static and gets no timeout.

### Addresses, prefixes and ranges

- An address with a prefix length is stored as its network: `203.0.113.77/24` becomes `203.0.113.0/24`.
- An IPv4 range that is exactly one prefix is stored as that prefix: `198.51.100.0-198.51.100.255` becomes `198.51.100.0/24`. Other ranges stay ranges, for example `198.51.100.10-198.51.100.20`.
- An entry that is already in the list is refused with `failure: already have such entry`. Overlapping entries are accepted, for example a /24 and an address inside it.
- IPv6 lists take addresses and prefixes, but no ranges: `failure: 2001:db8::1-2001:db8::5 is not a valid dns name`. An IPv6 address without a prefix length is stored as a /128.

:::note
Anything that is not a valid address is stored as a DNS name, without an error. A range written in short form, such as `203.0.113.1-254`, becomes a name that never resolves, and the entry matches nothing. Write ranges in full: `203.0.113.1-203.0.113.254`.
:::

### Domain names

- The router resolves the name with its own DNS settings (`/ip/dns`) and adds one dynamic entry for each address in the answer, with the name as the comment. IPv4 lists get the A records, IPv6 lists the AAAA records.
- The dynamic entries show no timeout. When the DNS record expires, the router resolves the name again: addresses that changed are replaced, the others stay.
- The list holds whatever the router's DNS server answers. A filtering DNS server that answers `0.0.0.0` for a name puts `0.0.0.0` in the list. A device that asks another DNS server can get other addresses for the same name.
- Names served by CDNs or by round-robin DNS can return different addresses on each query, so a list built from the name can miss addresses that devices use. When the devices use the router as their DNS server, a static DNS `FWD` entry with `address-list` adds exactly the addresses the router answers them (see [Use domain names in firewall rules](/docs/network-management/dns#use-domain-names-in-firewall-rules)).
- An entry that holds a name shows the name in `ADDRESS`. When the name resolves, dynamic entries with the name as their comment follow it. A name entry without them does not resolve, which is how a short range that became a name shows up.
- Removing the name entry removes the addresses it resolved to.

## Other features that add entries

- DNS: a static DNS entry with `address-list` adds the addresses the router answers for the name, see [Use domain names in firewall rules](/docs/network-management/dns#use-domain-names-in-firewall-rules).
- DHCP server: `address-lists` on the server or on a lease adds the address of a bound lease, see [`/ip/dhcp-server`](/docs/cli-reference/ip/dhcp-server) and [`/ip/dhcp-server/lease`](/docs/cli-reference/ip/dhcp-server/lease).
- PPP: `address-list` in a PPP profile adds the address the server assigns or the client receives, see [User profiles](/docs/authentication-authorization-accounting/ppp-aaa#user-profiles).

For all parameters, see the CLI reference for [`/ip/firewall/address-list`](/docs/cli-reference/ip/firewall/address-list) and [`/ipv6/firewall/address-list`](/docs/cli-reference/ipv6/firewall/address-list).
