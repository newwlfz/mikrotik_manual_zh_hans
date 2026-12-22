---
sidebar_key: "cli-reference/system/watchdog"
sidebar_position: 37
title: "watchdog"
source: https://manual.mikrotik.com/docs/cli-reference/system/watchdog
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/watchdog 
**类型：** 设置目录

当系统停止响应（软件 Watchdog 定时器）时，或当某个 IP 地址不再回复 Ping 请求（Ping Watchdog）时，重新启动路由器，并在软件故障后生成支持输出文件。详情请参阅 [Watchdog](./watchdog.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="watch-address" typ="alt { ip: ipAddr
, ipv6: composite { address: ip6Addr
, interface: [ iface_enum]
 }
 }">配置 ping watchdog 的 Ping 目标。路由器在 `ping-timeout` 时间内发送六次 Ping，若六次全部失败则重启。`none` 表示关闭 ping watchdog。请使用可靠在线且经由所监控链路可达的地址，例如网关，或在 VPN 场景下使用对端的隧道地址。如果该地址持续不可达，路由器会在每次启动后再次重启，间隔约为 `ping-start-after-boot` 加上 `ping-timeout`。默认值：none。</ArgTableRow>
<ArgTableRow arg="watchdog-timer" typ="bool">设置系统无响应达一分钟时路由器是否重启。默认值：yes。</ArgTableRow>
<ArgTableRow arg="ping-start-after-boot" typ="time">启动后到 ping watchdog 向 `watch-address` 发送第一次 Ping 之间的时间。若路由器已运行超过该时间，则设置 `watch-address` 后会立即开始发送 Ping。请将该值设置得长于所监控链路在启动后建立连接所需的时间。旧版导出中该参数称为 `no-ping-delay`。默认值：5m。</ArgTableRow>
<ArgTableRow arg="ping-timeout" typ="time">ping watchdog 向 `watch-address` 发送六次 Ping 所用的时间，每次间隔为 `ping-timeout` 除以六。六次全部失败时路由器重启。默认值：1m。</ArgTableRow>
<ArgTableRow arg="automatic-supout" typ="bool">路由器在软件发生故障时是否写入 `autosupout.rif`。原有文件会被重命名为 `autosupout.old.rif`。Ping Watchdog 重启不会写入该文件。默认：是。</ArgTableRow>
<ArgTableRow arg="auto-send-supout" typ="bool">路由器是否通过电子邮件将自动支持输出文件发送到 `send-email-to`。默认：否。</ArgTableRow>
<ArgTableRow arg="send-email-to" typ="string">当 `auto-send-supout=yes` 时，自动支持输出文件发送到的电子邮件地址。</ArgTableRow>
<ArgTableRow arg="send-email-from" typ="string">包含自动支持输出文件的电子邮件的发件人地址。未设置时，使用 `/tool/e-mail` 中的值。</ArgTableRow>
<ArgTableRow arg="send-smtp-server" typ="alt { ipv4: ipAddr
, fqdn: string
 }">用于发送附有自动支持输出文件的电子邮件的 SMTP 服务器，形式为 IPv4 地址或名称。未设置时，使用 `/tool/e-mail` 中的值。</ArgTableRow>
</ArgTable>
