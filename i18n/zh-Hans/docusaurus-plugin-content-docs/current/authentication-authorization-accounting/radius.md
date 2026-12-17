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
translated_at: "2026-12-17T15:43:46.266Z"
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

不使用 `!packet` 时，日志还会记录每个数据包的每个属性。

| 现象 | 原因 |
| :-- | :-- |
| `timeouts` 持续增长。PPP 登录失败，日志中出现 `authentication failed - radius timeout`。 | 服务器不可达，路由器不是该服务器上的客户端，或者共享密钥错误导致服务器丢弃请求。 |
| `bad-replies` 持续增长。 | 应答使用另一个密钥签名，或者没有 Message-Authenticator。 |
| `rejects` 持续增长。 | 服务器拒绝了该用户：密码错误或名称未知。 |
| 未统计到任何请求。 | 未在 service 中启用 RADIUS，没有条目匹配 service、`called-id` 或 `domain`，或者该名称已存在于路由器上。 |
| `status` 为 `connect:Connection refused`。 | 服务器未监听 TCP 端口 2083。在 User Manager 中，路由器条目需要 `protocol=radsec`。 |
| `status` 为 `client certificate required`。 | RadSec 条目为 `certificate=none`。 |
| `status` 为 `ssl: name verification failed`。 | 服务器的证书不包含 `address` 的值。 |
| `status` 为 `ssl: no trusted CA certificate found`。 | 服务器的证书颁发机构不是路由器上的受信任证书。 |

## 路由器如何选择条目 {#how-the-router-selects-an-entry}

当以下各项全部匹配时，该条目才会用于请求：

