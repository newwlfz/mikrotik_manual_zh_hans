---
sidebar_key: "network-management/dns"
sidebar_position: 3
title: "DNS"
description: "RouterOS DNS 解析器：将路由器用作网络的 DNS 服务器，检查并排查其故障，添加本地名称，将域发送到其他服务器，在防火墙中使用域名，使用 adlists 拦截广告，使用 DNS over HTTPS，并在网络之间中继 mDNS。"
tags:
  - 'dns'
  - 'doh'
  - 'adlist'
  - 'mdns'
source: https://manual.mikrotik.com/docs/network-management/dns
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

RouterOS 带有缓存 DNS 解析器。路由器使用它进行自身的查询，它也可以作为网络中设备的 DNS 服务器：它向上游 DNS 服务器（例如 ISP 的 DNS 服务器）发起查询，并将应答保存在缓存中。

在默认配置下，该功能已经可用，无需做任何更改。以下各节介绍配置方法、如何检查，以及本地名称和广告拦截等额外任务。这些额外功能仅对将路由器用作 DNS 服务器的设备生效：通过 DHCP 获得其他 DNS 服务器（例如 1.1.1.1）的设备，会绕过路由器的静态条目和广告列表。

## 将路由器用作网络的 DNS 服务器 {#use-the-router-as-the-dns-server-for-your-network}

默认配置已经完成此设置。如需自行配置：

1. 允许路由器应答网络中的设备：

   ```ros
   /ip/dns/set allow-remote-requests=yes
   ```

2. 将路由器地址作为 DNS 服务器提供给 DHCP 客户端：在 `/ip/dhcp-server/network` 中设置 `dns-server`，例如设为 192.168.88.1（请参阅 [DHCP server](/docs/network-management/dhcp/server)）。

路由器从其他服务获取上游服务器，例如通过 WAN 端口上的 DHCP 客户端从 ISP 获取。这些服务器在 `/ip/dns/print` 中显示为 `dynamic-servers`。要使用其他上游服务器，请在 `servers` 中设置它们。路由器会先尝试这些服务器，再尝试动态服务器：

```ros
/ip/dns/set servers=1.1.1.1,9.9.9.9
```

启用 `allow-remote-requests=yes` 后，路由器会在其所有地址的 UDP 和 TCP 端口 53 上应答 DNS 查询。默认防火墙会丢弃来自互联网的这类查询。如果使用自己的防火墙规则，也请丢弃这些查询，以免路由器成为互联网上任何人都能使用的开放解析器：

```ros
/ip/firewall/filter/add chain=input in-interface-list=WAN protocol=udp dst-port=53 action=drop comment="drop DNS from WAN"
/ip/firewall/filter/add chain=input in-interface-list=WAN protocol=tcp dst-port=53 action=drop comment="drop DNS from WAN"
```

## 检查与故障排除 {#check-and-troubleshoot}

要在路由器本身上测试名称：

```ros
:put [:resolve mikrotik.com]
```

要在网络中的计算机上测试路由器作为 DNS 服务器的功能，可直接向其发起查询，例如使用 `nslookup mikrotik.com 192.168.88.1`。

DNS 服务器的应答带有状态：

- `NOERROR`：名称存在。当名称没有所请求类型的记录时，应答仍可能不包含任何记录。
- `NXDOMAIN`：名称不存在。
- `SERVFAIL`：路由器无法获得应答，例如因为没有上游服务器及时应答。

路由器会按照应答的生存时间（TTL）将其保存在缓存中。要查看缓存的应答，或在更改后清空缓存：

```ros
/ip/dns/cache/print
/ip/dns/cache/flush
```

路由器会在 `dns` 主题中记录 DNS 错误，例如有关 DoH 服务器或 adlist 导入的错误：

```ros
/log/print where topics~"dns"
```

如果设备完全得不到应答，请检查 `allow-remote-requests` 和防火墙规则。如果名称解析为 `0.0.0.0`，则 adlist 阻止了它，可能是在路由器上，也可能是在上游服务器上。

## 本地名称 {#local-names}

静态条目由路由器自身应答名称查询，例如用于网络中的设备：

```ros
[admin@MikroTik] > /ip/dns/static/add name=nas.lan address=192.168.88.20
[admin@MikroTik] > /ip/dns/static/add name=printer.lan address=192.168.88.21
[admin@MikroTik] > /ip/dns/static/add name=example.lan address=192.168.88.30 match-subdomain=yes
[admin@MikroTik] > /ip/dns/static/print
Columns: NAME, TYPE, ADDRESS, TTL
# NAME         TYPE  ADDRESS        TTL
0 nas.lan      A     192.168.88.20  1d
1 printer.lan  A     192.168.88.21  1d
2 example.lan  A     192.168.88.30  1d
```

