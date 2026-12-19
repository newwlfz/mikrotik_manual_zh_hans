---
sidebar_key: "network-management/dhcp/dhcpv6-server"
sidebar_position: 5
title: "DHCPv6 Server"
description: "RouterOS DHCPv6 服务器负责委派 IPv6 前缀（DHCPv6-PD），并为客户端分配 IPv6 地址，支持静态绑定、RADIUS 以及按绑定限速。"
tags:
  - 'dhcpv6'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/network-management/dhcp/dhcpv6-server
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**Sub-menu:** `/ipv6/dhcp-server`

**Standards:** RFC 8415

DHCPv6 Server 负责委派 IPv6 前缀（DHCPv6-PD），并为客户端分配 IPv6 地址。它通常用于向下游路由器分发前缀的路由器，例如 ISP 的客户路由器。服务器从 `prefix-pool` 中设置的 IPv6 池获取前缀，从 `address-pool` 中设置的 IPv6 池获取地址，后者的前缀长度必须为 128。绑定也可以是静态的，或由 RADIUS 服务器分配。

每个绑定由客户端的 DUID 和 IAID 标识。当客户端绑定到某个前缀时，服务器会通过该客户端为该前缀添加一条动态路由（`route-distance`），以便委派前缀的流量到达客户端路由器。

大多数主机仅当所在网络的路由器通告设置了 managed 标志时，才会通过 DHCPv6 请求地址，如下文地址委派示例所示。RouterOS 的 DHCPv6 服务器和客户端使用相同的 DUID。有关 DHCPv6 的工作原理，请参阅 [DHCP 概念](/docs/network-management/dhcp)。

## 配置示例 {#configuration-example}

### Enabling IPv6 Prefix delegation

要启用 IPv6 前缀委派，请先创建 IPv6 地址池：

```ros
/ipv6/pool/add name=myPool prefix=2001:db8:7501::/60 prefix-length=62
```

使用 `prefix-length=62` 时，客户端会从 /60 的地址池中获得 /62 前缀。

然后使用该地址池添加 DHCPv6 Server：

```ros
/ipv6/dhcp-server/add name=myServer prefix-pool=myPool interface=local
```

要测试服务器，可以使用 RouterOS DHCPv6 客户端（请参阅 [DHCPv6 Client](/docs/network-management/dhcp/dhcpv6-client)），或者像本示例一样，在 Linux 主机上使用 wide-dhcpv6 客户端：

1. 安装 wide-dhcpv6-client。
2. 配置 `/etc/wide-dhcpv6/dhcp6c.conf`，在 eth2 上请求前缀，并从中为 eth3 分配编号：

   ```text
   interface eth2{
   send ia-pd 0;
   };

   id-assoc pd {
   prefix-interface eth3{
   sla-id 1;
   sla-len 2;
   };
   };
   ```

3. 运行客户端：

   ```bash
   sudo dhcp6c -d -D -f eth2
   ```

4. 检查 eth3 是否已从委派前缀中获得地址：

   ```text
   mrz@bumba:/media/aaa$ ip -6 addr
   ...
   2: eth3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qlen 1000
       inet6 2001:db8:7501:1:200:ff:fe00:0/64 scope global
          valid_lft forever preferred_lft forever
       inet6 fe80::224:1dff:fe17:81f7/64 scope link
          valid_lft forever preferred_lft forever
   ```

服务器会显示该绑定。若要每次都为此客户端分配相同的前缀，请将该绑定设为静态：

```ros
[admin@MikroTik] > /ipv6/dhcp-server/binding/print
Flags: D - DYNAMIC
Columns: ADDRESS, DUID, SERVER, STATUS
#   ADDRESS             DUID                    SERVER    STATUS
0 D 2001:db8:7501::/62  0x0003000100241d1781f7  myServer  bound
[admin@MikroTik] > /ipv6/dhcp-server/binding/make-static 0
```

服务器还会通过客户端的链路本地地址，为委派前缀添加路由：

