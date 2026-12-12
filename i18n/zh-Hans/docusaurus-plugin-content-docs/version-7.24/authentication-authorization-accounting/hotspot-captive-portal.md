---
title: "HotSpot - Captive portal"
description: 'The MikroTik HotSpot Gateway enables client authentication for public networks with features like DHCP address pools, multiple authentication methods, and walled-garden access. It requires IPv4 and has specific routing limitations, with configuration examples provided for setup.'
tags:
  - 'hotspot'
  - 'firewall'
  - 'dhcp'
source: https://manual.mikrotik.com/docs/7.24/authentication-authorization-accounting/hotspot-captive-portal
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T12:34:41.336Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MikroTik HotSpot 网关在客户端访问公共网络之前为其提供认证。

:::warning
Hotspot（强制门户）使用 web-proxy，目前只能使用默认路由表；由于使用了多个路由表，因此 PCC（per connection-classifier）不是有效的方法。
:::

:::warning
HotSpot 功能可能会被 device-mode 阻止。在配置 HotSpot 之前，请确保已在 `/system/device-mode` 中启用该功能（[更多信息](/docs/system-information-and-utilities/device-mode)。
:::

### HotSpot 属性 {#hotspot-properties}

| 属性 | 说明 |
| :--- | :--- |
| **name** | HotSpot 服务器实例的描述性名称。 |
| **interface** | HotSpot 服务将在此监听客户端请求的特定本地接口（物理或虚拟）。 |
| **address-pool** | HotSpot 客户端将通过 DHCP 从中获取 IP 地址的 IP 地址池。 |
| **profile** | 对 HotSpot Server Profile 的引用，其中包含登录方式和 HTML 目录等常用设置。 |
| **idle-timeout** | 无活动时间段；如果在该时间段内未检测到流量，客户端将被自动注销。 |
| **keepalive-timeout** | 用于检查客户端是否仍可访问的时间间隔；如果客户端无响应，则终止会话。 |
| **login-timeout** | 登录页面显示后，客户端完成身份验证过程所允许的最长持续时间。 |
| **addresses-per-mac** | 限制可与单个 MAC 地址关联的 IP 地址数量。 |
| **proxy-status** | 指示 HotSpot 系统所使用的内部 web-proxy 的当前运行状态。 |

### HotSpot 网关功能 {#hotspot-gateway-features}

- 客户端可使用不同的身份验证方式，通过路由器上的本地客户端数据库或远程 RADIUS 服务器进行认证。
- 在路由器本地数据库或远程 RADIUS 服务器上进行用户计费。
- walled-garden 系统，无需授权即可访问某些网页。
- 可修改登录页面，在其中放置公司信息。
- 自动、透明地将客户端的任意 IP 地址转换为有效地址。
- HotSpot 可通知 DHCP 客户端它们位于强制门户之后（RFC7710）。

只有在使用 IPv4 时，HotSpot 才能可靠工作。HotSpot 依赖防火墙 NAT 规则，而 IPv6 目前不支持这些规则。

## 示例 {#example}

```ros
[admin@MikroTik] /ip/hotspot> setup 
Select interface to run HotSpot on 

hotspot interface: ether3
Set HotSpot address for interface 

local address of network: 10.5.50.1/24
masquerade network: yes
Set pool for HotSpot addresses 

address pool of network: 10.5.50.2-10.5.50.254
Select hotspot SSL certificate 

select certificate: none
Select SMTP server 

ip address of smtp server: 0.0.0.0
Setup DNS configuration 

dns servers: 10.1.101.1
DNS name of local hotspot server 

dns name: myhotspot
Create local hotspot user 

name of local hotspot user: admin
password for the user: 
[admin@MikroTik] /ip/hotspot>
```

## 验证 HotSpot 配置 {#verify-hotspot-configuration}

```ros
[admin@MikroTik] /ip/hotspot> print 
Flags: X - disabled, I - invalid, S - HTTPS 
# NAME INTERFACE ADDRESS-POOL PROFILE IDLE-TIMEOUT
0 hotspot1 ether3 hs-pool-3 hsprof1 5m 
[admin@MikroTik] /ip/hotspot> 
[admin@MikroTik] /ip/pool> print 
# NAME RANGES 
0 hs-pool-3 10.5.50.2-10.5.50.254 
[admin@MikroTik] /ip/pool> /ip/dhcp-server 
[admin@MikroTik] /ip/dhcp-server> print 
Flags: X - disabled, I - invalid 
# NAME INTERFACE RELAY ADDRESS-POOL LEASE-TIME ADD-ARP
0 dhcp1 ether3 hs-pool-3 1h 
[admin@MikroTik] /ip/dhcp-server> /ip/firewall/nat 
[admin@MikroTik] /ip/firewall/nat> print 
Flags: X - disabled, I - invalid, D - dynamic 
0 X ;;; place hotspot rules here
chain=unused-hs-chain action=passthrough 

1 ;;; masquerade hotspot network
chain=srcnat action=masquerade src-address=10.5.50.0/24 
[admin@MikroTik] /ip/firewall/nat> 
```

