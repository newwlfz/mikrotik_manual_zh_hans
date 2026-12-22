---
sidebar_key: "cli-reference/ip/dhcp-server/alert"
title: "alert"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/alert
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/dhcp-server/alert 
**类型：** 目录

检测接口上的未知（rogue）DHCP 服务器。该告警功能约每分钟发送一次自身的 DHCPDISCOVER，并将所见每条 DHCP 回复的源地址与 `valid-server` 进行核对。未知服务器将以 `dhcp,critical` 主题记录日志，列入 `unknown-server`，并触发 `on-alert`。由于该告警功能自身会发送 DHCP 请求，请勿在路由器运行 DHCP Client 的接口上使用该功能。详情请参阅 [DHCP Server](/docs/cli-reference/ip/dhcp-server/docs/network-management/dhcp/server)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">警报已禁用。新建的警报默认处于禁用状态。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">警报配置无效。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">用于监视 DHCP 服务器的接口。</ArgTableRow>
<ArgTableRow arg="valid-server" typ="multi { mac-address: macAddr
 }">该接口上允许的 DHCP 服务器的 MAC 地址。来自其他服务器的响应会触发警报。</ArgTableRow>
<ArgTableRow arg="on-alert" typ="alt { script: string
 }">检测到未知 DHCP 服务器时运行的脚本。</ArgTableRow>
<ArgTableRow arg="alert-timeout" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }">检测到的服务器在该时间后被遗忘。如果此后该服务器仍然存在，则会触发新的告警。使用 `none` 时，检测到的服务器永远不会被遗忘。默认：1h。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="unknown-server" typ="multi { mac-address: macAddr
 }">已检测到的未知 DHCP 服务器的 MAC 地址。</ArgTableRow>
</ArgTable>