```ros
[admin@MikroTik] > /ipv6/route/print where dst-address=2001:db8:7501::/62
Flags: D - DYNAMIC; A - ACTIVE; d - DHCP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS         GATEWAY                          ROUTING-TABLE  DISTANCE
DAd 2001:db8:7501::/62  fe80::224:1dff:fe17:81f7%local   main                  1
```

### Enabling IPv6 Address delegation

地址服务器的配置方式与前缀服务器类似，不同之处在于它使用 `address-pool` 而不是 `prefix-pool`，并且其池必须分配 /128 前缀。仅分配静态绑定的服务器不需要池。

```ros
[admin@MikroTik] > /ipv6/pool/print detail 
Flags: D - dynamic 
 0   name="myAddressPool" prefix=2001:db8:7501::/120 prefix-length=128 
[admin@MikroTik] > /ipv6/dhcp-server/print detail                                 
Flags: D - dynamic; X - disabled, I - invalid 
 0    name="myDHCP" interface=ether2 prefix-pool=static-only 
      address-pool=myAddressPool lease-time=3d rapid-commit=yes use-radius=no 
      preference=255 dhcp-option="" route-distance=1 use-reconfigure=no 
      address-lists="" duid="0x00030001b813f4840556" 
```

对于诸如 RouterOS DHCPv6 客户端之类的 DHCPv6 客户端来说，这已经足够：

```ros
[admin@MikroTik] > /ipv6/dhcp-client/print detail 
Flags: D - dynamic; X - disabled, I - invalid 
 0    interface=ether2 status=bound duid="0x00030001b123f48407f0" 
      dhcp-server-v6=fe80::ba69:f4af:fe14:558 request=address 
      add-default-route=no use-peer-dns=yes allow-reconfigure=no 
      dhcp-options="" pool-name="" pool-prefix-length=64 prefix-hint=::/0 
      prefix-address-lists="" dhcp-options="" 
      address=2001:db8:7501::, 2d23h59m51s
```

计算机等主机不会自行查找 DHCPv6 服务器：其所在网络中的路由器通告会告诉它们是否使用 DHCPv6。要让主机通过 DHCPv6 请求地址，请在接口的路由器通告中设置受管地址配置标志（`managed-address-configuration`）。这不需要为 SLAAC 通告前缀：

```ros
[admin@MikroTik] > /ipv6/nd/print detail 
Flags: X - disabled, I - invalid; * - default 
 0    interface=ether2 ra-interval=3m20s-10m ra-delay=3s mtu=unspecified 
      reachable-time=unspecified retransmit-interval=unspecified 
      ra-lifetime=30m ra-preference=medium hop-limit=unspecified 
      advertise-mac-address=yes advertise-dns=yes 
      managed-address-configuration=yes other-configuration=no
[admin@MikroTik] > /ipv6/nd/prefix/print detail 
Flags: X - disabled, I - invalid; D - dynamic 
 0    prefix=::/64 6to4-interface=none interface=ether2 on-link=yes 
      autonomous=yes valid-lifetime=4w2d preferred-lifetime=1w 
```

连接到 ether2 的计算机随后会收到设置了 managed 标志的路由器通告，在大多数主机上，这会启动一个请求地址的 DHCPv6 客户端。

完整的服务器配置（含注释）：

```ros
# Address pool for the bridge network; the prefix length must be 128
/ipv6/pool
add name=myLocalLan prefix=2001:db8::/100 prefix-length=128
# DHCPv6 server that gives out addresses from the pool
/ipv6/dhcp-server
add address-pool=myLocalLan interface=bridge name=myLocalServer
# Set the managed flag (M) in router advertisements, so hosts on the bridge use DHCPv6
/ipv6/nd
add interface=bridge managed-address-configuration=yes
# Enable router advertisements on the bridge; no prefix is needed, only the managed flag
/ipv6/nd/prefix
add interface=bridge
```

:::warning
不同客户端在此配置下的行为有所不同。例如，macOS 在启动时会获取地址，但如果在休眠后没有通告前缀，可能不会续租，因为 macOS 在没有 SLAAC 地址时不会使用其 DHCPv6 客户端。其他客户端可能需要在通告的前缀上设置 `autonomous=no` 后才会使用 DHCPv6。请根据网络中的客户端调整配置。
:::

