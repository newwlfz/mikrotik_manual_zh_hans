---
sidebar_key: "network-management/dhcp/server"
sidebar_position: 2
title: "DHCP Server"
description: 'The RouterOS DHCP server assigns IPv4 addresses and network settings to clients from IP pools, with static leases, networks, DHCP options and option sets, option matchers, RADIUS support, rate limiting and rogue DHCP server alerts.'
tags:
  - 'dhcp'
source: https://manual.mikrotik.com/docs/network-management/dhcp/server
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**Sub-menu:** `/ip/dhcp-server`

DHCP Server 会向路由器所服务网络中的客户端分配 IPv4 地址和网络设置。它从 IP 地址池中分配地址，并发送匹配的 DHCP 网络的设置：网关、DNS 服务器、域名、NTP 和 WINS 服务器以及其他选项。它还可以分发绑定到特定客户端的静态租约，并从 RADIUS 服务器获取租约。有关 DHCP 交互、租约和续租的工作方式，请参阅 [DHCP 概念](/docs/network-management/dhcp)。

DHCP Server 需要：

- 服务器接口上的 IP 地址。若没有，服务器将显示为无效。
- 包含待分配地址的 IP 地址池（`/ip/pool`）。请勿将路由器自身的地址加入地址池。
- DHCP 网络（`/ip/dhcp-server/network`），其中包含发送给该子网客户端的设置。
- DHCP Server 本身（`/ip/dhcp-server`），用于将接口与地址池关联。

`setup` 命令可一步创建地址池、网络和服务器。以下配置示例展示了这两种方式。

每个接口可以为直接连接的客户端提供一个 DHCP Server。同一接口上还可以有更多服务器，用于处理经 DHCP Relay 转发的请求，每个中继地址对应一个（请参阅 `relay` 属性）。

:::warning
DHCP Server 需要一个真实接口来接收原始以太网数据包。当它运行在网桥上时，网桥至少需要一个能接收这些数据包的端口；服务器在空网桥上无法正常工作。
:::

## 配置示例 {#configuration-examples}

### 设置 {#setup}

`setup` 命令可一步创建 IP 地址池、网络和 DHCP Server。它会依次询问每个值，并根据接口的地址给出建议值。

首先，为接口添加 IP 地址：

```ros
/ip/address/add address=192.168.88.1/24 interface=ether3
```

然后运行 `setup`，并确认或修改每个建议值：

```ros
[admin@MikroTik] > /ip/dhcp-server/setup
Select interface to run DHCP server on
dhcp server interface: ether3
Select network for DHCP addresses
dhcp address space: 192.168.88.0/24
Select gateway for given network
gateway for dhcp network: 192.168.88.1
Select pool of ip addresses given out by DHCP server
addresses to give out: 192.168.88.2-192.168.88.254
Select whether the DHCP server sends DNS servers to clients
send dns: yes
Select DNS servers (leave empty to use servers from DNS settings)
dns servers: 192.168.88.1
Select lease time
lease time: 1800s
```

DHCP Server 现已在 ether3 上启用。

### 手动配置 {#manual-configuration}

要手动配置相同的 DHCP Server，请自行创建每个部分：

1. 在服务器所运行的接口上添加路由器的 IP 地址。在本示例中，路由器同时也是该网络的网关：

   ```ros
   /ip/address/add address=192.168.88.1/24 interface=bridge1
   ```

2. 创建 IP 地址池，填入要分配的地址。不要将路由器自身的地址加入该地址池：

   ```ros
   /ip/pool/add name=dhcp_pool0 ranges=192.168.88.2-192.168.88.254
   ```

3. 添加网络条目，填入发送给客户端的设置，例如网关和 DNS 服务器：

   ```ros
   /ip/dhcp-server/network/add address=192.168.88.0/24 dns-server=192.168.88.1 gateway=192.168.88.1
   ```

4. 在接口上添加 DHCP Server，并指定地址池：

   ```ros
   /ip/dhcp-server/add address-pool=dhcp_pool0 interface=bridge1 name=dhcp1
   ```

