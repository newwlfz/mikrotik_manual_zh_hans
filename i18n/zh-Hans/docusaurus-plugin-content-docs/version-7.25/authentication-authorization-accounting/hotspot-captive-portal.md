---
title: "HotSpot - Captive portal"
description: 'The MikroTik HotSpot Gateway enables client authentication for public networks with features like DHCP address pools, multiple authentication methods, and walled-garden access. It requires IPv4 and has specific routing limitations, with configuration examples provided for setup.'
tags:
  - 'hotspot'
  - 'firewall'
  - 'dhcp'
source: https://manual.mikrotik.com/docs/7.25/authentication-authorization-accounting/hotspot-captive-portal
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T10:12:59.177Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

MikroTik HotSpot 网关在客户端访问公共网络之前为其提供认证。

:::warning
HotSpot（强制门户）——使用 web-proxy，且目前只能使用默认路由表；由于会用到多个路由表，因此 PCC（per connection-classifier）并不是一种有效的方法。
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

只有在使用 IPv4 时，HotSpot 才能可靠运行。HotSpot 依赖防火墙 NAT 规则，而这些规则目前不支持 IPv6。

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

### **安装过程中询问的参数** {#parameters-asked-during-the-setup-process}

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

This submenu contains a list of HotSpot server profiles. There may be various different HotSpot systems, defined as Server Profiles, on the same gateway machine. One or more interfaces can be grouped into one server profile. There are very few settings for the servers on particular interfaces - most of the configuration is set in the server profiles. For example, it is possible to make a completely different set of servlet pages for each server profile, and define different RADIUS servers for authentication.

