---
sidebar_key: "cli-reference/system/ntp/client"
title: "client"
source: https://manual.mikrotik.com/docs/cli-reference/system/ntp/client
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/ntp/client 
**类型：** Settings Directory

网络时间协议（NTP）客户端设置。客户端将路由器的时钟与一个或多个 NTP 服务器同步。静态服务器在 `servers` 中设置，或在 [servers](/docs/cli-reference/system/ntp/client/servers) 列表中设置；当 `use-peer-ntp` 启用时，DHCP Client 会动态添加服务器。参阅 [NTP](/docs/system-information-and-utilities) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">启用 NTP 客户端。禁用时，`status` 为 `stopped`。默认：否。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (unicast | broadcast | multicast | manycast)">
客户端从服务器获取时间的方式：
- `unicast`（默认）：直接查询每台已配置的服务器。
- `broadcast`：监听本地网络中服务器广播的时间。
- `multicast`：监听本地网络中服务器多播的时间。
- `manycast`：通过向本地网络发送 manycast 查询来发现服务器。
</ArgTableRow>
<ArgTableRow arg="servers" typ="multi { server-list: address (flags=46D)
 }">以空格分隔的 NTP 服务器列表。接受 IPv4 和 IPv6 地址（必要时带 `@vrf` 或 `%interface` 后缀）和域名，域名通过 `/ip/dns` 解析。此列表中的服务器也会与动态条目一起出现在[服务器](/docs/cli-reference/system/ntp/client/servers)列表中。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">用于与服务器通信的 VRF。默认：main。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="freq-drift" typ="num">本地时钟的估计频率漂移，单位为 PPM。使用 [`reset-freq-drift`](/docs/cli-reference/system/ntp/client/reset-freq-drift) 重置。</ArgTableRow>
<ArgTableRow arg="status" typ="enum (stopped | waiting | synchronized | using-local-clock)">
当前客户端状态：
- `stopped` - 客户端已禁用。
- `waiting` - 尚无可用服务器（无响应，或所有对等端均被拒绝）。
- `synchronized` - 时钟已同步到 `synced-server`。
- `using-local-clock` - 使用本地时钟作为参考（需要在 [`/system/ntp/server`](/docs/cli-reference/system/ntp/server) 中设置 `use-local-clock=yes`）。
</ArgTableRow>
<ArgTableRow arg="synced-server" typ="address (flags=46D)">时钟所同步到的服务器地址。当本地时钟作为参考时为 `127.127.1.0`。</ArgTableRow>
<ArgTableRow arg="synced-stratum" typ="num">同步源的层级。主服务器为 stratum 1；每进行一次同步，层级加一。</ArgTableRow>
<ArgTableRow arg="system-offset" typ="num">本地时钟与 NTP 源之间的偏移量；使用 `print` 读取时以毫秒为单位显示。</ArgTableRow>
</ArgTable>
