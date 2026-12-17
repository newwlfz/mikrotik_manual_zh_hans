---
sidebar_key: "authentication-authorization-accounting/radius"
sidebar_position: 5
title: "RADIUS"
description: 'RouterOS RADIUS client: add RADIUS servers, authenticate PPP, router login, DHCP and HotSpot users, send accounting, accept Disconnect and CoA requests, use RadSec, and look up the supported RADIUS attributes.'
tags:
  - 'radius'
  - 'authentication'
  - 'vpn'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/radius
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T12:44:42.589Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RADIUS（Remote Authentication Dial-In User Service）将用户账户集中保存在中央服务器上。RouterOS 的 RADIUS 客户端向服务器询问某用户是否允许连接，应用服务器为该用户返回的设置（地址、速率限制、会话时长），并将会话上报给服务器用于计费。一台服务器可以管理多台路由器的用户。

`/radius` 菜单中保存着服务器列表。每个条目指定使用该服务器的路由器服务：`ppp`、`login`（[路由器用户](/docs/authentication-authorization-accounting/user)）、`hotspot`（[HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal)）、`dhcp`（[DHCP 服务器](/docs/network-management/dhcp/server)）、`dot1x`（[Dot1X](/docs/authentication-authorization-accounting/dot1x)）、`ipsec`（[IPsec](/docs/virtual-private-networks/ipsec)）和 `wireless`。`ppp` 服务涵盖所有 PPP 服务器：PPPoE、L2TP、SSTP 等。每个服务还有各自的设置来启用 RADIUS。

路由器上已有的 PPP secret 或路由器用户，由路由器本地进行校验。路由器不会就该名称向服务器询问。

在服务器上，将路由器添加为客户端，并使用相同的共享密钥，然后加载 MikroTik 属性字典（参见本页末尾的 RADIUS 属性）。[User Manager](/docs/authentication-authorization-accounting/user-manager) 是运行在 RouterOS 上的 RADIUS 服务器。本页的服务器示例使用 FreeRADIUS 的 `users` 文件格式。

## 认证 PPP 用户 {#authenticate-ppp-users}

本示例将 PPP 服务器（例如 [PPPoE 服务器](/docs/virtual-private-networks/pppoe)）的登录信息发送到位于 192.0.2.10 的 RADIUS 服务器。添加该服务器并为 PPP 启用 RADIUS：

```ros
/radius/add service=ppp address=192.0.2.10 secret=Example-secret-1
/ppp/aaa/set use-radius=yes
```

在服务器上，该用户获得固定地址和速率限制：

```text
alice Cleartext-Password := "Example-pass-1"
	Framed-IP-Address = 10.0.0.10,
	Mikrotik-Rate-Limit = "10M/50M"
```

当用户连接时，会话带有 `R` 标志和来自服务器的地址：

```ros
[admin@MikroTik] > /ppp/active/print
Flags: R - RADIUS
Columns: NAME, SERVICE, CALLER-ID, ADDRESS, UPTIME
#   NAME   SERVICE  CALLER-ID          ADDRESS    UPTIME
0 R alice  pppoe    00:00:5E:00:53:0B  10.0.0.10  9s
```

速率限制是用户接口上的动态简单队列。第一个值限制用户的上传，第二个值限制下载：

```ros
[admin@MikroTik] > /queue/simple/print where dynamic
Flags: D - DYNAMIC
0 D name="<pppoe-alice>" target=<pppoe-alice> parent=none packet-marks=""
    priority=8/8 queue=default-small/default-small limit-at=10M/50M
    max-limit=10M/50M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
    bucket-size=0.1/0.1
```

默认配置包含一条 FastTrack 规则，而简单队列不会限制经 FastTrack 处理的连接。在依赖这些队列之前，请参阅[简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)。

服务器下发的 Framed-IP-Address 或 Framed-Pool 会替换 PPP 配置文件的 `remote-address`。服务器未发送的设置取自 PPP 服务器的默认配置文件（服务器设置中的 `default-profile`）。响应中的 `Mikrotik-Group` 会为用户选择另一个 PPP 配置文件。

## 使用 RADIUS 账户登录路由器 {#log-in-to-the-router-with-radius-accounts}

此示例让管理员使用同一服务器上的账户登录路由器。在条目的服务中添加 `login`，并为路由器用户启用 RADIUS：

```ros
/radius/set [find address=192.0.2.10] service=ppp,login
/user/aaa/set use-radius=yes
```

在服务器上，`Mikrotik-Group` 指定该账户所属的[用户组](/docs/authentication-authorization-accounting/user)：

```text
netadmin Cleartext-Password := "Example-pass-2"
	Mikrotik-Group = "full"
```

使用该账户登录，并列出经 RADIUS 认证的会话：

```ros
[netadmin@MikroTik] > /user/active/print where radius
Flags: R - RADIUS
Columns: WHEN, NAME, ADDRESS, VIA
#   WHEN                 NAME      ADDRESS     VIA
0 R 2026-11-20 08:57:50  netadmin  192.0.2.20  ssh
```

`ADDRESS` 是管理员登录时所使用的地址。

:::warning
服务器接受用于登录请求的每个账户都能登录路由器。没有 `Mikrotik-Group` 的账户，或所属组在路由器上不存在的账户，会被赋予 `/user/aaa` 中 `default-group` 所设置的组，该组默认为 `read`。`read` 组能做的不仅是查看：其策略请参阅 [User](/docs/authentication-authorization-accounting/user)。如果同一服务器还承载 PPP 或 HotSpot 用户，请将其配置为仅对管理员账户接受 Service-Type 为 `Login` 的请求。
:::

对于 `/user` 中已存在的名称，路由器不会向服务器查询，因此请保留一个本地管理员账户，以备服务器无法访问时使用。

## 授权 DHCP 客户端 {#authorize-dhcp-clients}

使用 RADIUS 时，[DHCP server](/docs/network-management/dhcp/server) 在分配租约前会先询问 RADIUS 服务器。服务器可为每台设备设置地址、租约时间和速率限制。示例使用默认配置 `defconf` 中的 DHCP server：

```ros
/radius/set [find address=192.0.2.10] service=ppp,login,dhcp
/ip/dhcp-server/set defconf use-radius=yes
```

在默认设置下，路由器会将设备的 MAC 地址作为用户名发送，密码为空。在服务器上，按设备的 MAC 地址接受该设备：