| Property | Description |
| :-- | :-- |
| **dns-name** (*string*; Default: **""**) | DNS name of the HotSpot server. This is the DNS name used as the name of the HotSpot server (i.e., it appears as the location of the login page). This name will automatically be added as a static DNS entry in the DNS cache. |
| **hotspot-address** (*IP*; Default: **0.0.0.0**) | IP address of HotSpot service. |
| **html-directory** (*string*; Default: **hotspot**) | Directory name in which HotSpot HTML pages are stored (by default *hotspot* directory). It is possible to specify a different directory with modified HTML pages. To change the HotSpot login page, get HotSpot files from your router, change and upload them back to the same location. Full path must be typed in the html-directory field, including "/flash/(hotspot\_dir)" |
| **html-directory-override** (*string*; Default: **none**) | Alternative path for HotSpot HTML files. It should be used only when customized HotSpot HTML files are stored on external storage. |
| **http-cookie-lifetime** (*time*; Default: **3d**) | HTTP cookie validity time, the option is related to *cookie* HotSpot login method |
| **http-proxy** (*IP:Port*; Default: **0.0.0.0:0**) | Address and port of the proxy server for HotSpot service, when the default value is used all requests are resolved by the local `/ip/proxy` |
| **https-redirect** (*yes \| no*; Default: **yes**) | Whether to redirect the unauthenticated user to the HotSpot login page, if the user is visiting an https:// url. Since the certificate domain name will mismatch, often this leads to errors, so you can set this parameter to "no" and all https requests will simply be rejected and user will have to visit an http page. |
| **login-by** (*cookie\|http-chap\|http-pap\|https\|mac\|trial\|mac-cookie*; Default: **http-chap, cookie**) | The HotSpot authentication method used<ul><li><strong>mac-cookie</strong> - enables login by mac cookie method</li><li><strong>cookie</strong> - may only be used with another HTTP authentication method. HTTP cookie is generated, when the user authenticates in HotSpot for the first time. User is not asked for the login/password and is authenticated automatically, until <em>cookie-lifetime</em> is active</li><li><strong>http-chap</strong> - login/password is required for the user to authenticate in HotSpot. CHAP challenge-response method with MD5 hashing algorithm is used for protecting passwords.</li><li><strong>http-pap</strong> - login/password is required for user to authenticate in HotSpot. Username and password are sent over network in plain text.</li><li><strong>https</strong> - login/password is required for user to authenticate in HotSpot. Client login/password exchange between client and server is encrypted with SSL tunnel. </li><li><strong>mac</strong> - client is authenticated without asking for a login form. Client MAC-address is added to <code>/ip/hotspot/user</code> database, client is authenticated as soon as connected to the HotSpot</li><li><strong>trial</strong> - client is allowed to use the internet without HotSpot login for the specified amount of time</li></ul> |
| **mac-auth-password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Used together with MAC authentication, the field is used to specify password for the users to be authenticated by their MAC addresses. The following option is required, when a specific RADIUS server rejects authentication for the clients with a blank password |
| **name** (*string*; Default: ) | Descriptive name of the profile |
| **nas-port-type** (*string*; Default: **wireless-802.11**) | NAS-Port-Type value to be sent to RADIUS server, NAS-Port-Type values are described in the RADIUS RFC 2865. This optional value attribute indicates the type of the physical port of the HotSpot server. |
| **radius-accounting** (*yes \| no*; Default: **yes**) | Send RADIUS server accounting information for each user, when yes is used |
| **radius-default-domain** (*string*; Default: ) | Default domain to use for RADIUS requests. Allows using separate RADIUS server per *`/ip/hotspot/profile`*. If used, same domain name should be specified under /radius domain value. |
| **radius-interim-update** (*time \| received*; Default: **received**) | How often to send accounting updates. When *received* is set, interim-time from the RADIUS server is used. **0s** is the same as *received*. |
| **radius-location-name** (*string*; Default: ) | RADIUS-Location-Id to be sent to RADIUS server. Used to identify location of the HotSpot server during the communication with RADIUS server. Value is optional and used together with RADIUS server. |
| **radius-mac-format** (*"XX XX XX XX XX XX"\|XX:XX:XX:XX:XX:XX\|XXXXXX-XXXXXX\|XXXXXXXXXXXX\|XX-XX-XX-XX-XX-XX\|XXXX:XXXX:XXXX\|XXXXXX:XXXXXX*; Default: **XX:XX:XX:XX:XX:XX**) | Option to set format of user mac-address, that is sent to RADIUS server during AAA session. |
| **rate-limit** (*string*; Default: **""**) | Rate limitation in the form of **rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time]]]] [priority] [rx-rate-min[/tx-rate-min]]** from the point of view of the router (so "rx" is client upload, and "tx" is client download). All rates should be numbers with optional 'k' (1,000s) or 'M' (1,000,000s). If tx-rate is not specified, rx-rate is as tx-rate too. Same goes for tx-burst-rate and tx-burst-threshold and tx-burst-time. If both rx-burst-threshold and tx-burst-threshold are not specified (but burst-rate is specified), rx-rate and tx-rate are used as burst thresholds. If both rx-burst-time and tx-burst-time are not specified, 1s is used as the default. rx-rate-min and tx-rate min are the values of limit-at properties |
| **smtp-server** (*IP*; Default: **0.0.0.0**) | SMTP server address to be used to redirect HotSpot users' SMTP requests. |
| **split-user-domain** (*yes \| no*; Default: **no**) | Split username from domain name when the username is given in "user@domain" or in "domain\user" format from RADIUS server |
| **ssl-certificate** (*string \| none*; Default: **none**) | Name of the SSL certificate on the router to use only for HTTPS authentication. |
| **trial-uptime** (*time/time*; Default: **30m/1d**) | Used only with *trial* authentication method. First time value specifies how long trial user identified by MAC address can use access to public networks without HotSpot authentication. Second time value specifies the amount of time, that has to pass until the user is allowed to use trial again. |
| **trial-user-profile** (*string*; Default: **default**) | Specifies **HotSpot user profile** for trial users. |
| **use-radius** (*yes \| no*; Default: **no**) | Use RADIUS to authenticate HotSpot users. |

## HotSpot User Profiles

**Sub-menu:** `/ip/hotspot/user/profile`

User profile menu is used for common HotSpot client settings. Profiles are like User groups with the same set of settings, rate-limit, filter chain name, etc.

