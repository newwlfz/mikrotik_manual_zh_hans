---
sidebar_key: "authentication-authorization-accounting/hotspot-captive-portal"
title: "HotSpot - Captive portal"
description: 'Set up a HotSpot (captive portal) in RouterOS: run the setup, add users and user profiles with rate and time limits, select the login methods, let selected traffic through without login, and authenticate against a RADIUS server.'
tags:
  - 'hotspot'
  - 'firewall'
  - 'dhcp'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T11:55:27.088Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

HotSpot 要求网络用户在获得网络访问权限之前先登录。连接到 HotSpot 网络的设备会获得 IP 地址，并能解析 DNS 名称，但该设备通过 HTTP 打开的每个网页都会被路由器的登录页面替换，其他所有流量都会被拒绝。用户登录后，该设备便拥有网络访问权限，直到用户注销或达到限制为止。

HotSpot 可以：

- 从路由器上的列表或 RADIUS 服务器对用户进行身份验证；
- 按时间、流量和数据速率限制每个用户；
- 根据 MAC 地址让已知设备无需登录页面即可登录；
- 提供无需账户的限时试用访问；
- 允许选定的站点、服务和设备免登录通过（walled garden 和 IP bindings）；
- 显示你自己的登录页面，请参阅 [HotSpot 自定义](/docs/authentication-authorization-accounting/hotspot-captive-portal/hotspot-customisation)。

## 开始之前 {#before-you-start}

- HotSpot 仅支持 IPv4。
- [Device-mode](/docs/system-information-and-utilities/device-mode) 可能会阻止 HotSpot。请确认 `/system/device-mode/print` 中的 `hotspot` 为 `yes`。
- 一个 HotSpot 服务器运行在一个接口上。要为多个端口提供服务，请将这些端口放入网桥，并在网桥接口上运行 HotSpot，而不是在网桥端口上运行。不要将连接 Internet 的接口加入该网桥。
- 用户速率限制会创建一个简单队列。简单队列不会限制经过 FastTrack 的连接，请参阅[简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)。
- 如果在管理路由器的接口上设置 HotSpot，则在登录页面登录之前将无法访问路由器。请通过其他接口管理路由器，或先为你的计算机添加 IP binding，具体如本页的 IP bindings 部分所述。

## 设置 HotSpot {#set-up-a-hotspot}

`/ip/hotspot/setup` 命令会询问几个问题，并创建 HotSpot 服务器及其所需的所有内容。

| 问题 | 回答 |
| :-- | :-- |
| `hotspot interface` | 客户端所在的接口。在采用默认配置的路由器上，该接口为 `bridge`。 |
| `local address of network` | 路由器在该接口上的地址。系统会提供该接口已有的地址。 |
| `masquerade network` | 填 `yes` 会为 HotSpot 网络添加源 NAT 规则。 |
| `address pool of network` | 供客户端使用的地址。如果该接口有 DHCP Server，则会提供其地址池。 |
| `select certificate` | 除非使用 `https` 登录方式，否则回答 `none`。 |
| `ip address of smtp server` | 保留 `0.0.0.0`。 |
| `dns servers` | 路由器自身使用的 DNS 服务器。回答内容会写入 `/ip/dns`，因此请勿在此输入路由器的地址。 |
| `dns name` | 登录页面的名称，例如 `hotspot.lan`。路由器会为客户端将此名称解析为自身的地址。留空则使用 IP 地址。 |
| `name of local hotspot user`、`password for the user` | 第一个用户账户。仅在路由器尚无 HotSpot 用户时才会询问这两个问题。 |

在采用默认配置的路由器上，以 `bridge` 作为 HotSpot 接口、`hotspot.lan` 作为 DNS 名称时，该设置会创建以下配置：

```ros
/ip/hotspot/profile
add dns-name=hotspot.lan hotspot-address=192.168.88.1 name=hsprof1
/ip/hotspot
add address-pool=default-dhcp disabled=no interface=bridge \
    name=hotspot1 profile=hsprof1
/ip/hotspot/user
add name=user1
/ip/firewall/nat
add action=masquerade chain=srcnat \
    comment="masquerade hotspot network" src-address=192.168.88.0/24
```

