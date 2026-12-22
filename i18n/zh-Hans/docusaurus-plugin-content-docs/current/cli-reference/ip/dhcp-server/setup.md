---
sidebar_key: "cli-reference/ip/dhcp-server/setup"
sidebar_position: 7
title: "setup"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/setup
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/dhcp-server/setup 
**类型：** 命令

交互式设置可一步创建 IP 地址池、DHCP 网络和 DHCP Server。它依次提示输入各个值，并根据接口地址建议网络、网关和地址范围，租期时间则根据服务器默认值建议。示例请参阅 [DHCP Server](/docs/cli-reference/ip/dhcp-server/docs/network-management/dhcp/server)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">运行 DHCP Server 的接口。</ArgTableRow>
<ArgTableRow arg="network" typ="composite { address: ipAddr
, netmask: num [ .. 32]
 }">用于分配地址的网络，例如 `192.168.88.0/24`。根据接口地址自动填充。</ArgTableRow>
<ArgTableRow arg="gateway" typ="ipAddr">发送给客户端的默认网关。根据接口地址自动填充。</ArgTableRow>
<ArgTableRow arg="relay" typ="ipAddr">当客户端不直接连接时，DHCP Relay 的地址。</ArgTableRow>
<ArgTableRow arg="ippool" typ="multi { range: composite { min: ipAddr
, max: ipAddr
 }
 }">要分配的地址范围，例如 `192.168.88.2-192.168.88.254`。设置过程会使用该范围创建一个 IP pool。</ArgTableRow>
<ArgTableRow arg="send-dns" typ="bool">DHCP 服务器是否向客户端发送 DNS 服务器。设置过程要求填写 `yes` 或 `no`。</ArgTableRow>
<ArgTableRow arg="dns-servers" typ="multi { address: ipAddr
 }">发送给客户端的 DNS 服务器。留空则发送路由器 DNS 设置（`/ip/dns`）中的 DNS 服务器。</ArgTableRow>
<ArgTableRow arg="lease-time" typ="time">新服务器的租约时间。建议值：1800s。</ArgTableRow>
</ArgTable>