```text
00:00:5E:00:53:0A Auth-Type := Accept
	Framed-IP-Address = 192.168.88.50,
	Session-Timeout = 3600,
	Mikrotik-Rate-Limit = "5M/20M"
```

`Session-Timeout` 是以秒为单位的租约时间。该租约带有 `R` 标志：

```ros
[admin@MikroTik] > /ip/dhcp-server/lease/print
Flags: R - RADIUS, D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS, HOST-NAME, SERVER, RATE-LIMIT, STATUS,
         LAST-SEEN
#   ADDRESS        MAC-ADDRESS        HOST-NAME  SERVER   RATE-L  STATUS  LAS
0 R 192.168.88.50  00:00:5E:00:53:0A  laptop     defconf  5M/20M  bound   12s
```

被服务器拒绝的设备不会获得地址。对于正在使用的 DHCP 服务器，在为其启用 RADIUS 之前，请先将网络中的所有设备添加到服务器。

## 认证 HotSpot 用户 {#authenticate-hotspot-users}

为该条目的服务添加 `hotspot`，并在 HotSpot 服务器配置文件中设置 `use-radius=yes`。[HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal) 页面介绍了 HotSpot 服务器及其配置文件。

## 认证 IPsec 用户 {#authenticate-ipsec-users}

IKEv2 服务器可以将客户端的 EAP 认证传递给 RADIUS。[IPsec](/docs/virtual-private-networks/ipsec) 包含完整的服务器设置；本示例仅展示 RADIUS 部分。服务器证书为 `ike-server`。将 `ipsec` 添加到该条目的服务中，并在身份中设置 `auth-method=eap-radius`：

```ros
/radius/set [find address=192.0.2.10] \
    service=ppp,login,dhcp,ipsec
/ip/pool/add name=ike-pool ranges=10.10.10.10-10.10.10.100
/ip/ipsec/mode-config/add name=ike-conf address-pool=ike-pool
/ip/ipsec/peer/add name=ike-clients passive=yes exchange-mode=ike2
/ip/ipsec/identity/add peer=ike-clients auth-method=eap-radius \
    certificate=ike-server generate-policy=port-strict \
    mode-config=ike-conf
```

在服务器上，Framed-IP-Address 会为客户端分配固定地址，以替代地址池中的地址：

```text
mario Cleartext-Password := "Example-pass-3"
	Framed-IP-Address = 10.10.10.50
```

使用 EAP-MSCHAPv2 登录的客户端会连同其用户名和服务器下发的地址一起列出：

```ros
[admin@MikroTik] > /ip/ipsec/active-peers/print
Flags: R - RESPONDER
Columns: ID, STATE, UPTIME, PH2-TOTAL, REMOTE-ADDRESS, DYNAMIC-ADDRESS
#   ID     STATE        UPTIME  PH2-TOTAL  REMOTE-ADDRESS  DYNAMIC-ADDRESS
0 R mario  established  9s              1  192.0.2.50      10.10.10.50
```

## 认证 Dot1X 客户端 {#authenticate-dot1x-clients}

[Dot1X](/docs/authentication-authorization-accounting/dot1x) 服务器将以太网端口上设备的 EAP 认证转发给 RADIUS。将 `dot1x` 添加到该项的服务列表中，并将该端口添加到 Dot1X 服务器：

```ros
/radius/set [find address=192.0.2.10] \
    service=ppp,login,dhcp,ipsec,dot1x
/interface/dot1x/server/add interface=ether2 auth-types=dot1x
```

```text
carol Cleartext-Password := "Example-pass-4"
```

设备登录后，该端口即被授权：

```ros
[admin@MikroTik] > /interface/dot1x/server/state/print
Columns: INTERFACE, STATUS
#  INTERFACE  STATUS
0  ether2     authorized
```

使用 `auth-types=mac-auth` 时，路由器会将设备的 MAC 地址作为用户名发送，默认密码为空，与 DHCP Server 的做法相同。[Dot1X](/docs/authentication-authorization-accounting/dot1x) 服务器的 `mac-auth-mode` 和 `radius-mac-format` 可更改密码和地址格式。

## 发送计费 {#send-accounting}

路由器会向服务器报告每个会话的开始和结束，并在设置中间间隔时报告其间的流量计数器。在 `/ppp/aaa`、`/user/aaa` 和 Dot1X 服务器中，计费默认开启（`accounting=yes`）；同一菜单中的 `interim-update` 用于设置间隔。对于 DHCP，这两项设置都位于 `/ip/dhcp-server/config` 中。在 HotSpot 服务器配置文件中，相关设置为 `radius-accounting` 和 `radius-interim-update`。服务器可以使用 Acct-Interim-Interval 为单个会话设置间隔。

## 添加第二台服务器 {#add-a-second-server}

路由器按列表顺序使用这些条目。本示例添加了第二个服务器，用于第一个服务器不应答时；还添加了第三个服务器，用于保留计费记录的副本：

```ros
/radius/add service=ppp,login,dhcp address=192.0.2.11 \
    secret=Example-secret-2
/radius/add service=ppp,dhcp address=192.0.2.12 \
    secret=Example-secret-3 accounting-backup=yes
```

```ros
[admin@MikroTik] > /radius/print detail
0  service=ppp,login,dhcp,ipsec,dot1x called-id="" domain="" address=192.0.2.10
   authentication-port=1812 accounting-port=1813 timeout=1s100ms
   radsec-timeout=3s300ms accounting-backup=no realm="" protocol=udp
   certificate=none require-message-auth=yes-for-request-resp status=""

1  service=ppp,login,dhcp called-id="" domain="" address=192.0.2.11
   authentication-port=1812 accounting-port=1813 timeout=1s100ms
   radsec-timeout=3s300ms accounting-backup=no realm="" protocol=udp
   certificate=none require-message-auth=yes-for-request-resp status=""

2  service=ppp,dhcp called-id="" domain="" address=192.0.2.12
   authentication-port=1812 accounting-port=1813 timeout=1s100ms
   radsec-timeout=3s300ms accounting-backup=yes realm="" protocol=udp
   certificate=none require-message-auth=yes-for-request-resp status=""
```