| Property | Description |
| :-- | :-- |
| **add-mac-cookie** (*yes\|no*; Default: **yes**) | Allows adding a mac cookie for users. |
| **address-list** (*string*; Default: ) | Name of the address list in which the user's IP address will be added. Useful to mark traffic per user group for queue tree configurations. |
| **address-pool** (*string \|none*; Default: **none**) | IP pool name from which the user will get an IP. When the user has improper network settings configuration on the computer, the HotSpot server makes a translation and assigns the correct IP address from the pool instead of the incorrect one |
| **advertise** (*yes \| no*; Default: **no**) | Enable forced advertisement popups. After a certain interval, a specific web-page is being displayed for HotSpot users. The advertisement page might be blocked by browser popup blockers. |
| **advertise-interval** (*time[,time[,..]]*; Default: **30m,10m**) | Set of intervals between advertisement popups. After the list is done, the last value is used for all further advertisements, 10 minutes |
| **advertise-timeout** (*time \| immediately \| never*; Default: **1m**) | How long the advertisement is shown, before blocking network access for the HotSpot client. Connection to the Internet is not allowed when the advertisement is not shown. |
| **advertise-url** (*string[,string[,..]]*; Default: ) | List of URLs that are shown for advertisement popups. After the last URL is used, the list starts from the beginning. |
| **idle-timeout** (*time \| none*; Default: **none**) | Maximal period of inactivity for authorized HotSpot clients. The timer counts when there is no traffic coming from that client and going through the router, for example, the computer is switched off. The user is logged out, dropped from the host list, and the address used by the user is freed when the timeout is reached. |
| **incoming-filter** (*string*; Default: ) | Name of the firewall chain applied to incoming packets from the users of this profile. A jump rule is required from the built-in chain (input, forward, output) to chain=hotspot |
| **incoming-packet-mark** (*string*; Default: ) | Packet mark put on incoming packets from every user of this profile |
| **keepalive-timeout** (*time \| none*; Default: ) | Keepalive timeout for authorized HotSpot clients. Used to detect that the computer of the client is alive and reachable. The user is logged out when the timeout value is reached |
| **mac-cookie-timeout** (*time*; Default: **3d**) | Selects the mac-cookie timeout from the last login or logout. |
| **name** (*string*; Default: ) | Descriptive name of the profile |
| **on-login** (*string*; Default: **""**) | Script name to be executed when the user logs in to the HotSpot from the particular profile. It is possible to get the username from internal <strong>user</strong> and <strong>interface</strong> variables. For example, <em>:log info "User $user logged in!"</em>. If the HotSpot is set on a bridge interface, then the <strong>interface</strong> variable will show the bridge as the actual interface unless <strong>use-ip-firewall</strong> is set in the bridge settings. List of available variables: <br/><ul><li>$user</li><li>$username (alternative var name for $user)</li><li>$address</li><li>$"mac-address"</li><li>$interface</li></ul> |
| **on-logout** (*string*; Default: **""**) | Script name to be executed when the user logs out from the HotSpot. It is possible to get the username from internal <strong>user</strong> and <strong>interface</strong> variables. For example, <em>:log info "User $user logged in!"</em> . If the HotSpot is set on a bridge interface, then the <strong>interface</strong> variable will show the bridge as the actual interface unless <strong>use-ip-firewall</strong> is set in the bridge settings. List of available variables: <br/><ul><li>$user</li><li>$username (alternative var name for $user)</li><li>$address</li><li>$"mac-address"</li><li>$interface</li><li>$cause</li></ul> Starting with v6.34rc11 some additional variables are available: <br/><ul><li>$uptime-secs - final session time in seconds</li><li>$bytes-in - bytes uploaded</li><li>$bytes-out - bytes downloaded</li><li>$bytes-total - bytes up + bytes down</li><li>$packets-in - packets uploaded</li><li>$packets-out - packets downloaded</li><li>$packets-total - packets up + packets down</li></ul> |
| **open-status-page** (*always \| http-login*; Default: **always**) | Option to show status page for a user authenticated with the mac login method. For example, to show advertisement on the status page (alogin.html)<ul><li><strong>http-login</strong> - open the status page only for HTTP login (includes cookie and HTTPS)</li><li><strong>always</strong> - open the HTTP status page in case of mac login as well</li></ul> |
| **outgoing-filter** (*string*; Default: ) | Name of the firewall chain applied to outgoing packets from the users of this profile. A jump rule is required from the built-in chain (input, forward, output) to chain=hotspot |
| **outgoing-packet-mark** (*string*; Default: ) | Packet mark put on outgoing packets from every user of this profile |
| **rate-limit** (*string*; Default: **""**) | A simple dynamic queue is created for the user once the user logs in to the HotSpot. Rate-limitation is configured in the following form **[rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority] [rx-rate-min[/tx-rate-min]]]]**. For example, to set 1M download, 512k upload for the client, rate-limit=512k/1M |
| **session-timeout** (*time*; Default: **0s**) | Allowed session time for the client. After this time, the user is logged out unconditionally |
| **shared-users** (*integer*; Default: **1**) | Allowed number of simultaneously logged-in users with the same HotSpot username |
| **status-autorefresh** (*time \| none*; Default: **none**) | HotSpot status page autorefresh interval |
| **transparent-proxy** (*yes \|*; Default: **yes**) | Use a transparent HTTP proxy for the authorized users of this profile |

