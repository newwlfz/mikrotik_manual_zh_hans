---
sidebar_key: "cli-reference/system/ntp/server"
sidebar_position: 4
title: "server"
source: https://manual.mikrotik.com/docs/cli-reference/system/ntp/server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/ntp/server
**类型：** 设置目录

NTP 服务器设置。该服务器响应网络上 NTP 客户端的时间查询；提供的时间为路由器自身同步到的时间。参阅 [NTP](../../../system-information-and-utilities.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">启用 NTP 服务器。默认：否。</ArgTableRow>
<ArgTableRow arg="broadcast" typ="bool">定期向 `broadcast-addresses` 中的地址发送时间。默认：否。</ArgTableRow>
<ArgTableRow arg="multicast" typ="bool">以组播方式向本地网络分发时间。默认：否。</ArgTableRow>
<ArgTableRow arg="manycast" typ="bool">参与 manycast 发现，客户端通过组播查询查找服务器。默认：否。</ArgTableRow>
<ArgTableRow arg="broadcast-addresses" typ="multi { broadcast-address: ipAddr
 }">启用 `broadcast` 时要发送时间的广播地址。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">服务器运行的 VRF。默认值：main。</ArgTableRow>
<ArgTableRow arg="use-local-clock" typ="bool">当没有更合适的时间源时，使用路由器的本地时钟作为时间参考；此时守护进程会以 `local-clock-stratum` 对外提供时间服务，并跟随其自身时钟。在此状态下，客户端的 `status` 会显示 `using-local-clock`。路由器的时钟在没有外部同步的情况下会产生漂移，因此不要将其用于精确计时。默认值：no。</ArgTableRow>
<ArgTableRow arg="local-clock-stratum" typ="num">启用 `use-local-clock` 时为本地时钟公布的层级。默认值：5。</ArgTableRow>
<ArgTableRow arg="auth-key" typ="enum (none) { none:0 }">用于时间交换的对称密钥认证的密钥，取自 [`/system/ntp/key`](./key.md)。默认值：无（不进行认证）。</ArgTableRow>
</ArgTable>
