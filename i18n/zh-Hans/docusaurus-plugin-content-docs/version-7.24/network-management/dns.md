---
title: "DNS"
description: "本页介绍 MikroTik RouterOS 中的 DNS 功能，说明如何将路由器配置为 DNS 缓存或主服务器，并提供远程请求、缓存策略和动态服务器集成等选项。页面还详细介绍了缓存大小、TTL 设置和 DNS over HTTPS（DoH）支持等配置属性。"
tags:
  - 'dns'
  - 'doh'
  - 'adlist'
source: https://manual.mikrotik.com/docs/7.24/network-management/dns
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-17T01:42:01.054Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 简介 {#introduction}

域名系统（DNS）通常指互联网的电话簿。换言之，DNS 是一个数据库，它将字符串（称为主机名）关联到特定的 IP 地址，例如将 [mikrotik.com](https://mikrotik.com) 关联到 159.148.172.205 或 2a02:610:7501:2000::205

启用 DNS 功能的 MikroTik 路由器可被设置为任何兼容 DNS 的客户端的 DNS 缓存。此外，还可以在 MikroTik 路由器的 DHCP 服务器设置中，将其指定为主 DNS 服务器。启用远程请求后，MikroTik 路由器会在端口 53 上响应 TCP 和 UDP DNS 请求。

当同时设置静态服务器和动态服务器时，优先使用静态服务器条目，但这并不表示始终会使用静态服务器（例如，先前从动态服务器收到查询，但之后才添加静态服务器，此时会优先使用动态条目）。

:::tip
使用 DNS 服务器的 *allow-remote-requests* 时，请确保仅允许已知主机通过 TCP 和 UDP 协议访问您服务器的端口 53。
:::

在局域网中管理 DNS 功能有几种方式：使用公共 DNS、将路由器用作缓存，或不干预 DNS 配置。以如下拓扑为例：互联网服务提供商（ISP）→ 网关（GW）→ 局域网（LAN）。GW 是基于 RouterOS 的设备，采用默认配置：

- 不在“GW”的 DHCP Server 网络配置中配置任何 DNS 服务器：设备会将从 `ISP` 收到的 DNS 服务器 IP 地址配置转发给 `LAN` 设备。
- 在“GW”的 DHCP Server 网络配置中配置 DNS 服务器：设备会将已配置的 DNS 服务器提供给 `LAN` 设备（还必须启用“/ip/dns/set allow-remote-requests=yes”）。
- 在“GW”的 DHCP Server 网络配置中的 DNS 服务器下配置“dns-none”：设备不会将任何 **动态** DNS 服务器转发给 `LAN` 设备。

### DNS 配置 {#dns-configuration}

DNS 功能用于为路由器自身以及连接到它的客户端提供域名解析。

| 属性 | 说明 |
| :-- | :-- |
| **allow-remote-requests** (*yes* \| *no*; Default: **no**) | 指定是否允许将路由器用作远程客户端的 DNS 缓存。否则，只有路由器本身会使用 DNS 配置。 |
| **address-list-extra-time** *(time; Default: **0s**)* | 创建地址列表条目时额外增加到 TTL 的时长。 |
| **cache-max-ttl** (*time*; Default: **1w**) | 缓存记录的最大生存时间。换言之，缓存记录在超过 cache-max-TTL 时长后将无条件过期。从 DNS 服务器收到的较短 TTL 仍会被遵循。 |
| **cache-size** (*integer[64..4294967295]*; Default: **2048**) | 指定 DNS 缓存的大小，单位为 KiB。 |
| **max-concurrent-queries** (*integer*; Default: **100**) | 指定允许的并发查询数。 |
| **max-concurrent-tcp-sessions** (*integer*; Default: **20**) | 指定允许的并发 TCP 会话数。 |
| **max-udp-packet-size** (*integer [50..65507]*; Default: **4096**) | 允许的 UDP 数据包的最大大小。 |
| **mdns-repeat-ifaces** (*list of interfaces*; Default: ) | 此列表中的接口一旦收到 mDNS 数据包，就会将其转发到该列表中的所有其他接口。仅支持 IPv4。 |
| **query-server-timeout** (*time*; Default: **2s**) | 指定等待服务器返回查询响应的时长。 |
| **query-total-timeout** (*time*; Default: **10s**) | 指定等待查询响应的总时长。注意，配置此设置时必须考虑“query-server-timeout”以及所使用的 DNS 服务器数量。 |
| **servers** (*list of IPv4/IPv6 addresses@vrf*; Default: ) | DNS 服务器的 IPv4/IPv6 地址列表 |
| **cache-used** (*integer*) | 显示当前已使用的缓存大小，单位为 KiB |
| **dynamic-server** (*IPv4/IPv6 list*) | 来自不同服务（例如 DHCP）的动态添加的 DNS 服务器列表。 |
| **doh-max-concurrent-queries** (*integer*; Default: **50**) | 指定允许的 DoH 并发查询数。 |
| **doh-max-server-connections** (*integer*; Default: **5**) | 指定允许的到 DoH 服务器的并发连接数。 |
| **doh-timeout** (*time*; Default: **5s**) | 指定等待 DoH 服务器返回查询响应的时长。 |
| **use-doh-server** (*string; Default: )* | 指定 DNS 查询必须使用哪个 DoH 服务器。如果指定了 DoH 功能，它将覆盖“*servers*”的使用。服务器必须以“https://”前缀指定。仅支持一个 DoH 服务器。 |
| **verify-doh-cert** (*yes* \| *no*; Default: **no**) | 指定在使用 DoH 服务器时是否验证该服务器。将使用“/certificate”列表来验证服务器的有效性。 |
| **vrf** (vrf; Default: main) | 指定应使用 DNS 解析器的 VRF。DNS 解析器只处理源自指定 VRF 或来自解析器本身的请求。 |

```text
[admin@MikroTik] > ip dns print         
                      servers: 
              dynamic-servers: 10.155.0.1
               use-doh-server: 
              verify-doh-cert: no
   doh-max-server-connections: 5
   doh-max-concurrent-queries: 50
                  doh-timeout: 5s
        allow-remote-requests: yes
          max-udp-packet-size: 4096
         query-server-timeout: 2s
          query-total-timeout: 10s
       max-concurrent-queries: 100
  max-concurrent-tcp-sessions: 20
                   cache-size: 2048KiB
                cache-max-ttl: 1d
                   cache-used: 48KiB
```

动态 DNS 服务器来自 RouterOS 中提供的不同功能，例如 DHCP Client、VPN 客户端、IPv6 Router Advertisements 等。

服务器按队列顺序处理：静态服务器作为一个有序列表，动态服务器作为一个有序列表。当 DNS 缓存需要向服务器发送请求时，它会逐个尝试服务器，直到其中之一响应。此后，该服务器将用于所有类型的 DNS 请求。任何类型的 DNS 请求都使用同一台服务器，例如 A 和 AAAA 类型。如果只使用动态服务器，那么重启后 DNS 返回的结果可能会发生变化，因为从上述功能获取服务器的速度各不相同，服务器加载到 IP/DNS 设置中的顺序也可能不同。

如果某个时刻正在使用的服务器变得不可用，无法提供 DNS 应答，则 DNS 缓存会重新开始 DNS 服务器查找过程，并再次遍历指定的服务器列表。

### DNS 缓存 {#dns-cache}

此菜单提供两个列表，其中包含存储在服务器上的 DNS 记录：

- *"*`/ip/dns/cache`*"*：此菜单提供已缓存的 DNS 条目列表，RouterOS 缓存可使用这些条目回复客户端请求；
- *"*`/ip/dns/cache/all`*"*：此菜单提供所有已缓存 DNS 记录的完整列表，其中也包括例如 PTR 记录。

:::tip
可使用以下命令清空 DNS 缓存：`/ip/dns/cache/flush`。
:::

### DNS 静态记录 {#dns-static}

MikroTik RouterOS 的 DNS 缓存还附带一个内嵌 DNS 服务器功能，允许配置多种类型的 DNS 条目，供将路由器用作 DNS 服务器的 DNS 客户端使用。该功能还可用于向网络客户端提供虚假的 DNS 信息。例如，它可将针对某组域名（或整个互联网）的任意 DNS 请求解析到自己的页面。

```text
[admin@MikroTik] /ip/dns/static/add name=www.mikrotik.com address=10.0.0.1

```

该服务器还可基于基本正则表达式解析 DNS 请求，从而用同一条目匹配多个请求。如果某个条目不符合 DNS 命名规范，则将其视为正则表达式。该列表是有序的，并按从上到下的顺序检查：先检查正则表达式，再检查普通记录。

使用正则表达式匹配 DNS 请求：

```text
[admin@MikroTik] /ip/dns/static/add regexp=".*mikrotik.*" address=10.0.0.2
```

如果 DNS 静态条目列表与请求的域名匹配，则路由器将认为自身负责该特定名称的任意类型 DNS 请求。例如，如果列表中只有一条 “A” 记录，但路由器收到 “AAAA” 请求，则它会用静态列表中的 “A” 记录进行应答，并向上游服务器查询 “AAAA” 记录。若该记录存在，则转发应答；若不存在，则路由器会返回一个不含任何记录的 “ok” DNS 应答。如果希望用不可用的记录覆盖上游服务器的域名记录，则可以例如为特定域名添加一条静态条目，并为其指定一个虚拟的 IPv6 地址 “::ffff”。

以有序列表形式列出所有已配置的 DNS 条目：

```text
[admin@MikroTik] /ip/dns/static/print 
Columns: NAME, REGEXP, ADDRESS, TTL
# NAME             REGEXP       ADDRESS   TTL
0 www.mikrotik.com               10.0.0.1  1d 
1                  [*mikrotik*]  10.0.0.2  1d
```

| 属性 | 说明 |
| :-- | :-- |
| **address** (*IPv4/IPv6*) | 用于“A”或“AAAA”类型记录的地址。 |
| **cname**(*string**)* | 域名的别名。 |
| **forward-to** | 必须将特定 DNS 请求转发到的域名服务器的 IP 地址。 |
| **mx-exchange** (*string*) | MX 服务器的域名。 |
| **name** (*string)* | 域名。 |
| **srv-port** (*integer*; 默认：0) | 提供服务所用的 TCP 或 UDP 端口。 |
| **srv-target** | 提供服务的主机的规范主机名，以点号结尾。 |
| **text** (*string**)* | 有关域名的文本信息。 |
| **type**(*A* \| *AAAA* \| *CNAME* \| *FWD* \| *MX* \| *NS* \| *NXDOMAIN* \| *SRV* \| *TXT* ; 默认：*A*) | DNS 记录的类型。 |
| **address-list** (*string**)* | 防火墙地址列表的名称，当某个请求匹配该条目时，地址会被动态添加到该列表。TTL 过期后，该条目将从地址列表中删除。 |
| **comment**(*string**)* | 关于域名记录的注释。 |
| **disabled** (*yes* \| *no*; 默认：yes) | DNS 记录是否处于活动状态。 |
| **match-subdomain** (*yes* \| *no*; 默认：no) | 该记录是否匹配子域名的请求。 |
| **mx-preference** (*integer*; 默认：0) | 特定 MX 记录的偏好值。 |
| **ns**(*string*) | 特定记录的权威域名服务器名称。 |
| **regexp** (regex) | 用于校验域名的正则表达式。 |
| **srv-priority** (*integer*; 默认：0) | 特定 SRV 记录的优先级。 |
| **srv-weight** (*integer*; 默认：0) | 特定 SRV 记录的权重。 |
| **ttl** (*time*; 默认：*24h*) | 缓存记录的最长生存时间。 |

:::info
对于每条静态 A 和 AAAA 记录，缓存中会自动添加一条 PTR 记录。
:::

:::warning
regexp 区分大小写，而 DNS 请求不区分大小写，因此 RouterOS 在匹配任何静态条目前会将 DNS 名称转换为小写。应仅使用小写字母编写正则表达式。正则表达式匹配明显慢于纯文本条目，因此建议尽量减少正则表达式规则的数量，并优化表达式本身。
:::

:::warning
通过混合用户界面（CLI 和 GUI）配置正则表达式时需谨慎。从 CLI 添加条目本身可能需要转义字符。建议先添加条目并执行 print 命令，以确认添加过程中正则表达式未被更改。
:::

## DNS over HTTPS (DoH)

RouterOS 支持 DNS over HTTPS（DoH）。DoH 使用 HTTPS 协议发送和接收 DNS 请求，以获得更好的数据完整性。其主要目标是通过消除“中间人”攻击（MITM）来提供隐私保护。

[Video: DoH setup](http://youtube.com/watch?v=w4erB0VzyIE)

配置 DoH 服务器：

```ros
/ip/dns/set use-doh-server=DoH_Server_Query_URL verify-doh-cert=yes
```

:::info
可使用[内置证书颁发机构存储](/docs/authentication-authorization-accounting/certificates#built-in-trust-store-authorities)验证 DoH 服务器证书，无需手动导入相关的根证书。
:::

:::info
仅支持一个 DoH 服务器。
:::

请注意，至少需要配置一个常规 DNS 服务器，供路由器解析 DoH 主机名本身。

```ros
/ip/dns/set servers=1.1.1.1
```

如果未配置任何动态或静态 DNS 服务器，请为 DoH 服务器域名添加静态 DNS 条目，如下所示：

```ros
/ip/dns/static/add address=IP_Address name=Domain_Name
```

:::tip
如果正在使用 DoH 服务器（DoH DNS 名称可解析），那么它将是当时唯一生效的 DNS 服务，IP/DNS servers 列表中的标准 DNS 服务器将不会被使用。
:::

:::tip
如果 *`/certificate/settings/set` crl-use* 设置为 *yes*，RouterOS 将检查证书链中每个证书的 CRL，因此应将整个证书链安装到设备中——从根 CA 开始，经过中间 CA（如有），直到用于特定服务的证书。

例如，Google DoH、Cloudflare 和 OpenDNS 的完整证书链包含三个证书，NextDNS 则包含四个证书。
:::
:::info
ARM64、x86 和 CHR 设备在与 DoH 服务器通信时会协商使用 HTTP/2。如果服务器支持，路由器会对 DNS over HTTPS 查询使用 HTTP/2，与 HTTP/1.1 相比可提供更好的多路复用并降低延迟。如果任一端不支持 HTTP/2，连接将回退到 HTTP/1.1。
:::

### 已知兼容/不兼容的 DoH 服务 {#known-compatibleincompatible-doh-services}

#### 兼容的 DoH 服务 {#compatible-doh-services}

- Cloudflare
- Google
- NextDNS
- OpenDNS

#### 不兼容的 DoH 服务 {#incompatible-doh-services}

- Mullvad
- Yandex
- UncensoredDNS
- Quad9

## Adlist

Adlist 是网络级广告拦截的重要组成部分，包含一组经过筛选的域名，这些域名以投放广告而闻名。该功能通过利用域名系统（DNS）解析来拦截发往这些域名的 A 和 AAAA 请求。当客户端设备向 DNS 服务器查询 adlist 中列出的域名时，DNS 解析过程会发生改变。DNS 服务器不会返回广告投放域名的实际 IP 地址，而是响应 IP 地址 0.0.0.0。这实际上使该请求进入空路由，因为 0.0.0.0 是一个不可路由的元地址，用于表示无效、未知或不适用的目标。通过这种方式重定向与广告相关的请求，adlist 功能可确保广告内容不被加载，从而提升网络性能，并通过减少不需要的广告流量来改善用户体验。

[Video: Adlist setup](http://youtube.com/watch?v=RMJnjyAOfLI)

:::warning
**配置前，请增大 DNS 缓存，因为它用于存储 Adlist 条目。达到上限后，DNS,error 主题中会输出错误“*adlist read: max cache size reached*”**
:::

:::warning
Adlist 存储在设备的内部存储器中。请确保有足够的可用空间来保存所需的 Adlist。
:::

| 属性 | 描述 |
| :-- | :-- |
| url | 用于指定 Adlist 的 URL。 |
| ssl-verify | 指定是否验证 Adlist URL 服务器的 SSL 证书。将使用“/certificate”列表验证服务器有效性。 |
| match-count | 已匹配的 DNS 名称请求数。 |
| name-count | 从 Adlist 导入的 DNS 名称数。 |
| file | 用于指定读取 Adlist 数据的本地文件路径。 |
| pause | 暂时暂停使用所有 Adlist。 |
| reload | 检查所有列表的更新。如果发现更新，则更新列表，并根据需要删除或添加条目。发出 reload 时不会完整重新下载列表，而只会执行必要的更新。<br/><br/><strong>重要：</strong>并非必须使用 reload 更新列表，Adlist 每四小时检查一次是否有新更新。<br/><br/> |

### Adlist 白名单 {#whitelist-for-adlist}

若要将某些域名从 Adlist 中豁免，需要创建静态 DNS FWD 条目，例如 `/ip/dns/static/add name=bar.test type=FWD`。如果存在此类条目，则当路由器具有相关的静态 DNS 条目 `/ip/dns/static/add name=bar.test type=A` 时，查询由路由器应答；或者，如果没有静态规则，则转发到下一个 DNS，该 DNS 可以是动态的，也可以是在 `/ip/dns/set servers=` 下配置的。DoH 同样支持 FWD 条目。

### 配置示例 {#configuration-examples}

#### 基于 URL 的 adlist {#url-based-adlist}

```ros
/ip/dns/adlist/add url=https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts ssl-verify=no
```

要查看存在并匹配的域名数量，可以运行：

```ros
/ip/dns/adlist/print 
Flags: X - disabled 
0 url="https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts" ssl-verify=no match-count=122 name-count=164769

```

#### 本地托管的 adlist {#locally-hosted-adlist}

要创建 adlist，可以创建一个包含域名的文本文件。示例：

```
0.0.0.0 example1.com
0.0.0.0 eu1.example.com
0.0.0.0 ex.com
0.0.0.0 com.example.com
```

:::info
你可以在 PC 上创建 txt 文件，但也可以在 RouterOS 中使用以下命令创建：

“/file/add name=host.txt”，然后添加条目后可以运行 “/file/edit host.txt contents”。按 “ctrl o” 保存条目。
:::

要将文件添加到 adlist：

```ros
/ip/dns/adlist/add file=host.txt

```

:::info
你可以使用 `/ip/dns/adlist/print` 验证文件格式是否正确，结果会显示已添加了多少个主机名；主机名格式必须与上一示例中给出的格式一致。
:::

```ros
/ip/dns/adlist/print 
Flags: X - disabled 
 0   file=host.txt match-count=0 name-count=4 
```

## Forwarders

DNS Forwarders 允许用户配置一个具名 DNS 转发器，可用作静态 FWD 条目的 *forward-to* 值。

每个 *Forwarder* 都可以配置多个常规上游服务器和 DoH 服务器。已配置的 *forwarder* 服务器将按轮询算法使用：对于每个查询，都会使用下一个服务器来解析 DNS 名称。

### Forwarder 配置 {#forwarder-configuration}

在 *`/ip/dns/forwarders`* 部分中，可以添加、修改或删除 *forwarders*。

| 属性 | 说明 |
| :-- | :-- |
| **name**（*string；* 默认：） | Forwarder 名称。 |
| **dns-servers**（*string*；默认：） | 域名服务器的 IP 地址或 DNS 名称。可包含多条记录，例如 *dns-servers=1.1.1.1,8.8.8.8,local.dns* |
| **doh-servers**（*string；* 默认：） | DoH 服务器的 URL。可包含多条记录。 |
| **verify-doh-cert**（*yes* \| *no**；* 默认：*yes*） | 指定在使用 DoH 服务器时是否验证该服务器。它会使用“/certificate”列表来验证服务器的有效性。 |

### 配置示例 {#configuration-example}

配置/添加*转发器*：

```routeros
/ip/dns/forwarders
add dns-servers=1.1.1.1,local.dns doh-servers=https://dns.google/dns-query name=forwarder1
```

配置/添加静态 DNS FWD 条目：

```routeros
/ip/dns/static
add forward-to=forwarder1 name=mikrotik.com type=FWD
```

现在，每当路由器收到解析 [mikrotik.com](http://mikrotik.com) 的请求时，该请求会使用轮询算法转发到 *1.1.1.1*、*local.dns* 或 *Google DoH* 服务器。

## mDNS

RouterOS 支持 [Multicast DNS (mDNS)](https://datatracker.ietf.org/doc/html/rfc6762)，用于本地网络服务发现。默认情况下，mDNS 在单个子网内运行。mDNS 中继器功能允许通过“mdns-repeat-ifaces”属性将 mDNS 功能扩展到不同接口或 VLAN。

### 使用 mDNS Repeater 的影响 {#impact-of-using-mdns-repeater}

- 跨子网服务发现：位于不同子网或 VLAN 的设备可以相互发现，从而更容易找到服务（例如打印机、文件共享）。
- 网络流量增加：mDNS repeater 可能增加组播流量，在设备众多的大型网络中尤其容易导致拥塞。

mDNS repeater 常用于以下设备：

- Apple 生态（AirPrint、AirPlay）。
- 智能家居设备（Thread、IoT）。
- Chromecast 和媒体流播放。
- Avahi（Linux/Unix）。

要在接口之间启用 mDNS 中继，使连接到这些接口的设备能够通过 mDNS 相互发现，请使用以下命令：

```routeros
/ip/dns/set mdns-repeat-ifaces=<interface1>,<interface2>
```

:::info
mDNS 中继需要支持组播的接口（例如 Ethernet、VLAN、bridge）。不支持 WireGuard 等隧道接口。

目前仅支持 IPv4。
:::

:::warning
MikroTik mDNS 中继是一项本地服务，会截获组播数据包并重新广播。它需要一条“input” 规则。mDNS 组播流量不会经过“forward” 链。如果防火墙规则较为严格，用于防止本地子网访问路由器，则必须在任何 drop 规则之前显式允许 mDNS 流量，即允许在“input” 链上接收 UDP 端口 5353 的流量。
:::
