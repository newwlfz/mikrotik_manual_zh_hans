---
sidebar_key: "cli-reference/interface/veth"
sidebar_position: 35
title: "veth"
source: https://manual.mikrotik.com/docs/cli-reference/interface/veth
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/veth 
**条件：** !smips
**系统能力：** container
**类型：** 目录

虚拟以太网接口，用于将 Container 连接到 RouterOS。veth 的一端是 RouterOS 接口，另一端是使用该 veth 的 Container 的网络接口，其名称与 veth 相同，并使用 `container-mac-address`。地址、网关和 DHCP 设置在 Container 内部配置。仅当使用它的 Container 运行时，veth 才运行。参阅 [VETH](./veth.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled：未使用该 veth。</ArgTableRow>
<ArgTableRow arg="R" typ="running">Running：使用该 veth 的 Container 正在运行。未运行该 Container 时，MAC 地址显示为 `00:00:00:00:00:00`，并且 veth 上的路由器地址无效。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">veth 的名称。在 Container 内部，该接口使用相同的名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">veth 在路由器一端的 MAC 地址。对于 `dhcp=yes` 的 veth，DHCP Server 会看到此地址，因此 Container 的静态租约使用该地址。留空时，在 Container 启动时自动设置。</ArgTableRow>
<ArgTableRow arg="container-mac-address" typ="macAddr">veth 容器端的 MAC 地址，即容器内部接口的地址。为空时，容器启动时会自动设置。</ArgTableRow>
<ArgTableRow arg="address" typ="multi { address: address (flags=46/)
 }">容器接口的 IPv4 和 IPv6 地址，多个地址之间用逗号分隔，例如 `172.17.0.2/24,2001:db8:17::2/64`。路由器需要在 veth 上拥有同一子网内的自身地址（或在 veth 作为其端口的网桥上拥有该地址），才能访问容器。</ArgTableRow>
<ArgTableRow arg="gateway" typ="address (flags=4)">容器内部的 IPv4 默认网关，通常为路由器在 veth 上的地址。</ArgTableRow>
<ArgTableRow arg="gateway6" typ="address (flags=6)">容器内部的 IPv6 默认网关。</ArgTableRow>
<ArgTableRow arg="dhcp" typ="bool">使用 `yes` 时，RouterOS 会为 Container 在 veth 上运行 DHCP Client，并在 Container 内部应用租约（地址和默认路由）。DHCP Server 看到的是 veth 的 `mac-address` 和主机名 `<identity>-<veth name>`。Container 的 DNS 服务器来自 Container 设置，而不是来自 DHCP。默认：否。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="dhcp-address" typ="address (flags=46/)">当 `dhcp=yes` 时，DHCP Client 为 Container 租用的地址。</ArgTableRow>
</ArgTable>