### 为设备分配固定地址 {#give-a-device-a-fixed-address}

静态租约使设备每次请求地址时都获得相同的地址。设备继续使用 DHCP，因此无需更改设备上的任何设置。

要将设备当前使用的地址保留下来，请将其租约设为静态。按设备的 MAC 地址找到该租约；如需使用其他地址，请设置其他地址：

```ros
/ip/dhcp-server/lease/make-static [find mac-address=6C:3B:6B:7C:41:3E]
/ip/dhcp-server/lease/set [find mac-address=6C:3B:6B:7C:41:3E] address=192.168.88.50
```

设备续租时将获得新地址。如需更快生效，请重新连接设备或在设备上续租。

要在设备连接之前设置地址，请使用其 MAC 地址添加静态租约：

```ros
/ip/dhcp-server/lease/add mac-address=6C:3B:6B:7C:41:3E address=192.168.88.50 server=dhcp1
```

该地址不必位于地址池中。

### IPv6-mostly network

在以 IPv6 为主的网络中，无需 IPv4 即可运行的设备只使用 IPv6，其他设备仍会获取 IPv4 地址。无需 IPv4 即可运行的设备会向 DHCP Server 请求 IPv6-Only Preferred 选项（选项 108，RFC 8925）。将 `ipv6-only-preferred=yes` 设为启用后，服务器会向此类客户端返回该选项且不分配地址，也不会为其创建租约。未请求该选项的客户端会从地址池中获取地址。

Prerequisites:

- 客户端在此网络上获取 IPv6 地址和 IPv6 默认路由。
- 该网络配有 NAT64 转换器，仅使用 IPv6 的客户端可通过它访问 IPv4 目的地。RouterOS 不支持 NAT64（参见 [NAT](/docs/firewall-and-quality-of-service/firewall/nat)），因此该转换器由其他设备提供。

在 DHCP Server 上启用该选项，此处为默认配置中的 `defconf` 服务器：

```ros
/ip/dhcp-server/set defconf ipv6-only-preferred=yes
```

客户端还需要 NAT64 转换器的前缀。当在 [`/ipv6/nd`](/docs/cli-reference/ipv6/nd) 中设置 `pref64` 时，路由器会在其路由器通告中发送该前缀。此示例使用众所周知的 NAT64 前缀；请设置转换器的前缀：

```ros
/ipv6/nd/set [find default=yes] pref64=64:ff9b::/96
```

要检查结果，请连接一个请求该选项的客户端和一个不请求该选项的客户端，然后打印租约。只有未请求该选项的客户端才有租约：

```ros
/ip/dhcp-server/lease/print
```

```text
Flags: D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS, SERVER, STATUS, LAST-SEEN
#   ADDRESS         MAC-ADDRESS        SERVER   STATUS  LAST-SEEN
0 D 192.168.88.252  D4:CA:6D:11:22:33  defconf  bound   0s
```

### 检测恶意 DHCP 服务器 {#detect-a-rogue-dhcp-server}

自带 DHCP Server 的设备（例如有人接入 LAN 的家用路由器）也会应答 DHCP 请求。接受其分配的客户端会从该设备而不是你的路由器获取地址、网关和 DNS 服务器。DHCP 警报可发现此类服务器：它会记录不在其有效服务器列表中的服务器发来的 DHCP 应答，并运行脚本。该警报仅报告服务器，不会阻止它。

本示例监视 `ether2`，即你的 DHCP Server 运行的接口。不要在路由器作为 DHCP Client 的接口上添加该警报，如警报章节所述。

