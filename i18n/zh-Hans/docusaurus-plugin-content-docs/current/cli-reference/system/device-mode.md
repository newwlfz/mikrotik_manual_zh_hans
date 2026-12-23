---
sidebar_key: "cli-reference/system/device-mode"
title: "device-mode"
source: https://manual.mikrotik.com/docs/cli-reference/system/device-mode
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/device-mode 
**类型：** Settings Directory

当前 Device-mode 设置。模式和各项功能的开关在启动时生效，只能通过 [`update`](/docs/cli-reference/system/device-mode/update) 更改，且需要物理确认。详情请参阅 [Device mode](/docs/cli-reference/system/device-mode) 指南。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mode" typ="enum">
当前设备模式。
- `advanced` - 适用于 CCR 和 1100 系列设备；此前称为 `enterprise`。
- `basic` - 适用于大多数其他设备。
- `home` - 适用于家用路由器。
- `rose` - 适用于 RDS 及类似大量使用磁盘的设备。
</ArgTableRow>
<ArgTableRow arg="allowed-versions" typ="string">以逗号分隔的被视为安全的 RouterOS 版本列表，用于阻止降级到存在漏洞的版本（例如 `7.13+,6.49.8+`）。升级到附带较新列表的版本时会更新该列表；降级则不会。启用 `install-any-version` 时忽略。</ArgTableRow>
<ArgTableRow arg="flagged" typ="bool">设备是否处于 flagged 状态：启动配置分析发现了未经授权访问的迹象，并禁用了可疑配置。使用 `update flagged=no` 进行审查并清除。</ArgTableRow>
<ArgTableRow arg="flagging-enabled" typ="bool">启动时是否运行针对未经授权访问迹象的配置分析。默认：是。</ArgTableRow>
<ArgTableRow arg="scheduler" typ="bool">是否允许 `/system/scheduler` 执行操作。</ArgTableRow>
<ArgTableRow arg="socks" typ="bool">是否允许 `/ip/socks` 中的 SOCKS 代理。</ArgTableRow>
<ArgTableRow arg="fetch" typ="bool">是否允许 `/tool/fetch`。</ArgTableRow>
<ArgTableRow arg="pptp" typ="bool">是否允许 `/interface/pptp-client` 和 `/interface/pptp-server`。</ArgTableRow>
<ArgTableRow arg="l2tp" typ="bool">是否允许 `/interface/l2tp-client` 和 `/interface/l2tp-server`。</ArgTableRow>
<ArgTableRow arg="bandwidth-test" typ="bool">是否允许 `/tool/bandwidth-test`、`/tool/bandwidth-server` 和 `/tool/speed-test`。</ArgTableRow>
<ArgTableRow arg="traffic-gen" typ="bool">是否允许 `/tool/traffic-generator`、`/tool/flood-ping` 和 `/tool/ping-speed`。</ArgTableRow>
<ArgTableRow arg="sniffer" typ="bool">是否允许 `/tool/sniffer`。</ArgTableRow>
<ArgTableRow arg="ipsec" typ="bool">是否允许使用 `/ip/ipsec`。</ArgTableRow>
<ArgTableRow arg="romon" typ="bool">是否允许使用 `/tool/romon`。</ArgTableRow>
<ArgTableRow arg="proxy" typ="bool">是否允许 `/ip/proxy` 中的 Web Proxy。</ArgTableRow>
<ArgTableRow arg="hotspot" typ="bool">是否允许使用 `/ip/hotspot`。</ArgTableRow>
<ArgTableRow arg="smb" typ="bool">是否允许 `/ip/smb`。</ArgTableRow>
<ArgTableRow arg="email" typ="bool">是否允许 `/tool/e-mail`。</ArgTableRow>
<ArgTableRow arg="zerotier" typ="bool">是否允许 `/zerotier`。</ArgTableRow>
<ArgTableRow arg="container" typ="bool">是否允许使用 Container 功能（`/container`）。</ArgTableRow>
<ArgTableRow arg="install-any-version" typ="bool">是否允许安装不在 `allowed-versions` 列表中的 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="partitions" typ="bool">是否允许更改分区数量（`/partitions`）。</ArgTableRow>
<ArgTableRow arg="routerboard" typ="bool">是否允许更改 `/system/routerboard/settings` 选项（自动升级除外）以及在双启动设备上进行 SwOS/RouterOS 切换。</ArgTableRow>
<ArgTableRow arg="attempt-count" typ="num">自上次重置以来 device-mode 更新失败的尝试次数；取消待处理更新的请求不计入。达到三次后，`update` 会被拒绝，并开启一个持续时间为上次 `activation-timeout` 所设值的重置窗口；在该窗口内按下按钮或断电重启会重置计数器。已确认的更新也会重置计数器。默认值：0。</ArgTableRow>
</ArgTable>