服务器的 `address-pool` 不仅用于命名客户端地址。使用地址池时，HotSpot 还能为自身 IP 设置与网络不匹配的设备提供服务，例如使用另一网络中静态地址的笔记本电脑。路由器会针对设备所期望的网关进行应答，并将该设备的地址转换为地址池中的空闲地址；`/ip/hotspot/host/print` 会将该地址显示为 `to-address`。当 `address-pool=none` 时，地址不会转换，此类设备也得不到应答。

如果接口没有 DHCP Server，该设置还会为其创建 IP 地址池和 DHCP Server。路由器现有的防火墙规则不会被更改；HotSpot 会添加自己的动态规则，这些规则列在本页末尾。

检查服务器是否运行：

```ros
/ip/hotspot/print
```

```ros
Columns: NAME, INTERFACE, ADDRESS-POOL, PROFILE, IDLE-TIMEOUT
# NAME      INTERFACE  ADDRESS-POOL  PROFILE  IDLE-TIMEOUT
0 hotspot1  bridge     default-dhcp  hsprof1  5m
```

将设备连接到 HotSpot 网络并打开一个 HTTP 页面，例如 `http://example.com`。此时打开的却是路由器的登录页面。该设备现在位于主机列表中：

```ros
/ip/hotspot/host/print
```

```ros
Flags: H - DHCP
Columns: MAC-ADDRESS, ADDRESS, TO-ADDRESS, SERVER, IDLE-TIMEOUT
#   MAC-ADDRESS        ADDRESS         TO-ADDRESS      SERVER    IDLE-TIMEOUT
0 H 52:54:09:80:02:01  192.168.88.254  192.168.88.254  hotspot1  5m
1 H 52:54:09:81:02:01  192.168.88.253  192.168.88.253  hotspot1  5m
```

使用已创建的用户登录。主机将获得 `A`（已授权）标志，会话会出现在活动列表中：

```ros
/ip/hotspot/active/print
```

```ros
Columns: USER, ADDRESS, UPTIME
# USER   ADDRESS         UPTIME
0 user1  192.168.88.254  2s
```

要注销用户，请从 `/ip/hotspot/active` 中删除该会话。用户也可以打开状态页面 `http://hotspot.lan/status`，并在那里注销。

## 添加用户和限制 {#add-users-and-limits}

用户位于 `/ip/hotspot/user` 中。`/ip/hotspot/user/profile` 中的用户配置保存多个用户共享的设置。

添加用户：

```ros
/ip/hotspot/user/add name=anna password=ChangeMe-1
```

### 限制数据速率和会话时间 {#limit-the-data-rate-and-the-session-time}

为访客创建配置，并创建使用该配置的用户：

```ros
/ip/hotspot/user/profile/add name=guest rate-limit=512k/2M \
    session-timeout=1h shared-users=1 address-list=hotspot-guests
/ip/hotspot/user/add name=guest1 password=ChangeMe-2 profile=guest
```

- `rate-limit` 是该配置文件中每个用户的上传/下载限制。第一个值限制用户发送的流量，第二个值限制用户接收的流量。
- `session-timeout` 超过该时间后用户将被注销。
- `shared-users` 是允许使用同一用户名同时登录的设备数量。再多一台设备登录时将失败，并提示 “no more sessions are allowed for user”。
- `address-list` 将每个已登录用户的地址添加到防火墙地址列表。可在自己的防火墙、mangle 或队列规则中使用该列表。

当 `guest1` 处于登录状态时，路由器会为该用户创建动态简单队列和一条地址列表条目。用户注销后，两者都会被删除：

```ros
/queue/simple/print where dynamic
/ip/firewall/address-list/print where list=hotspot-guests
```

```ros
Flags: D - DYNAMIC
0 D name="<hotspot-guest1>" target=192.168.88.253/32 parent=none
    packet-marks="" priority=8/8 queue=default-small/default-small
    limit-at=512k/2M max-limit=512k/2M burst-limit=0/0 burst-threshold=0/0
    burst-time=0s/0s bucket-size=0.1/0.1

Flags: D - DYNAMIC
Columns: LIST, ADDRESS, CREATION-TIME
#   LIST            ADDRESS         CREATION-TIME
0 D hotspot-guests  192.168.88.253  2026-11-13 20:45:06
```

