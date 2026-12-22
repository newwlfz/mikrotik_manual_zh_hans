---
sidebar_key: "cli-reference/ip/dhcp-server/network"
sidebar_position: 5
title: "network"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/network
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/dhcp-server/network
**类型：** 目录

发送给 DHCP Client 的设置。服务器向客户端发送包含客户端地址的网络条目的设置。详情请参阅 [DHCP Server](/docs/cli-reference/ip/dhcp-server/docs/network-management/dhcp/server)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">网络是动态创建的。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="composite { address: ipAddr
, netmask: num [ .. 32]
 }">此条目适用的网络，例如 `192.168.88.0/24`。</ArgTableRow>
<ArgTableRow arg="gateway" typ="multi { address: ipAddr
 }">发送给客户端的默认网关（选项 3）。可以列出多个网关。</ArgTableRow>
<ArgTableRow arg="netmask" typ="num">当需要与 `address` 的子网掩码不同时，以前缀长度形式发送给客户端的子网掩码。设置为 `0` 时，使用 `address` 的子网掩码。</ArgTableRow>
<ArgTableRow arg="dns-server" typ="alt { server: multi { address: ipAddr
 }
 }">发送给客户端的 DNS 服务器（选项 6）。未设置时，服务器发送路由器自身使用的 DNS 服务器（`/ip/dns`）。</ArgTableRow>
<ArgTableRow arg="dns-none" typ="bool">是否完全不发送任何 DNS 服务器，甚至包括路由器自身的 DNS 服务器。默认：否。</ArgTableRow>
<ArgTableRow arg="wins-server" typ="multi { address: ipAddr
 }">发送给客户端的 WINS 服务器（选项 44）。</ArgTableRow>
<ArgTableRow arg="ntp-server" typ="alt { server: multi { address: ipAddr
 }
 }">发送给客户端的 NTP 服务器（选项 42）。未设置时，服务器发送路由器自身使用的 NTP 服务器。</ArgTableRow>
<ArgTableRow arg="ntp-none" typ="bool">是否完全不发送 NTP 服务器，连路由器自身的 NTP 服务器也不发送。默认：否。</ArgTableRow>
<ArgTableRow arg="caps-manager" typ="multi { address: ipAddr
 }">发送给客户端的 CAPsMAN 地址（选项 138）。</ArgTableRow>
<ArgTableRow arg="domain" typ="string">发送给客户端的域名（选项 15）。</ArgTableRow>
<ArgTableRow arg="next-server" typ="ipAddr">网络启动下一步所用服务器的地址，通过 `siaddr` 字段发送，例如 TFTP 服务器。未设置时，发送 DHCP 服务器的地址。</ArgTableRow>
<ArgTableRow arg="boot-file-name" typ="string">网络启动所使用的启动文件名称，在 `file` 字段中发送。</ArgTableRow>
<ArgTableRow arg="dhcp-option" typ="multi { array-id, option: enum
 }">发送给此网络中客户端的选项（`/ip/dhcp-server/option`）。服务器和租约中的选项优先。</ArgTableRow>
<ArgTableRow arg="dhcp-option-set" typ="enum (none)">发送给此网络中客户端的选项集（`/ip/dhcp-server/option/sets`）。服务器和租约中的选项优先。</ArgTableRow>
<ArgTableRow arg="cmr-none" typ="bool">不会向客户端发送任何服务器</ArgTableRow>
<ArgTableRow arg="cmr-server" typ="ipAddr">如果未设置，则在启用 CMR 时将包含 DHCP Server 的 IP 地址；如果已设置，则即使禁用 CMR，也始终包含自定义 IP 地址。</ArgTableRow>
</ArgTable>
