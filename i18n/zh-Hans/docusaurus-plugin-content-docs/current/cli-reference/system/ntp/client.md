---
sidebar_key: "cli-reference/system/ntp/client"
title: "client"
source: https://manual.mikrotik.com/docs/cli-reference/system/ntp/client
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T20:52:04.474Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/ntp/client 
**类型：** 设置目录

网络时间协议（NTP）客户端设置。客户端将路由器的时钟与一个或多个 NTP 服务器同步。静态服务器在 `servers` 中设置，或在 [servers](/docs/cli-reference/system/ntp/client/servers) 列表中设置；当 `use-peer-ntp` 启用时，DHCP Client 会动态添加服务器。参阅 [NTP](/docs/system-information-and-utilities) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Enable the NTP client. When disabled, `status` is `stopped`. Default: no.</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (unicast | broadcast | multicast | manycast)">
How the client gets time from servers:
- `unicast` (default) - Query each configured server directly.
- `broadcast` - Listen for time broadcast by servers on the local network.
- `multicast` - Listen for time multicast by servers on the local network.
- `manycast` - Discover servers by sending manycast queries to the local network.
</ArgTableRow>
<ArgTableRow arg="servers" typ="multi { server-list: address (flags=46D)
 }">Space-separated list of NTP servers. Accepts IPv4 and IPv6 addresses (with `@vrf` or `%interface` suffixes where needed) and domain names, which are resolved with `/ip/dns`. Servers from this list also appear in the [servers](/docs/cli-reference/system/ntp/client/servers) list alongside dynamic entries.</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">VRF used for communication with the servers. Default: main.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="freq-drift" typ="num">Estimated frequency drift of the local clock, in PPM. Reset with [`reset-freq-drift`](/docs/cli-reference/system/ntp/client/reset-freq-drift).</ArgTableRow>
<ArgTableRow arg="status" typ="enum (stopped | waiting | synchronized | using-local-clock)">
Current client state:
- `stopped` - The client is disabled.
- `waiting` - No server is usable yet (no answer, or all peers rejected).
- `synchronized` - The clock is synchronized to `synced-server`.
- `using-local-clock` - The local clock is used as the reference (requires `use-local-clock=yes` in [`/system/ntp/server`](/docs/cli-reference/system/ntp/server)).
</ArgTableRow>
<ArgTableRow arg="synced-server" typ="address (flags=46D)">Address of the server the clock is synchronized to. `127.127.1.0` when the local clock is the reference.</ArgTableRow>
<ArgTableRow arg="synced-stratum" typ="num">Stratum of the synchronized source. Primary servers are stratum 1; each synchronization step adds one.</ArgTableRow>
<ArgTableRow arg="system-offset" typ="num">Offset between the local clock and the NTP source; shown in milliseconds when read with `print`.</ArgTableRow>
</ArgTable>