## HotSpot Users

This is the menu, where client's user/password information is actually added. Additional configuration options for HotSpot users are configured here as well.

| Property | Description |
| :-- | :-- |
| **address** (*IP*; Default: **0.0.0.0**) | IP address, when specified, the client will get the address from the HotSpot one-to-one NAT translations. Address does not restrict HotSpot login only from this address |
| **comment** (*string*; Default: ) | descriptive information for the HotSpot user. It might be used for scripts to change parameters for specific clients |
| **email** (*string*; Default: ) | HotSpot client's e-mail, informational value for the HotSpot user |
| **limit-bytes-in** (*integer*; Default: **0**) | Maximal amount of bytes that can be received from the user. The user is disconnected from HotSpot after the limit is reached. |
| **limit-bytes-out** (*integer*; Default: **0**) | Maximal amount of bytes that can be transmitted from the user. The user is disconnected from HotSpot after the limit is reached. |
| **limit-bytes-total** (*integer*; Default: **0**) | (limit-bytes-in+limit-bytes-out). The user is disconnected from HotSpot after the limit is reached. |
| **limit-uptime** (*time*; Default: **0**) | Uptime limit for the HotSpot client. The user is disconnected from HotSpot as soon as the uptime is reached. |
| **mac-address** (*MAC*; Default: **00:00:00:00:00:00**) | The client is allowed to log in only from the specified MAC-address. If the value is *00:00:00:00:00:00*, any mac address is allowed. |
| **name** (*string*; Default: ) | HotSpot login page username. When MAC-address authentication is used, the name is configured as the client's MAC-address |
| **password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | User password |
| **profile** (*string*; Default: **default**) | User profile configured in *`/ip/hotspot/user/profile`* |
| **routes** (*string*; Default: ) | Routes added to HotSpot gateway when the client is connected. The route format is **dst-address gateway metric** (for example, *192.168.1.0/24 192.168.0.1 1*) |
| **server** (*string \| all*; Default: **all**) | HotSpot server's name to which the user is allowed to log in |
| **otp-secret** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | A one-time password token that is used for HotSpot user authorization. It could be used as a separate "password" for HotSpot user authentication. |

## Read-only properties

| Property | Description |
| :-- | :-- |
| **bytes-in** (*integer*) | Total amount of data bytes received from the client. |
| **bytes-out** (*integer*) | Total amount of data bytes sent to the client. |
| **packets-in** (*integer*) | Total number of packets received from the client. |
| **packets-out** (*integer*) | Total number of packets sent to the client. |
| **uptime** (*time*) | Current session duration since the client was authenticated. |

## HotSpot Active

**Sub-menu:** `/ip/hotspot/active`

HotSpot active menu shows all clients authenticated in HotSpot, the menu is informational (read-only). It is not possible to change anything here, except the user can be logged out with the remove command.