- 路由器将请求发送到第一个已启用且与服务匹配的条目。该请求会发送三次。如果未收到应答，则将请求发送到下一个匹配的条目。
- 每个新请求都会重新从第一个条目开始。
- 除应答的条目外，带有 `accounting-backup=yes` 的条目也会收到每个计费请求的副本。路由器不会向该条目发送认证请求。
- `/radius/add` 中的 `place-before` 会将新条目置于现有条目之前。

## 从服务器更改或断开会话 {#change-or-disconnect-a-session-from-the-server}

服务器可以通过 Disconnect-Request 结束会话，并通过 Change of Authorization (CoA) 请求（RFC 5176，早期为 RFC 3576）更改正在运行的会话。在您允许这些请求之前，路由器会忽略它们：

```ros
/radius/incoming/set accept=yes
```

路由器监听 UDP 端口 3799；`port` 可更改该端口，`vrf` 用于选择路由器监听的 VRF。路由器使用第一个 `/radius` 条目的共享密钥校验请求，该条目的地址为请求的源地址。它不应答来自其他地址的请求。拥有条目的服务器可以更改并断开路由器的每个会话，也可以断开由另一台服务器认证的用户的会话。

当服务器位于 WAN 侧时，默认防火墙会丢弃这些请求。在默认丢弃规则之前，放行来自服务器地址的该端口：

```ros
/ip/firewall/filter/add chain=input action=accept protocol=udp \
    dst-port=3799 src-address=192.0.2.10 comment="RADIUS CoA" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

在服务器上运行此命令，可更改已连接 PPP 用户的速率限制。`radclient` 是 FreeRADIUS 的一部分：

```bash
echo 'User-Name=alice,Mikrotik-Rate-Limit="20M/100M"' | \
    radclient -x 192.0.2.1:3799 coa Example-secret-1
```

```text
Sent CoA-Request Id 179 from 0.0.0.0:52783 to 192.0.2.1:3799 length 43
	User-Name = "alice"
	Mikrotik-Rate-Limit = "20M/100M"
Received CoA-ACK Id 179 from 192.0.2.1:3799 to 192.0.2.10:52783 length 38
	Message-Authenticator = 0x3e08daec066d6cdd8aab7b9d6f3b98c7
```

该用户的队列将应用新的限制，且会话保持连接：

```ros
[admin@MikroTik] > /queue/simple/print where name~"alice"
Flags: D - DYNAMIC
1 D name="<pppoe-alice>" target=<pppoe-alice> parent=none packet-marks=""
    priority=8/8 queue=default-small/default-small limit-at=20M/100M
    max-limit=20M/100M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
    bucket-size=0.1/0.1
```

此命令断开用户连接：

```bash
echo 'User-Name=alice' | \
    radclient -x 192.0.2.1:3799 disconnect Example-secret-1
```

```text
Sent Disconnect-Request Id 18 from 0.0.0.0:34758 to 192.0.2.1:3799 length 27
	User-Name = "alice"
Received Disconnect-ACK Id 18 from 192.0.2.1:3799 to 192.0.2.10:34758 length 38
	Message-Authenticator = 0x15c3ee3b3b79a6f8b4fd44b83b46bb1a
```

- PPP 会话通过 `User-Name` 或 `Acct-Session-Id` 查找。当用户有多个会话时，仅带 `User-Name` 的请求会更改或断开其中一个会话。发送 `Acct-Session-Id` 以选择会话。
- HotSpot 会话通过 `Framed-IP-Address`（即设备的地址）查找。
- DHCP 租约通过 `Acct-Session-Id` 查找。
- 路由器登录（`/user/aaa`）不支持这些请求。路由器以 CoA-NAK 或 Disconnect-NAK 应答。
- 当没有匹配的会话时，路由器以 CoA-NAK 或 Disconnect-NAK 应答。
- 对于密钥错误的请求，路由器不应答。`/radius/incoming/monitor` 会在 `bad-requests` 中对其进行计数。

某些厂商将 Disconnect-Request 称为 Packet of Disconnect（PoD）。

使用 RadSec 时，请求通过到服务器的 TLS 连接传入，而不是发往 `/radius/incoming` 的 `port`。

[User Manager](/docs/authentication-authorization-accounting/user-manager) 会自行发送这些请求，例如当已连接用户的套餐发生变化时。

### 从 FreeRADIUS 发送请求 {#send-the-requests-from-freeradius}

FreeRADIUS 在处理路由器计费信息时，可以自行发送这些请求。本示例对在一次会话中下载超过 3 GB 的 PPP 用户进行限速，并断开账户已被封禁的 PPP 用户的会话。这些请求通过 User-Name 和 Acct-Session-Id 查找会话，与查找 PPP 会话的方式相同。路由器必须发送临时更新：用户从服务器获取 `Acct-Interim-Interval`，或在路由器上设置 `interim-update`。路由器条目使用 `protocol=udp`。

示例中的用户：

```text
mario Cleartext-Password := "Example-pass-4"
	Mikrotik-Rate-Limit = "10M/20M",
	Acct-Interim-Interval = 60

luigi Auth-Type := Reject
	Reply-Message = "Account blocked"