### 发送 DNS 服务器、域搜索列表和 NTP 服务器 {#send-dns-servers-a-domain-search-list-and-ntp-servers}

服务器以 DHCPv6 选项形式发送其他设置，这些选项在 [`/ipv6/dhcp-server/option`](/docs/cli-reference/ipv6/dhcp-server/option) 中定义。选项值的写法与 [DHCP (IPv4) 选项值](/docs/cli-reference/ip/dhcp-server/option) 相同：引号中的 IPv6 地址会转换为 16 字节，引号中的文本按文本发送，`0x` 表示十六进制字符串的开头。相邻书写的各部分会拼接在一起，因此 `"'2001:db8:1::53''2001:db8:1::54'"` 会发送两个 DNS 服务器。

此示例在 ether2 上分配地址，并发送三个选项：

- **DNS 服务器**（option 23）：DNS 服务器的地址。
- **域搜索列表**（option 24）：DNS 格式的域名。名称的每个部分紧跟其长度，长度写为一个十六进制字节，名称以零字节结束。`office.example.com` 写作 `0x06'office'0x07'example'0x03'com'0x00`。对于多个域，依次写入编码后的名称。
- **NTP 服务器**（option 56）：子选项 1（服务器地址），长度为 16，写作 `0x00010010`，后跟地址。

选项集（`/ipv6/dhcp-server/option/sets`）用于对选项进行分组，因此服务器在 `dhcp-option` 中只需使用一个名称：

```ros
/ipv6/address
add address=2001:db8:1::1/64 interface=ether2 advertise=no
/ipv6/pool
add name=lan-pool prefix=2001:db8:1::1000/116 prefix-length=128
/ipv6/dhcp-server/option
add name=dns code=23 value="'2001:db8:1::53'"
add name=domain-search code=24 \
    value="0x06'office'0x07'example'0x03'com'0x00"
add name=ntp code=56 value="0x00010010'2001:db8:1::123'"
/ipv6/dhcp-server/option/sets
add name=lan-options options=dns,domain-search,ntp
/ipv6/dhcp-server
add name=lan interface=ether2 address-pool=lan-pool \
    dhcp-option=lan-options
```

计算机等主机仅当所在网络中的路由器通告指示其使用 DHCPv6 时，才会使用 DHCPv6。请按地址委派示例所示，设置托管地址配置标志。

仅当客户端在其 Option Request 选项（选项 6）中请求某个已配置的选项时，服务器才会发送该选项。RouterOS 没有用于发送客户端未请求的选项的设置。

RouterOS DHCPv6 客户端仅请求 DNS 服务器。要请求更多选项，请添加代码为 6 的客户端选项，并在其中以每项两字节列出以下选项代码：`0x0017`（23）、`0x0018`（24）和 `0x0038`（56）。`dhcp-options` 会替换客户端的默认列表，因此请在其中保留 `fqdn`，以继续将路由器的标识作为其名称发送。脚本会将客户端收到的选项存储在一个全局变量中：

```ros
/ipv6/dhcp-client/option
add name=request-options code=6 value=0x001700180038
/ipv6/dhcp-client
add interface=ether2 request=address \
    dhcp-options=fqdn,request-options \
    script=":global dhcpv6Options \$options"
```

要按选项代码以十六进制查看接收到的选项：

```ros
:global dhcpv6Options
:foreach c,v in=$dhcpv6Options do={:put "$c $[:convert $v to=hex]"}
```

选项 24 携带 `office.example.com`，选项 56 携带 NTP 服务器 `2001:db8:1::123`。该列表还包含客户端和服务器标识符（选项 1 和 2）、地址（选项 3）以及 Rapid Commit（选项 14）：

```ros
1 0003000102000000e102
14
2 0003000102000000e101
23 20010db8000100000000000000000053
24 066f6666696365076578616d706c6503636f6d00
3 000000030001fa4000032a000005001820010db800010000000000000000100000038f400003f480
56 0001001020010db8000100000000000000000123
```

RouterOS 客户端使用接收到的 DNS 服务器（`use-peer-dns`）。其 NTP 客户端不会从 DHCPv6 获取 NTP 服务器。