| Parameters | Description |
| :-- | :-- |
| **server** (read-only; name) | HotSpot server name client is logged in |
| **user** (read-only; name) | name of the HotSpot user |
| **domain** (read-only; text) | the domain of the user (if split from the username), the parameter is used only with RADIUS authentication |
| **address** (read-only; IP address) | The IP address of the HotSpot user |
| **mac-address** (read-only; MAC-address) | MAC-address of the HotSpot user |
| **login-by** (read-only; multiple-choice: cookie **/** http-chap **/** http-pap **/** https **/** mac **/** mac-cookie **/** trial) | the authentication method used by the HotSpot client |
| **uptime** (read-only; time) | current session time of the user, it is showing how long the user has been logged in |
| **idle-time** (read-only; time) | the amount of time the user has been idle |
| **session-time-left** (read-only; time) | the exact value of session-time, that is applied for the user. Value shows how long user is allowed to be online to be logged off automatically by **uptime** reached |
| **idle-timeout** (read-only; time) | the exact value of the user's idle-timeout |
| **keepalive-timeout** (read-only; time) | the exact value of the keepalive-timeout, that is applied for the user. Value shows how long the host can stay out of reach to be removed from the HotSpot |
| **limit-bytes-in** (read-only; integer) | value shows how many bytes received from the client, the option is active when the appropriate parameter is configured for HotSpot user |
| **limit-bytes-out** (read-only; integer) | value shows how many bytes sent to the client, the option is active when the appropriate parameter is configured for HotSpot user |
| **limit-bytes-total** (read-only; integer) | value shows how many bytes total were sent/received from the client, the option is active when the appropriate parameter is configured for HotSpot user |

## HotSpot Host

**Sub-menu:** `/ip/hotspot/host`

The host table lists all computers connected to the HotSpot server. The host table is informational and it is not possible to change any value there:

| Parameters | Description |
| :-- | :-- |
| **mac-address** (read-only; MAC-address) | HotSpot user MAC-address |
| **address** (read-only; IP address) | HotSpot client's original IP address |
| **to-address** (read-only; IP address) | The new client address assigned by HotSpot might be the same as the original **address** |
| **server** (read-only; name) | HotSpot server name the client is connected to |
| **bridge-port** (read-only; name) | *`/interface/bridge/port`* the client is connected to, value is unknown when HotSpot is not configured on the bridge |
| **uptime** (read-only; time) | value shows how long the user is online (connected to the HotSpot) |
| **idle-time** (read-only; time) | time the user has been idle |
| **idle-timeout** (read-only; time) | value of the client idle-timeout (unauthorized client) |
| **keepalive-timeout** (read-only; time) | keepalive-timeout value of the unauthorized client |
| **bytes-in** (read-only; integer) | amount of bytes received from an unauthorized client |
| **packet-in** (read-only; integer) | amount of packets received from an unauthorized client |
| **bytes-out** (read-only; integer) | amount of bytes sent to an unauthorized client |
| **packet-out** (read-only; integer) | amount of packets sent to an unauthorized client |

## HotSpot walled-garden

A Walled garden is a system which allows unauthorized use of some resources, but requires authorization to access other resources. This is useful, for example, to give access to some general information about the HotSpot service provider or billing options.

The menu only manages Walled Garden for HTTP and HTTPs protocols. Other protocols can also be included in Walled Garden, but that is configured elsewhere (in `/ip/hotspot/walled-garden/ip`).