```

将这些条目放在 `users` 文件（`mods-config/files/authorize`）的顶部，位于 `DEFAULT` 条目之前。

将路由器添加为 CoA 服务器，例如在文件 `sites-enabled/coa-routers` 中。`ipaddr` 是发送计费信息的路由器的地址，FreeRADIUS 将请求发送到此服务器。密钥是路由器上 `/radius` 条目的密钥：

```text
home_server router1-coa {
	type = coa
	ipaddr = 192.0.2.1
	port = 3799
	secret = Example-secret-1
	coa {
		irt = 2
		mrt = 16
		mrc = 5
		mrd = 30
	}
}
```

路由器仅应答来自其 `/radius` 条目地址的请求。当服务器有多个地址时，将 `src_ipaddr = 192.0.2.10` 添加到 `home_server`。

在 `policy.d/mikrotik-coa` 中添加策略：

```text
mikrotik_fair_use {
	if (&Acct-Status-Type == Interim-Update && &Acct-Output-Octets > 3000000000) {
		update coa {
			&User-Name := &User-Name
			&Acct-Session-Id := &Acct-Session-Id
			&Mikrotik-Rate-Limit := "1M/2M"
		}
	}
}
mikrotik_blocked {
	if (&Acct-Status-Type == Interim-Update && &User-Name == "luigi") {
		update disconnect {
			&User-Name := &User-Name
			&Acct-Session-Id := &Acct-Session-Id
		}
	}
}
```

在 `sites-enabled/default` 的 `accounting` 段开头调用它们，并重启 FreeRADIUS：

```text
accounting {
	mikrotik_fair_use
	mikrotik_blocked
	...
```

在超出限制后的第一次临时更新时，路由器会收到 CoA 并更改该用户的队列。用户保持连接：

```ros
[admin@MikroTik] > /queue/simple/print where name="<pppoe-mario>"
Flags: D - DYNAMIC
0 D name="<pppoe-mario>" target=<pppoe-mario> parent=none packet-marks=""
    priority=8/8 queue=default-small/default-small limit-at=1M/2M
    max-limit=1M/2M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
    bucket-size=0.1/0.1
```

路由器的计数器，在测试前使用 `/radius/incoming/reset-counters` 重置：

```ros
[admin@MikroTik] > /radius/incoming/monitor once
      requests: 1
  bad-requests: 0
          acks: 1
          naks: 0
```

- `freeradius -X` 显示每个请求和路由器的应答，例如 `Received CoA-ACK`。
- 公平使用策略会在每次超出限制的临时更新时再次发送 CoA，路由器会再次应用相同的速率。
- Acct-Output-Octets 在 4 GiB 后重新开始计数。对于更高的限制，还要检查 Acct-Output-Gigawords。
- 通过添加账户的 `Auth-Type := Reject` 条目并将其名称加入 `mikrotik_blocked` 来阻止该账户。此时已打开的会话会在下一次临时更新时断开，该条目会拒绝后续登录。若没有该条目，客户端会立即再次登录。

## Encrypt the connection with RadSec

RadSec 通过 TLS 在 TCP 端口 2083 上承载 RADIUS。当路由器与服务器之间的路径不可信时，请使用它。路由器需要：

- 客户端证书及其私钥。
- 签署服务器证书的证书颁发机构，作为受信任证书。
- 包含该条目 `address` 中所设地址的服务器证书。

[证书](/docs/authentication-authorization-accounting/certificates) 说明了如何创建、签名、导出和导入证书。在本示例中，客户端证书以名称 `radius-client` 导入。将该条目改为 RadSec：

```ros
/radius/set [find address=192.0.2.10] protocol=radsec \
    certificate=radius-client
```

首次请求后，`status` 显示 TLS 连接的状态：

```ros
[admin@MikroTik] > /radius/print detail where address=192.0.2.10
0  service=ppp,login,dhcp,ipsec,dot1x called-id="" domain="" address=192.0.2.10
   authentication-port=1812 accounting-port=1813 timeout=1s100ms
   radsec-timeout=3s300ms accounting-backup=no realm="" protocol=radsec
   certificate=radius-client require-message-auth=yes-for-request-resp
   status="TLS connected"
```

- 使用 RadSec 时，路由器连接到 TCP 端口 2083。不使用 `authentication-port` 和 `accounting-port`。
- 不使用 `secret`。RFC 6614 将 RadSec 的共享密钥设置为 `radsec`：在要求提供密钥的服务器上配置该密钥。

当服务器是另一台路由器上的 [User Manager](/docs/authentication-authorization-accounting/user-manager) 时，设置服务器证书，并将路由器条目标记为 RadSec 客户端：

```ros
/user-manager/set enabled=yes radsec-certificate=radius-server
/user-manager/router/add name=router1 address=192.0.2.1 \
    protocol=radsec
```

仅当路由器的客户端证书包含路由器条目的地址（例如 `subject-alt-name=IP:192.0.2.1`）时，User Manager 才接受该连接。若名称不同，User Manager 的日志中会出现 `ssl: name verification failed`，路由器则显示 `status="ssl: bad certificate (6)"`。

## 检查与故障排除 {#check-and-troubleshoot}

`/radius/monitor` 统计单个条目的请求数和响应数：

```ros
[admin@MikroTik] > /radius/monitor [find address=192.0.2.10] once
               pending: 0
              requests: 3
               accepts: 1
               rejects: 0
            challenges: 0
  accounting-responses: 2
         other-replies: 0
               resends: 0
              timeouts: 0
           bad-replies: 0
      last-request-rtt: 10ms
```

- `accepts` 统计已接受的登录次数，`accounting-responses` 统计对计费请求的响应数。
- `rejects` 统计服务器拒绝的登录次数。
- `resends` 和 `timeouts` 统计没有响应的请求数。
- `bad-replies` 统计未通过共享密钥或 Message-Authenticator 校验的响应数。

`/radius/reset-counters` 将全部条目的计数器归零。条目的只读 `status` 显示最近一次连接错误，或 RadSec 连接的状态。

要在日志中查看每个请求和响应，请添加 `radius` 主题：

```ros
/system/logging/add topics=radius,debug,!packet
```

Without `!packet`, the log also has every attribute of every packet.

| Symptom | Cause |
| :-- | :-- |
| `timeouts` grows. A PPP login fails with `authentication failed - radius timeout` in the log. | The server is not reachable, the router is not a client on the server, or the shared secret is wrong and the server drops the request. |
| `bad-replies` grows. | The answer is signed with another secret, or it has no Message-Authenticator. |
| `rejects` grows. | The server refused the user: a wrong password or an unknown name. |
| No requests are counted. | RADIUS is not turned on in the service, no entry matches the service, `called-id` or `domain`, or the name exists on the router. |
| `status` is `connect:Connection refused`. | The server does not listen on TCP port 2083. On User Manager, the router entry needs `protocol=radsec`. |
| `status` is `client certificate required`. | The RadSec entry has `certificate=none`. |
| `status` is `ssl: name verification failed`. | The certificate of the server does not contain the value of `address`. |
| `status` is `ssl: no trusted CA certificate found`. | The certificate authority of the server is not a trusted certificate on the router. |

## How the router selects an entry

An entry is used for a request when all of these match:

- `service` contains the service that makes the request.
- `called-id` is empty or equals the Called-Station-Id of the request. For PPPoE, this is the service name of the PPPoE server.
- `domain` is empty or equals the domain of the user name. The domain is the part before `\` or after `@`.

A user who logs in as `EXAMPLE\alice` is sent to the server as `alice`, with `EXAMPLE` in the MS-CHAP-Domain attribute. A user who logs in as `alice@example.org` is sent with the complete name, and `example.org` in MS-CHAP-Domain.

Put the entries with a `domain` before the entries with an empty `domain`. When the server of the first matching entry refuses the user, the router does not ask the next entry. [User Manager](/docs/authentication-authorization-accounting/user-manager) has an example that sends the users of a partner realm to the server of the partner.

A HotSpot server profile with `radius-default-domain` sends all logins of the profile to the entry with the same `domain`, also names that have another domain. The name is sent as the user typed it, and the default domain is in MS-CHAP-Domain and Mikrotik-Realm.

`realm` sets the Mikrotik-Realm attribute in the Access-Requests of the entry. Without `realm`, the attribute has the domain of the user name, or the `radius-default-domain` of a HotSpot profile. It is not sent when there is no domain.

`src-address` sets the source address of the packets. The same address is sent as NAS-IP-Address.

`address` can be an IPv6 address; the router then sends NAS-IPv6-Address in place of NAS-IP-Address. To reach a server in a VRF, add the VRF name to the address: `address=192.0.2.10@vrf1`.

## Message-Authenticator

The router adds the Message-Authenticator attribute to every Access-Request. With `require-message-auth=yes-for-request-resp`, the default, the router also drops an answer to an Access-Request that has no Message-Authenticator and counts it in `bad-replies`. Accounting requests and their answers do not have the attribute. Set `require-message-auth=no` only for a server that cannot send the attribute. The router drops an answer with a wrong Message-Authenticator with either value.

## RADIUS attributes

Two dictionary files list the attributes that RouterOS supports:

- [RADIUS reference dictionary](pathname:///assets/319783010_RADIUS_reference_dictionary.txt) is a complete dictionary in the FreeRADIUS format. It can conflict with the default dictionary of your RADIUS server. Correct the configuration of the server, not the dictionary: RouterOS supports no other attributes.
- [MikroTik vendor attributes](pathname:///assets/319783011_MikroTik_Vendor_attributes.txt) has only the MikroTik vendor-specific attributes, to include in an existing dictionary.

On a router with User Manager, `/user-manager/attribute/print` lists the attributes that User Manager can send.

The attributes that the server sends override the settings of the service: the PPP profile, the HotSpot user profile or the DHCP server. A setting that the server does not send comes from the service.

### Access-Request

- **Service-Type** - `Framed` for PPP, DHCP, Dot1X and IPsec; `Login` for router login and HotSpot.
- **Framed-Protocol** - `PPP` (PPP only).
- **NAS-Identifier** - Identity of the router.
- **NAS-IP-Address** - Address of the router: the source address of the request. With an IPv6 server, NAS-IPv6-Address is sent.
- **NAS-Port** - Port number of the session on the router. Dot1X server - index of the interface on which the server runs, the same value as IF-MIB::ifIndex.
- **Acct-Session-Id** - Session ID, eight hexadecimal digits. The first two digits depend on the service. The next digit is incremented on each reboot, and the last digits on each new session, so an ID is not repeated for 1 million connections of one service after a boot. If the server gets a Start message for a new session while it still keeps an older session open, the Stop message of the older session was lost: the server must close the old session and start the new one.
- **NAS-Port-Type** - Async PPP and SSTP - `Async`; PPTP, L2TP and IPsec - `Virtual`; PPPoE, DHCP and Dot1X - `Ethernet`; ISDN - `ISDN Sync`; HotSpot - `Ethernet`, `Cable` or `Wireless-802.11`, as set in `nas-port-type` of the HotSpot server profile.
- **Calling-Station-Id** - PPPoE and HotSpot - MAC address of the client in capital letters; PPTP, L2TP, SSTP and IPsec - public IP address of the client; router login - IP address of the client; DHCP - client ID of the device; Dot1X - MAC address of the device, written with dashes.
- **Called-Station-Id** - PPPoE - service name; PPTP, L2TP, SSTP and IPsec - IP address of the server; HotSpot - name of the HotSpot server; DHCP - name of the DHCP server; Dot1X - MAC address of the port of the router, written with dashes.
- **NAS-Port-Id** - Async PPP - serial port name; PPPoE, DHCP and Dot1X - name of the interface on which the server runs; HotSpot - name of the physical HotSpot interface (if bridged, the bridge port name); not present for ISDN, PPTP, L2TP and SSTP.
- **Framed-IP-Address** - IP address of the HotSpot client after Universal Client translation.
- **Mikrotik-Host-IP** - IP address of the HotSpot client before Universal Client translation (the original IP address of the client).
- **User-Name** - Login name of the client. For DHCP and Dot1X MAC authentication, the MAC address of the device, by default in capital letters.
- **Framed-MTU** - 1400 (Dot1X and IPsec).
- **EAP-Message** - EAP packet of the client (Dot1X and IPsec).
- **MS-CHAP-Domain** - Domain of the user name, if present.
- **Mikrotik-Realm** - Value of `realm` of the entry. Without `realm`, the same value as MS-CHAP-Domain.
- **WISPr-Location-ID** - Value of `radius-location-id` of the HotSpot server profile.
- **WISPr-Location-Name** - Value of `radius-location-name` of the HotSpot server profile.
- **WISPr-Logoff-URL** - Full link to the HotSpot logout page.
- **Message-Authenticator** - Signature of the request.

The password attributes depend on the authentication method. Router login uses MS-CHAPv2. HotSpot uses CHAP by default, PAP if unencrypted passwords are enabled, and cannot use MS-CHAP. DHCP and Dot1X MAC authentication send an empty User-Password by default. Dot1X and IPsec carry the EAP method of the client in EAP-Message.

- **User-Password** - Encrypted password (PAP).
- **CHAP-Password**, **CHAP-Challenge** - Encrypted password and challenge (CHAP).
- **MS-CHAP-Response**, **MS-CHAP-Challenge** - Encrypted password and challenge (MS-CHAPv1).
- **MS-CHAP2-Response**, **MS-CHAP-Challenge** - Encrypted password and challenge (MS-CHAPv2).

### Access-Accept

- **Framed-IP-Address** - IP address of the client. For PPP, if the address belongs to the 127.0.0.0/8 or 224.0.0.0/3 networks, the address comes from the pool of the profile. If Framed-IP-Address is sent, Framed-Pool is ignored. For IPsec, the address given to the client by mode config.
- **Framed-IP-Netmask** - Netmask of the client. PPP - together with Framed-IP-Address, adds a route to the network of the address through the client; HotSpot - ignored.
- **Framed-Pool** - Name of the IP pool on the router that gives the address of the client.
- **Framed-IPv6-Prefix** - IPv6 prefix that the router advertises to the PPP client.
- **Framed-IPv6-Pool** - Name of the IPv6 pool on the router that gives the prefix advertised to the PPP client.
- **Delegated-IPv6-Prefix** - IPv6 prefix that the router delegates to the PPP client with DHCPv6.
- **Mikrotik-Delegated-IPv6-Pool** - Name of the IPv6 pool on the router that gives the delegated prefix.
- **Idle-Timeout** - Overrides `idle-timeout` of the service.
- **Session-Timeout** - Overrides `session-timeout` of the service. For DHCP, the lease time.
- **Port-Limit** - Maximal number of simultaneous connections with the same user name (overrides `shared-users` of the HotSpot user profile).
- **Class** - Cookie. The router includes it unchanged in the accounting requests of the session.
- **Framed-Route** - Route to add on the router. The format is specified in RFC 2865 (chapter 5.22). Can be sent several times.
- **Filter-Id** - Name of a firewall filter chain. For PPP, the router adds dynamic rules to the `ppp` chain that jump to this chain for the packets from and to the client. For HotSpot, the rules are added to the `hotspot` chain. Jump rules from the `forward` chain to the `ppp` or `hotspot` chain must exist. The suffix `.in` or `.out` after the name adds the rule only for incoming or only for outgoing traffic. If Filter-Id is sent several times, only the last ones for incoming and outgoing are used.
- **Mikrotik-Mark-Id** - Packet mark (HotSpot only). The router adds dynamic rules to the `hotspot` chain of the firewall mangle that mark the packets from and to the client. The suffix `.in` or `.out` adds the rule only for incoming or only for outgoing traffic. If the attribute is sent several times, only the last ones for incoming and outgoing are used.
- **Mikrotik-Address-List** - Name of a firewall address list. The router adds the address of the client to the list while the session or the lease is active.
- **Mikrotik-DHCP-Option-Set** - Name of a DHCP option set on the router that is sent to the device (DHCP only).
- **Acct-Interim-Interval** - Interval of the Interim-Update accounting requests in seconds. PPP - if 0, the interval of `/ppp/aaa` is used. HotSpot - only respected if `radius-interim-update=received` in the HotSpot server profile.
- **MS-MPPE-Encryption-Policy** - `require-encryption` property (PPP only).
- **MS-MPPE-Encryption-Types** - `use-encryption` property. A non-zero value means to use encryption (PPP only).
- **Ascend-Data-Rate** - Data rate limit. If the attribute is sent two times, the first limits the transmit rate and the second the receive rate. If it is sent together with Ascend-Xmit-Rate, it sets the receive rate. 0 means unlimited. Ignored if Mikrotik-Rate-Limit is present.
- **Ascend-Xmit-Rate** - Transmit rate limit. 0 means unlimited. Ignored if Mikrotik-Rate-Limit is present.
- **MS-CHAP2-Success** - Authentication response if MS-CHAPv2 was used.
- **MS-MPPE-Send-Key**, **MS-MPPE-Recv-Key** - Encryption keys for encrypted PPP, sent by the server only if MS-CHAPv2 was used (PPP only).
- **Ascend-Client-Gateway** - Client gateway for the DHCP-pool HotSpot login method (HotSpot only).
- **Mikrotik-Recv-Limit** - Total receive limit in bytes for the client.
- **Mikrotik-Recv-Limit-Gigawords** - Upper 32 bits of the receive limit (bits 32..63, when bits 0..31 are sent in Mikrotik-Recv-Limit).
- **Mikrotik-Xmit-Limit** - Total transmit limit in bytes for the client.
- **Mikrotik-Xmit-Limit-Gigawords** - Upper 32 bits of the transmit limit (bits 32..63, when bits 0..31 are sent in Mikrotik-Xmit-Limit).
- **Mikrotik-Total-Limit** - Limit in bytes for the received and transmitted traffic together (HotSpot).
- **Mikrotik-Wireless-Forward** - Does not forward the frames of the client back to the wireless infrastructure if this attribute is set to "0" (wireless only).
- **Mikrotik-Wireless-Skip-Dot1x** - Disables 802.1x authentication for the wireless client if set to a non-zero value (wireless only).
- **Mikrotik-Wireless-Enc-Algo** - WEP encryption algorithm: 0 - no encryption, 1 - 40-bit WEP, 2 - 104-bit WEP (wireless only).
- **Mikrotik-Wireless-Enc-Key** - WEP encryption key for the client (wireless only).
- **Mikrotik-Wireless-VLANID** - VLAN ID for the client (wireless only).
- **Mikrotik-Wireless-VLANIDtype** - VLAN ID type for the client: 0 - 802.1q tag, 1 - 802.1ad tag (wireless only).
- **Mikrotik-Switching-Filter** - Dynamic switch rules for a client that the [Dot1X](/docs/authentication-authorization-accounting/dot1x) server authenticates.
- **Tunnel-Type**, **Tunnel-Medium-Type**, **Tunnel-Private-Group-ID** - VLAN of a client that the [Dot1X](/docs/authentication-authorization-accounting/dot1x) server authenticates.
- **Mikrotik-Rate-Limit** - Data rate limit for the client. See Rate limit format.
- **Mikrotik-Group** - Router login - name of the user group; HotSpot - name of the HotSpot user profile; PPP - name of the PPP profile.
- **Mikrotik-Advertise-URL** - URL of the page with advertisements that is displayed to HotSpot clients. If this attribute is sent, advertisements are enabled, including the transparent proxy, even if they are disabled in the user profile. The server can send the attribute several times; the URLs are used in turn.
- **Mikrotik-Advertise-Interval** - Time between two advertisements. The server can send the attribute several times. The values are used one by one for each successful advertisement, and the last value is used when the end of the list is reached.
- **WISPr-Redirection-URL** - URL to which HotSpot clients are redirected after a successful login.
- **WISPr-Bandwidth-Min-Up** - Minimal data rate (CIR) for the upload of the HotSpot client.
- **WISPr-Bandwidth-Min-Down** - Minimal data rate (CIR) for the download of the HotSpot client.
- **WISPr-Bandwidth-Max-Up** - Maximal data rate (MIR) for the upload of the HotSpot client.
- **WISPr-Bandwidth-Max-Down** - Maximal data rate (MIR) for the download of the HotSpot client.
- **WISPr-Session-Terminate-Time** - Time when the user is disconnected, in the form "YYYY-MM-DDThh:mm:ssTZD": Y - year; M - month; D - day; T - separator between date and time; h - hour (24-hour format); m - minute; s - second; TZD - time zone as "+hh:mm", "+hhmm", "-hh:mm" or "-hhmm".

Mikrotik-Rate-Limit takes precedence over the other ways to set the data rate. The Ascend attributes come second and the WISPr attributes last.

### Rate limit format

The format of Mikrotik-Rate-Limit is:

```text
rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate]
[rx-burst-threshold[/tx-burst-threshold]
[rx-burst-time[/tx-burst-time] [priority [rx-rate-min[/tx-rate-min]]]]]]
```

The value is one line with spaces between the fields. The rates are from the point of view of the router: `rx` is the upload of the client and `tx` the download. All rates are numbers with an optional `k` (1 000) or `M` (1 000 000).

- If `tx-rate` is not set, it is the same as `rx-rate`. The same applies to the burst rate, the burst threshold and the burst time.
- If the burst thresholds are not set but a burst rate is, `rx-rate` and `tx-rate` are the burst thresholds.
- If the burst times are not set, they are 1 second.
- `priority` is 1 to 8, where 1 is the highest priority.
- If `rx-rate-min` and `tx-rate-min` are not set, they are the same as `rx-rate` and `tx-rate`. They cannot be higher than `rx-rate` and `tx-rate`.

Examples:

- **128k** - rx-rate=128000, tx-rate=128000 (no bursts).
- **64k/128M** - rx-rate=64000, tx-rate=128000000.
- **64k 256k** - rx/tx-rate=64000, rx/tx-burst-rate=256000, rx/tx-burst-threshold=64000, rx/tx-burst-time=1s.
- **64k/64k 256k/256k 128k/128k 10/10** - rx/tx-rate=64000, rx/tx-burst-rate=256000, rx/tx-burst-threshold=128000, rx/tx-burst-time=10s.

### Accounting-Request

An accounting request has the attributes of the Access-Request, without the password attributes and the Message-Authenticator, and these:

- **Acct-Status-Type** - Start, Stop, or Interim-Update.
- **Acct-Authentic** - Whether RADIUS or the router authenticated the session.
- **Class** - Cookie of the server, as received in the Access-Accept.
- **Acct-Delay-Time** - How long the router has tried to send this request.
- **Event-Timestamp** - Time of the event.
- **Framed-IP-Address** - Address of the client.

Stop and Interim-Update requests also have:

- **Acct-Session-Time** - Connection uptime in seconds.
- **Acct-Input-Octets** - Bytes received from the client: the upload of the client.
- **Acct-Input-Gigawords** - Upper 32 bits of the bytes received from the client (bits 32..63, when bits 0..31 are sent in Acct-Input-Octets).
- **Acct-Input-Packets** - Number of packets received from the client.
- **Acct-Output-Octets** - Bytes sent to the client: the download of the client.
- **Acct-Output-Gigawords** - Upper 32 bits of the bytes sent to the client (bits 32..63, when bits 0..31 are sent in Acct-Output-Octets).
- **Acct-Output-Packets** - Number of packets sent to the client.

Stop requests also have:

- **Acct-Terminate-Cause** - Cause of the session end (see RFC 2866, chapter 5.10).

### Change of Authorization

A CoA request can change these attributes of a running session:

- **Mikrotik-Group**
- **Mikrotik-Recv-Limit**
- **Mikrotik-Xmit-Limit**
- **Mikrotik-Rate-Limit**
- **Ascend-Data-Rate** (only if Mikrotik-Rate-Limit is not present)
- **Ascend-Xmit-Rate** (only if Mikrotik-Rate-Limit is not present)
- **Mikrotik-Mark-Id**
- **Filter-Id**
- **Mikrotik-Address-List**
- **Mikrotik-Advertise-URL**
- **Mikrotik-Advertise-Interval**
- **Session-Timeout**
- **Idle-Timeout**
- **Port-Limit**

A CoA request cannot change the IP address, the pool or the routes of a session. Disconnect the user to change them.

### MikroTik attribute numbers

The vendor ID of MikroTik is 14988.

| Name | Vendor ID | Number |
| :-- | --: | --: |
| **Mikrotik-Recv-Limit** | 14988 | 1 |
| **Mikrotik-Xmit-Limit** | 14988 | 2 |
| **Mikrotik-Group** | 14988 | 3 |
| **Mikrotik-Wireless-Forward** | 14988 | 4 |
| **Mikrotik-Wireless-Skip-Dot1x** | 14988 | 5 |
| **Mikrotik-Wireless-Enc-Algo** | 14988 | 6 |
| **Mikrotik-Wireless-Enc-Key** | 14988 | 7 |
| **Mikrotik-Rate-Limit** | 14988 | 8 |
| **Mikrotik-Realm** | 14988 | 9 |
| **Mikrotik-Host-IP** | 14988 | 10 |
| **Mikrotik-Mark-Id** | 14988 | 11 |
| **Mikrotik-Advertise-URL** | 14988 | 12 |
| **Mikrotik-Advertise-Interval** | 14988 | 13 |
| **Mikrotik-Recv-Limit-Gigawords** | 14988 | 14 |
| **Mikrotik-Xmit-Limit-Gigawords** | 14988 | 15 |
| **Mikrotik-Wireless-PSK** | 14988 | 16 |
| **Mikrotik-Total-Limit** | 14988 | 17 |
| **Mikrotik-Total-Limit-Gigawords** | 14988 | 18 |
| **Mikrotik-Address-List** | 14988 | 19 |
| **Mikrotik-Wireless-MPKey** | 14988 | 20 |
| **Mikrotik-Wireless-Comment** | 14988 | 21 |
| **Mikrotik-Delegated-IPv6-Pool** | 14988 | 22 |
| **Mikrotik-DHCP-Option-Set** | 14988 | 23 |
| **Mikrotik-DHCP-Option-Param-STR1** | 14988 | 24 |
| **Mikrotik-DHCP-Option-Param-STR2** | 14988 | 25 |
| **Mikrotik-Wireless-VLANID** | 14988 | 26 |
| **Mikrotik-Wireless-VLANIDtype** | 14988 | 27 |
| **Mikrotik-Wireless-Minsignal** | 14988 | 28 |
| **Mikrotik-Wireless-Maxsignal** | 14988 | 29 |
| **Mikrotik-Switching-Filter** | 14988 | 30 |

### Standard and other vendor attribute numbers

| Name | Vendor ID | Number | Defined in |
| :-- | --: | --: | :-- |
| **Acct-Authentic** |  | 45 | RFC 2866 |
| **Acct-Delay-Time** |  | 41 | RFC 2866 |
| **Acct-Input-Gigawords** |  | 52 | RFC 2869 |
| **Acct-Input-Octets** |  | 42 | RFC 2866 |
| **Acct-Input-Packets** |  | 47 | RFC 2866 |
| **Acct-Interim-Interval** |  | 85 | RFC 2869 |
| **Acct-Output-Gigawords** |  | 53 | RFC 2869 |
| **Acct-Output-Octets** |  | 43 | RFC 2866 |
| **Acct-Output-Packets** |  | 48 | RFC 2866 |
| **Acct-Session-Id** |  | 44 | RFC 2866 |
| **Acct-Session-Time** |  | 46 | RFC 2866 |
| **Acct-Status-Type** |  | 40 | RFC 2866 |
| **Acct-Terminate-Cause** |  | 49 | RFC 2866 |
| **Ascend-Client-Gateway** | 529 | 132 |  |
| **Ascend-Data-Rate** | 529 | 197 |  |
| **Ascend-Xmit-Rate** | 529 | 255 |  |
| **Called-Station-Id** |  | 30 | RFC 2865 |
| **Calling-Station-Id** |  | 31 | RFC 2865 |
| **CHAP-Challenge** |  | 60 | RFC 2865 |
| **CHAP-Password** |  | 3 | RFC 2865 |
| **Class** |  | 25 | RFC 2865 |
| **Delegated-IPv6-Prefix** |  | 123 | RFC 4818 |
| **EAP-Message** |  | 79 | RFC 2869 |
| **Error-Cause** |  | 101 | RFC 5176 |
| **Event-Timestamp** |  | 55 | RFC 2869 |
| **Filter-Id** |  | 11 | RFC 2865 |
| **Framed-Compression** |  | 13 | RFC 2865 |
| **Framed-IP-Address** |  | 8 | RFC 2865 |
| **Framed-IP-Netmask** |  | 9 | RFC 2865 |
| **Framed-IPv6-Pool** |  | 100 | RFC 3162 |
| **Framed-IPv6-Prefix** |  | 97 | RFC 3162 |
| **Framed-Mtu** |  | 12 | RFC 2865 |
| **Framed-Pool** |  | 88 | RFC 2869 |
| **Framed-Protocol** |  | 7 | RFC 2865 |
| **Framed-Route** |  | 22 | RFC 2865 |
| **Framed-Routing** |  | 10 | RFC 2865 |
| **Idle-Timeout** |  | 28 | RFC 2865 |
| **Message-Authenticator** |  | 80 | RFC 2869 |
| **MS-CHAP-Challenge** | 311 | 11 | RFC 2548 |
| **MS-CHAP-Domain** | 311 | 10 | RFC 2548 |
| **MS-CHAP-Response** | 311 | 1 | RFC 2548 |
| **MS-CHAP2-Response** | 311 | 25 | RFC 2548 |
| **MS-CHAP2-Success** | 311 | 26 | RFC 2548 |
| **MS-MPPE-Encryption-Policy** | 311 | 7 | RFC 2548 |
| **MS-MPPE-Encryption-Types** | 311 | 8 | RFC 2548 |
| **MS-MPPE-Recv-Key** | 311 | 17 | RFC 2548 |
| **MS-MPPE-Send-Key** | 311 | 16 | RFC 2548 |
| **NAS-Identifier** |  | 32 | RFC 2865 |
| **NAS-IP-Address** |  | 4 | RFC 2865 |
| **NAS-IPv6-Address** |  | 95 | RFC 3162 |
| **NAS-Port** |  | 5 | RFC 2865 |
| **NAS-Port-Id** |  | 87 | RFC 2869 |
| **NAS-Port-Type** |  | 61 | RFC 2865 |
| **Port-Limit** |  | 62 | RFC 2865 |
| **Redback-Agent-Remote-Id** | 2352 | 96 |  |
| **Redback-Agent-Circuit-Id** | 2352 | 97 |  |
| **Service-Type** |  | 6 | RFC 2865 |
| **Session-Timeout** |  | 27 | RFC 2865 |
| **Tunnel-Medium-Type** |  | 65 | RFC 2868 |
| **Tunnel-Private-Group-ID** |  | 81 | RFC 2868 |
| **Tunnel-Type** |  | 64 | RFC 2868 |
| **User-Name** |  | 1 | RFC 2865 |
| **User-Password** |  | 2 | RFC 2865 |
| **WISPr-Bandwidth-Max-Down** | 14122 | 8 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Bandwidth-Max-Up** | 14122 | 7 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Bandwidth-Min-Down** | 14122 | 6 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Bandwidth-Min-Up** | 14122 | 5 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Location-Id** | 14122 | 1 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Location-Name** | 14122 | 2 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Logoff-URL** | 14122 | 3 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Redirection-URL** | 14122 | 4 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Session-Terminate-Time** | 14122 | 9 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Session-Terminate-End-Of-Day** | 14122 | 10 | [wi-fi.org](https://www.wi-fi.org/) |
| **WISPr-Billing-Class-Of-Service** | 14122 | 11 | [wi-fi.org](https://www.wi-fi.org/) |

## Read more

- [`/radius`](/docs/authentication-authorization-accounting/radius), [`/radius/monitor`](/docs/authentication-authorization-accounting/docs/cli-reference/radius/monitor), [`/radius/incoming`](/docs/cli-reference/radius/incoming), [`/radius/incoming/monitor`](/docs/cli-reference/radius/incoming/monitor)
- [User](/docs/authentication-authorization-accounting/user)
- [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)
- [HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal)
- [Dot1X](/docs/authentication-authorization-accounting/dot1x)
- [IPsec](/docs/virtual-private-networks/ipsec)
- [User Manager](/docs/authentication-authorization-accounting/user-manager)
- [Certificates](/docs/authentication-authorization-accounting/certificates)