1. 创建该警报运行的脚本。对于已启用的警报列出的每个未知服务器，该脚本会向日志写入一条警告，其中包含接口和服务器的 MAC 地址：

   ```ros
   /system/script/add name=rogue-dhcp policy=read source={
     :foreach a in=[/ip/dhcp-server/alert/find where disabled=no] do={
       :local rogue [/ip/dhcp-server/alert/get $a unknown-server]
       :if ([:len $rogue] > 0) do={
         :local iface [/ip/dhcp-server/alert/get $a interface]
         :local text ("unknown dhcp server on " . $iface . ": " \
           . [:tostr $rogue])
         :log warning $text
       }
     }
   }
   ```

   如需同时接收电子邮件，请配置 [电子邮件](/docs/system-information-and-utilities/e-mail)，并在脚本中的 `:log` 行之后添加以下行：

   ```ros
   /tool/e-mail/send to=it@example.com subject="Rogue DHCP" body=$text
   ```

2. 在 `ether2` 上添加警报。路由器自身的 DHCP 服务器使用 `ether2` 的 MAC 地址进行应答，因此该地址是有效服务器：

   ```ros
   /ip/dhcp-server/alert/add interface=ether2 on-alert=rogue-dhcp \
       valid-server=[/interface/ethernet/get ether2 mac-address] \
       disabled=no
   ```

警报大约每分钟发送一次自己的 DHCPDISCOVER，因此即使没有客户端请求地址，也能发现非法服务器。当非法服务器持续应答时，警报和脚本会在 `alert-timeout`（默认 1 小时）后重复。

要检查警报，请将带有 DHCP 服务器的设备连接到 `ether2` 上的网络，例如第二台路由器。大约一分钟内，日志会显示警报，其中包含未知服务器的 MAC 地址和 IP 地址，以及脚本的消息：

```ros
/log/print where message~"^(dhcp alert|unknown dhcp server)"
```

```text
 2026-11-27 07:54:03 dhcp,critical,error dhcp alert on ether2: discovered unknown dhcp server, mac 52:54:00:77:02:02, ip 10.77.0.254
 2026-11-27 07:54:04 script,warning unknown dhcp server on ether2: 52:54:00:77:02:02
```

警报会在 `unknown-server` 中列出 MAC 地址。`valid-server` 是 `ether2` 的 MAC 地址：

```ros
/ip/dhcp-server/alert/print detail
```

```text
0  interface=ether2 valid-server=52:54:00:77:02:07 on-alert=rogue-dhcp
   alert-timeout=1h unknown-server=52:54:00:77:02:02
```

检查完成后断开测试设备。如需在不等待 `alert-timeout` 的情况下再次检查，请清除已检测到的服务器：

```ros
/ip/dhcp-server/alert/reset-alert [find interface=ether2]
```

如果网络中还有另一个合法的 DHCP Server，告警也会报告它。请将该服务器在日志行中的 MAC 地址添加到 `valid-server` 中，位于 `ether2` 的 MAC 地址之后：

```ros
/ip/dhcp-server/alert/set [find interface=ether2] \
    valid-server=52:54:00:77:02:07,52:54:00:77:02:02
```

## 属性 {#properties}

DHCP server 的所有属性均在 [`/ip/dhcp-server`](/docs/cli-reference/ip/dhcp-server) CLI 参考中说明。以下行为需要进一步说明。

### 未知地址的请求 {#requests-for-unknown-addresses}

从其他网络迁移过来、或服务器已不再持有其租约的客户端，可能会请求服务器无法提供的地址。当 `authoritative=yes`（默认值）时，服务器会以 DHCPNAK 应答此类请求，客户端因此立即重新开始，而不必等待请求超时。当 `authoritative=no` 时，若此类请求为广播（例如来自正在重新绑定的客户端），服务器会忽略它们，将其留给其他服务器处理。对单播续约请求，无论采用哪种设置都会作出应答：以 DHCPNAK 应答，或在请求的地址在地址池中空闲时授予新租约。

若要由另一台服务器先行应答，例如以主服务器为主、将本路由器作为备份，请设置 `delay-threshold`。此后服务器会忽略请求，直到客户端的尝试时间达到该设定值；该时长由客户端在其请求的 `secs` 字段中报告。

### 位于 DHCP Relay 之后的客户端 {#clients-behind-a-dhcp-relay}

