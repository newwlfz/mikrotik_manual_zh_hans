---
sidebar_key: "authentication-authorization-accounting/user-manager"
sidebar_position: 6
title: "User Manager"
description: 'User Manager is the RADIUS server of RouterOS: add routers and users, send RADIUS attributes, limit speed, traffic and time with profiles, change the plan of a connected user with CoA, limit simultaneous sessions, use user names with a domain and send other realms to another server, use one-time passwords, create vouchers and reports, and back up the database.'
tags:
  - 'radius'
  - 'authentication'
  - 'authorization'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/user-manager
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T13:42:36.384Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

User Manager 是运行在 RouterOS 上的 RADIUS 服务器。它为多台路由器维护同一个用户数据库，每台路由器通过 [RADIUS](/docs/authentication-authorization-accounting/radius) 客户端请求它认证用户。DHCP、[Dot1X](/docs/authentication-authorization-accounting/dot1x)、HotSpot、IPsec、[PPP](/docs/authentication-authorization-accounting/ppp-aaa)、无线以及路由器登录均可使用它。

- User Manager 是一个单独的[软件包](/docs/getting-started/installation-and-upgrade/packages)，即 `user-manager`。它适用于除 SMIPS 外的所有架构。数据库存储在路由器上，因此请检查磁盘较小设备的可用空间。
- 认证方法包括 PAP、CHAP、MS-CHAP、MS-CHAPv2、EAP-TLS、EAP-TTLS 和 EAP-PEAP。
- 许可级别限制活动会话的数量：请参阅 [MikroTik 设备](/docs/getting-started/routeros-licensing/mikrotik-hardware) 和 [x86 与 CHR](/docs/getting-started/routeros-licensing/x86) 的表格。同一用户的两个会话按两个会话计算。
- User Manager 遵循 [RFC 2865](https://tools.ietf.org/html/rfc2865) 和 [RFC 3579](https://tools.ietf.org/html/rfc3579)。

![PPPoE, DHCP and VPN servers, wireless access points, 802.1X switches and HotSpot routers send RADIUS requests to User Manager](/img/074aaadffaa40983.webp)

这些示例使用两台路由器。User Manager 运行在路由器 172.31.30.195 上。路由器 172.31.30.25 是 L2TP 和 PPPoE 服务器，并将其用户发送到 User Manager。向 RADIUS 服务器发起请求的路由器称为 NAS（网络访问服务器）。

## 添加路由器和用户 {#add-a-router-and-a-user}

在 User Manager 路由器上，启用 User Manager，使用共享密钥添加 NAS，并添加用户：

```ros
/user-manager/set enabled=yes
/user-manager/router/add name=vpn-server address=172.31.30.25 \
    shared-secret=Radius-Secret-1
/user-manager/user/add name=mario password=Mario-Pass-1
```

在 NAS 上，将 User Manager 添加为 RADIUS 服务器，使用相同的密钥，并让 PPP 使用 RADIUS：

```ros
/radius/add address=172.31.30.195 secret=Radius-Secret-1 service=ppp
/radius/incoming/set accept=yes
/ppp/aaa/set use-radius=yes interim-update=1m
```

- `/radius/incoming/set accept=yes` 允许 User Manager 更改和断开会话。User Manager 需要它来实施限制、更改套餐和关闭会话。如果 NAS 在 `/radius/incoming` 中监听另一个 `port`，请在路由器条目的 `coa-port` 中设置相同的端口。
- `interim-update` 使 NAS 每分钟发送一次会话的计数器。User Manager 在收到计数器时检查限制。
- User Manager 监听 UDP 端口 1812（认证）和 1813（计费）。User Manager 路由器的防火墙必须接受来自 NAS 的这些端口，并且 NAS 的防火墙必须接受来自 User Manager 的 `/radius/incoming` 的 `port`（默认 3799）。

家庭或办公路由器的默认防火墙会在 WAN 侧丢弃这些数据包。请在默认丢弃规则之前接受它们。在 User Manager 路由器上：

```ros
/ip/firewall/filter/add chain=input action=accept protocol=udp \
    dst-port=1812,1813 src-address=172.31.30.25 comment="RADIUS from NAS" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

在 NAS 上：

```ros
/ip/firewall/filter/add chain=input action=accept protocol=udp \
    dst-port=3799 src-address=172.31.30.195 comment="RADIUS CoA" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

当 mario 连接到 L2TP 服务器时，会话会显示在 User Manager 中：

```ros
[admin@MikroTik] > /user-manager/session/print detail
Flags: A - ACTIVE
0  A user=mario acct-session-id="81100080" nas-port-type=virtual
     nas-ip-address=172.31.30.25 nas-identifier="nas1"
     calling-station-id="172.31.30.195" user-address=10.0.0.99 status=start
     started=2026-11-19 13:25:28 uptime=0s download=0 upload=0
     last-accounting-packet=2026-11-19 13:25:28
```

仅当 NAS 发送计费信息时，才会列出会话。`/user-manager/router/monitor` 用于统计路由器的请求数：

```ros
[admin@MikroTik] > /user-manager/router/monitor [find] once
      broken-requests: 0
     unknown-requests: 0
      access-requests: 1
      access-failures: 0
  accounting-requests: 2
  accounting-failures: 0
       disconnect-ack: 0
       disconnect-nak: 0
              coa-ack: 0
              coa-nak: 0
      sent-from-cache: 0
```

User Manager 也可以为其运行所在的路由器提供服务。添加一个路由器条目，并添加一个地址为 127.0.0.1 的 `/radius` 条目。本页末尾附近的 L2TP/IPsec 示例就是此类完整配置。

与 NAS 的连接可通过 RadSec 加密：请参阅 [RADIUS](/docs/authentication-authorization-accounting/radius)。使用 RadSec 时，User Manager 在 TLS 连接内发送更改请求和断开请求，并且不使用 `coa-port`。

## 向 NAS 发送 RADIUS 属性 {#send-radius-attributes-to-the-nas}

User Manager 将用户的属性添加到 Access-Accept 消息中。NAS 会将这些属性应用到会话。该用户始终获取地址 10.0.0.5：

```ros
/user-manager/user/set [find name=mario] \
    attributes=Framed-IP-Address:10.0.0.5
```

具有固定地址的用户只能有一个会话，因此请保持 `shared-users=1`。

`/user-manager/user/monitor` 显示用户获得的属性：

```ros
[admin@MikroTik] > /user-manager/user/monitor [find name=mario] once
         total-uptime: 31s                                             
       total-download: 469                                             
         total-upload: 1901                                            
      active-sessions: 1                                               
  active-sub-sessions: 1                                               
   attributes-details: Framed-IP-Address:10.0.0.5:ip-address:0x0A000005
```

多个属性之间用逗号分隔：

```ros
/user-manager/user/set [find name=mario] \
    attributes=Mikrotik-Address-List:vpn-users,Acct-Interim-Interval:120
```

这会替换用户之前的属性。

`/user-manager/attribute` 包含 User Manager 已知的属性，预定义属性列表位于本页末尾。要发送其他属性，请先加上该属性的编号：

```ros
/user-manager/attribute/add name=Reply-Message type-id=18 \
    value-type=string
```

[RADIUS](/docs/authentication-authorization-accounting/radius) 说明了 RouterOS 如何处理各个属性。

## 用户组 {#group-users}

组可以为多个用户赋予相同的属性，并设置该组用户可使用的认证方式。下面的组从地址池 `branch-pool` 中为其用户分配地址，该地址池必须存在于 NAS 上：

```ros
/user-manager/user/group/add name=branch outer-auths=mschap2,chap \
    attributes=Framed-Pool:branch-pool
/user-manager/user/set [find name=mario] group=branch
```

- 新建的组没有认证方法。请设置 `outer-auths`，否则该组的用户无法登录。
- `outer-auths` 是请求本身使用的认证方法：`pap`、`chap`、`mschap1`、`mschap2`、`eap-tls`、`eap-ttls`、`eap-peap`、`eap-mschap2`。
- `inner-auths` 是 EAP-TTLS 或 EAP-PEAP 隧道内部使用的认证方法：`ttls-pap`、`ttls-chap`、`ttls-mschap1`、`ttls-mschap2`、`peap-mschap2`。
- 内置两个组。`default` 允许所有方法，是新用户所属的组。`default-anonymous` 允许使用不带内部方法的 EAP-TTLS 和 EAP-PEAP。

对于 EAP 方法，请将来自[证书](/docs/authentication-authorization-accounting/certificates)存储的服务器证书设置到 `/user-manager` 的 `certificate` 中。

## 使用配置文件限制速度、流量和时间 {#limit-speed-traffic-and-time-with-profiles}

不使用配置文件时，用户只需提供名称和密码。设置 `use-profiles=yes` 后，每个用户都必须有有效的配置文件，各项限制由配置文件设定。该设置适用于所有用户：在启用该设置之前，请为现有用户（包括路由器登录账号）分配配置文件。

各部分如下：

- 限制（`/user-manager/limitation`）是一组限制值：速度、流量、时间。
- 配置文件（`/user-manager/profile`）是供用户使用的套餐方案。它具有有效期，并可设置价格。
- 配置文件限制（`/user-manager/profile-limitation`）将限制关联到配置文件，并指定生效的日期和时间段。
- 用户配置文件（`/user-manager/user-profile`）为某个用户分配配置文件。

此示例为 mario 分配一个 30 天套餐，上传 5 Mbps、下载 10 Mbps：

```ros
/user-manager/set use-profiles=yes
/user-manager/limitation/add name=10M rate-limit-rx=5M \
    rate-limit-tx=10M
/user-manager/profile/add name=home name-for-users="Home 10M" \
    validity=30d
/user-manager/profile-limitation/add profile=home limitation=10M
/user-manager/user-profile/add user=mario profile=home
```

`rx` 值限制 NAS 从用户接收的数据（上传），`tx` 值限制 NAS 发送给用户的数据（下载）。User Manager 通过 Mikrotik-Rate-Limit 属性下发速度，NAS 在用户下次登录时为其创建队列：

```ros
[admin@MikroTik] > /queue/simple/print
Flags: D - DYNAMIC
0 D name="<l2tp-mario>" target=<l2tp-mario> parent=none packet-marks=""
    priority=8/8 queue=default-small/default-small limit-at=5M/10M
    max-limit=5M/10M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
    bucket-size=0.1/0.1
```

之后当限制的速度发生变化时，User Manager 会立即将新速度发送给已连接的用户。

用户配置文件显示该套餐的状态以及结束时间：

```ros
[admin@MikroTik] > /user-manager/user-profile/print detail
0  user=mario profile=home state=running-active end-time=2026-12-26 08:56:06
```

| 状态 | 含义 |
| :-- | :-- |
| `waiting` | 该配置文件设置了 `starts-when=first-auth`，且用户尚未登录。 |
| `running-active` | 用户当前正在使用的配置文件。 |
| `running` | 有效但未使用的配置文件：用户正在使用另一个配置文件，或此配置文件的限制已达上限。 |
| `used` | 有效期已过。该配置文件无法再次使用。 |

:::warning
RouterOS 的 IPsec 服务不施加速率限制。
:::

### 流量和时间限制 {#traffic-and-time-limits}

`download-limit`、`upload-limit`、`transfer-limit`（下载和上传合计）和 `uptime-limit` 用于设置用户可使用的量：

```ros
/user-manager/limitation/set [find name=10M] transfer-limit=50G \
    uptime-limit=10h
```

- 这些限制按用户的所有会话合计计算，而不是按每个会话分别计算。
- User Manager 在 NAS 发送会话计数器时，以及限制发生变化时检查这些限制。NAS 必须发送带临时更新的计费信息，并且必须接受断开请求（`/radius/incoming/set accept=yes`）。
- 达到限制且用户没有其他配置文件时，User Manager 会断开该会话。该会话带有 `terminate-cause=um-limits-reached`，后续登录会被拒绝。当用户有其他配置文件时，用户会保持连接并获得该配置文件，如下一节所示。
- `reset-counters-interval` 会按小时、天、周或月清除用户的计数器，从 `reset-counters-start-time` 起算。

### 有效期 {#validity}

`validity` 表示用户可以使用某个配置文件的时长。使用 `starts-when=assigned` 时，从配置文件分配给用户时开始计时。使用 `starts-when=first-auth` 时，从首次登录开始计时：

```ros
/user-manager/limitation/add name=1M rate-limit-rx=1M \
    rate-limit-tx=1M
/user-manager/profile/add name=trial validity=1d \
    starts-when=first-auth
/user-manager/profile-limitation/add profile=trial limitation=1M
```

有效期结束后，User Manager 会断开会话，用户配置文件的状态变为 `used`。

### 多个配置文件和限制 {#several-profiles-and-limitations}

- 一个用户可以拥有多个配置文件，但一次只使用一个。当配置文件到期或其限制达到时，用户会获得下一个配置文件。`/user-manager/user-profile/activate-user-profile` 可立即将某个配置文件设为活动配置文件。
- 要在达到流量限制后降低用户速度而不切断用户，请为用户分配两个配置文件：第一个带限制，第二个速度较低且无限制。达到限制时，User Manager 会将第二个配置文件设为活动状态，并通过 CoA 请求将其速度发送给 NAS。用户保持连接。
- 一个配置文件可以针对不同的日期和时间段设置多个限制。这样可以在白天提供全速，在夜间提供较低速度：

```ros
/user-manager/profile-limitation/set [find profile=home] \
    from-time=6h till-time=23h59m59s
/user-manager/profile-limitation/add profile=home limitation=1M \
    from-time=0s till-time=6h
```

- 在配置文件没有任何限制覆盖的时间段，用户无法登录。
- 当某个配置文件的多个限制覆盖同一时间段时，用户必须同时遵守所有这些限制。例如，一个限制可以设置按天的流量限制，另一个可以设置按月的流量限制。

## 在用户已连接时更改套餐 {#change-a-plan-while-the-user-is-connected}

User Manager 通过向 NAS 发送 Change of Authorization（CoA）请求来更改正在运行的会话，而用户保持连接状态。NAS 必须接受这些请求（`/radius/incoming/set accept=yes`）。本节中的示例使用 PPPoE 服务器作为 NAS。

以下操作会立即将 mario 从 `home` 配置文件切换到更快的配置文件：

```ros
/user-manager/limitation/add name=50M rate-limit-rx=10M \
    rate-limit-tx=50M
/user-manager/profile/add name=fast name-for-users="Fast 50M" \
    validity=30d
/user-manager/profile-limitation/add profile=fast limitation=50M
/user-manager/user-profile/add user=mario profile=fast
/user-manager/user-profile/activate-user-profile \
    [find user=mario profile=fast]
```

NAS 会替换 mario 的队列，因此该队列会获得新的编号，并对该请求进行计数：

```ros
[admin@MikroTik] > /queue/simple/print where dynamic
Flags: D - DYNAMIC
1 D name="<pppoe-mario>" target=<pppoe-mario> parent=none packet-marks=""
    priority=8/8 queue=default-small/default-small limit-at=10M/50M
    max-limit=10M/50M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
    bucket-size=0.1/0.1
```

```ros
[admin@MikroTik] > /radius/incoming/monitor once
      requests: 1
  bad-requests: 0
          acks: 1
          naks: 0
```

新配置文件已生效。旧配置文件保持 `running` 状态：

```ros
[admin@MikroTik] > /user-manager/user-profile/print detail
0  user=mario profile=home state=running end-time=2026-12-26 08:56:06
 
1  user=mario profile=fast state=running-active end-time=2026-12-26 08:56:26
```

可以删除旧配置文件。用户仍保持连接：

```ros
/user-manager/user-profile/remove [find user=mario profile=home]
```

限制的更改会作用于每个已连接且拥有该限制的用户。这会提高 `fast` 计划的速度：

```ros
/user-manager/limitation/set [find name=50M] rate-limit-rx=20M \
    rate-limit-tx=100M
```

```ros
[admin@MikroTik] > /queue/simple/print where dynamic
Flags: D - DYNAMIC
2 D name="<pppoe-mario>" target=<pppoe-mario> parent=none packet-marks=""
    priority=8/8 queue=default-small/default-small limit-at=20M/100M
    max-limit=20M/100M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
    bucket-size=0.1/0.1
```

NAS 的计数器会累加，因此 `requests` 和 `acks` 各增加 1：

```ros
[admin@MikroTik] > /radius/incoming/monitor once
      requests: 2
  bad-requests: 0
          acks: 2
          naks: 0
```

### User Manager 向 NAS 发送的内容 {#what-user-manager-sends-to-the-nas}

| User Manager 中的更改 | 向 NAS 发送的请求 |
| :-- | :-- |
| 限制的速度（`rate-limit-rx`、`rate-limit-tx` 以及突发、优先级和最小值） | 携带新 Mikrotik-Rate-Limit 的 CoA |
| 在活动配置文件中添加或移除限制 | CoA |
| `/user-manager/user-profile/activate-user-profile` | CoA |
| 达到流量或时间限制，且用户还有其他配置文件 | 携带下一个配置文件速度的 CoA |
| 达到流量或时间限制，且用户没有其他配置文件 | 断开连接 |
| 用户被禁用或移除 | 断开连接 |
| 正在使用的用户配置文件被移除，且用户没有其他配置文件 | 断开连接 |
| `/user-manager/session/close-session` | 断开连接 |
| 已设置 `use-profiles=yes`，且已连接用户没有配置文件 | 断开连接 |
| 用户或组的 `attributes` | 不发送任何请求。NAS 会在下次登录时获取新属性。 |

- 请求包含会话的 User-Name、Acct-Session-Id、Framed-IP-Address 和 Calling-Station-Id。借助这些属性，RouterOS NAS 可以找到 PPP、HotSpot 和 DHCP 会话。
- NAS 的路由器登录服务不支持这些请求，并以 NAK 应答。收到 CoA-NAK 后，User Manager 会发送断开连接请求，但该请求也会被拒绝，用户仍保持登录状态。

### 当 NAS 不响应时 {#when-the-nas-does-not-answer}

User Manager 每隔五秒发送一次请求，共发送三次。当 NAS 不应答时，更改不会送达用户：用户仍以旧设置保持连接在 NAS 上。`/user-manager/router/monitor` 不会把 ACK 或 NAK 计为该请求的应答。请检查：

- 在 NAS 的 `/radius/incoming` 中配置 `accept=yes`，并确保其中的 `port` 与路由器条目的 `coa-port` 使用同一端口。默认端口为 3799。
- NAS 的防火墙在该端口上允许来自 User Manager 的 UDP。
- NAS 在 `/radius` 中配置了 User Manager，其地址为请求的来源地址。NAS 使用第一条 `/radius` 条目的密钥校验请求，该条目的地址为请求的源地址；对于来自其他地址的请求，NAS 不应答。
- User Manager 从路由为 NAS 选定的地址发送请求。当 User Manager 所在路由器有多个地址时，请确保通往 NAS 的路由使用 NAS 在 `/radius` 中配置的地址。

然后在 NAS 上断开该用户。PPP 客户端会自动重新连接，HotSpot 用户会在登录页面重新登录。新会话将获得当前设置：

```ros
/ppp/active/remove [find name=mario]
/ip/hotspot/active/remove [find user=mario]
```

## 限制并发会话 {#limit-simultaneous-sessions}

用户的 `shared-users` 用于设置该用户可同时拥有的会话数。默认值为 1。

```ros
/user-manager/user/set [find name=mario] shared-users=2
```

当用户达到该上限后再次登录时，User Manager 会拒绝新的登录，并断开该用户最早的会话。随后，新设备的再次尝试会被接受。为此，NAS 必须接受断开请求。

配置文件的 `override-shared-users` 会在用户使用该配置文件期间替换用户自身的值。

## 限制用户的连接来源 {#restrict-where-a-user-connects-from}

用户的 `caller-id` 会与请求中的 Calling-Station-Id 属性进行比较。对于 L2TP 用户，这是用户连接所用的地址；对于 PPPoE 用户和某些其他服务，这是 MAC 地址。来自其他地址的登录会被拒绝。

```ros
/user-manager/user/set [find name=mario] caller-id=192.0.2.20
```

要移除此限制，请清除该值：

```ros
/user-manager/user/set [find name=mario] caller-id=""
```

## 带域名的用户名 {#user-names-with-a-domain}

User Manager 会比较完整的用户名。以 `luigi@example.net` 登录的用户在 User Manager 中必须具有此名称：

```ros
/user-manager/user/add name=luigi@example.net password=Luigi-Pass-1
/user-manager/user-profile/add user=luigi@example.net profile=home
```

```ros
[admin@MikroTik] > /user-manager/session/print where active
Flags: A - ACTIVE
4  A user=luigi@example.net acct-session-id="81300024" nas-port-type=ethernet
     nas-port-id="access" nas-ip-address=172.31.30.25 nas-identifier="nas1"
     calling-station-id="F6:34:B6:38:23:90" user-address=10.0.0.196
     status=start started=2026-11-26 09:06:52 uptime=0s download=0 upload=0
     last-accounting-packet=2026-11-26 09:06:52
```

- 当仅存在 `mario` 时，以 `mario@example.net` 登录会被拒绝。日志中显示 `username doesn't exist`。
- RouterOS NAS 会将形式为 `EXAMPLE\mario` 的名称作为 `mario` 发送，并将 `EXAMPLE` 放入 MS-CHAP-Domain 属性。随后 User Manager 会检查用户 `mario`。在 User Manager 中，`EXAMPLE\mario` 和 `OTHER\mario` 都是用户 `mario`。

## 将另一个域的用户发送到另一台服务器 {#send-the-users-of-another-realm-to-another-server}

NAS 可以将一个域（realm）的用户发送到另一台 RADIUS 服务器，并将所有其他用户发送到 User Manager。在此示例中，`partner.example` 的用户属于某个合作伙伴，其 RADIUS 服务器为 172.31.29.183。在 NAS 上，将合作伙伴的服务器添加到 User Manager 条目之前：

```ros
/radius/add address=172.31.29.183 secret=Partner-Secret-1 \
    service=ppp domain=partner.example \
    place-before=[find address=172.31.30.195]
```

NAS 使用第一个与用户匹配的条目，而 `domain` 为空的条目会匹配所有用户。当 User Manager 条目位于最前面时，User Manager 会拒绝合作伙伴的用户，并且 NAS 不会询问下一台服务器。

```ros
[admin@MikroTik] > /radius/print
Columns: SERVICE, DOMAIN, ADDRESS
# SERVICE  DOMAIN           ADDRESS      
0 ppp      partner.example  172.31.29.183
1 ppp                       172.31.30.195
```

用户 `mario@partner.example` 通过合作伙伴的服务器登录。合作伙伴的服务器会收到完整名称（含域名）：

```ros
[admin@MikroTik] > /ppp/active/print where name=mario@partner.example
Flags: R - RADIUS
Columns: NAME, SERVICE, CALLER-ID, ADDRESS, UPTIME
#   NAME                   SERVICE  CALLER-ID          ADDRESS     UPTIME
1 R mario@partner.example  pppoe    3A:64:9B:7C:74:6B  10.0.0.195  9s
```

```ros
[admin@MikroTik] > /radius/monitor [find domain=partner.example] once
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

- 合作伙伴的服务器必须将 NAS 作为客户端，并使用相同的 secret。
- 会话的计费会计入与登录相同的条目。
- 当合作伙伴的服务器无应答时，NAS 会查询下一个匹配条目。随后 User Manager 条目会收到带有完整名称的请求，并且仅当 User Manager 中存在使用该名称的用户时，该用户才能登录。
- 在合作伙伴用户连接到的每台 NAS 上添加该条目。User Manager 不会将请求转发到其他服务器。
- `/radius` 条目的 `realm` 会在其请求中设置 Mikrotik-Realm 属性，例如用于告知合作伙伴该用户来自哪个网络。用户名不会改变。User Manager 不使用该属性。
- 对于 HotSpot，HotSpot 服务器配置文件的 `radius-default-domain` 会将配置文件中的所有登录发送到具有相同 `domain` 的条目，其他域名的名称也不例外。名称按用户输入的原样发送，且 MS-CHAP-Domain 和 Mikrotik-Realm 使用默认域名。

:::warning
NAS 会针对每个会话接受来自 `/radius` 中每台服务器的更改请求和断开请求。合作伙伴的服务器也可以更改和断开 User Manager 用户的会话。仅添加你信任的服务器。
:::

## 使用一次性密码 {#use-one-time-passwords}

使用 `otp-secret` 时，用户必须在密码中添加基于时间的一次性密码（TOTP）。该验证码为六位数字，每 30 秒变化一次。

```ros
/user-manager/user/add name=luigi password=Luigi-Pass-2 \
    otp-secret=JBSWY3DPEHPK3PXP
/user-manager/user-profile/add user=luigi profile=home
```

- `otp-secret` 是 Base32 格式的密钥，Google Authenticator 等身份验证器应用即使用该格式。请在应用中输入相同的密钥。
- 用户将密码和验证码一起输入。当应用显示 620872 时，luigi 使用 `Luigi-Pass-2620872` 登录。
- 仅提供密码会被拒绝，且验证码仅能用于一次登录。
- 验证码取决于时间。请正确设置 User Manager 路由器的 [clock](/docs/system-information-and-utilities/clock)，例如使用 NTP 客户端。

### 使用一次性密码登录路由器 {#log-in-to-the-router-with-a-one-time-password}

这样可为路由器登录增加第二因素。示例在同一台路由器上运行 User Manager，因此地址为 127.0.0.1。

将路由器添加到 User Manager 并添加用户。Mikrotik-Group 属性用于设置登录的[用户组](/docs/authentication-authorization-accounting/user)：

```ros
/user-manager/set enabled=yes
/user-manager/router/add name=local address=127.0.0.1 \
    shared-secret=Radius-Secret-2
/user-manager/user/add name=carol password=Carol-Pass-1 \
    otp-secret=JBSWY3DPEHPK3PXP attributes=Mikrotik-Group:full
/user-manager/user-profile/add user=carol profile=home
```

让路由器登录使用 RADIUS：

```ros
/radius/add address=127.0.0.1 secret=Radius-Secret-2 service=login
/user/aaa/set use-radius=yes
```

- 路由器先检查本地用户。仅当名称不是本地用户时，才向 RADIUS 请求。
- 若没有 Mikrotik-Group 属性，用户将获得 `/user/aaa` 中 `default-group` 指定的组。
- 本地账户无需验证码即可登录。请保留一个使用强密码的本地管理员账户：当 User Manager 无响应或时钟不正确时，这是登录的途径。

将密钥添加到身份验证器应用。登录时，输入密码和应用显示的验证码：

![An authenticator application shows the six-digit code for 192.168.88.1 and the seconds until it changes](/img/73454df958b000d2.jpg)

## Create many users at once

`add-batch-users` creates users with random names and passwords. This creates three users with six lowercase letters as the name and a password of eight letters and digits, and gives them a profile:

```ros
/user-manager/user/add-batch-users number-of-users=3 \
    username-length=6 username-characters=lowercase \
    password-length=8 \
    password-characters=lowercase,numbers,uppercase \
    profile=trial comment=guests
```

`username-prefix` starts all the names with the same text.

## Export and print user credentials

`generate-voucher` writes the names and passwords of users to a file from a template. The templates are in the folder `um5files/PRIVATE/TEMPLATES/vouchers` of the router:

- `printable_vouchers.html` makes a page of cards to print.
- `export.csv` and `export.xml` make a list for another program.

```ros
/user-manager/user/generate-voucher \
    voucher-template=printable_vouchers.html [find comment=guests]
/user-manager/user/generate-voucher voucher-template=export.csv \
    [find]
```

The files are written to `um5files/PRIVATE/GENERATED/vouchers` with `gen_` before the name of the template. The CSV file has one line for each user:

```text
Login,Password
"mario","Mario-Pass-1"
"rriieu","s3W4t9kt"
"ysdlre","syCVSvKO"
"vqbnad","OGs4Ca7C"
```

By default, each user gets a card with the user name, the password and the name of the profile:

![Three printable vouchers with the MikroTik logo, the user name, the password, the profile name trial and the text "If you want to extend time, please contact reception"](/img/abee06aa890ea583.png)

The files can be copied from the router as any other [file](/docs/system-information-and-utilities/files), or opened in a web browser at `/um/PRIVATE/GENERATED/vouchers/`. The web server refuses the `PRIVATE` folder until a name and a password are set:

```ros
/user-manager/advanced/set web-private-username=report \
    web-private-password=Report-Pass-1
```

The templates can be changed. They can use these variables:

- `$(username)` - the name of the user.
- `$(password)` - the password of the user.
- `$(userprofname)` - the profile that the user has now.
- `$(userprofendtime)` - the time when the profile ends, if it has an end.

## Generate a usage report

`generate-report` writes the sessions to a file, for example for billing. The template `report_default.html` is in `um5files/PRIVATE/TEMPLATES/reports`:

```ros
/user-manager/generate-report report-template=report_default.html \
    columns=username,uptime,download,upload
```

The report is written to `um5files/PRIVATE/GENERATED/reports/gen_report_default.html`. In a web browser it is at `/um/PRIVATE/GENERATED/reports/gen_report_default.html`.

![A usage report with the user name, uptime, download and upload columns](/img/1a6f9e70c884c21f.webp)

## See and close sessions

`/user-manager/session` has the active and the finished sessions with their counters. `status` shows which accounting messages were received:

- `start`, `interim`, `stop` - the accounting messages of the session.
- `close-acked` - the session is closed. A closed session can also have `expired`.

`terminate-cause` shows why a session ended: for example `user-request` when the user disconnected, `um-limits-reached` when a limit was reached, `um-user-disabled` when the user was disabled, and `um-admin-request` after `close-session` (`admin-reset` for a HotSpot session).

To disconnect a user, close the session. The NAS must accept disconnect requests:

```ros
/user-manager/session/close-session [find user=mario active]
```

`/user-manager/user/monitor` shows the totals of a user, and `/user-manager/router/reset-counters` clears the counters of a router.

## Web page for users

Each user can open a web page to see the statistics of the account and the profiles. The page is at `/um/` of the User Manager router, for example `http://172.31.30.195/um/`. It uses the `www` and `www-ssl` [services](/docs/system-information-and-utilities/services) of the router.

The page can be changed. Its files are in the folder `um5files`:

| File | Description |
| :-- | :-- |
| **css/login.css** | Style sheet of the login page. |
| **css/user.css** | Style sheet of the page of the user. |
| **img/PayPal\_mark\_37x23.gif** | PayPal logo. |
| **img/ajax-loader.gif** | Image that is shown while a page loads. |
| **img/mikrotik\_logo.png** | MikroTik logo that is shown on all pages. |
| **js/generic.js** | JavaScript file of all pages. |
| **js/login.js** | JavaScript file of the login page. |
| **js/user.js** | JavaScript file of the page of the user. |
| **user/login\_dynamic.html** | Layout of the login page. |
| **user/user\_dynamic.html** | Layout of the page of the user. |

### Sell profiles

Users can buy a profile on the web page and pay with PayPal. Set the PayPal API account in `/user-manager/advanced` (`paypal-allow`, `paypal-user`, `paypal-password`, `paypal-signature`, `paypal-currency`) and give the profile a `price`.

A profile with a price has the button **Buy this Profile**:

![The profile list with the Buy this Profile button](/img/a947415d24d11d74.webp)

The user continues on the PayPal page, selects how to pay and confirms with **Pay Now**:

![The PayPal checkout page with the PayPal balance and a card to pay with, and the Pay Now button](/img/368b0af05bc7f389.webp)

When the payment is completed, User Manager asks PayPal to approve it. After the approval the profile is given to the user.

![The purchased profile in the list of the user](/img/39c330686cc9db0e.webp)

`/user-manager/payment` lists the payments. Only a payment with the status `approved` is complete. `paypal-use-sandbox=yes` uses the test environment of PayPal.

## Back up and move the database

User Manager keeps its users, profiles, routers, sessions and payments in its own database, in the folder set with `db-path` of `/user-manager/database`.

- The system [backup](/docs/getting-started/configuration-management/backup) and `/export` of the router do not include the database.
- `enabled` and `db-path` are part of the router configuration, not of the database. A configuration reset changes them.
- Save the database before and after large changes.

```ros
/user-manager/database/save name=um-backup
```

This writes the file `um-backup.umb`. `overwrite=yes` replaces a file that exists. To restore, also on another router, copy the file to the router and load it:

```ros
/user-manager/database/load name=um-backup
```

`load` replaces the database with the saved one. `/user-manager/database/optimize-db` compacts the database file.

On a new router, install the `user-manager` package and set `enabled=yes` as well: these are not in the saved file. If the address of the User Manager router changes, change it in the `/radius` entry of each NAS.

### Migrate from RouterOS v6

After an upgrade from RouterOS v6, User Manager starts with a new, empty database. To convert the old one, the folder of the old User Manager (`user-manager`) with all its files must be on the router. The folder can be renamed or copied to another router.

```ros
/user-manager/database/migrate-legacy-db \
    database-path=user-manager
```

The command converts the users, profiles, user profiles, limitations, profile limitations, user counters, routers and sessions. `overwrite=yes` replaces the current database.

## L2TP/IPsec server with User Manager on the same router

In this example one router is the L2TP/IPsec server and runs User Manager for its users. It is a separate router with a new configuration, not the routers of the earlier examples.

![Two clients connect over the internet to the router with L2TP/IPsec tunnels](/img/5cb98b1471afb086.webp)

Enable User Manager, add the router itself as a NAS, and add a user:

```ros
/user-manager/set enabled=yes
/user-manager/router/add name=local address=127.0.0.1 \
    shared-secret=Radius-Secret-2
/user-manager/user/add name=user1 password=Example-pass-1
```

Add the RADIUS client with the same secret and let PPP use it:

```ros
/radius/add address=127.0.0.1 secret=Radius-Secret-2 service=ppp
/radius/incoming/set accept=yes
/ppp/aaa/set use-radius=yes interim-update=1m
```

Add a pool for the users, set the addresses in the PPP profile, and enable the L2TP server with IPsec:

```ros
/ip/pool/add name=vpn-pool ranges=192.168.99.2-192.168.99.100
/ppp/profile/set default-encryption local-address=192.168.99.1 \
    remote-address=vpn-pool
/interface/l2tp-server/server/set enabled=yes use-ipsec=required \
    ipsec-secret=Example-ipsec-secret-1
```

The users of an L2TP/IPsec server are PPP users, so the service of the RADIUS client is `ppp`.

## Find why a login is refused

User Manager writes the reason to the log when the `manager` topic is logged:

```ros
/system/logging/add topics=manager action=memory
```

The log of the User Manager router then has a line for each refused request, for example `rejected for user: <guest1> no valid profile for this user`. Read it with `/log/print where topics~"manager"`.

| Reason in the log | What to check |
| :-- | :-- |
| `username doesn't exist` | The name is not in `/user-manager/user`. A name with a domain, such as `luigi@example.net`, must be added with the domain. |
| `Username or Password wrong.` | The name and the password. A user with `otp-secret` must add the current code to the password. |
| `OTP already used` | The code of a one-time password works for one login. Wait for the next code. |
| `no valid profile for this user` | `use-profiles=yes` is set and the user has no profile, or the validity of the profile is over. |
| `Uptime limit reached`, `Transfer limit reached` | The user reached a limit of the limitation. Give the user another profile, or wait for the counters to be cleared. |
| `simultaneous user session limit reached` | The user has `shared-users` sessions. User Manager disconnects the oldest one, and the next attempt is accepted. |

A login is also refused when the method of the request is not in `outer-auths` of the group of the user, and at a time that no limitation of the profile covers.

## Predefined attributes

These attributes exist in `/user-manager/attribute` after the installation. Vendor 14988 is MikroTik. [RADIUS](/docs/authentication-authorization-accounting/radius) explains the attributes.

| Attribute | Vendor ID | Type ID | Value type |
| :-- | :-- | --: | :-- |
| Framed-IP-Address | 0 (standard) | 8 | ip-address |
| Framed-IP-Netmask | 0 (standard) | 9 | ip-address |
| Session-Timeout | 0 (standard) | 27 | uint32 |
| Idle-Timeout | 0 (standard) | 28 | uint32 |
| Tunnel-Type | 0 (standard) | 64 | uint32 |
| Tunnel-Medium-Type | 0 (standard) | 65 | uint32 |
| Tunnel-Private-Group-ID | 0 (standard) | 81 | string |
| Acct-Interim-Interval | 0 (standard) | 85 | uint32 |
| Framed-Pool | 0 (standard) | 88 | string |
| Framed-IPv6-Prefix | 0 (standard) | 97 | ip6-prefix |
| Framed-IPv6-Pool | 0 (standard) | 100 | string |
| Delegated-IPv6-Prefix | 0 (standard) | 123 | ip6-prefix |
| Framed-IPv6-Address | 0 (standard) | 168 | ip-address |
| Mikrotik-Recv-Limit | 14988 | 1 | uint32 |
| Mikrotik-Xmit-Limit | 14988 | 2 | uint32 |
| Mikrotik-Group | 14988 | 3 | string |
| Mikrotik-Wireless-Forward | 14988 | 4 | uint32 |
| Mikrotik-Wireless-Skip-Dot1x | 14988 | 5 | uint32 |
| Mikrotik-Wireless-Enc-Algo | 14988 | 6 | uint32 |
| Mikrotik-Wireless-Enc-Key | 14988 | 7 | string |
| Mikrotik-Rate-Limit | 14988 | 8 | string |
| Mikrotik-Realm | 14988 | 9 | string |
| Mikrotik-Host-IP | 14988 | 10 | ip-address |
| Mikrotik-Mark-Id | 14988 | 11 | string |
| Mikrotik-Advertise-URL | 14988 | 12 | string |
| Mikrotik-Advertise-Interval | 14988 | 13 | uint32 |
| Mikrotik-Recv-Limit-Gigawords | 14988 | 14 | uint32 |
| Mikrotik-Xmit-Limit-Gigawords | 14988 | 15 | uint32 |
| Mikrotik-Wireless-PSK | 14988 | 16 | string |
| Mikrotik-Total-Limit | 14988 | 17 | uint32 |
| Mikrotik-Total-Limit-Gigawords | 14988 | 18 | uint32 |
| Mikrotik-Address-List | 14988 | 19 | string |
| Mikrotik-Wireless-MPKey | 14988 | 20 | string |
| Mikrotik-Wireless-Comment | 14988 | 21 | string |
| Mikrotik-Delegated-IPv6-Pool | 14988 | 22 | string |
| Mikrotik-DHCP-Option-Set | 14988 | 23 | string |
| Mikrotik-DHCP-Option-Param-STR1 | 14988 | 24 | string |
| Mikrotik-DHCP-Option-Param-STR2 | 14988 | 25 | string |
| Mikrotik-Wireless-VLANID | 14988 | 26 | uint32 |
| Mikrotik-Wireless-VLANIDtype | 14988 | 27 | uint32 |
| Mikrotik-Wireless-Minsignal | 14988 | 28 | string |
| Mikrotik-Wireless-Maxsignal | 14988 | 29 | string |
| Mikrotik-Switching-Filter | 14988 | 30 | string |

All predefined attributes are sent in Access-Accept messages. `packet-types` of an attribute can add Access-Challenge.

Values of Tunnel-Type ([RFC 2868](https://tools.ietf.org/html/rfc2868)):

| Value | Description |
| --: | :-- |
| 1 | Point-to-Point Tunneling Protocol (PPTP) |
| 2 | Layer Two Forwarding (L2F) |
| 3 | Layer Two Tunneling Protocol (L2TP) |
| 4 | Ascend Tunnel Management Protocol (ATMP) |
| 5 | Virtual Tunneling Protocol (VTP) |
| 6 | IP Authentication Header in the Tunnel-mode (AH) |
| 7 | IP-in-IP Encapsulation (IP-IP) |
| 8 | Minimal IP-in-IP Encapsulation (MIN-IP-IP) |
| 9 | IP Encapsulating Security Payload in the Tunnel-mode (ESP) |
| 10 | Generic Route Encapsulation (GRE) |
| 11 | Bay Dial Virtual Services (DVS) |
| 12 | IP-in-IP Tunneling |
| 13 | Virtual LAN |

Values of Tunnel-Medium-Type:

| Value | Description |
| --: | :-- |
| 1 | IPv4 (IP version 4) |
| 2 | IPv6 (IP version 6) |
| 3 | NSAP |
| 4 | HDLC (8-bit multidrop) |
| 5 | BBN 1822 |
| 6 | 802 (includes all 802 media plus Ethernet "canonical format") |
| 7 | E.163 (POTS) |
| 8 | E.164 (SMDS, Frame Relay, ATM) |
| 9 | F.69 (Telex) |
| 10 | X.121 (X.25, Frame Relay) |
| 11 | IPX |
| 12 | Appletalk |
| 13 | Decnet IV |
| 14 | Banyan Vines |
| 15 | E.164 with NSAP format subaddress |

## Read more

- [`/user-manager`](/docs/authentication-authorization-accounting/user-manager), [`/user-manager/user`](/docs/authentication-authorization-accounting/user), [`/user-manager/user/group`](/docs/cli-reference/user-manager/user/group), [`/user-manager/router`](/docs/cli-reference/user-manager/router), [`/user-manager/session`](/docs/cli-reference/user-manager/session)
- [`/user-manager/limitation`](/docs/cli-reference/user-manager/limitation), [`/user-manager/profile`](/docs/cli-reference/user-manager/profile), [`/user-manager/profile-limitation`](/docs/cli-reference/user-manager/profile-limitation), [`/user-manager/user-profile`](/docs/cli-reference/user-manager/user-profile)
- [`/user-manager/attribute`](/docs/cli-reference/user-manager/attribute), [`/user-manager/database`](/docs/cli-reference/user-manager/database), [`/user-manager/advanced`](/docs/cli-reference/user-manager/advanced), [`/user-manager/payment`](/docs/cli-reference/user-manager/payment)
- [RADIUS](/docs/authentication-authorization-accounting/radius)
- [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)
- [Dot1X](/docs/authentication-authorization-accounting/dot1x)
- [Enterprise wireless security with User Manager](/docs/wireless/user-guides/enterprise-wireless-security-user)
- [Enterprise Wi-Fi and MAC authentication with User Manager](/docs/wireless/wifi/configuring-enterprise-and-mac-authentication)
