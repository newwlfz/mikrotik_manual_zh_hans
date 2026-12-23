---
sidebar_key: "cli-reference/system/device-mode/update"
sidebar_position: 1
title: "update"
source: https://manual.mikrotik.com/docs/cli-reference/system/device-mode/update
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/device-mode/update 
**类型：** Command

启动 device-mode 配置更改。该更改会在按下按钮或重新上电后生效，并重启设备；如果在 `activation-timeout` 内未确认，则会被取消。普通重启也会取消该更改。不带参数运行 `update` 会取消待处理的更新；当已有更新待处理时，带参数运行 `update` 会取消该待处理更新，且自身不会应用。请参阅 [Device mode](/docs/system-information-and-utilities) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mode" typ="enum">
要应用的 Device-mode。指定 `mode` 会替换整个 device-mode 配置，但同一命令中给出的其他参数除外；省略的功能将采用新模式的默认值。
- `advanced` - 以前称为 `enterprise`。
- `basic` - 适用于大多数其他设备。
- `home` - 适用于家用路由器。
- `rose` - 适用于 RDS 及类似磁盘使用量较大的设备。
</ArgTableRow>
<ArgTableRow arg="flagged" typ="bool">检查配置是否存在未经授权的更改后，将其设置为 `no` 以清除标记状态。需要物理确认。</ArgTableRow>
<ArgTableRow arg="flagging-enabled" typ="bool">启用或禁用针对未经授权访问迹象的配置分析。默认：yes。</ArgTableRow>
<ArgTableRow arg="scheduler" typ="bool">允许或阻止 `/system/scheduler`。</ArgTableRow>
<ArgTableRow arg="socks" typ="bool">允许或阻止 `/ip/socks`。</ArgTableRow>
<ArgTableRow arg="fetch" typ="bool">允许或阻止 `/tool/fetch`。</ArgTableRow>
<ArgTableRow arg="pptp" typ="bool">允许或阻止 PPTP 客户端和服务器接口。</ArgTableRow>
<ArgTableRow arg="l2tp" typ="bool">允许或阻止 L2TP 客户端和服务器接口。</ArgTableRow>
<ArgTableRow arg="bandwidth-test" typ="bool">允许或阻止 `/tool/bandwidth-test`、`/tool/bandwidth-server` 和 `/tool/speed-test`。</ArgTableRow>
<ArgTableRow arg="traffic-gen" typ="bool">允许或阻止 `/tool/traffic-generator`、`/tool/flood-ping` 和 `/tool/ping-speed`。</ArgTableRow>
<ArgTableRow arg="sniffer" typ="bool">允许或阻止 `/tool/sniffer`。</ArgTableRow>
<ArgTableRow arg="ipsec" typ="bool">允许或阻止 `/ip/ipsec`。</ArgTableRow>
<ArgTableRow arg="romon" typ="bool">允许或阻止 `/tool/romon`。</ArgTableRow>
<ArgTableRow arg="proxy" typ="bool">允许或阻止 `/ip/proxy`。</ArgTableRow>
<ArgTableRow arg="hotspot" typ="bool">允许或阻止 `/ip/hotspot`。</ArgTableRow>
<ArgTableRow arg="smb" typ="bool">允许或阻止 `/ip/smb`。</ArgTableRow>
<ArgTableRow arg="email" typ="bool">允许或阻止 `/tool/e-mail`。</ArgTableRow>
<ArgTableRow arg="zerotier" typ="bool">允许或阻止 `/zerotier`。</ArgTableRow>
<ArgTableRow arg="container" typ="bool">允许或阻止 Container 功能。</ArgTableRow>
<ArgTableRow arg="install-any-version" typ="bool">允许或阻止降级到 allowed-versions 列表之外的 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="partitions" typ="bool">允许或阻止更改分区数量。</ArgTableRow>
<ArgTableRow arg="routerboard" typ="bool">允许或阻止 `/system/routerboard/settings`（自动升级除外）以及双启动设备上的 SwOS/RouterOS 切换。</ArgTableRow>
<ArgTableRow arg="activation-timeout" typ="time">等待物理确认（按下按钮或重新上电）的时长，超时后更新将被取消。同时设置更新在三次尝试失败后被拒绝时 `attempt-count` 的重置窗口长度。范围：00:00:10 至 1d00:00:00。默认：5m。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="update" typ="string">待处理更新的状态及其确认剩余时间；没有待处理更新时为空。</ArgTableRow>
</ArgTable>
