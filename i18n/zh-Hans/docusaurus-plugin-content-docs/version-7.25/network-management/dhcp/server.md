---
title: "DHCP Server"
description: 'The RouterOS DHCP server assigns IPv4 addresses and network settings to clients from IP pools, with static leases, networks, DHCP options and option sets, option matchers, RADIUS support, rate limiting and rogue DHCP server alerts.'
tags:
  - 'dhcp'
source: https://manual.mikrotik.com/docs/7.25/network-management/dhcp/server
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T07:43:09.459Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**Sub-menu:** `/ip/dhcp-server`

DHCP Server 会向路由器所服务网络中的客户端分配 IPv4 地址和网络设置。它从 IP 地址池中分配地址，并发送匹配的 DHCP 网络的设置：网关、DNS 服务器、域名、NTP 和 WINS 服务器以及其他选项。它还可以分发绑定到特定客户端的静态租约，并从 RADIUS 服务器获取租约。有关 DHCP 交互、租约和续租的工作方式，请参阅 [DHCP 概念](/docs/network-management)。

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

## 属性 {#properties}

DHCP server 的所有属性均在 [`/ip/dhcp-server`](/docs/cli-reference/ip/dhcp-server) CLI 参考中说明。以下行为需要进一步说明。

### 未知地址的请求 {#requests-for-unknown-addresses}

从其他网络迁移过来、或服务器已不再持有其租约的客户端，可能会请求服务器无法提供的地址。当 `authoritative=yes`（默认值）时，服务器会以 DHCPNAK 应答此类请求，客户端因此立即重新开始，而不必等待请求超时。当 `authoritative=no` 时，若此类请求为广播（例如来自正在重新绑定的客户端），服务器会忽略它们，将其留给其他服务器处理。对单播续约请求，无论采用哪种设置都会作出应答：以 DHCPNAK 应答，或在请求的地址在地址池中空闲时授予新租约。

若要由另一台服务器先行应答，例如以主服务器为主、将本路由器作为备份，请设置 `delay-threshold`。此后服务器会忽略请求，直到客户端的尝试时间达到该设定值；该时长由客户端在其请求的 `secs` 字段中报告。

### 位于 DHCP Relay 之后的客户端 {#clients-behind-a-dhcp-relay}

只有当服务器的 `relay` 属性已设置时，服务器才会应答中继的请求：将其设为 DHCP Relay 的地址（即 Relay 的 `local-address`），或设为 `255.255.255.255` 以适用于任意 Relay。这样，同一接口上便可运行多个服务器，每个 Relay 对应一个。完整示例请参阅 [DHCP Relay](/docs/network-management/dhcp/relay)。

### 客户端的 DNS 条目 {#dns-entries-for-clients}

设置 `add-dns-entries=yes` 后，服务器会为每个已绑定的租约添加一条动态 DNS 条目（类型 A），这样客户端便可经由路由器的 DNS 解析器通过名称访问。名称由客户端发送的主机名后接 `add-dns-entries-suffix`（默认为 `lan`）构成，例如 `laptop.lan`，条目的 TTL 即租约时间。当网络中没有 `domain` 时，服务器还会将该后缀作为域名下发给客户端。

## Network

**Sub-menu:** `/ip/dhcp-server/network`

网络条目包含发送给地址位于该网络中的客户端的设置：网关、DNS 和 NTP 服务器、域名、选项以及网络启动设置。未设置 `dns-server` 或 `ntp-server` 时，服务器会发送路由器自身使用的 DNS 或 NTP 服务器；设置 `dns-none` 或 `ntp-none` 可禁止发送。所有属性的说明见 [`/ip/dhcp-server/network`](/docs/cli-reference/ip/dhcp-server/network) CLI 参考。

## Leases

**Sub-menu:** `/ip/dhcp-server/lease`

租约菜单以动态条目形式显示服务器已分配的租约，以及为客户端分配固定地址、特定地址池中的地址或客户端自身设置而添加的静态租约。所有租约属性、状态值和命令的说明见 [`/ip/dhcp-server/lease`](/docs/cli-reference/ip/dhcp-server/lease) CLI 参考。

客户端请求地址时，服务器按以下方式选择一个地址：

- 拥有静态租约的客户端会获得该租约的地址。不对静态地址进行冲突检查。
- 其他客户端从地址池获取空闲地址。启用 `conflict-detection`（默认）时，服务器会先用 ARP 请求和 ICMP 回显请求检查该地址，因此提供地址会延迟约半秒。如果另一台主机应答，该地址会在租约时长内作为带有 `conflict` 状态的租约保留，服务器会向客户端提供另一个空闲地址。

The server then offers the address, and the lease is bound when the client requests it. When a client releases its address or its lease expires, a dynamic lease is removed and the address returns to the pool; a static lease stays and is used again when the client returns.

### Lease storage

The server saves its leases to disk periodically, every 5 minutes by default, to reduce writes to the flash storage. This interval and the RADIUS accounting settings are set in `/ip/dhcp-server/config`, see the [`/ip/dhcp-server/config`](/docs/cli-reference/ip/dhcp-server/config) CLI reference.