### 单个客户端的选项 {#options-for-one-client}

绑定可以在 `dhcp-option` 中携带自己的选项。绑定中的选项会替换具有相同代码的服务器选项，客户端仍会收到服务器的其他选项。不能使用现有动态绑定的 DUID 和 IAID 添加静态绑定；应将该动态绑定改为静态绑定。首先查找客户端的绑定：

```ros
[admin@Server] > /ipv6/dhcp-server/binding/print
Flags: D - DYNAMIC
Columns: ADDRESS, DUID, SERVER, STATUS
#   ADDRESS               DUID                    SERVER  STATUS
0 D 2001:db8:1::1000/128  0x0003000102000000e102  lan     bound
```

在此示例中，上一示例中的客户端将获得不同的 NTP 服务器：

```ros
/ipv6/dhcp-server/option
add name=ntp-lab code=56 value="0x00010010'2001:db8:1::124'"
/ipv6/dhcp-server/binding
make-static [find address=2001:db8:1::1000/128]
set [find address=2001:db8:1::1000/128] dhcp-option=ntp-lab
```

服务器会在下一次回复客户端时发送该绑定的选项。使用 `use-reconfigure=yes` 时，服务器会让客户端立即续租（请参阅“服务器发起的续租”）。要在 RouterOS 客户端上查看新选项，请释放地址；客户端会在几秒内请求一个新地址，脚本会存储新选项：

```ros
/ipv6/dhcp-client/release [find interface=ether2]
```

与之前相同的检查现在会在选项 56 中显示 NTP 服务器 `2001:db8:1::124`：

```ros
1 0003000102000000e102
14
2 0003000102000000e101
23 20010db8000100000000000000000053
24 066f6666696365076578616d706c6503636f6d00
3 000000030001fa4000032a000005001820010db800010000000000000000100000038f400003f480
56 0001001020010db8000100000000000000000124
```

## 属性 {#properties}

DHCPv6 Server 的所有属性均在 [`/ipv6/dhcp-server`](/docs/cli-reference/ipv6/dhcp-server) CLI 参考中说明。以下行为需要进一步解释。

### Server-initiated renewal

当 `use-reconfigure=yes` 时，接受 Reconfigure 消息的客户端（例如设置了 `allow-reconfigure=yes` 的 RouterOS DHCPv6 客户端）会获得一个 reconfigure 密钥。之后，当服务器的 `address-pool`、`lease-time` 或 `dhcp-option` 发生变化，或其绑定设置发生变化时，服务器会主动向这些客户端发送 Reconfigure 消息，使客户端立即续租并采用更改。绑定的 `send-reconfigure` 命令可手动发送一次。

### 客户端的 DNS 条目 {#dns-entries-for-clients}

当 `add-dns-entries=yes` 时，服务器会为每个地址绑定添加一条动态 DNS 条目（类型 AAAA）。名称为客户端发送的 FQDN 后接 `add-dns-entries-suffix`（默认为 `lan`），条目的 TTL 为租约时间。前缀绑定不会获得 DNS 条目。

## Bindings

**Sub-menu:** `/ipv6/dhcp-server/binding`

动态绑定与客户端的 DUID 相关联，因此 DUID 发生变化的客户端会获得与之前不同的前缀。静态绑定为通过 DUID 和 IAID 标识的客户端提供固定的前缀或地址。所有绑定属性、状态值和命令均在 [`/ipv6/dhcp-server/binding`](/docs/cli-reference/ipv6/dhcp-server/binding) CLI 参考中说明。

例如，动态分配的 /62 前缀

```ros
[admin@RB493G] /ipv6/dhcp-server/binding> print detail
Flags: X - disabled, D - dynamic
 0 D address=2001:db8:7501:ff00::/62 duid="1605fcb400241d1781f7" iaid=0
     server=local-dhcp life-time=3d status=bound expires-after=2d23h40m10s
     last-seen=19m50s

 1 D address=2001:db8:7501:ff04::/62 duid="0019d1393535" iaid=2
     server=local-dhcp life-time=3d status=bound expires-after=2d23h43m47s
     last-seen=16m13s
```