### 限制用户的总时长和总流量 {#limit-the-total-time-and-traffic-of-a-user}

配置文件中的 `session-timeout` 只限制单次会话，用户仍可再次登录。而用户本身的限制是在所有会话中累计计算的：

```ros
/ip/hotspot/user/add name=daypass password=ChangeMe-3 limit-uptime=1d \
    limit-bytes-total=2G
```

达到限制后，用户将被注销。再次登录会失败，并提示“user daypass has reached uptime limit”或“user daypass has reached traffic limit”。该用户的计数器位于 `/ip/hotspot/user/print detail` 中。要让该用户重新登录，请重置这些计数器：

```ros
/ip/hotspot/user/reset-counters daypass
```

### 在登录和注销时运行脚本 {#run-a-script-at-login-and-logout}

用户配置文件的 `on-login` 和 `on-logout` 脚本会为该配置文件中的每个用户运行。以下示例向日志写入一行：

```ros
/ip/hotspot/user/profile/set guest \
    on-login=":log info \"HotSpot login: \$user \$address\"" \
    on-logout=":log info \"HotSpot logout: \$user \$cause\""
```

```ros
/log/print where message~"^HotSpot log"
```

```ros
 2026-11-13 20:45:47 script,info HotSpot login: guest1 192.168.88.253
 2026-11-13 20:45:49 script,info HotSpot logout: guest1 admin reset
 2026-11-13 20:51:40 script,info HotSpot login: guest1 192.168.88.254
 2026-11-13 20:51:45 script,info HotSpot logout: guest1 user request
 2026-11-13 20:51:50 script,info HotSpot login: guest1 192.168.88.254
 2026-11-13 20:51:54 script,info HotSpot logout: guest1 admin reset
```

脚本可以使用以下变量：

| 变量 | 值 |
| :-- | :-- |
| `$user`、`$username` | 用户名。 |
| `$address` | 设备的 IP 地址。 |
| `$"mac-address"` | 设备的 MAC 地址。 |
| `$interface` | HotSpot 接口。当 HotSpot 运行在网桥上时，此值为网桥，除非网桥设置中启用了 `use-ip-firewall`；此时为设备的网桥端口。 |
| `$cause` | 仅在 `on-logout` 中：会话结束的原因，例如 `user request`、`session timeout` 或 `traffic limit reached`。 |
| `$"uptime-secs"` | 仅在 `on-logout` 中：会话时长（秒）。 |
| `$"bytes-in"`、`$"bytes-out"`、`$"bytes-total"` | 仅在 `on-logout` 中：用户发送和接收的字节数。 |
| `$"packets-in"`、`$"packets-out"`、`$"packets-total"` | 仅在 `on-logout` 中：用户发送和接收的数据包数。 |

## 选择登录方式 {#select-the-login-methods}

`/ip/hotspot/profile` 中服务器配置的 `login-by` 设置决定用户如何登录。可以同时启用多种方式。默认为 `cookie,http-chap`。

| 方式 | 用户的登录方式 |
| :-- | :-- |
| `http-chap` | 在登录页面上使用用户名和密码登录。页面本身不发送密码：页面上的 JavaScript 会将密码与路由器提供的质询值一起哈希。 |
| `http-pap` | 在登录页面上使用用户名和密码登录。密码以明文发送。登录链接或直接发送密码的外部页面需要此方式。 |
| `https` | 与 `http-pap` 相同，但登录页面通过 HTTPS 打开。请在服务器配置中设置 `ssl-certificate`；证书必须对该配置的 `dns-name` 有效。随后服务器在 `/ip/hotspot/print` 中带有 `S` 标志。 |
| `cookie` | 自动登录，使用此前通过用户名和密码登录时留下的浏览器 cookie。cookie 在 `http-cookie-lifetime` 内有效。 |
| `mac-cookie` | 自动登录，依据此前登录过的设备（例如手机）的 MAC 地址。它是与 `cookie` 相互独立的方式，不使用浏览器。 |
| `mac` | 自动登录，前提是存在以设备 MAC 地址为名称的用户。 |
| `trial` | 通过登录页面上的链接登录，无需账户，但时间有限。 |