只有当服务器的 `relay` 属性已设置时，服务器才会应答中继的请求：将其设为 DHCP Relay 的地址（即 Relay 的 `local-address`），或设为 `255.255.255.255` 以适用于任意 Relay。这样，同一接口上便可运行多个服务器，每个 Relay 对应一个。完整示例请参阅 [DHCP Relay](/docs/network-management/dhcp/relay)。

### 客户端的 DNS 条目 {#dns-entries-for-clients}

设置 `add-dns-entries=yes` 后，服务器会为每个已绑定的租约添加一条动态 DNS 条目（类型 A），这样客户端便可经由路由器的 DNS 解析器通过名称访问。名称由客户端发送的主机名后接 `add-dns-entries-suffix`（默认为 `lan`）构成，例如 `laptop.lan`，条目的 TTL 即租约时间。当网络中没有 `domain` 时，服务器还会将该后缀作为域名下发给客户端。

服务器会为每个不同的主机名创建一条条目。如果多个客户端发送相同的主机名，只有第一个绑定的租约会获得条目，其他租约会跳过该主机名，并且冲突会被记录到 `dhcp,debug` 主题中：

```text
dhcp,debug <server> failed to add dns entry for IP <address>: entry exists
```

当创建该条目的租约被释放或过期时，该条目会被移除；使用相同主机名的其他租约会在下一次续约时重新创建该条目。为每个设备分配唯一的主机名，让每个设备都拥有一个 DNS 名称。租约列表始终会列出每个客户端及其各自的 IP 地址和 MAC 地址。

## Network

**Sub-menu:** `/ip/dhcp-server/network`

网络条目包含发送给地址位于该网络中的客户端的设置：网关、DNS 和 NTP 服务器、域名、选项以及网络启动设置。未设置 `dns-server` 或 `ntp-server` 时，服务器会发送路由器自身使用的 DNS 或 NTP 服务器；设置 `dns-none` 或 `ntp-none` 可禁止发送。所有属性的说明见 [`/ip/dhcp-server/network`](/docs/cli-reference/ip/dhcp-server/network) CLI 参考。

## Leases

**Sub-menu:** `/ip/dhcp-server/lease`

租约菜单以动态条目形式显示服务器已分配的租约，以及为客户端分配固定地址、特定地址池中的地址或客户端自身设置而添加的静态租约。所有租约属性、状态值和命令的说明见 [`/ip/dhcp-server/lease`](/docs/cli-reference/ip/dhcp-server/lease) CLI 参考。

客户端请求地址时，服务器按以下方式选择一个地址：

- 拥有静态租约的客户端会获得该租约的地址。不对静态地址进行冲突检查。
- 其他客户端从地址池获取空闲地址。启用 `conflict-detection`（默认）时，服务器会先用 ARP 请求和 ICMP 回显请求检查该地址，因此提供地址会延迟约半秒。如果另一台主机应答，该地址会在租约时长内作为带有 `conflict` 状态的租约保留，服务器会向客户端提供另一个空闲地址。

服务器随后提供该地址，客户端请求该地址时，租约即绑定。当客户端释放其地址或租约到期时，动态租约会被删除，地址返回地址池；静态租约则保留，并在客户端再次连接时重新使用。

### 租约地址列表 {#lease-address-lists}

服务器可以通过其 `address-lists` 属性，将每个已绑定租约的地址添加到防火墙地址列表。静态租约可以有自己的 `address-lists`。若有，则该租约的列表会覆盖服务器的 `address-lists`：仅使用该租约的列表，不使用服务器的列表。

### 租约存储 {#lease-storage}

服务器会定期将租约保存到磁盘，默认每 5 分钟一次，以减少对闪存的写入。该间隔和 RADIUS 计费设置可在 `/ip/dhcp-server/config` 中配置，请参阅 [`/ip/dhcp-server/config`](/docs/cli-reference/ip/dhcp-server/config) CLI 参考。

### 速率限制 {#rate-limiting}

可通过客户端租约的 `rate-limit` 属性限制该客户端的带宽。随后，服务器会为该租约的地址添加一个动态简单队列。

:::warning
队列不适用于经过 FastTrack 的流量。请确保防火墙未对要限制的流量进行 FastTrack。
:::