- IPv6 地址会生成 AAAA 条目。
- 路由器还会为这些地址应答反向查询（PTR）。
- 设置 `match-subdomain=yes` 后，条目会同时应答该名称及其下所有名称，例如 `www.example.lan`。

当 `add-dns-entries` 设置开启时，DHCP Server 和 IP 邻居发现会自动添加静态条目，并标记为 `D`（动态）。请参阅 [DHCP Server](/docs/network-management/dhcp/server) 和 [`/ip/neighbor/discovery-settings`](/docs/cli-reference/ip/neighbor/discovery-settings)。

## 将域名发送到另一台 DNS 服务器 {#send-a-domain-to-another-dns-server}

`FWD` 条目会将针对某个名称的查询发送到另一台 DNS 服务器，而不是常规上游服务器；例如，将公司网络的名称发送到公司的 DNS 服务器：

```ros
/ip/dns/static/add name=corp.example.com type=FWD forward-to=10.0.0.53 match-subdomain=yes
```

`forward-to` 接受 IP 地址、DNS 名称或转发器的名称。如果没有 `forward-to`，`FWD` 条目会将查询发送到常规上游服务器。

转发器是用于 `FWD` 条目的 DNS 和 DoH 服务器命名组。路由器会依次将每个查询发送到该组中的下一台服务器：

```ros
/ip/dns/forwarders/add name=branch dns-servers=10.1.0.53,10.1.1.53
/ip/dns/static/add name=branch.example.com type=FWD forward-to=branch match-subdomain=yes
```

路由器不会跳过转发器中已停止响应的服务器：发往该服务器的查询会失败。只添加能正常工作的服务器。

## 在防火墙规则中使用域名 {#use-domain-names-in-firewall-rules}

使用 `address-list` 时，路由器会将某个条目所解析出的地址添加到防火墙地址列表中。对于 `FWD` 条目，这些地址来自上游响应：

```ros
/ip/dns/static/add name=example.com type=FWD address-list=example-com match-subdomain=yes
```

当网络中的设备通过路由器查询 `example.com` 后，该列表将包含响应中的地址：

```ros
[admin@MikroTik] > /ip/firewall/address-list/print where list=example-com
Flags: D - DYNAMIC
Columns: LIST, ADDRESS, CREATION-TIME
#   LIST         ADDRESS        CREATION-TIME
;;; created for example.com.
0 D example-com  198.51.100.10  2026-09-24 12:32:52
;;; created for example.com.
1 D example-com  198.51.100.11  2026-09-24 12:32:52
```

在防火墙规则或 Mangle 规则中使用该列表，以便以不同方式路由某个域的流量（参见[策略路由](/docs/user-guides/routing-and-networking-protocols/policy-routing)）。当应答的 TTL 加上 `/ip/dns` 中的 `address-list-extra-time` 已到期时，路由器会删除该条目。只有设备的查询会添加条目。路由器自身的查询（例如使用 `:resolve`）不会添加条目。

## 使用 adlist 拦截广告 {#block-ads-with-adlists}

adlist 是一份域名列表，例如广告和跟踪服务器的域名，路由器会拦截这些域名。对于这些名称，它用 `0.0.0.0` 应答 A 查询，用 `::` 应答 AAAA 查询，因此设备无法访问它们。

路由器会将 adlist 保存在 DNS 缓存中，因此在添加列表前，请提高 `cache-size`。约 75 000 个名称的列表需要约 6 MiB；该示例也为常规缓存留出了空间：

```ros
[admin@MikroTik] > /ip/dns/set cache-size=16384
[admin@MikroTik] > /ip/dns/adlist/add url=https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
[admin@MikroTik] > /ip/dns/adlist/print
0  url="https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts"
   match-count=0 name-count=76524
```

`name-count` 显示路由器导入了多少个名称，`match-count` 显示该列表拦截了多少次查询。

当缓存过小时，路由器会停止导入，并记录日志 `adlist read: max cache size reached`。事后再调大 `cache-size` 并不会补全该列表。请删除该 adlist 并重新添加。

adlist 也可以是路由器上的文件，每行一个名称，采用 hosts 文件格式或纯名称：

```ros
/file/add name=adlist.txt contents="0.0.0.0 ads.example.net\ntracker.example.net\n"
/ip/dns/adlist/add file=adlist.txt
```

要停止拦截某个名称，请为其添加一条 `FWD` 条目。路由器随后会将该名称的查询发往上游服务器：

```ros
/ip/dns/static/add name=ads.example.net type=FWD
```

要暂时停止所有 adlist（例如停止 10 分钟）：

```ros
/ip/dns/adlist/pause duration=10m
```