### **Parameters asked during the setup process**

| 参数 | 描述 |
| :-- | :-- |
| **hotspot interface** (*string*; 默认：**allow**) | 运行 HotSpot 的接口名称。要在网桥接口上运行 HotSpot，请确保公共接口未包含在网桥端口中。 |
| **local address of network** (*IP*; 默认：**10.5.50.1/24**) | HotSpot 网关地址 |
| **masquerade network** (*yes \| no*; 默认：**yes**) | 是否对 HotSpot 网络进行地址伪装；当为 **yes** 时，会向 *`/ip/firewall/nat`* 添加一条 *action=masquerade* 规则 |
| **address pool of network** (*string*; 默认：**yes**) | HotSpot 网络的地址池，用于将用户 IP 地址更改为有效地址。在向不愿更改其网络设置的移动客户端提供网络访问时很有用。 |
| **select certificate** (*none \| import-other-certificate*; 默认：) | 当需要 HTTPS 授权方式时，选择 SSL 证书。 |
| **ip address of smtp server** (*IP*; 默认：**0.0.0.0**) | SMTP 服务器的 IP 地址，HotSpot 网络的 SMTP 请求（TCP 端口 25）将重定向到该地址 |
| **dns servers** (*IP*; 默认：**0.0.0.0**) | 用于 HotSpot 客户端的 DNS 服务器地址，配置取自 HotSpot 网关的 *`/ip/dns`* 菜单 |
| **dns name** (*string*; 默认：**""**) | HotSpot 服务器的域名；需要完全限定域名，例如 [www.example.com](http://www.example.com) |
| **name of local hotspot user** (*string*; 默认：**"admin"**) | 自动创建的一个 HotSpot 用户的用户名，该用户会添加到 *`/ip/hotspot/user`* |
| **password for the user** (*string*; 默认：) | 自动创建的 HotSpot 用户的密码 |

## HotSpot

**子菜单：** `/ip/hotspot`

该菜单用于管理路由器的 HotSpot 服务器。可以在以太网、无线、VLAN 和网桥接口上运行 HotSpot。每个接口仅允许运行一个 HotSpot 服务器。在网桥接口上配置 HotSpot 时，应将 HotSpot 接口设置为网桥接口，而不是网桥端口；不要将公共接口添加到网桥端口。可以手动将 HotSpot 服务器添加到 *`/ip/hotspot`* 菜单，但建议运行 *`/ip/hotspot/setup`*，它会添加所有必要的设置。

| 参数 | 说明 |
| :-- | :-- |
| **name** (text) | HotSpot 服务器的名称或标识符 |
| **address-pool** (name/none; default: *none*) | 用于将任意 HotSpot 客户端 IP 地址更改为有效地址的地址空间。适用于为不愿更改其网络设置的移动客户端提供公共网络访问 |
| **idle-timeout** (time/none; default: *5m*) | 未授权客户端的空闲时间段。当该客户端没有流量时（字面意思是，客户端计算机应已关机），一旦达到超时时间，用户将从 HotSpot 主机列表中移除，其使用的地址变为可用 |
| **keepalive-timeout** (time/none; default: *none*) | 主机在不可达状态下可保持多久后从 HotSpot 中移除的值 |
| **login-timeout** (time/none; default: *none*) | 在此时间段后，如果主机尚未通过系统授权，则该主机条目将从主机表中删除。循环会重复，直到主机登录系统。如果存在主机在主机表中长时间未授权后无法登录的情况，请启用此项。 |
| **interface** (name of an interface) | 运行 HotSpot 的接口 |
| **addresses-per-mac** (integer**/**unlimited; default: 2) | 当多个 HotSpot 客户端使用同一个 MAC 地址连接时，允许与该 MAC 地址绑定的 IP 地址数量 |
| **profile** (name; default: ***default*)** | HotSpot 服务器的默认 HotSpot 配置文件，位于 *`/ip/hotspot/profile`* |

## Read-only

| 参数 | 说明 |
| :-- | :-- |
| keepalive-timeout (read-only; time) | 应用于用户的 keepalive-timeout 的精确值。该值表示主机在不可达状态下可保留多长时间后从 HotSpot 中移除 |

## HotSpot 配置文件 {#hotspot-profile}

此子菜单包含 HotSpot 服务器配置文件列表。在同一台网关设备上可以有多个不同的 HotSpot 系统，它们被定义为服务器配置文件（Server Profile）。一个或多个接口可以归入同一个服务器配置文件。针对特定接口的服务器设置很少，大部分配置都在服务器配置文件中完成。例如，可以为每个服务器配置文件制作一整套完全不同的 servlet 页面，并为认证定义不同的 RADIUS 服务器。

| Property | Description |
| :-- | :-- |
| **dns-name** (*string*; Default: **""**) | HotSpot 服务器的 DNS 名称。该 DNS 名称用作 HotSpot 服务器的名称（即显示为登录页面的位置）。该名称会自动作为静态 DNS 条目添加到 DNS 缓存中。 |
| **hotspot-address** (*IP*; Default: **0.0.0.0**) | HotSpot 服务的 IP 地址。 |
| **html-directory** (*string*; Default: **hotspot**) | 存放 HotSpot HTML 页面的目录名称（默认为 *hotspot* 目录）。可以指定存放修改后 HTML 页面的其他目录。要更改 HotSpot 登录页面，请从路由器获取 HotSpot 文件，修改后上传回同一位置。必须在 html-directory 字段中输入完整路径，包括 "/flash/(hotspot\_dir)" |
| **html-directory-override** (*string*; Default: **none**) | HotSpot HTML 文件的备用路径。仅当自定义的 HotSpot HTML 文件存放在外部存储设备上时才应使用。 |
| **http-cookie-lifetime** (*time*; Default: **3d**) | HTTP cookie 的有效期，该选项与 *cookie* 方式的 HotSpot 登录方法相关 |
| **http-proxy** (*IP:Port*; Default: **0.0.0.0:0**) | HotSpot 服务所用代理服务器的地址和端口；使用默认值时，所有请求都由本地的 `/ip/proxy` 处理 |
| **https-redirect** (*yes \| no*; Default: **yes**) | 当用户访问 https:// URL 时，是否将未认证用户重定向到 HotSpot 登录页面。由于证书域名不匹配，这通常会导致错误，因此可以将该参数设置为 "no"，此时所有 https 请求都会被直接拒绝，用户必须访问 http 页面。 |
| **login-by** (*cookie\|http-chap\|http-pap\|https\|mac\|trial\|mac-cookie*; Default: **http-chap, cookie**) | HotSpot 使用的认证方法<ul><li><strong>mac-cookie</strong> - 启用 mac cookie 登录方式</li><li><strong>cookie</strong> - 只能与另一种 HTTP 认证方法配合使用。当用户在 HotSpot 中首次认证时生成 HTTP cookie。系统不再询问用户名/密码，在 <em>cookie-lifetime</em> 有效期内自动完成认证</li><li><strong>http-chap</strong> - 用户需要在 HotSpot 中通过用户名/密码认证。使用带 MD5 哈希算法的 CHAP 质询-响应方法来保护密码。</li><li><strong>http-pap</strong> - 用户需要在 HotSpot 中使用用户名/密码认证。用户名和密码以明文形式通过网络发送。</li><li><strong>https</strong> - 用户需要在 HotSpot 中使用用户名/密码认证。客户端与服务器之间的登录/密码交换通过 SSL 隧道加密。 </li><li><strong>mac</strong> - 客户端无需填写登录表单即可完成认证。客户端 MAC 地址会被添加到 <code>/ip/hotspot/user</code> 数据库，客户端一连接到 HotSpot 即完成认证</li><li><strong>trial</strong> - 允许客户端在指定时间内无需 HotSpot 登录即可使用互联网</li></ul> |
| **mac-auth-password** (*string*; Default: ) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 与 MAC 认证配合使用，该字段用于指定通过 MAC 地址认证的用户所使用的密码。当特定 RADIUS 服务器拒绝密码为空的客户端认证时，需要设置该选项 |
| **name** (*string*; Default: ) | 配置文件的描述性名称 |
| **nas-port-type** (*string*; Default: **wireless-802.11**) | 发送给 RADIUS 服务器的 NAS-Port-Type 值，NAS-Port-Type 的取值在 RADIUS RFC 2865 中描述。该可选值属性表示 HotSpot 服务器物理端口的类型。 |
| **radius-accounting** (*yes \| no*; Default: **yes**) | 当设置为 yes 时，为每个用户向 RADIUS 服务器发送计费信息 |
| **radius-default-domain** (*string*; Default: ) | 用于 RADIUS 请求的默认域。允许为每个 *`/ip/hotspot/profile`* 使用单独的 RADIUS 服务器。如果使用，应在 /radius 的 domain 值中指定相同的域名。 |
| **radius-interim-update** (*time \| received*; Default: **received**) | 发送计费更新的频率。设置为 *received* 时，使用 RADIUS 服务器提供的 interim-time。**0s** 等同于 *received*。 |
| **radius-location-name** (*string*; Default: ) | 发送给 RADIUS 服务器的 RADIUS-Location-Id。用于在与 RADIUS 服务器通信期间标识 HotSpot 服务器的位置。该值是可选的，与 RADIUS 服务器配合使用。 |
| **radius-mac-format** (*"XX XX XX XX XX XX"\|XX:XX:XX:XX:XX:XX\|XXXXXX-XXXXXX\|XXXXXXXXXXXX\|XX-XX-XX-XX-XX-XX\|XXXX:XXXX:XXXX\|XXXXXX:XXXXXX*; Default: **XX:XX:XX:XX:XX:XX**) | 用于设置用户 MAC 地址格式的选项，该地址在 AAA 会话期间发送给 RADIUS 服务器。 |
| **rate-limit** (*string*; Default: **""**) | 从路由器角度看的速率限制，格式为 **rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time]]]] [priority] [rx-rate-min[/tx-rate-min]]**（因此“rx”是客户端上传，“tx”是客户端下载）。所有速率都应为数字，可带 'k'（1,000）或 'M'（1,000,000）后缀。如果未指定 tx-rate，则 rx-rate 也作为 tx-rate。tx-burst-rate、tx-burst-threshold 和 tx-burst-time 同理。如果 rx-burst-threshold 和 tx-burst-threshold 均未指定（但指定了 burst-rate），则使用 rx-rate 和 tx-rate 作为突发阈值。如果 rx-burst-time 和 tx-burst-time 均未指定，默认使用 1s。rx-rate-min 和 tx-rate min 是 limit-at 属性的值 |
| **smtp-server** (*IP*; Default: **0.0.0.0**) | 用于重定向 HotSpot 用户 SMTP 请求的 SMTP 服务器地址。 |
| **split-user-domain** (*yes \| no*; Default: **no**) | 当 RADIUS 服务器提供的用户名格式为“user@domain”或“domain\user”时，从域名中拆分出用户名 |
| **ssl-certificate** (*string \| none*; Default: **none**) | 路由器上仅用于 HTTPS 认证的 SSL 证书名称。 |
| **trial-uptime** (*time/time*; Default: **30m/1d**) | 仅用于 *trial* 认证方法。第一个时间值指定按 MAC 地址识别的试用用户可以无需 HotSpot 认证访问公共网络的时长。第二个时间值指定在允许用户再次使用试用功能之前必须经过的时间。 |
| **trial-user-profile** (*string*; Default: **default**) | 为试用用户指定 **hotspot user profile**。 |
| **use-radius** (*yes \| no*; Default: **no**) | 使用 RADIUS 认证 HotSpot 用户。 |

## HotSpot 用户配置 {#hotspot-user-profiles}

**子菜单：** `/ip/hotspot/user/profile`

用户配置菜单用于设置 HotSpot 客户端的通用参数。配置类似于用户组，具有相同的设置集合、速率限制、过滤链名称等。

| 属性 | 说明 |
| :-- | :-- |
| **add-mac-cookie**（*yes\|no*；默认：**yes**） | 允许为用户添加 mac cookie。 |
| **address-list**（*string*；默认：） | 地址列表名称，用户的 IP 地址将被添加到该列表中。适用于在队列树配置中按用户组标记流量。 |
| **address-pool**（*string \|none*；默认：**none**） | 用户从中获取 IP 的 IP 池名称。当用户在计算机上的网络设置配置不正确时，HotSpot 服务器会进行转换，并从池中分配正确的 IP 地址以替代错误的地址 |
| **advertise**（*yes \| no*；默认：**no**） | 启用强制广告弹窗。经过一定间隔后，会向 HotSpot 用户显示特定的网页。广告页面可能会被浏览器弹窗拦截器阻止。 |
| **advertise-interval**（*time[,time[,..]]*；默认：**30m,10m**） | 广告弹窗之间的间隔集合。列表用完后，后续所有广告均使用最后一个值，即 10 分钟 |
| **advertise-timeout**（*time \| immediately \| never*；默认：**1m**） | 广告显示的时长，超过后即阻止 HotSpot 客户端的网络访问。广告未显示时不允许连接 Internet。 |
| **advertise-url**（*string[,string[,..]]*；默认：） | 广告弹窗所显示的 URL 列表。最后一个 URL 用完后，列表从头开始。 |
| **idle-timeout**（*time \| none*；默认：**none**） | 已授权 HotSpot 客户端的最大空闲时间。当没有来自该客户端的流量经过路由器（例如计算机关闭）时计时器开始计时。达到超时后，用户被注销、从主机列表中移除，并释放该用户使用的地址。 |
| **incoming-filter**（*string*；默认：） | 应用于来自该配置用户的入站数据包的防火墙链名称。需要从内置链（input、forward、output）到 chain=hotspot 的跳转规则 |
| **incoming-packet-mark**（*string*；默认：） | 为来自该配置每个用户的入站数据包设置的包标记 |
| **keepalive-timeout**（*time \| none*；默认：） | 已授权 HotSpot 客户端的 keepalive 超时。用于检测客户端计算机是否在线且可达。达到超时值后用户被注销 |
| **mac-cookie-timeout**（*time*；默认：**3d**） | 选择从上次登录或注销起计算的 mac-cookie 超时时间。 |
| **name**（*string*；默认：） | 配置的描述性名称 |
| **on-login**（*string*；默认：**""**） | 当用户从该特定配置登录 HotSpot 时要执行的脚本名称。可以从内部 <strong>user</strong> 和 <strong>interface</strong> 变量获取用户名。例如：<em>:log info "User $user logged in!"</em>。如果 hotspot 设置在网桥接口上，那么 <strong>interface</strong> 变量将把网桥显示为实际接口，除非在网桥设置中设置了 <strong>use-ip-firewall</strong>。可用变量列表：<br/><ul><li>$user</li><li>$username（$user 的替代变量名）</li><li>$address</li><li>$"mac-address"</li><li>$interface</li></ul> |
| **on-logout**（*string*；默认：**""**） | 当用户从 HotSpot 注销时要执行的脚本名称。可以从内部 <strong>user</strong> 和 <strong>interface</strong> 变量获取用户名。例如：<em>:log info "User $user logged in!"</em>。如果 hotspot 设置在网桥接口上，那么 <strong>interface</strong> 变量将把网桥显示为实际接口，除非在网桥设置中设置了 <strong>use-ip-firewall</strong>。可用变量列表：<br/><ul><li>$user</li><li>$username（$user 的替代变量名）</li><li>$address</li><li>$"mac-address"</li><li>$interface</li><li>$cause</li></ul> 从 v6.34rc11 开始，还提供一些附加变量：<br/><ul><li>$uptime-secs - 最终会话时间（秒）</li><li>$bytes-in - 上传字节数</li><li>$bytes-out - 下载字节数</li><li>$bytes-total - 上传字节数 + 下载字节数</li><li>$packets-in - 上传数据包数</li><li>$packets-out - 下载数据包数</li><li>$packets-total - 上传数据包数 + 下载数据包数</li></ul> |
| **open-status-page**（*always \| http-login*；默认：**always**） | 用于为通过 mac 登录方式认证的用户显示状态页面的选项。例如，在状态页面（alogin.html）上显示广告<ul><li><strong>http-login</strong> - 仅为 HTTP 登录（包括 cookie 和 HTTPS）打开状态页面</li><li><strong>always</strong> - 在 mac 登录的情况下也打开 HTTP 状态页面</li></ul> |
| **outgoing-filter**（*string*；默认：） | 应用于来自该配置用户的出站数据包的防火墙链名称。需要从内置链（input、forward、output）到 chain=hotspot 的跳转规则 |
| **outgoing-packet-mark**（*string*；默认：） | 为来自该配置每个用户的出站数据包设置的包标记 |
| **rate-limit**（*string*；默认：**""**） | 用户登录 HotSpot 后，会为该用户创建一个简单的动态队列。速率限制按以下形式配置 **[rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority] [rx-rate-min[/tx-rate-min]]]]**。例如，要为客户端设置 1M 下载、512k 上传，可使用 rate-limit=512k/1M |
| **session-timeout**（*time*；默认：**0s**） | 客户端允许的会话时间。超过该时间后，用户被无条件注销 |
| **shared-users**（*integer*；默认：**1**） | 允许使用同一 HotSpot 用户名同时登录的用户数 |
| **status-autorefresh**（*time \| none*；默认：**none**） | HotSpot 状态页面自动刷新间隔 |
| **transparent-proxy**（*yes \|*；默认：**yes**） | 为使用该配置的已授权用户使用透明 HTTP 代理 |

## HotSpot 用户 {#hotspot-users}

此菜单实际用于添加客户端的用户/密码信息。HotSpot 用户的其他配置选项也在此处配置。

| 属性 | 说明 |
| :-- | :-- |
| **address** (*IP*；默认：**0.0.0.0**) | IP 地址。指定后，客户端将从 HotSpot 的一对一 NAT 转换中获取该地址。该地址并不限制客户端只能从此地址登录 HotSpot |
| **comment** (*string*；默认：空) | HotSpot 用户的描述性信息。脚本可用其为特定客户端更改参数 |
| **email** (*string*；默认：空) | HotSpot 客户端的电子邮件，为 HotSpot 用户提供参考信息 |
| **limit-bytes-in** (*integer*；默认：**0**) | 可从该用户接收的最大字节数。达到该限制后，用户将与 HotSpot 断开连接。 |
| **limit-bytes-out** (*integer*；默认：**0**) | 可从该用户传输的最大字节数。达到该限制后，用户将与 HotSpot 断开连接。 |
| **limit-bytes-total** (*integer*；默认：**0**) | （limit-bytes-in+limit-bytes-out）。达到该限制后，用户将与 HotSpot 断开连接。 |
| **limit-uptime** (*time*；默认：**0**) | HotSpot 客户端的在线时长限制。达到该时长后，用户将立即与 HotSpot 断开连接。 |
| **mac-address** (*MAC*；默认：**00:00:00:00:00:00**) | 仅允许客户端从指定的 MAC 地址登录。如果值为 *00:00:00:00:00:00*，则允许任意 MAC 地址。 |
| **name** (*string*；默认：空) | HotSpot 登录页面的用户名。使用 MAC 地址认证时，该名称配置为客户端的 MAC 地址 |
| **password** (*string*；默认：空) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用户密码 |
| **profile** (*string*；默认：**default**) | 在 *`/ip/hotspot/user/profile`* 中配置的用户配置 |
| **routes** (*string*；默认：空) | 客户端连接时添加到 HotSpot 网关的路由。路由格式为 **dst-address gateway metric**（例如 *192.168.1.0/24 192.168.0.1 1*） |
| **server** (*string \| all*；默认：**all**) | 允许用户登录的 HotSpot 服务器名称 |
| **otp-secret** (*string*；默认：空) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于 HotSpot 用户授权的一次性密码令牌。它可作为单独的“密码”用于 HotSpot 用户认证。 |

## 只读属性 {#read-only-properties}

| 属性 | 说明 |
| :-- | :-- |
| **bytes-in** (*integer*) | 从客户端接收的数据字节总数。 |
| **bytes-out** (*integer*) | 发送到客户端的数据字节总数。 |
| **packets-in** (*integer*) | 从客户端接收的数据包总数。 |
| **packets-out** (*integer*) | 发送到客户端的数据包总数。 |
| **uptime** (*time*) | 自客户端通过认证以来的当前会话时长。 |

## HotSpot Active

**子菜单：** `/ip/hotspot/active`

HotSpot active 菜单显示所有在 HotSpot 中通过认证的客户端，该菜单仅供查看（只读）。此处无法更改任何内容，只能使用 remove 命令将用户注销。

| 参数 | 说明 |
| :-- | :-- |
| **server**（只读；名称） | 客户端登录的 HotSpot 服务器名称 |
| **user**（只读；名称） | HotSpot 用户的名称 |
| **domain**（只读；文本） | 用户的域（如果从用户名中拆分），该参数仅在使用 RADIUS 认证时使用 |
| **address**（只读；IP 地址） | HotSpot 用户的 IP 地址 |
| **mac-address**（只读；MAC 地址） | HotSpot 用户的 MAC 地址 |
| **login-by**（只读；多选：cookie **/** http-chap **/** http-pap **/** https **/** mac **/** mac-cookie **/** trial） | HotSpot 客户端使用的认证方式 |
| **uptime**（只读；时间） | 用户当前会话时间，显示用户已登录的时长 |
| **idle-time**（只读；时间） | 用户处于空闲状态的时间 |
| **session-time-left**（只读；时间） | 为该用户应用的 session-time 精确值。该值显示用户允许多久保持在线；当 **uptime** 达到后会自动注销 |
| **idle-timeout**（只读；时间） | 用户的 idle-timeout 精确值 |
| **keepalive-timeout**（只读；时间） | 为该用户应用的 keepalive-timeout 精确值。该值显示主机在多长时间无响应后会被从 HotSpot 中移除 |
| **limit-bytes-in**（只读；整数） | 该值显示从客户端接收的字节数，当为 HotSpot 用户配置了相应参数时该选项生效 |
| **limit-bytes-out**（只读；整数） | 该值显示发送给客户端的字节数，当为 HotSpot 用户配置了相应参数时该选项生效 |
| **limit-bytes-total**（只读；整数） | 该值显示与客户端之间发送/接收的总字节数，当为 HotSpot 用户配置了相应参数时该选项生效 |

## HotSpot 主机 {#hotspot-host}

**子菜单：** `/ip/hotspot/host`

主机表列出所有连接到 HotSpot 服务器的计算机。主机表仅用于提供信息，无法在其中更改任何值：

| 参数 | 说明 |
| :-- | :-- |
| **mac-address**（只读；MAC 地址） | HotSpot 用户的 MAC 地址 |
| **address**（只读；IP 地址） | HotSpot 客户端的原始 IP 地址 |
| **to-address**（只读；IP 地址） | 由 HotSpot 分配的新客户端地址，可能与原始 **address** 相同 |
| **server**（只读；名称） | 客户端所连接的 HotSpot 服务器名称 |
| **bridge-port**（只读；名称） | 客户端所连接的 *`/interface/bridge/port`*；当 HotSpot 未配置在网桥上时，该值未知 |
| **uptime**（只读；时间） | 该值表示用户在线（已连接到 HotSpot）的时长 |
| **idle-time**（只读；时间） | 用户处于空闲状态的时长 |
| **idle-timeout**（只读；时间） | 客户端 idle-timeout 的值（未授权客户端） |
| **keepalive-timeout**（只读；时间） | 未授权客户端的 keepalive-timeout 值 |
| **bytes-in**（只读；整数） | 从未授权客户端接收的字节数 |
| **packet-in**（只读；整数） | 从未授权客户端接收的数据包数 |
| **bytes-out**（只读；整数） | 发送给未授权客户端的字节数 |
| **packet-out**（只读；整数） | 发送给未授权客户端的数据包数 |

## HotSpot 围墙花园 {#hotspot-walled-garden}

围墙花园（Walled garden）是一种允许未授权使用部分资源、但访问其他资源仍需授权的系统。例如，可用于提供 HotSpot 服务提供商的一般信息或计费选项。

该菜单仅管理 HTTP 和 HTTPs 协议的围墙花园。其他协议也可纳入围墙花园，但需在其他位置配置（在 `/ip/hotspot/walled-garden/ip` 中）。

| 属性 | 说明 |
| :-- | :-- |
| **action** (*allow \| deny*；默认：**allow**) | 当数据包匹配规则时执行的操作<ul><li><strong>allow</strong> - 允许未经授权访问网页</li><li><strong>deny</strong> - 访问网页需要授权</li></ul> |
| **server** (*string*；默认：) | 规则所应用于的 HotSpot 服务器名称。 |
| **src-address** (*IP*；默认：) | 用户的源地址，通常为 HotSpot 客户端的 IP 地址 |
| **method** (*string*；默认：) | 请求的 HTTP 方法 |
| **dst-host** (*string*；默认：) | 目标 Web 服务器的域名 |
| **dst-port** (*integer*；默认：) | 客户端向其发送请求的 TCP 端口号 |
| **path** (*string*；默认：) | 请求的路径。路径位于 '''http://dst\_host' 之后 |

# 只读属性 {#read-only-properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **dst-address** (*IP*) |  |
| **hits** (*integer*) |  |

通配符属性（dst-host 和 path）匹配完整字符串（例如，如果将它们设置为“example”，则不会匹配“[example.com](http://example.com)”）。可用的通配符为 '\*'（匹配任意数量的任意字符）和 '?'（匹配任意单个字符）。此处也接受正则表达式，但如果应将属性视为正则表达式，则它应以冒号（':'）开头。为表明给定模式之前不允许出现任何符号，可在模式开头使用 ^ 符号。为指定给定模式之后不允许出现任何符号，可在模式末尾使用 $ 符号。

### 示例 {#example-1}

若要在 Walled Garden 中仅允许绕过认证访问 “[www.example.com/test](http://www.example.com/test)”，而不允许访问 “[www.example.com/test/test.php](http://www.example.com/test/test.php)”：

```
/ip/hotspot/walled-garden
add dst-host=:^www.example.com path=":/test\$"
```

## HotSpot walled-garden ip

为其他协议以及不同的源/目标地址（或地址列表）绕过 HotSpot 认证。用于不同的服务（Winbox、SSH、Telnet、SIP 等）。

| 属性 | 说明 |
| :-- | :-- |
| **action** (*accept \|drop\|reject*; Default: **allow**) | 当数据包匹配规则时执行的操作<ul><li><strong>allow</strong> - 允许无需授权访问已开放的服务</li><li><strong>drop</strong> - 需要授权才能访问该服务</li><li><strong>reject</strong> - 需要授权才能访问该服务；访问该服务时，将生成 ICMP 拒绝消息 host-unreachable</li></ul> |
| **server** (*string*; Default: ) | HotSpot 服务器的名称，规则将应用于该服务器。 |
| **src-address** (*IP*; Default: ) | 用户的源地址，通常是 HotSpot 客户端的 IP 地址 |
| **dst-address** (*IP*; Default: ) | 目标 IP 地址，即 Web 服务器的 IP 地址。如果已指定 **dst-host**，则忽略此项。 |
| **src-address-list** (*string*; Default: ) | 源地址列表名称 |
| **dst-address-list** (*string*; Default: ) | 目标地址列表。如果已指定 **dst-host**，则忽略此项。 |
| **dst-host** (*string*; Default: ) | 目标 Web 服务器的域名。指定此参数后，会向 Walled Garden 添加一条动态条目 |
| **dst-port** (*integer*; Default: ) | 客户端向其发送请求的 TCP 端口号 |
| **protocol** (*integer \| string*; Default: ) | IP 协议 |

## IP Binding

**Sub-menu:** `/ip/hotspot/ip-binding`

IP-Binding HotSpot menu allows the setup of static One-to-One NAT translations, allows bypassing specific HotSpot clients without any authentication, and also allows blocking specific hosts and subnets from the HotSpot network

| Property | Description |
| :-- | :-- |
| **address** (*IP Range*; Default: **""**) | The original IP address of the client |
| **mac-address** (*MAC*; Default: **""**) | MAC address of the client |
| **server** (*string \| all*; Default: **"all"**) | Name of the HotSpot server.<ul><li><strong>all</strong> - will be applied to all hotspot servers</li></ul> |
| **to-address** (*IP*; Default: **""**) | New IP address of the client, translation occurs on the router (client does not know anything about the translation) |
| **type** (*blocked \| bypassed \| regular*; Default: **""**) | Type of the IP-binding action<ul><li><strong>regular</strong> - performs One-to-One NAT according to the rule, translates the <strong>address</strong> to <strong>to-address</strong></li><li><strong>bypassed</strong> - performs the translation, but excludes the client from login to the HotSpot</li><li><strong>blocked</strong> - translation is not performed and packets from a host are dropped</li></ul> |

## Cookies

The menu contains all cookies sent to the HotSpot clients, which are authorized by the cookie method. All the entries are read-only.

**Sub-menu:** `/ip/hotspot/cookie`

| Property | Description |
| :-- | :-- |
| **domain** (*string*) | The domain name (if split from the username) |
| **expires-in** (*time*) | How long the cookie is valid |
| **mac-address** (*MAC*) | Client's MAC-address |
| **user** (*string*) | HotSpot username |

## MAC Cookie

MAC cookie is a hotspot feature, designed to improve accessibility for smartphones, laptops and other mobile devices.

When the MAC cookie feature is enabled (**login-by**=mac-cookie, **add-mac-cookie**=yes set in user profile), the following actions are taken:

- **First successful login**. Mac cookie keeps a record of username and password for the MAC address if there is only one host with such a MAC. Cookie timeout is set to a value equal to mac-cookie-timeout.
- **New host appears**. Hotspot checks if there is a mac cookie record for the MAC address and logs in the host using the recorded username and password. If there is more than one host with the same MAC address, the user will not be logged in and the MAC cookie record for this address will be deleted.

When **a user logs out** mac cookie is removed in the following cases:

- user-request - User clicked on the logout button.
- admin-reset - Disconnected from the radius server or the user is removed from the hotspot active menu.
- nas-request - Traffic limit reached.
- session-timeout.

To debug problems with mac-cookies you will need to enable hotspot debug logs and look for reasons why mac-cookie login didn't work for a certain host.

### Reasons when mac cookie is removed by server

- `/ip/hotspot/cookie/remove [number]`.
- Radius server sends Disconnect-Request.
- End-User has logged out himself via hotspot status page.
- End user has reached his data cap ("traffic limit reached").
- Session-Timeout.
- If mac-cookie login fails.
- If the server detects that in the host table there is more than one entry with the same mac-address.

### Properties of the HotSpot API JSON (RFC 7710)

Based on the `api.json` template provided in the documentation, here are the descriptions for each property used to communicate captive portal status to client devices:

- **captive**: A boolean value (`true` or `false`) that informs the client device whether it is currently restricted by the captive portal. If the user is already authenticated, it returns `false`.
- **user-portal-url**: The specific URL where the user can access the login page or manage their current session. In MikroTik RouterOS, this is dynamically populated by the `$(link-login-only)` variable.
- **seconds-remaining**: (Optional) An integer representing the number of seconds left before the current session expires. This is only included if a session timeout is configured.
- **bytes-remaining**: (Optional) An integer representing the remaining data quota in bytes available to the user. This is only included if data limits are applied to the HotSpot user.
- **can-extend-session**: A boolean value indicating whether the user has the ability to extend their current session or purchase/request more time/data via the portal.

## Load balancing with mangle on Hotspot server

In a multi-uplink Hotspot setup (for example, [PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier), default routing often might fail to work as expected because the router prioritises mangle rules over the local destination check.

To fix this, ensure traffic destined for the Hotspot server is routed via the **local** table before the **mangle** chain is evaluated. You can achieve this by:

1. Adjusting the "`/routing/settings"` ([Routing table lookup](/docs/user-guides/routing-and-networking-protocols/routing-decision#routing-table-lookup).
2. Or, adding specific "`/routing/rule"` entries to force the Hotspot server's traffic to use the local table first (including HTTP 80 traffic which is used to detect the Hotspot server).