### Rate limiting

You can limit the bandwidth of a client with the `rate-limit` property of its lease. The server then adds a dynamic simple queue for the address of the lease.

:::warning
Queues do not apply to FastTracked traffic. Make sure the firewall does not FastTrack the traffic you want to limit.

:::

Only static leases can have a rate limit, so first make the lease static:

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

Then set the rate limit. The server creates a dynamic simple queue for the lease:

```ros
[admin@MikroTik] > /ip/dhcp-server/lease/set 0 rate-limit=10M/10M

[admin@MikroTik] > /queue/simple/print 
Flags: X - disabled, I - invalid, D - dynamic 
 0  D name="dhcp-ds<MikroTik/6C:3B:6B:7C:41:3E>" target=192.168.88.254/32 parent=none packet-marks="" priority=8/8 queue=default-small/default-small limit-at=10M/10M max-limit=10M/10M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s 
      bucket-size=0.1/0.1
```

:::note
`allow-dual-stack-queue` is enabled by default, so a DHCP lease and a DHCPv6 binding of the same client share one dynamic simple queue. Without it, the server creates separate queues for IPv4 and IPv6.

:::

The shared queue contains both the IPv4 and the IPv6 address:

```ros
[admin@MikroTik] > /queue/simple/print 
Flags: X - disabled, I - invalid, D - dynamic 
 0  D name="dhcp-ds<MikroTik/6C:3B:6B:7C:41:3E>" target=192.168.88.254/32,fdb4:4de7:a3f8:418c::/66 parent=none packet-marks="" priority=8/8 queue=default-small/default-small limit-at=10M/10M max-limit=10M/10M burst-limit=0/0 burst-threshold=0/0 
      burst-time=0s/0s bucket-size=0.1/0.1 
```

## RADIUS Support

The DHCP server can also get leases from a RADIUS server (`use-radius=yes`). It sends and accepts the following RADIUS attributes.

### Access-Request

- NAS-Identifier - router identity.
- NAS-IP-Address - IP address of the router itself.
- NAS-Port - the ID of the interface where the DHCP server is configured. This value is the same as the IF-MIB::ifIndex.
- NAS-Port-Id - the name of the interface where the DHCP server is configured.
- NAS-Port-Type - Ethernet.
- Calling-Station-Id - client identifier (active-client-id).
- Framed-IP-Address - IP address of the client (active-address).
- Called-Station-Id - the name of the DHCP server.
- User-Name - MAC address of the client (active-mac-address).
- Password - " ".

### Access-Accept

- Framed-IP-Address - IP address that will be assigned to a client.
- Framed-Pool - IP pool from which to assign an IP address to a client.
- Rate-Limit - Data rate limitation for DHCP clients. Format is: `rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time][priority] [rx-rate-min[/tx-rate-min]]]]`. All rates should be numbers with optional 'k' (1,000s) or 'M' (1,000,000s). If tx-rate is not specified, rx-rate is used as tx-rate too. Same goes for tx-burst-rate and tx-burst-threshold and tx-burst-time. If both rx-burst-threshold and tx-burst-threshold are not specified (but burst-rate is specified), rx-rate and tx-rate are used as burst thresholds. If both rx-burst-time and tx-burst-time are not specified, 1s is used as the default. Priority takes values 1..8, where 1 implies the highest priority, but 8 - the lowest. If rx-rate-min and tx-rate-min are not specified, rx-rate and tx-rate values are used. The rx-rate-min and tx-rate-min values cannot exceed rx-rate and tx-rate values.
- Ascend-Data-Rate - TX/RX data rate limitation if multiple attributes are provided, the first limits the tx data rate, the second - the RX data rate. If used together with Ascend-Xmit-Rate, specifies the RX rate. 0 if unlimited.
- Ascend-Xmit-Rate - tx data rate limitation. It may be used to specify the TX limit only instead of sending two sequential Ascend-Data-Rate attributes (in that case Ascend-Data-Rate will specify the receive rate). 0 if unlimited.
- Session-Timeout - max lease time (lease-time).

### Rate limit per lease

A RADIUS server can assign a rate limit to each lease with the Mikrotik-Rate-Limit attribute. First, set the DHCP server to use RADIUS:

```ros
/radius
add address=10.0.0.1 secret=VERYsecret123 service=dhcp
/ip/dhcp-server
set dhcp1 use-radius=yes
```

Then configure the RADIUS server to send the Mikrotik-Rate-Limit attribute. For FreeRADIUS with MySQL, add entries to the `radcheck` and `radreply` tables for the MAC address of the client, for example:

```sql
INSERT INTO `radcheck` (`username`, `attribute`, `op`, `value`) VALUES
('00:0C:42:00:D4:64', 'Auth-Type', ':=', 'Accept');

INSERT INTO `radreply` (`username`, `attribute`, `op`, `value`) VALUES
('00:0C:42:00:D4:64', 'Framed-IP-Address', '=', '192.168.88.254'),
('00:0C:42:00:D4:64', 'Mikrotik-Rate-Limit', '=', '10M');
```

## Alerts