[Video: Adlist setup](https://youtube.com/watch?v=RMJnjyAOfLI)

## DNS over HTTPS

使用 DNS over HTTPS（DoH）时，路由器会通过 HTTPS 将其上游查询加密后发送到一台 DoH 服务器：

```ros
/ip/dns/set use-doh-server=https://cloudflare-dns.com/dns-query verify-doh-cert=yes
```

保留 `servers` 或 `dynamic-servers`，或为 DoH 服务器的主机名添加静态条目：路由器会通过其常规 DNS 服务器查找该名称。当 `verify-doh-cert=yes` 时，路由器会使用内置信任库和 `/certificate` 中的证书来校验服务器证书（请参阅[证书](/docs/authentication-authorization-accounting/certificates#built-in-trust-store-authorities)）。

某些 DoH 服务需要 HTTP/2，而只有 ARM64 和 x86 设备（包括 CHR）支持该协议：

- Cloudflare、Control D、Google、NextDNS 和 OpenDNS 可在所有设备上使用。
- Mullvad、Quad9 和 UncensoredDNS 仅在 ARM64 和 x86 设备上可用。

设置 DoH 服务器后，路由器会将所有上游查询发送到该服务器，而不会回退到常规 DNS 服务器。当无法访问 DoH 服务器时，设备会收到 `SERVFAIL`。`FWD` 条目仍使用其自身的服务器。

[Video: DoH setup](https://youtube.com/watch?v=w4erB0VzyIE)

## 更多记录类型和正则表达式 {#more-record-types-and-regular-expressions}

静态条目也可以包含其他记录类型：

- `CNAME` 为名称提供别名。路由器会连同目标的地址一起应答，该地址可以来自静态条目，也可以来自上游：`/ip/dns/static/add name=files.lan type=CNAME cname=nas.lan`。
- `NXDOMAIN` 使名称不存在，对所有记录类型均如此：`/ip/dns/static/add name=tracker.example.com type=NXDOMAIN`。
- `MX` 指定域名的邮件服务器：`/ip/dns/static/add name=lan type=MX mx-exchange=mail.lan mx-preference=10`。
- `TXT` 保存文本：`/ip/dns/static/add name=lan type=TXT text="managed by RouterOS"`。

要用一个条目匹配多个名称，请改用正则表达式代替 `name`：

```ros
/ip/dns/static/add regexp="^host[0-9]+\\.lan\$" address=192.168.88.40
```

路由器会以小写形式将表达式与名称进行匹配，因此请以小写形式书写。在命令行中，反斜杠写作 `\\`，`$` 写作 `\$`：上面的条目存储为 `^host[0-9]+\.lan$`。

每个名称和记录类型只创建一个条目。当多个条目匹配同一个名称时，例如一个带 `match-subdomain=yes` 的条目和一个针对其下级名称的条目，列表的顺序并不决定由哪一个进行应答。

由 DHCP Server 或邻居发现添加的动态条目遵循更严格的规则。每个名称和记录类型只创建一个条目。若两个客户端或邻居产生相同的名称，则保留先创建的条目，跳过后续条目。冲突会记录到 `dhcp,debug` 或 `discover,debug` 主题的日志中。当创建该条目的租约或邻居消失时，该条目会被移除，随后具有相同名称的其他来源可以重新创建它。具有相同名称和类型的手动条目会被接受，其地址会一并返回，但不推荐使用这种配置。

## mDNS repeater

组播 DNS（mDNS）让设备在本地网络中相互发现，例如打印机（AirPrint）、媒体播放器（AirPlay、Chromecast）和智能家居设备。mDNS 仅在单个网络内传播。mDNS 中继会在您列出的接口之间转发它，因此不同网络或 VLAN 中的设备可以相互发现：

```ros
/ip/dns/set mdns-repeat-ifaces=bridge,vlan20
```

使用承载组播的接口，例如 Ethernet、VLAN、网桥或 EoIP 接口。中继会为每个列出的网络增加组播流量。

路由器自身接收 mDNS 数据包，因此这些数据包会经过防火墙的 input 链。默认防火墙会在 `LAN` 接口列表中的接口上接受它们。如果您的 input 规则在某个列出的接口上丢弃 UDP 端口 5353，例如不在 `LAN` 中的 VLAN，请在丢弃流量的规则之前添加以下规则：

```ros
/ip/firewall/filter/add chain=input protocol=udp dst-port=5353 action=accept comment="accept mDNS"
```

## 技术细节 {#technical-details}

### 路由器如何应答查询 {#how-the-router-answers-a-query}

路由器的应答取决于该名称存在的条目：

| 名称对应的条目 | 应答 |
| :-- | :-- |
| 无 | 来自缓存或上游服务器。 |
| 静态条目，例如 A | 来自该条目，按其记录类型。其他记录类型来自上游；当上游没有相应记录时，路由器返回不带记录的 `NOERROR`。 |
| 名称在 adlist 中 | A 返回 `0.0.0.0`，AAAA 返回 `::`，即使存在静态 A 或 AAAA 条目也是如此。其他记录类型来自上游。 |
| `FWD` 条目 | 来自 `forward-to` 服务器，或来自上游服务器。adlist 不适用。 |
| `FWD` 和 A 条目 | 来自 A 条目。 |
| `NXDOMAIN` 条目 | 所有记录类型均返回 `NXDOMAIN`。 |

名称按小写进行匹配。缓存使用剩余 TTL 应答。

### 上游服务器 {#upstream-servers}

- 路由器会先按顺序尝试静态 `servers`，然后尝试 `dynamic-servers`，例如 DHCP Client 在 `use-peer-dns=yes` 时提供的服务器。
- 路由器会等待 `query-server-timeout` 时间以获得应答，然后再尝试下一个服务器。当某个服务器应答后，路由器会在后续查询中继续使用它。
- 如果在 `query-total-timeout` 内没有服务器应答，设备会得到 `SERVFAIL`。
- 当有 `max-concurrent-queries` 个查询正在等待上游应答时，路由器会丢弃新查询（包括它本可从缓存中应答的查询），直到其中一个等待中的查询完成。
- `/ip/dns` 中的更改会立即生效。此时到达的查询可能得不到应答，设备会再次发送该查询。缓存会保留。

### Cache

- `cache-max-ttl` 限制上游应答的 TTL。静态条目使用各自的 `ttl`，默认 1 天。
- Adlist 会计入 `cache-size`：每个名称约需 75 字节。
- `/ip/dns/cache` 列出路由器给出的应答。`/ip/dns/cache/all` 还会列出它保存的其他记录，例如静态条目的 PTR 记录。正则表达式条目没有 PTR 记录。

### Adlists

- 每行包含一个名称，单独出现或跟在地址（`0.0.0.0`、`127.0.0.1` 或 `::1`）之后，与 hosts 文件格式相同。以 `#` 开头的行及行尾为注释。名称必须为小写，且不支持 `*.example.com` 等通配符。
- 仅拦截所列出的名称，不拦截其下级名称。被拦截的应答 TTL 为 2 秒。
- 禁用 adlist 不会释放其名称占用的缓存内存；这些名称仍计入 `cache-size`。只有移除该列表才会释放内存。
- 路由器会验证 HTTPS adlist URL 的证书（`ssl-verify=yes`）。对于使用自签名证书的服务器，请将其 CA 证书导入 `/certificate`，或设置 `ssl-verify=no`。
- 路由器每 4 小时检查所有列表是否有变更；`/ip/dns/adlist/reload` 可立即检查。路由器将列表保存在其磁盘上。
- 一台路由器最多可拥有 64 个 adlist。

### DNS over HTTPS

- 路由器保持一条到 DoH 服务器的 HTTPS 连接（TCP 端口 443），并通过该连接发送所有查询。
- 在 ARM64 和 x86 设备上，当服务器支持时，路由器使用 HTTP/2。其他设备使用 HTTP/1.1。
- DoH 错误记录在 `dns` 主题中，例如 `DoH server connection error: timeout connecting`。

### Forwarders

- 转发器的服务器在 `dns-servers` 和 `doh-servers` 之间轮流处理，每次处理一个查询。发往不应答服务器的查询会在 `query-total-timeout` 后失败。
- 对于转发器，`verify-doh-cert` 默认开启，这一点与 `/ip/dns` 中不同。

### VRF

- 解析器会应答 `vrf` 中所设 VRF 内的设备，默认为 `main`。其他 VRF 中的设备不会得到应答。
- 上游服务器通过主路由表访问。要访问另一个 VRF 中的服务器，请将其写为 `address@vrf`，例如 `servers=10.0.0.1@vrf1`。

### mDNS repeater

- 路由器会中继 IPv4 mDNS（UDP 端口 5353 发往 224.0.0.251），并在其他接口上以自身地址发送这些数据包。IPv6 mDNS（ff02::fb）不会中继。
- WireGuard 等三层隧道不承载组播，因此无法通过它们中继 mDNS。

有关所有属性，请参阅 CLI 参考中的 [`/ip/dns`](/docs/network-management/dns)、[`/ip/dns/static`](/docs/cli-reference/ip/dns/static)、[`/ip/dns/adlist`](/docs/cli-reference/ip/dns/adlist) 和 [`/ip/dns/forwarders`](/docs/cli-reference/ip/dns/forwarders)。