- `service` 包含发起请求的服务。
- `called-id` 为空，或等于请求的 Called-Station-Id。对于 PPPoE，这是 PPPoE 服务器的服务名。
- `domain` 为空，或等于用户名的域。域是 `\` 之前或 `@` 之后的部分。

以 `EXAMPLE\alice` 登录的用户会以 `alice` 发送到服务器，并在 MS-CHAP-Domain 属性中携带 `EXAMPLE`。以 `alice@example.org` 登录的用户会以完整名称发送，并在 MS-CHAP-Domain 中携带 `example.org`。

将带有 `domain` 的条目放在 `domain` 为空的条目之前。当第一个匹配条目的服务器拒绝该用户时，路由器不会询问下一个条目。[User Manager](/docs/authentication-authorization-accounting/user-manager) 中有一个示例，会将合作伙伴域的用户发送到合作伙伴的服务器。

带有 `radius-default-domain` 的 HotSpot 服务器配置文件会将配置文件中的所有登录发送到具有相同 `domain` 的条目，包括具有其他域的名称。名称按用户输入的形式发送，默认域包含在 MS-CHAP-Domain 和 Mikrotik-Realm 中。

`realm` 用于设置条目 Access-Requests 中的 Mikrotik-Realm 属性。未指定 `realm` 时，该属性使用用户名的域，或 HotSpot 配置文件的 `radius-default-domain`。没有域时不会发送该属性。

`src-address` 用于设置数据包的源地址。同一地址会作为 NAS-IP-Address 发送。

`address` 可以是 IPv6 地址；此时路由器改为发送 NAS-IPv6-Address，而不是 NAS-IP-Address。要访问 VRF 中的服务器，请在地址后附加 VRF 名称：`address=192.0.2.10@vrf1`。

## Message-Authenticator

路由器会为每个 Access-Request 添加 Message-Authenticator 属性。使用默认值 `require-message-auth=yes-for-request-resp` 时，路由器还会丢弃没有 Message-Authenticator 的 Access-Request 应答，并将其计入 `bad-replies`。Accounting 请求及其应答不包含该属性。仅对无法发送该属性的服务器设置 `require-message-auth=no`。无论采用哪个值，路由器都会丢弃 Message-Authenticator 错误的应答。

## RADIUS attributes

有两个字典文件列出了 RouterOS 支持的属性：

- [RADIUS 参考字典](pathname:///assets/319783010_RADIUS_reference_dictionary.txt) 是 FreeRADIUS 格式的完整字典。它可能与 RADIUS 服务器的默认字典冲突。请修正服务器配置，而不是字典：RouterOS 不支持其他属性。
- [MikroTik 厂商属性](pathname:///assets/319783011_MikroTik_Vendor_attributes.txt) 仅包含 MikroTik 厂商特定属性，可并入现有字典。

在装有 User Manager 的路由器上，`/user-manager/attribute/print` 会列出 User Manager 可发送的属性。

服务器发送的属性会覆盖服务的设置：PPP 配置文件、HotSpot 用户配置文件或 DHCP 服务器。服务器未发送的设置则来自服务。

### Access-Request

- **Service-Type** - PPP、DHCP、Dot1X 和 IPsec 为 `Framed`；路由器登录和 HotSpot 为 `Login`。
- **Framed-Protocol** - `PPP`（仅 PPP）。
- **NAS-Identifier** - 路由器的 identity。
- **NAS-IP-Address** - 路由器的地址：请求的源地址。使用 IPv6 服务器时，发送 NAS-IPv6-Address。
- **NAS-Port** - 路由器上会话的端口号。Dot1X 服务器 - 服务器所运行接口的索引，与 IF-MIB::ifIndex 的值相同。
- **Acct-Session-Id** - 会话 ID，8 位十六进制数字。前两位取决于服务类型。下一位在每次重启时递增，最后几位在每次新会话时递增，因此一次启动后，同一服务的 100 万个连接内 ID 不会重复。如果服务器在仍保留较旧会话时收到新会话的 Start 消息，说明较旧会话的 Stop 消息已丢失：服务器必须关闭旧会话并启动新会话。
- **NAS-Port-Type** - Async PPP 和 SSTP - `Async`；PPTP、L2TP 和 IPsec - `Virtual`；PPPoE、DHCP 和 Dot1X - `Ethernet`；ISDN - `ISDN Sync`；HotSpot - `Ethernet`、`Cable` 或 `Wireless-802.11`，取决于 HotSpot 服务器配置文件中的 `nas-port-type`。
- **Calling-Station-Id** - PPPoE 和 HotSpot - 客户端的 MAC 地址，使用大写字母；PPTP、L2TP、SSTP 和 IPsec - 客户端的公网 IP 地址；路由器登录 - 客户端的 IP 地址；DHCP - 设备的客户端 ID；Dot1X - 设备的 MAC 地址，以连字符分隔。
- **Called-Station-Id** - PPPoE - 服务名称；PPTP、L2TP、SSTP 和 IPsec - 服务器的 IP 地址；HotSpot - HotSpot 服务器的名称；DHCP - DHCP 服务器的名称；Dot1X - 路由器端口的 MAC 地址，以连字符分隔。
- **NAS-Port-Id** - Async PPP - 串口名称；PPPoE、DHCP 和 Dot1X - 服务器所运行接口的名称；HotSpot - 物理 HotSpot 接口的名称（如果已桥接，则为网桥端口名称）；ISDN、PPTP、L2TP 和 SSTP 没有该属性。
- **Framed-IP-Address** - Universal Client 转换后 HotSpot 客户端的 IP 地址。
- **Mikrotik-Host-IP** - Universal Client 转换前 HotSpot 客户端的 IP 地址（客户端的原始 IP 地址）。
- **User-Name** - 客户端的登录名。对于 DHCP 和 Dot1X MAC 认证，为设备的 MAC 地址，默认使用大写字母。
- **Framed-MTU** - 1400（Dot1X 和 IPsec）。
- **EAP-Message** - 客户端的 EAP 数据包（Dot1X 和 IPsec）。
- **MS-CHAP-Domain** - 用户名中的域（如果存在）。
- **Mikrotik-Realm** - 条目的 `realm` 值。没有 `realm` 时，与 MS-CHAP-Domain 的值相同。
- **WISPr-Location-ID** - HotSpot 服务器配置文件中 `radius-location-id` 的值。
- **WISPr-Location-Name** - HotSpot 服务器配置文件中 `radius-location-name` 的值。
- **WISPr-Logoff-URL** - HotSpot 注销页面的完整链接。
- **Message-Authenticator** - 请求的签名。

密码属性取决于认证方式。路由器登录使用 MS-CHAPv2。HotSpot 默认使用 CHAP，如果启用了未加密密码则使用 PAP，且不能使用 MS-CHAP。DHCP 和 Dot1X MAC 认证默认发送空的 User-Password。Dot1X 和 IPsec 在 EAP-Message 中携带客户端的 EAP 方法。

- **User-Password** - 加密的密码（PAP）。
- **CHAP-Password**、**CHAP-Challenge** - 加密的密码和质询（CHAP）。
- **MS-CHAP-Response**、**MS-CHAP-Challenge** - 加密的密码和质询（MS-CHAPv1）。
- **MS-CHAP2-Response**、**MS-CHAP-Challenge** - 加密的密码和质询（MS-CHAPv2）。

### Access-Accept

- **Framed-IP-Address** - 客户端的 IP 地址。对于 PPP，如果该地址属于 127.0.0.0/8 或 224.0.0.0/3 网络，则地址来自配置文件的地址池。如果发送了 Framed-IP-Address，则忽略 Framed-Pool。对于 IPsec，为 mode config 分配给客户端的地址。
- **Framed-IP-Netmask** - 客户端的子网掩码。PPP - 与 Framed-IP-Address 一起，添加一条经客户端到达该地址所在网络的路由；HotSpot - 忽略。
- **Framed-Pool** - 路由器上为客户端分配地址的 IP 地址池名称。
- **Framed-IPv6-Prefix** - 路由器向 PPP 客户端通告的 IPv6 前缀。
- **Framed-IPv6-Pool** - 路由器上提供向 PPP 客户端通告的前缀的 IPv6 地址池名称。
- **Delegated-IPv6-Prefix** - 路由器通过 DHCPv6 委派给 PPP 客户端的 IPv6 前缀。
- **Mikrotik-Delegated-IPv6-Pool** - 路由器上提供委派前缀的 IPv6 地址池名称。
- **Idle-Timeout** - 覆盖服务的 `idle-timeout`。
- **Session-Timeout** - 覆盖服务的 `session-timeout`。对于 DHCP，为租约时间。
- **Port-Limit** - 同一用户名的最大并发连接数（覆盖 HotSpot 用户配置文件的 `shared-users`）。
- **Class** - Cookie。路由器在会话的计费请求中原样包含该值。
- **Framed-Route** - 要在路由器上添加的路由。格式在 RFC 2865（第 5.22 章）中规定。可以多次发送。
- **Filter-Id** - 防火墙过滤链的名称。对于 PPP，路由器在 `ppp` 链中添加动态规则，对来自和发往客户端的数据包跳转到此链。对于 HotSpot，规则添加到 `hotspot` 链。必须存在从 `forward` 链跳转到 `ppp` 或 `hotspot` 链的规则。名称后的后缀 `.in` 或 `.out` 使规则仅适用于入站或仅出站流量。如果多次发送 Filter-Id，则仅使用最后一条入站规则和最后一条出站规则。
- **Mikrotik-Mark-Id** - 数据包标记（仅 HotSpot）。路由器在防火墙 mangle 的 `hotspot` 链中添加动态规则，标记来自和发往客户端的数据包。后缀 `.in` 或 `.out` 使规则仅适用于入站或仅出站流量。如果多次发送该属性，则仅使用最后一条入站规则和最后一条出站规则。
- **Mikrotik-Address-List** - 防火墙地址列表的名称。在会话或租约有效期间，路由器将客户端的地址添加到该列表。
- **Mikrotik-DHCP-Option-Set** - 路由器上发送给设备的 DHCP 选项集名称（仅 DHCP）。
- **Acct-Interim-Interval** - Interim-Update 计费请求的间隔，单位为秒。PPP - 如果为 0，则使用 `/ppp/aaa` 的间隔。HotSpot - 仅当 HotSpot 服务器配置文件中 `radius-interim-update=received` 时生效。
- **MS-MPPE-Encryption-Policy** - `require-encryption` 属性（仅 PPP）。
- **MS-MPPE-Encryption-Types** - `use-encryption` 属性。非零值表示使用加密（仅 PPP）。
- **Ascend-Data-Rate** - 数据速率限制。如果该属性发送两次，第一个限制发送速率，第二个限制接收速率。如果与 Ascend-Xmit-Rate 一起发送，则设置接收速率。0 表示不限制。如果存在 Mikrotik-Rate-Limit，则忽略。
- **Ascend-Xmit-Rate** - 发送速率限制。0 表示不限制。如果存在 Mikrotik-Rate-Limit，则忽略。
- **MS-CHAP2-Success** - 使用 MS-CHAPv2 时的认证响应。
- **MS-MPPE-Send-Key**、**MS-MPPE-Recv-Key** - 用于加密 PPP 的加密密钥，仅在使用了 MS-CHAPv2 时由服务器发送（仅 PPP）。
- **Ascend-Client-Gateway** - DHCP-pool HotSpot 登录方式的客户端网关（仅 HotSpot）。
- **Mikrotik-Recv-Limit** - 客户端的总接收限制，单位为字节。
- **Mikrotik-Recv-Limit-Gigawords** - 接收限制的高 32 位（第 32..63 位，当第 0..31 位在 Mikrotik-Recv-Limit 中发送时）。
- **Mikrotik-Xmit-Limit** - 客户端的总发送限制，单位为字节。
- **Mikrotik-Xmit-Limit-Gigawords** - 发送限制的高 32 位（第 32..63 位，当第 0..31 位在 Mikrotik-Xmit-Limit 中发送时）。
- **Mikrotik-Total-Limit** - 接收和发送流量合计的限制，单位为字节（HotSpot）。
- **Mikrotik-Wireless-Forward** - 如果该属性设置为“0”，则不将客户端的帧转发回无线基础设施（仅无线）。
- **Mikrotik-Wireless-Skip-Dot1x** - 如果设置为非零值，则对无线客户端禁用 802.1x 认证（仅无线）。
- **Mikrotik-Wireless-Enc-Algo** - WEP 加密算法：0 - 不加密，1 - 40 位 WEP，2 - 104 位 WEP（仅无线）。
- **Mikrotik-Wireless-Enc-Key** - 客户端的 WEP 加密密钥（仅无线）。
- **Mikrotik-Wireless-VLANID** - 客户端的 VLAN ID（仅无线）。
- **Mikrotik-Wireless-VLANIDtype** - 客户端的 VLAN ID 类型：0 - 802.1q 标签，1 - 802.1ad 标签（仅无线）。
- **Mikrotik-Switching-Filter** - 由 [Dot1X](/docs/authentication-authorization-accounting/dot1x) 服务器认证的客户端的动态交换规则。
- **Tunnel-Type**、**Tunnel-Medium-Type**、**Tunnel-Private-Group-ID** - 由 [Dot1X](/docs/authentication-authorization-accounting/dot1x) 服务器认证的客户端的 VLAN。
- **Mikrotik-Rate-Limit** - 客户端的数据速率限制。参见速率限制格式。
- **Mikrotik-Group** - 路由器登录 - 用户组的名称；HotSpot - HotSpot 用户配置文件的名称；PPP - PPP 配置文件的名称。
- **Mikrotik-Advertise-URL** - 向 HotSpot 客户端显示的广告页面的 URL。如果发送了该属性，则启用广告（包括透明代理），即使在用户配置文件中已禁用。服务器可以多次发送该属性；URL 依次轮流使用。
- **Mikrotik-Advertise-Interval** - 两次广告之间的时间。服务器可以多次发送该属性。值按顺序用于每次成功的广告，到达列表末尾时使用最后一个值。
- **WISPr-Redirection-URL** - 登录成功后 HotSpot 客户端被重定向到的 URL。
- **WISPr-Bandwidth-Min-Up** - HotSpot 客户端上传的最小数据速率（CIR）。
- **WISPr-Bandwidth-Min-Down** - HotSpot 客户端下载的最小数据速率（CIR）。
- **WISPr-Bandwidth-Max-Up** - HotSpot 客户端上传的最大数据速率（MIR）。
- **WISPr-Bandwidth-Max-Down** - HotSpot 客户端下载的最大数据速率（MIR）。
- **WISPr-Session-Terminate-Time** - 用户断开连接的时间，格式为“YYYY-MM-DDThh:mm:ssTZD”：Y - 年；M - 月；D - 日；T - 日期与时间之间的分隔符；h - 小时（24 小时制）；m - 分钟；s - 秒；TZD - 时区，形式为“+hh:mm”、“+hhmm”、“-hh:mm”或“-hhmm”。

Mikrotik-Rate-Limit 优先于其他设置数据速率的方式。Ascend 属性次之，WISPr 属性最后。

### 速率限制格式 {#rate-limit-format}

Mikrotik-Rate-Limit 的格式如下：

```text
rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate]
[rx-burst-threshold[/tx-burst-threshold]
[rx-burst-time[/tx-burst-time] [priority [rx-rate-min[/tx-rate-min]]]]]]
```

该值为一行，字段之间用空格分隔。速率以路由器为视角：`rx` 表示客户端的上传，`tx` 表示下载。所有速率均为数字，可带可选后缀 `k`（1 000）或 `M`（1 000 000）。

- 如果未设置 `tx-rate`，则它与 `rx-rate` 相同。突发速率、突发阈值和突发时间也是如此。
- 如果未设置突发阈值但设置了突发速率，则 `rx-rate` 和 `tx-rate` 即为突发阈值。
- 如果未设置突发时间，则默认为 1 秒。
- `priority` 为 1 到 8，其中 1 为最高优先级。
- 如果未设置 `rx-rate-min` 和 `tx-rate-min`，则它们与 `rx-rate` 和 `tx-rate` 相同。它们的值不能高于 `rx-rate` 和 `tx-rate`。

Examples:

- **128k** - rx-rate=128000, tx-rate=128000 (no bursts).
- **64k/128M** - rx-rate=64000, tx-rate=128000000.
- **64k 256k** - rx/tx-rate=64000, rx/tx-burst-rate=256000, rx/tx-burst-threshold=64000, rx/tx-burst-time=1s.
- **64k/64k 256k/256k 128k/128k 10/10** - rx/tx-rate=64000, rx/tx-burst-rate=256000, rx/tx-burst-threshold=128000, rx/tx-burst-time=10s.

### Accounting-Request

计费请求包含 Access-Request 的属性（不含密码属性和 Message-Authenticator），以及以下属性：

- **Acct-Status-Type** - Start、Stop 或 Interim-Update。
- **Acct-Authentic** - 会话是由 RADIUS 还是由路由器认证的。
- **Class** - 服务器的 Cookie，即 Access-Accept 中收到的内容。
- **Acct-Delay-Time** - 路由器尝试发送此请求所持续的时间。
- **Event-Timestamp** - 事件发生的时间。
- **Framed-IP-Address** - 客户端的地址。

Stop 和 Interim-Update 请求还包含：

- **Acct-Session-Time** - 连接在线时长（秒）。
- **Acct-Input-Octets** - 从客户端接收的字节数：客户端的上传量。
- **Acct-Input-Gigawords** - 从客户端接收字节数的高 32 位（第 32..63 位，当第 0..31 位通过 Acct-Input-Octets 发送时）。
- **Acct-Input-Packets** - 从客户端接收的数据包数。
- **Acct-Output-Octets** - 发送到客户端的字节数：客户端的下载量。
- **Acct-Output-Gigawords** - 发送到客户端字节数的高 32 位（第 32..63 位，当第 0..31 位通过 Acct-Output-Octets 发送时）。
- **Acct-Output-Packets** - 发送到客户端的数据包数。

Stop 请求还包含：

- **Acct-Terminate-Cause** - 会话结束的原因（参见 RFC 2866 第 5.10 章）。

### 授权变更 {#change-of-authorization}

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