未启用 `http-pap` 时，发送明文密码的登录会失败，并提示“Web 浏览器未发送质询响应（请重试，启用 JavaScript）”。

### 通过 HTTPS 登录 {#log-in-over-https}

使用 `https` 方法时，登录页面通过 HTTPS 打开，因此用户名和密码在设备与路由器之间是加密的。登录页面的证书必须满足两个条件：

- 该证书对登录页面的 DNS 名称有效，即服务器配置文件的 `dns-name`。
- 用户设备信任签发该证书的机构。由公共证书颁发机构签发的证书无需在设备上进行任何设置即可满足此条件。

本示例使用路由器的 IP Cloud 名称作为登录页面的名称，并为该名称使用 Let's Encrypt 证书。必须先启用 IP Cloud DDNS 服务；请参阅 [Let's Encrypt 证书](/docs/authentication-authorization-accounting/certificates#lets-encrypt-certificate)。如需改用自有域名，请参阅 [为自有域名申请证书](/docs/authentication-authorization-accounting/certificates#certificate-for-your-own-domain-name)。

申请证书：

```ros
/certificate
add-acme name=hotspot-cert domain-names=[/ip/cloud/get dns-name]
```

证书签发后，在 `/certificate/print` 中会带有 `K` 和 `a` 标志。然后在服务器配置中设置名称、证书和登录方式：

```ros
/ip/hotspot/profile
set hsprof1 dns-name=[/ip/cloud/get dns-name] \
    ssl-certificate=hotspot-cert login-by=cookie,http-chap,https
```

此时服务器已带有 `S` 标志：

```ros
[admin@MikroTik] > /ip/hotspot/print
Flags: S - HTTPS
Columns: NAME, INTERFACE, ADDRESS-POOL, PROFILE, IDLE-TIMEOUT
#   NAME      INTERFACE  ADDRESS-POOL  PROFILE  IDLE-TIMEOUT
0 S hotspot1  bridge     default-dhcp  hsprof1  5m
```

要检查结果，将设备连接到 HotSpot 网络并打开 HTTP 站点。设备会被重定向到 `https://<name>/login`，其中 `<name>` 是 IP Cloud 名称，登录页面打开时不会出现证书警告。用户无需输入该名称：通过重定向即可进入登录页面。

### 使用 MAC cookie 记住设备 {#remember-devices-with-a-mac-cookie}

使用 `mac-cookie` 时，用户只需登录一次。之后，设备每次重新接入网络时，路由器都会自动将其登录，直到 cookie 过期。这适用于经常离开并重新加入网络的手机。

```ros
/ip/hotspot/profile/set hsprof1 login-by=cookie,http-chap,mac-cookie
```

用户配置文件必须设置 `add-mac-cookie=yes`（这是默认值），而 `mac-cookie-timeout` 用于设置 cookie 的有效时长。Cookie 位于 `/ip/hotspot/cookie` 中；MAC cookie 带有 `M` 标志：

```ros
/ip/hotspot/cookie/print
```

```ros
Flags: M - MAC-COOKIE
Columns: USER, MAC-ADDRESS, EXPIRES-IN
#   USER  MAC-ADDRESS        EXPIRES-IN
0 M anna  52:54:09:80:02:01  2d23h59m58s
1   anna  52:54:09:80:02:01  2d23h59m58s
```

当用户在状态页面注销时，cookie 会被移除。若要让某台设备重新登录，请从该列表中移除它的 cookie。

### 通过 MAC 地址登录设备 {#log-in-devices-by-mac-address}

使用 `mac` 时，设备完全不需要登录页面。添加一个用户名称为该设备 MAC 地址的用户：

```ros
/ip/hotspot/profile/set hsprof1 login-by=cookie,http-chap,mac
/ip/hotspot/user/add name=00:00:5E:00:53:10 comment="reception TV"
```

MAC 地址很容易被复制，因此仅对无法显示登录页面的设备使用此方法。

### 授予试用访问权限 {#give-trial-access}

使用 `trial` 时，登录页面会显示“可免费试用”链接。用户点击该链接后，可获得时长为 `trial-uptime-limit` 的访问权限，并可在 `trial-uptime-reset` 之后再次使用试用：

```ros
/ip/hotspot/profile/set hsprof1 login-by=cookie,http-chap,trial \
    trial-uptime-limit=30m trial-uptime-reset=1d
```

路由器会为每次试用创建一个动态用户，其名称为 `T-` 加上设备的 MAC 地址，其配置文件由 `trial-user-profile` 设置。当时间用尽后，新的试用登录会失败，并显示消息“已达到运行时间上限”，直到重置时间过后。

## 允许流量在未登录时通过 {#let-traffic-through-without-login}

### 站点：walled garden {#sites-walled-garden}

walled garden 列出了设备在登录前可以访问的网站，例如你自己的站点或支付页面。`/ip/hotspot/walled-garden` 中的规则按站点的主机名匹配 HTTP 和 HTTPS 请求：

```ros
/ip/hotspot/walled-garden/add dst-host=example.com
/ip/hotspot/walled-garden/add dst-host=*.example.com
```

`dst-host` 和 `path` 必须匹配整个值。使用 `*` 匹配任意数量的字符，使用 `?` 匹配单个字符。以 `:` 开头的值是正则表达式。它匹配值的任意部分，除非在开头用 `^`、在结尾用 `$` 进行锚定：

```ros
/ip/hotspot/walled-garden
add dst-host=":^example\\.com\$" action=allow
```

HTTPS 请求仅按其主机名进行匹配。包含 `path` 或 `method` 的规则只匹配 HTTP 请求，不匹配 HTTPS 请求。

`/ip/hotspot/walled-garden/ip` 中的规则按地址、协议和端口匹配数据包，因此也适用于 Web 以外的服务：

```ros
/ip/hotspot/walled-garden/ip/add action=accept \
    dst-host=pay.example.com
/ip/hotspot/walled-garden/ip/add action=accept protocol=tcp \
    dst-port=443 dst-address=192.0.2.10
```

使用 `dst-host` 时，路由器会添加一条动态规则，其中的地址为该名称解析得到的地址。

围墙花园规则的 `hits` 计数器可表明该规则已被使用：

```ros
/ip/hotspot/walled-garden/print
```

```ros
Flags: X - DISABLED, D - DYNAMIC
Columns: DST-HOST, DST-PORT, ACTION, HITS
#    DST-HOST       DST-PORT  ACTION  HITS
0 D                      443  allow      0
;;; place hotspot rules here
1 X                           allow      0
2    example.com              allow      2
3    *.example.com            allow      1
```

### 设备：IP 绑定 {#devices-ip-bindings}

在 `/ip/hotspot/ip-binding` 中的 IP 绑定用于设置 HotSpot 如何处理单个设备，通过其 MAC 地址或 IP 地址进行选择：

```ros
/ip/hotspot/ip-binding/add mac-address=00:00:5E:00:53:20 type=bypassed \
    comment="office printer"
/ip/hotspot/ip-binding/add mac-address=00:00:5E:00:53:21 type=blocked
```

- `bypassed` - 设备无需登录即可访问网络。它会以 `P` 标记出现在主机列表中，且不会出现在活动列表中。
- `blocked` - 设备完全无法访问，也无法访问登录页面。
- `regular` - 设备照常登录；使用 `to-address` 时，HotSpot 会将其地址转换为该地址。

要为已连接的设备创建绑定，请在主机列表中的对应条目上使用 `/ip/hotspot/host/make-binding`。

## 使用 RADIUS 认证用户 {#authenticate-users-with-radius}

To keep the users on a RADIUS server, add the server for the `hotspot` service and enable RADIUS in the server profile:

```ros
/radius/add service=hotspot address=192.0.2.5 secret=ChangeMe-4
/ip/hotspot/profile/set hsprof1 use-radius=yes
```

Users that exist in `/ip/hotspot/user` still log in from the local list. A session that RADIUS authenticated has the `R` flag in `/ip/hotspot/active`. The reply of the server can set the limits of the session, for example `Session-Timeout` for the session time and `Mikrotik-Rate-Limit` for the rate limit. With `radius-accounting=yes`, which is the default, the router also sends accounting records for each session.

The attributes are listed on the [RADIUS](/docs/authentication-authorization-accounting/radius) page. [User Manager](/docs/authentication-authorization-accounting/user-manager) is a RADIUS server that runs on RouterOS.

## How HotSpot behaves

### Hosts and sessions

- Every device that sends traffic to the HotSpot interface gets an entry in `/ip/hotspot/host`. `found-by` shows the packet that created the entry.
- A logged-in user has an entry in `/ip/hotspot/active`. The session ends when the user logs out, when a limit or `session-timeout` is reached, when the device does not answer for the `keepalive-timeout` of the user profile, or when you remove the entry.
- `/ip/hotspot/active/login` logs a connected device in from the console, without the login page.

### What a device can do before login

- Its DNS requests are answered by the router.
- HTTP requests to a site in the walled garden pass. All other HTTP requests show the login page.
- Everything else is rejected, including ping to the router: TCP with a reset, other protocols with an ICMP "prohibited" message.

### Routing marks

The login page is served by the router itself. A mangle rule that puts a routing mark on all traffic from the HotSpot network, for example for load balancing between two uplinks, also marks the requests to the login page, and the page no longer opens. Exclude the traffic to the router from such a rule with `dst-address-type=!local`.

### Firewall rules that HotSpot adds

A running HotSpot server adds dynamic rules to the NAT and filter tables. They are placed before your own rules.

In `/ip/firewall/nat`, the `dstnat` chain sends the packets of HotSpot clients to the `hotspot` chain:

```ros
/ip/firewall/nat/print dynamic
```

```ros
Flags: D - DYNAMIC
 0 D chain=dstnat action=jump jump-target=hotspot hotspot=from-client

 1 D chain=hotspot action=jump jump-target=pre-hotspot

 2 D chain=hotspot action=redirect to-ports=64872 protocol=udp dst-port=53

 3 D chain=hotspot action=redirect to-ports=64872 protocol=tcp dst-port=53

 4 D chain=hotspot action=redirect to-ports=64873 protocol=tcp
     hotspot=local-dst dst-port=80

 5 D chain=hotspot action=redirect to-ports=64875 protocol=tcp
     hotspot=local-dst dst-port=443

 6 D chain=hotspot action=jump jump-target=hs-unauth protocol=tcp hotspot=!auth

 7 D chain=hotspot action=jump jump-target=hs-auth protocol=tcp hotspot=auth

 8 D chain=hs-unauth action=redirect to-ports=64874 protocol=tcp dst-port=80

 9 D chain=hs-unauth action=redirect to-ports=64874 protocol=tcp dst-port=3128

10 D chain=hs-unauth action=redirect to-ports=64874 protocol=tcp dst-port=8080

11 D chain=hs-unauth action=redirect to-ports=64875 protocol=tcp dst-port=443

12 D chain=hs-unauth action=jump jump-target=hs-smtp protocol=tcp dst-port=25

13 D chain=hs-auth action=redirect to-ports=64874 protocol=tcp hotspot=http

14 D chain=hs-auth action=jump jump-target=hs-smtp protocol=tcp dst-port=25
```

The rules redirect to four ports of the router, which `/ip/service/print where dynamic` lists:

| Port | Service | What it does |
| :-- | :-- | :-- |
| 64872 | `resolver` | Answers the DNS requests of the HotSpot clients, also those that a client sends to another DNS server. |
| 64873 | `hotspot` | Serves the login page and the other HotSpot pages over HTTP. |
| 64874 | `wproxy` | Receives the HTTP requests of clients that are not logged in. It lets the requests to walled garden sites through and answers the others with a redirect to the login page. |
| 64875 | `wproxy` | Receives the HTTPS requests of clients that are not logged in and lets the requests to walled garden sites through. |

- `hotspot` redirects DNS requests and the requests to the login page to the HotSpot service, and sends the other TCP packets to `hs-unauth` (not logged in) or `hs-auth` (logged in).
- `hs-unauth` redirects HTTP, the proxy ports 3128 and 8080, and HTTPS to the HotSpot service, which checks the walled garden and shows the login page. The rules for ports 3128 and 8080 catch the requests of a browser that is set to use a proxy server.
- `hs-auth` redirects the packets of logged-in users that have the `http` HotSpot mark to the proxy on port 64874.
- `hs-smtp` is empty until `smtp-server` is set in the server profile. Then it has a rule that sends the SMTP connections (TCP port 25) of the clients to that server.
- A walled garden IP rule for TCP appears in `hs-unauth` as a `return` rule, so the matching packets are not redirected.
- `pre-hotspot` is for your own rules: add rules to this chain to handle packets of HotSpot clients before the HotSpot rules.

In `/ip/firewall/filter`, the packets of clients that are not logged in go to their own chains:

```ros
/ip/firewall/filter/print dynamic where chain~"hs-" or hotspot
```

```ros
Flags: D - DYNAMIC
 0 D chain=forward action=jump jump-target=hs-unauth hotspot=from-client,!auth

 1 D chain=forward action=jump jump-target=hs-unauth-to hotspot=to-client,!auth

 2 D chain=input action=jump jump-target=hs-input hotspot=from-client

 3 D chain=input action=drop protocol=tcp hotspot=!from-client
     dst-port=64872-64875

 4 D chain=hs-input action=jump jump-target=pre-hs-input

 5 D chain=hs-input action=accept protocol=udp dst-port=64872

 6 D chain=hs-input action=accept protocol=tcp dst-port=64872-64875

 7 D chain=hs-input action=jump jump-target=hs-unauth hotspot=!auth

 8 D chain=hs-unauth action=reject reject-with=tcp-reset protocol=tcp

 9 D chain=hs-unauth action=reject reject-with=icmp-net-prohibited

10 D chain=hs-unauth-to action=reject reject-with=icmp-host-prohibited
```

- `hs-unauth` handles the packets from clients that are not logged in, and `hs-unauth-to` the packets to them. Both reject everything that a walled garden IP rule does not allow.
- `hs-input` accepts the connections of clients to the HotSpot service on the router.
- `pre-hs-input` is for your own rules for packets from HotSpot clients to the router.

- Rule 3 drops connections to the HotSpot service ports that do not come from a HotSpot client.

Each rule in `/ip/hotspot/walled-garden/ip` appears in the filter as two dynamic `return` rules, one in `hs-unauth` for the packets to the destination and one in `hs-unauth-to` for the replies. In the NAT table only the rules for TCP appear.

## Read more

- [HotSpot customisation](/docs/authentication-authorization-accounting/hotspot-captive-portal/hotspot-customisation) - your own login page.
- CLI reference: [`/ip/hotspot`](/docs/cli-reference/ip/hotspot), [`/ip/hotspot/profile`](/docs/authentication-authorization-accounting/docs/cli-reference/ip/hotspot/profile), [`/ip/hotspot/user`](/docs/authentication-authorization-accounting/user), [`/ip/hotspot/user/profile`](/docs/cli-reference/ip/hotspot/user/profile), [`/ip/hotspot/active`](/docs/cli-reference/ip/hotspot/active), [`/ip/hotspot/host`](/docs/cli-reference/ip/hotspot/host), [`/ip/hotspot/walled-garden`](/docs/cli-reference/ip/hotspot/walled-garden), [`/ip/hotspot/walled-garden/ip`](/docs/cli-reference/ip/hotspot/walled-garden), [`/ip/hotspot/ip-binding`](/docs/cli-reference/ip/hotspot/ip-binding), [`/ip/hotspot/cookie`](/docs/cli-reference/ip/hotspot/cookie), [`/ip/hotspot/setup`](/docs/cli-reference/ip/hotspot/setup).