### 速率限制 {#rate-limiting}

可以使用绑定的 `rate-limit` 属性限制客户端的带宽。随后，服务器会为该绑定的前缀或地址添加一个动态简单队列。

:::warning
队列不适用于经过 FastTrack 的流量。请确保防火墙未对要限制的流量进行 FastTrack。
:::

首先，将绑定设置为静态：

```ros
[admin@MikroTik] > /ipv6/dhcp-server/binding/print
Flags: X - disabled, D - dynamic
 #   ADDRESS                   DUID            SERVER         STATUS
 0 D fdb4:4de7:a3f8:418c::/66  0x6c3b6b7c413e  DHCPv6_Server  bound

[admin@MikroTik] > /ipv6/dhcp-server/binding/make-static 0

[admin@MikroTik] > /ipv6/dhcp-server/binding/print
Flags: X - disabled, D - dynamic
 #   ADDRESS                   DUID            SERVER         STATUS
 0   fdb4:4de7:a3f8:418c::/66  0x6c3b6b7c413e  DHCPv6_Server  bound
```

然后设置速率限制。服务器会为该绑定创建一个动态简单队列：

```ros
[admin@MikroTik] > /ipv6/dhcp-server/binding/set 0 rate-limit=10M/10M
[admin@MikroTik] > /queue/simple/print
Flags: X - disabled, I - invalid, D - dynamic
 0  D name="dhcp<6c3b6b7c413e fdb4:4de7:a3f8:418c::/66>" target=fdb4:4de7:a3f8:418c::/66 parent=none packet-marks="" priority=8/8
      queue=default-small/default-small limit-at=10M/10M max-limit=10M/10M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
      bucket-size=0.1/0.1
```

:::note
`allow-dual-stack-queue` 默认启用，因此同一客户端的 DHCPv6 绑定和 DHCP 租约会共用一个动态简单队列。若未启用，服务器会为 IPv6 和 IPv4 分别创建队列。
:::

共享队列同时包含 IPv4 和 IPv6 地址：

```ros
[admin@MikroTik] > /queue/simple/print
Flags: X - disabled, I - invalid, D - dynamic
 0  D name="dhcp-ds<6C:3B:6B:7C:41:3E>" target=192.168.1.200/32,fdb4:4de7:a3f8:418c::/66 parent=none packet-marks="" priority=8/8
      queue=default-small/default-small limit-at=10M/10M max-limit=10M/10M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
      bucket-size=0.1/0.1
```

## RADIUS Support

RADIUS 服务器可使用 Mikrotik-Rate-Limit 属性为每个 DHCPv6 绑定分配速率限制。首先，将 DHCPv6 服务器设置为使用 RADIUS：

```ros
/radius 
add address=10.0.0.1 secret=VERYsecret123 service=dhcp 
/ipv6/dhcp-server 
set dhcp1 use-radius=yes
```

然后配置 RADIUS 服务器以发送 Mikrotik-Rate-Limit 属性。对于使用 MySQL 的 FreeRADIUS，请在 `radcheck` 和 `radreply` 表中为该客户端添加条目，例如：

```sql
INSERT INTO `radcheck` (`username`, `attribute`, `op`, `value`) VALUES
('000c4200d464', 'Auth-Type', ':=', 'Accept');

INSERT INTO `radreply` (`username`, `attribute`, `op`, `value`) VALUES
('000c4200d464', 'Delegated-IPv6-Prefix', '=', 'fdb4:4de7:a3f8:418c::/66'),
('000c4200d464', 'Mikrotik-Rate-Limit', '=', '10M');
```

:::note
仅当服务器将 DHCP 租约和 DHCPv6 绑定识别为同一客户端时，才会创建共享队列：即通过租约的 MAC 地址，或在 DHCP 客户端发送基于 DUID 的客户端标识符（RFC 4361）时通过租约的 DUID，并依据绑定的 DUID 来识别。DHCPv6 客户端按设备生成 DUID，而不一定依据其运行所在接口的 MAC 地址，因此服务器可能会转而创建单独的队列。
:::
