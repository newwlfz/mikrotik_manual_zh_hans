---
sidebar_key: "authentication-authorization-accounting/hotspot-captive-portal"
title: "HotSpot - 强制门户"
description: "在 RouterOS 中设置 HotSpot（强制门户）：运行设置，添加带速率和时间限制的用户及用户配置文件，选择登录方式，允许选定流量免登录通过，并通过 RADIUS 服务器进行认证。"
tags:
  - 'hotspot'
  - 'firewall'
  - 'dhcp'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T12:44:42.589Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "HotSpot - 强制门户"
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

要将用户保留在 RADIUS 服务器上，请为 `hotspot` 服务添加该服务器，并在服务器配置文件中启用 RADIUS：

```ros
/radius/add service=hotspot address=192.0.2.5 secret=ChangeMe-4
/ip/hotspot/profile/set hsprof1 use-radius=yes
```

存在于 `/ip/hotspot/user` 中的用户仍从本地列表登录。由 RADIUS 认证的会话在 `/ip/hotspot/active` 中带有 `R` 标志。服务器的回复可以设置会话的限制，例如用 `Session-Timeout` 设置会话时间，用 `Mikrotik-Rate-Limit` 设置速率限制。当 `radius-accounting=yes`（默认）时，路由器还会为每个会话发送计费记录。

属性列在 [RADIUS](/docs/authentication-authorization-accounting/radius) 页面上。[User Manager](/docs/authentication-authorization-accounting/user-manager) 是一个运行在 RouterOS 上的 RADIUS 服务器。

## HotSpot 的工作方式 {#how-hotspot-behaves}

### 主机和会话 {#hosts-and-sessions}

- 每个向 HotSpot 接口发送流量的设备都会在 `/ip/hotspot/host` 中获得一个条目。`found-by` 显示创建该条目的数据包。
- 已登录用户在 `/ip/hotspot/active` 中有一个条目。当用户注销、达到限制或 `session-timeout`、设备在用户配置文件的 `keepalive-timeout` 内无响应，或您删除该条目时，会话结束。
- `/ip/hotspot/active/login` 可从控制台登录已连接的设备，无需使用登录页面。

### 设备在登录前可执行的操作 {#what-a-device-can-do-before-login}

- 其 DNS 请求由路由器应答。
- 对围墙花园中站点的 HTTP 请求会放行。其他所有 HTTP 请求都会显示登录页面。
- 其他所有内容都会被拒绝，包括发往路由器的 ping：TCP 会收到重置，其他协议会收到 ICMP“禁止”消息。

### 路由标记 {#routing-marks}

登录页面由路由器本身提供。如果一条 Mangle 规则为 HotSpot 网络的所有流量设置路由标记（例如用于在两条上行链路之间进行负载均衡），那么发往登录页面的请求也会被标记，页面便无法再打开。可使用 `dst-address-type=!local` 将发往路由器的流量从此类规则中排除。

### HotSpot 添加的防火墙规则 {#firewall-rules-that-hotspot-adds}

运行中的 HotSpot 服务器会向 NAT 和 filter 表添加动态规则。这些规则会置于您自己的规则之前。

在 `/ip/firewall/nat` 中，`dstnat` 链将 HotSpot 客户端的数据包发送到 `hotspot` 链：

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

这些规则将流量重定向到路由器的四个端口，`/ip/service/print where dynamic` 会列出这些端口：

| 端口 | 服务 | 作用 |
| :-- | :-- | :-- |
| 64872 | `resolver` | 应答 HotSpot 客户端的 DNS 请求，也包括客户端发送到其他 DNS 服务器的请求。 |
| 64873 | `hotspot` | 通过 HTTP 提供登录页面和其他 HotSpot 页面。 |
| 64874 | `wproxy` | 接收未登录客户端的 HTTP 请求。它放行发往 walled garden 站点的请求，并对其余请求以重定向到登录页面的方式应答。 |
| 64875 | `wproxy` | 接收未登录客户端的 HTTPS 请求，并放行发往 walled garden 站点的请求。 |

- `hotspot` 将 DNS 请求和发往登录页面的请求重定向到 HotSpot 服务，并把其他 TCP 数据包发送到 `hs-unauth`（未登录）或 `hs-auth`（已登录）。
- `hs-unauth` 将 HTTP、代理端口 3128 和 8080 以及 HTTPS 重定向到 HotSpot 服务，由该服务检查 walled garden 并显示登录页面。端口 3128 和 8080 的规则会捕获设置为使用代理服务器的浏览器的请求。
- `hs-auth` 将带有 `http` HotSpot 标记的已登录用户的数据包重定向到端口 64874 上的代理。
- 在服务器配置文件中设置 `smtp-server` 之前，`hs-smtp` 为空。设置之后，它包含一条规则，将客户端的 SMTP 连接（TCP 端口 25）发送到该服务器。
- TCP 的 walled garden IP 规则在 `hs-unauth` 中显示为 `return` 规则，因此匹配的数据包不会被重定向。
- `pre-hotspot` 用于你自己的规则：向该链添加规则，以便在 HotSpot 规则之前处理 HotSpot 客户端的数据包。

在 `/ip/firewall/filter` 中，未登录客户端的数据包会进入各自的链：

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

- `hs-unauth` 处理来自未登录客户端的数据包，`hs-unauth-to` 处理发往这些客户端的数据包。两者都会拒绝 walled garden IP 规则不允许的所有内容。
- `hs-input` 接受客户端到路由器上 HotSpot 服务的连接。
- `pre-hs-input` 用于放置你自己的规则，处理从 HotSpot 客户端发往路由器的数据包。

- 规则 3 会丢弃发往 HotSpot 服务端口、但并非来自 HotSpot 客户端的连接。

`/ip/hotspot/walled-garden/ip` 中的每条规则都会在 filter 中显示为两条动态 `return` 规则：一条位于 `hs-unauth`，用于发往目标的数据包；另一条位于 `hs-unauth-to`，用于回复数据包。在 NAT 表中，只会显示 TCP 的规则。

## 阅读更多 {#read-more}

- [HotSpot 定制](/docs/authentication-authorization-accounting/hotspot-captive-portal/hotspot-customisation)：你自己的登录页面。
- CLI 参考：[`/ip/hotspot`](/docs/cli-reference/ip/hotspot)、[`/ip/hotspot/profile`](/docs/authentication-authorization-accounting/docs/cli-reference/ip/hotspot/profile)、[`/ip/hotspot/user`](/docs/authentication-authorization-accounting/user)、[`/ip/hotspot/user/profile`](/docs/cli-reference/ip/hotspot/user/profile)、[`/ip/hotspot/active`](/docs/cli-reference/ip/hotspot/active)、[`/ip/hotspot/host`](/docs/cli-reference/ip/hotspot/host)、[`/ip/hotspot/walled-garden`](/docs/cli-reference/ip/hotspot/walled-garden)、[`/ip/hotspot/walled-garden/ip`](/docs/cli-reference/ip/hotspot/walled-garden)、[`/ip/hotspot/ip-binding`](/docs/cli-reference/ip/hotspot/ip-binding)、[`/ip/hotspot/cookie`](/docs/cli-reference/ip/hotspot/cookie)、[`/ip/hotspot/setup`](/docs/cli-reference/ip/hotspot/setup)。