只有静态租约才能设置速率限制，因此先将租约设为静态：

```ros
[admin@MikroTik] > /ip/dhcp-server/lease/print 
Flags: X - disabled, R - radius, D - dynamic, B - blocked 
 #   ADDRESS               MAC-ADDRESS       HOST-NAME               SERVER               RATE-LIMIT               STATUS 
 0 D 192.168.88.254        6C:3B:6B:7C:41:3E MikroTik                DHCPv4_Server                                 bound 

[admin@MikroTik] > /ip/dhcp-server/lease/make-static 0

[admin@MikroTik] > /ip/dhcp-server/lease/print 
Flags: X - disabled, R - radius, D - dynamic, B - blocked 
 #   ADDRESS               MAC-ADDRESS       HOST-NAME               SERVER               RATE-LIMIT               STATUS 
 0   192.168.88.254        6C:3B:6B:7C:41:3E MikroTik                DHCPv4_Server                                 bound
```

然后设置速率限制。服务器会为该租约创建动态简单队列：

```ros
[admin@MikroTik] > /ip/dhcp-server/lease/set 0 rate-limit=10M/10M

[admin@MikroTik] > /queue/simple/print 
Flags: X - disabled, I - invalid, D - dynamic 
 0  D name="dhcp-ds<MikroTik/6C:3B:6B:7C:41:3E>" target=192.168.88.254/32 parent=none packet-marks="" priority=8/8 queue=default-small/default-small limit-at=10M/10M max-limit=10M/10M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s 
      bucket-size=0.1/0.1
```

:::note
`allow-dual-stack-queue` 默认启用，因此同一客户端的 DHCP 租约和 DHCPv6 绑定共享一个动态简单队列。若未启用，服务器会为 IPv4 和 IPv6 分别创建队列。
:::

共享队列同时包含 IPv4 和 IPv6 地址：

```ros
[admin@MikroTik] > /queue/simple/print 
Flags: X - disabled, I - invalid, D - dynamic 
 0  D name="dhcp-ds<MikroTik/6C:3B:6B:7C:41:3E>" target=192.168.88.254/32,fdb4:4de7:a3f8:418c::/66 parent=none packet-marks="" priority=8/8 queue=default-small/default-small limit-at=10M/10M max-limit=10M/10M burst-limit=0/0 burst-threshold=0/0 
      burst-time=0s/0s bucket-size=0.1/0.1 
```

## RADIUS Support

DHCP Server 还可以从 RADIUS 服务器获取租约（`use-radius=yes`）。它发送并接受以下 RADIUS 属性。

### Access-Request

- NAS-Identifier - 路由器标识。
- NAS-IP-Address - 路由器自身的 IP 地址。
- NAS-Port - 配置 DHCP Server 的接口 ID。该值与 IF-MIB::ifIndex 相同。
- NAS-Port-Id - 配置 DHCP Server 的接口名称。
- NAS-Port-Type - Ethernet。
- Calling-Station-Id - 客户端标识（active-client-id）。
- Framed-IP-Address - 客户端的 IP 地址（active-address）。
- Called-Station-Id - DHCP Server 的名称。
- User-Name - 客户端的 MAC 地址（active-mac-address）。
- Password - " "。

### Access-Accept