| Property | Description |
| :-- | :-- |
| **action** (*allow \| deny*; Default: **allow**) | Action to perform, when packet matches the rule<ul><li><strong>allow</strong> - allow access to the web-page without authorization</li><li><strong>deny</strong> - authorization is required to access the web-page</li></ul> |
| **server** (*string*; Default: ) | Name of the HotSpot server the rule is applied to. |
| **src-address** (*IP*; Default: ) | Source address of the user, usually the IP address of the HotSpot client |
| **method** (*string*; Default: ) | HTTP method of the request |
| **dst-host** (*string*; Default: ) | Domain name of the destination web-server |
| **dst-port** (*integer*; Default: ) | TCP port number the client sends request to |
| **path** (*string*; Default: ) | The path of the request. Path comes after '''http://dst\_host' |

# Read-only properties

| Property | Description |
| :-- | :-- |
| **dst-address** (*IP*) |  |
| **hits** (*integer*) |  |

Wildcard properties (dst-host and path) match a complete string (i.e., they will not match "[example.com](http://example.com)" if they are set to "example"). Available wildcards are '\*' (match any number of any characters) and '?' (match any one character). Regular expressions are also accepted here, but if the property should be treated as a regular expression, it should start with a colon (':'). To show that no symbols are allowed before the given pattern, we use the ^ symbol at the beginning of the pattern. To specify that no symbols are allowed after the given pattern, we use the $ symbol at the end of the pattern.

### Example {#example-1}

To only permit bypassed access in the walled garden to "[www.example.com/test](http://www.example.com/test)" but not to "[www.example.com/test/test.php](http://www.example.com/test/test.php)" :

```
/ip/hotspot/walled-garden
add dst-host=:^www.example.com path=":/test\$"
```

## HotSpot walled-garden ip

To bypass HotSpot authentication for other protocols and different src/dst addresses (or address-lists). Used for different services (Winbox, SSH, Telnet, SIP, etc.)

| Property | Description |
| :-- | :-- |
| **action** (*accept \|drop\|reject*; Default: **allow**) | Action to perform, when the packet matches the rule<ul><li><strong>allow</strong> - allow access to the opened service without authorization</li><li><strong>drop</strong> - the authorization is required to access the service</li><li><strong>reject</strong> - the authorization is required to access the service, when the service is accessed, an ICMP reject message host-unreachable will be generated</li></ul> |
| **server** (*string*; Default: ) | Name of the HotSpot server, rule is applied to. |
| **src-address** (*IP*; Default: ) | Source address of the user, usually the IP address of the HotSpot client |
| **dst-address** (*IP*; Default: ) | Destination IP address, the IP address of the WEB-server. Ignored if **dst-host** is already specified. |
| **src-address-list** (*string*; Default: ) | Source address list name |
| **dst-address-list** (*string*; Default: ) | Destination address list. Ignored if **dst-host** is already specified. |
| **dst-host** (*string*; Default: ) | Domain name of the destination web-server. When this parameter is specified, a dynamic entry is added to Walled Garden |
| **dst-port** (*integer*; Default: ) | TCP port number, client sends request to |
| **protocol** (*integer \| string*; Default: ) | IP protocol |

## IP Binding

**Sub-menu:** `/ip/hotspot/ip-binding`

IP-Binding HotSpot menu allows the setup of static One-to-One NAT translations, allows bypassing specific HotSpot clients without any authentication, and also allows blocking specific hosts and subnets from the HotSpot network

| Property | Description |
| :-- | :-- |
| **address** (*IP Range*; Default: **""**) | The original IP address of the client |
| **mac-address** (*MAC*; Default: **""**) | MAC address of the client |
| **server** (*string \| all*; Default: **"all"**) | Name of the HotSpot server.<ul><li><strong>all</strong> - will be applied to all HotSpot servers</li></ul> |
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

MAC cookie is a HotSpot feature, designed to improve accessibility for smartphones, laptops and other mobile devices.

When the MAC cookie feature is enabled (**login-by**=mac-cookie, **add-mac-cookie**=yes set in user profile), the following actions are taken:

- **First successful login**. Mac cookie keeps a record of username and password for the MAC address if there is only one host with such a MAC. Cookie timeout is set to a value equal to mac-cookie-timeout.
- **New host appears**. HotSpot checks if there is a mac cookie record for the MAC address and logs in the host using the recorded username and password. If there is more than one host with the same MAC address, the user will not be logged in and the MAC cookie record for this address will be deleted.

When **a user logs out** mac cookie is removed in the following cases:

- user-request - User clicked on the logout button.
- admin-reset - Disconnected from the radius server or the user is removed from the HotSpot active menu.
- nas-request - Traffic limit reached.
- session-timeout.

To debug problems with mac-cookies you will need to enable HotSpot debug logs and look for reasons why mac-cookie login didn't work for a certain host.

### Reasons when mac cookie is removed by server

- `/ip/hotspot/cookie/remove [number]`.
- Radius server sends Disconnect-Request.
- End-User has logged out himself via HotSpot status page.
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

## Load balancing with mangle on HotSpot server

In a multi-uplink HotSpot setup (for example, [PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier), default routing often might fail to work as expected because the router prioritises mangle rules over the local destination check.

To fix this, ensure traffic destined for the HotSpot server is routed via the **local** table before the **mangle** chain is evaluated. You can achieve this by:

1. Adjusting the "`/routing/settings"` ([Routing table lookup](/docs/user-guides/routing-and-networking-protocols/routing-decision#routing-table-lookup).
2. Or, adding specific "`/routing/rule"` entries to force the HotSpot server's traffic to use the local table first (including HTTP 80 traffic which is used to detect the HotSpot server).