The DHCP alert finds rogue DHCP servers on an interface. It watches the DHCP replies on the interface and checks whether each one comes from a valid DHCP server. A reply from an unknown server is logged, and the alert can also run a script:

```ros
[admin@MikroTik] > /log/print where topics~"dhcp"
 00:34:23 dhcp,critical,error dhcp alert on Public: discovered unknown dhcp server, mac 00:02:29:60:36:E7, ip 10.5.8.236
```

Because DHCP replies can be unicast, the alert might not see the offers other servers send to clients. So the alert also acts as a DHCP client: it sends its own DHCPDISCOVER about once a minute.

:::warning
Do not use the DHCP alert on a router that is a DHCP client on the same interface: the DHCPDISCOVER messages the alert sends can disturb the DHCP client. Use the alert on DHCP servers or on routers with a static IP address.

:::

**Sub-menu:** `/ip/dhcp-server/alert`

New alerts are created disabled; enable them after adding. All alert properties are described in the [`/ip/dhcp-server/alert`](/docs/cli-reference/ip/dhcp-server/alert) CLI reference.

## DHCP Options

**Sub-menu:** `/ip/dhcp-server/option`

You can define additional options for the DHCP server to send. When the same option is set on several levels, the first of these levels wins:

1. RADIUS.
2. Lease.
3. Server.
4. Network.

The server sends an option only when the client asks for it in its parameter request list (option 55). To send an option even when the client does not ask for it, set `force` on the option, for example on the `auto-proxy-config` option from the following examples:

```ros
/ip/dhcp-server/option/set [find name=auto-proxy-config] force=yes
```

All option properties, including how option values are written and which variables they can contain, are described in the [`/ip/dhcp-server/option`](/docs/cli-reference/ip/dhcp-server/option) CLI reference.

### DHCP Option Sets

**Sub-menu:** `/ip/dhcp-server/option/sets`

This menu allows combining multiple options in option sets, which later can be used to override the default DHCP server option set.

### Example

**Classless Route**

The classless static routes option (option 121, RFC 3442) sends routes to the client. This example sends a route to 160.0.0.0/24 and a default route, both through 10.1.101.1. The value consists of:

- `18` - Prefix length 24.
- `A00000` - The significant octets of the destination, 160.0.0.
- `0A016501` - The gateway, 10.1.101.1.
- `00` - Prefix length 0, which is the default route.
- `0A016501` - The gateway of the default route, 10.1.101.1.

A client that receives option 121 ignores the router option (option 3), so the default route is included here as well.

```ros
/ip/dhcp-server/option
add code=121 name=classless value=0x18A000000A016501000A016501
/ip/dhcp-server/network
set 0 dhcp-option=classless
```

Result on the client:

```ros
[admin@MikroTik] > /ip/route/print
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT, d - DHCP
Columns: DST-ADDRESS, GATEWAY, DISTANCE
    DST-ADDRESS   GATEWAY     DISTANCE
DAd 0.0.0.0/0     10.1.101.1         1
DAd 160.0.0.0/24  10.1.101.1         1
```

With the `$(NETWORK_GATEWAY)` variable, the gateway is taken from the network settings instead of being written into the value:

```ros
/ip/dhcp-server/option
add name=classless code=121 value="0x18A00000\$(NETWORK_GATEWAY)0x00\$(NETWORK_GATEWAY)"
```

**Auto proxy config**

```ros
/ip/dhcp-server/option 
  add code=252 name=auto-proxy-config value="'https://autoconfig.something.lv/wpad.dat'"
```

## Option matcher

The option matcher identifies DHCP clients by any DHCP option in their requests, and gives them an address from a specific IP pool. It compares the option either exactly (`exact`) or looks for the value anywhere in the option (`substring`). Use substring matching when the option contains more than the part you want to match, for example a vendor class identifier that also contains the device model or MAC address.

:::note
When two substring matchers match the same option, for example one for "ABC" and one for "ABCDE" with an option value of "ABCDEF", it is random which of them applies.

:::

:::note
Clients with a static lease keep their static address, even when a matcher matches them.

:::

All matcher properties are described in the [`/ip/dhcp-server/matcher`](/docs/cli-reference/ip/dhcp-server/matcher) CLI reference.

### Option matcher examples

Match *dhcp1* server clients by *exact* Vendor class identifier (DHCP option 60) and assign an address from the *pool1*:

```ros
/ip/dhcp-server/matcher
add address-pool=pool1 code=60 matching-type=exact name=test1 server=dhcp1 value=android-dhcp-11
```

Match clients on all DHCP servers by *exact* Client Id (DHCP option 61) configured as hex value and assign address from the *pool2*:

```ros
/ip/dhcp-server/matcher
add address-pool=pool2 code=61 matching-type=exact name=test2 server=all value=0x016c3b6bed8364
```

Match *dhcp2* server clients *partially* by Hostname (DHCP option 12) and assign an address from the *pool3*:

```ros
/ip/dhcp-server/matcher
add address-pool=pool3 code=12 matching-type=substring name=test3 server=dhcp2 value=MikroTik
```