- Framed-IP-Address：将分配给客户端的 IP 地址。
- Framed-Pool：用于向客户端分配 IP 地址的 IP 地址池。
- Rate-Limit：DHCP 客户端的速率限制。格式为：`rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time][priority] [rx-rate-min[/tx-rate-min]]]]`。所有速率应为数字，可带 'k'（乘以 1,000）或 'M'（乘以 1,000,000）。如果未指定 tx-rate，则 rx-rate 也用作 tx-rate。tx-burst-rate、tx-burst-threshold 和 tx-burst-time 同理。如果 rx-burst-threshold 和 tx-burst-threshold 均未指定（但已指定 burst-rate），则将 rx-rate 和 tx-rate 用作突发阈值。如果 rx-burst-time 和 tx-burst-time 均未指定，则默认使用 1s。priority 取值为 1..8，其中 1 表示最高优先级，8 表示最低优先级。如果未指定 rx-rate-min 和 tx-rate-min，则使用 rx-rate 和 tx-rate 的值。rx-rate-min 和 tx-rate-min 的值不能超过 rx-rate 和 tx-rate 的值。
- Ascend-Data-Rate：TX/RX 数据速率限制；如果提供多个属性，第一个限制 tx 数据速率，第二个限制 RX 数据速率。如果与 Ascend-Xmit-Rate 一起使用，则指定 RX 速率。0 表示不限速。
- Ascend-Xmit-Rate：tx 数据速率限制。可仅用它指定 TX 限制，而不发送两个连续的 Ascend-Data-Rate 属性（此时 Ascend-Data-Rate 将指定接收速率）。0 表示不限速。
- Session-Timeout：最大租约时间（lease-time）。

### 每个租约的速率限制 {#rate-limit-per-lease}

RADIUS 服务器可以使用 Mikrotik-Rate-Limit 属性为每个租约分配速率限制。首先，将 DHCP Server 设置为使用 RADIUS：

```ros
/radius
add address=10.0.0.1 secret=VERYsecret123 service=dhcp
/ip/dhcp-server
set dhcp1 use-radius=yes
```

然后配置 RADIUS 服务器发送 Mikrotik-Rate-Limit 属性。对于使用 MySQL 的 FreeRADIUS，在 `radcheck` 和 `radreply` 表中为客户端的 MAC 地址添加条目，例如：

```sql
INSERT INTO `radcheck` (`username`, `attribute`, `op`, `value`) VALUES
('00:0C:42:00:D4:64', 'Auth-Type', ':=', 'Accept');

INSERT INTO `radreply` (`username`, `attribute`, `op`, `value`) VALUES
('00:0C:42:00:D4:64', 'Framed-IP-Address', '=', '192.168.88.254'),
('00:0C:42:00:D4:64', 'Mikrotik-Rate-Limit', '=', '10M');
```

## Alerts

DHCP 警报用于发现接口上的恶意 DHCP 服务器。它会监视接口上的 DHCP 应答，并检查每个应答是否来自有效的 DHCP 服务器。来自未知服务器的应答会被记录到日志，该警报还可以运行脚本：

```ros
[admin@MikroTik] > /log/print where topics~"dhcp"
 00:34:23 dhcp,critical,error dhcp alert on Public: discovered unknown dhcp server, mac 00:02:29:60:36:E7, ip 10.5.8.236
```

由于 DHCP 应答可能是单播的，警报可能看不到其他服务器发送给客户端的 offer。因此警报也会充当 DHCP 客户端：它大约每分钟发送一次自己的 DHCPDISCOVER。

:::warning
不要在同一接口上同时充当 DHCP 客户端的路由器上使用 DHCP 警报：警报发送的 DHCPDISCOVER 消息会干扰 DHCP 客户端。请在 DHCP 服务器上，或在具有静态 IP 地址的路由器上使用该警报。
:::

**Sub-menu:** `/ip/dhcp-server/alert`

新建的警报默认处于禁用状态；添加后请将其启用。所有警报属性的说明请参阅 [`/ip/dhcp-server/alert`](/docs/cli-reference/ip/dhcp-server/alert) CLI 参考。

## DHCP Options

**Sub-menu:** `/ip/dhcp-server/option`

您可以为 DHCP 服务器定义要发送的附加选项。当同一选项在多个层级上设置时，以这些层级中最先的为准：

1. RADIUS
2. 租约
3. 服务器
4. 网络

只有当客户端在其参数请求列表（选项 55）中请求某个选项时，服务器才会发送该选项。若要在客户端未请求时仍发送某个选项，请在该选项上设置 `force`，例如下例中的 `auto-proxy-config` 选项：

```ros
/ip/dhcp-server/option/set [find name=auto-proxy-config] force=yes
```

