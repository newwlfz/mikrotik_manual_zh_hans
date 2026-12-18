---
sidebar_key: "cli-reference/ip/service"
title: "service"
source: https://manual.mikrotik.com/docs/cli-reference/ip/service
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T11:48:06.082Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/service 
**类型：** 目录

路由器的管理和服务监听器包括 WinBox、SSH、Telnet、FTP、Web 服务器（HTTP 使用 `www`，HTTPS 使用 `www-ssl`）、API（`api`、`api-ssl`）和反向代理。每个条目设置服务接受客户端连接的端口、地址和 VRF，以及 TLS 服务的证书。不能添加服务，只能更改和禁用现有服务。该列表还显示动态条目：包括其他功能和 Container 正在监听的端口，以及与该服务已建立的连接。Web 服务器的组成部分（WebFig、REST API 和图表）见 [`/ip/service/webserver`](/docs/cli-reference/ip/service/webserver)。概述和 RouterOS 使用的端口列表见 [服务](/docs/system-information-and-utilities/services)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">Dynamic entry created by RouterOS: a port that another feature or a container listens on (for example `btest`, `discover`, `resolver`, `dhcp`, `upnp`), or, together with the `c` flag, an established connection to a service.</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">The service is disabled and does not listen on its port.</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">The service cannot run with its settings, for example because another service already uses the port. The reason is shown as a comment, such as `cannot bind to port 80: Address in use (12)`.</ArgTableRow>
<ArgTableRow arg="c" typ="connection">The entry is an established connection to a service. `local` and `remote` show the addresses of the connection.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="port" typ="num">TCP port the service listens on, `1..65535`. When another service already listens on the port, the entry becomes invalid (`I`). The default depends on the service: `ftp` 21, `ssh` 22, `telnet` 23, `www` 80, `www-ssl` 443, `winbox` 8291, `api` 8728, `api-ssl` 8729, `reverse-proxy` 443.</ArgTableRow>
<ArgTableRow arg="address" typ="object { address: alt { address: ipPrefix
, address: ip6Prefix
 }
 }" deprecated="1">Deprecated name of `available-from`. A value set with `address` is written to `available-from`.</ArgTableRow>
<ArgTableRow arg="available-from" typ="object { address: alt { address: ipPrefix
, address: ip6Prefix
 }
 }">IPv4 and IPv6 prefixes of the clients allowed to use the service. A client from another address can still open the TCP connection, and the router then closes it without serving the client, so the port stays visible. To hide a service from untrusted networks, drop the traffic in the firewall input chain as well. Empty means any address. Default: empty.</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none) { none:0 }">Certificate the service presents to TLS clients. Applies to `www-ssl`, `api-ssl` and `reverse-proxy`. With `none`, `www-ssl` and `api-ssl` accept only anonymous Diffie-Hellman ciphers: the connection is encrypted, but the router does not prove its identity, and browsers and tools such as cURL cannot connect. Set a certificate for HTTPS. For `reverse-proxy`, the certificate is used by the rules that have none of their own (see [`/ip/reverse-proxy`](/docs/cli-reference/ip/reverse-proxy)). Default: none.</ArgTableRow>
<ArgTableRow arg="tls-version" typ="enum (any | only-1.2 | only-1.3 | min-1.2 | min-1.3) { any:0, only-1.2:2, only-1.3:3, min-1.2:4, min-1.3:5 }">
TLS versions the service accepts. Applies to the TLS services.
- `any` (default) - TLS 1.0, 1.1 and 1.2.
- `only-1.2` - Only TLS 1.2.
</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">VRF the service listens in. Default: main.</ArgTableRow>
<ArgTableRow arg="max-sessions" typ="num">Maximum number of simultaneous sessions of the service, `1..1000`. Default: 20.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="container" typ="enum () { :0 }">Name of the container that listens on the port, for dynamic entries created by containers.</ArgTableRow>
<ArgTableRow arg="netns" typ="num">Network namespace number of the container that listens on the port, for dynamic entries created by containers.</ArgTableRow>
<ArgTableRow arg="name" typ="string">Name of the service. For dynamic entries, the feature or program that listens on the port or holds the connection.</ArgTableRow>
<ArgTableRow arg="proto" typ="enum ()">Transport protocol of the port: `tcp` or `udp`.</ArgTableRow>
<ArgTableRow arg="local" typ="ip6Addr">Router address of an established connection (entries with the `c` flag).</ArgTableRow>
<ArgTableRow arg="remote" typ="composite { ip: ip6Addr
, port: num
 }">Client address and port of an established connection (entries with the `c` flag).</ArgTableRow>
</ArgTable>