所有选项属性（包括选项值的书写方式以及可包含的变量）均在 [`/ip/dhcp-server/option`](/docs/cli-reference/ip/dhcp-server/option) CLI 参考中说明。

### DHCP 选项集 {#dhcp-option-sets}

**Sub-menu:** `/ip/dhcp-server/option/sets`

该菜单允许将多个选项组合为选项集，之后可用选项集覆盖默认的 DHCP Server 选项集。

### 示例 {#example}

**无类路由**

无类静态路由选项（选项 121，RFC 3442）向客户端发送路由。此示例发送一条到 160.0.0.0/24 的路由和一条默认路由，二者均经由 10.1.101.1。该值由以下部分组成：

- `18` - 前缀长度 24。
- `A00000` - 目标地址的有效八位组，即 160.0.0。
- `0A016501` - 网关，10.1.101.1。
- `00` - 前缀长度 0，即默认路由。
- `0A016501` - 默认路由的网关，10.1.101.1。

接收选项 121 的客户端会忽略路由器选项（选项 3），因此此处也包含默认路由。

```ros
/ip/dhcp-server/option
add code=121 name=classless value=0x18A000000A016501000A016501
/ip/dhcp-server/network
set 0 dhcp-option=classless
```

客户端上的结果：

```ros
[admin@MikroTik] > /ip/route/print
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, d - DHCP
Columns: DST-ADDRESS, GATEWAY, DISTANCE
    DST-ADDRESS   GATEWAY     DISTANCE
DAd 0.0.0.0/0     10.1.101.1         1
DAd 160.0.0.0/24  10.1.101.1         1
```

使用 `$(NETWORK_GATEWAY)` 变量时，网关取自网络设置，而不是写入值中：

```ros
/ip/dhcp-server/option
add name=classless code=121 value="0x18A00000\$(NETWORK_GATEWAY)0x00\$(NETWORK_GATEWAY)"
```

**自动代理配置**

```ros
/ip/dhcp-server/option 
  add code=252 name=auto-proxy-config value="'https://autoconfig.something.lv/wpad.dat'"
```

## 选项匹配器 {#option-matcher}

选项匹配器根据 DHCP 客户端请求中的任意 DHCP 选项来识别客户端，并从指定的 IP 地址池中为其分配地址。它会对选项进行精确比较（`exact`），或在选项中任意位置查找该值（`substring`）。当选项包含的内容多于要匹配的部分时，例如供应商类别标识符中还包含设备型号或 MAC 地址，请使用子字符串匹配。

:::note
当两个子字符串匹配器匹配同一个选项时，例如一个匹配 “ABC”，另一个匹配 “ABCDE”，而选项值为 “ABCDEF”，则最终应用哪一个匹配器是随机的。
:::

:::note
即使匹配器命中了具有静态租约的客户端，这些客户端仍会保留其静态地址。
:::

所有 matcher 属性均记录于 [`/ip/dhcp-server/matcher`](/docs/cli-reference/ip/dhcp-server/matcher) CLI 参考文档中。

### Option matcher 示例 {#option-matcher-examples}

通过精确匹配（*exact*）Vendor class identifier（DHCP 选项 60）来匹配 *dhcp1* 服务器的客户端，并从 *pool1* 中分配地址：

```ros
/ip/dhcp-server/matcher
add address-pool=pool1 code=60 matching-type=exact name=test1 server=dhcp1 value=android-dhcp-11
```

通过精确匹配（*exact*）Client Id（DHCP 选项 61，以十六进制值配置）来匹配所有 DHCP 服务器上的客户端，并从 *pool2* 中分配地址：

```ros
/ip/dhcp-server/matcher
add address-pool=pool2 code=61 matching-type=exact name=test2 server=all value=0x016c3b6bed8364
```

按 Hostname（DHCP option 12）对 *dhcp2* 服务器的客户端进行*部分*匹配，并从 *pool3* 分配地址：

```ros
/ip/dhcp-server/matcher
add address-pool=pool3 code=12 matching-type=substring name=test3 server=dhcp2 value=MikroTik
```
