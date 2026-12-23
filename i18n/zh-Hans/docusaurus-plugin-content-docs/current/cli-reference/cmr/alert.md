---
sidebar_key: "cli-reference/cmr/alert"
title: "alert"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/alert
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## cmr/alert 
**软件包：** cmr
**类型：** Directory

告警规则定义条件，并在 CMR 控制器上执行其操作。设备规则通过 `labels` 选择设备。状态告警在配置的所有状态条件均匹配期间保持活动，并在变为活动状态时执行一次操作。只有在条件停止匹配、随后再次匹配之后，才会再次触发。事件告警对每次匹配的发生执行操作，从不会保持活动状态，也不会计入活动告警计数器。一条规则可包含多个状态条件，但最多只能包含一个事件条件。大多数告警按设备生效；`upgrade-job-done` 是针对整个升级作业的系统事件。有关条件、操作和告警范围，请参阅 [CMR - 告警规则](/docs/management-tools#alert-rules)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">告警规则已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" unset="1">警报规则的名称。</ArgTableRow>
<ArgTableRow arg="labels" typ="object" unset="1">
按标签选择该告警规则适用的设备。支持使用 + 和 - 符号分别作为 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。
未设置 `labels` 时，该规则适用于所有已连接的设备（`labels=all`）。
</ArgTableRow>
<ArgTableRow arg="connected" typ="bool" unset="1">
指定与设备已连接（`yes`）或已断开（`no`）相匹配的状态条件。
默认：no。
</ArgTableRow>
<ArgTableRow arg="cpu-above" typ="num" unset="1">
当 CPU 负载高于给定的百分比值（0..100）时发出告警；即使负载值等于该阈值，也会触发规则。
默认：未设置。
</ArgTableRow>
<ArgTableRow arg="cpu-below" typ="num" unset="1">
CPU 负载低于指定百分比值（0..100）时发出告警；仅当数值严格低于阈值时才会触发。
默认值：未设置。
</ArgTableRow>
<ArgTableRow arg="hdd-above" typ="num" unset="1">
当磁盘（HDD）负载高于给定百分比值（0..100）时发出告警；等于该阈值时同样会触发规则。
默认：未设置。
</ArgTableRow>
<ArgTableRow arg="hdd-below" typ="num" unset="1">
当磁盘（HDD）负载低于指定百分比值（0..100）时发出告警；仅当数值严格低于阈值时触发。
默认：未设置。
</ArgTableRow>
<ArgTableRow arg="mem-above" typ="num" unset="1">
当 RAM 负载高于指定的百分比值（0..100）时触发告警；负载等于阈值时同样会触发规则。
默认：未设置。
</ArgTableRow>
<ArgTableRow arg="mem-below" typ="num" unset="1">
当 RAM 负载低于给定百分比值（0..100）时触发告警；仅当数值严格低于阈值时才会触发。
默认：未设置。
</ArgTableRow>
<ArgTableRow arg="health-above" typ="num" unset="1">
当 `health-value` 指定的健康传感器数值高于给定值时发出警报；数值等于阈值时也会触发该规则。不报告该传感器的设备将被忽略。
默认：未设置。
</ArgTableRow>
<ArgTableRow arg="health-below" typ="num" unset="1">
当 `health-value` 指定的健康传感器低于给定值时发出告警；仅当数值严格低于阈值时才会触发。未报告该传感器的设备会被忽略。
默认值：未设置。
</ArgTableRow>
<ArgTableRow arg="health-value" typ="string" unset="1">要比较的健康传感器名称，需与 `/system/health/print` 中的名称一致，例如 `cpu-temperature`。在动作文本中使用 `[cpu-temperature]` 形式的占位符。</ArgTableRow>
<ArgTableRow arg="interface-change" typ="alt { change: enum (any)
, change: ubit (running, not-running, added, removed)
 }" unset="1">
接口状态变化时告警：
- `any`（默认）- 任意状态变化。
- `running` - 接口链路连通。
- `not-running` - 接口链路断开。
- `added` - 首次检测到接口。
- `removed` - 不再检测到接口。
`running` 和 `not-running` 遵循接口的链路状态，而非其管理状态：启用或禁用未连接的接口不会触发，而实际链路丢失或恢复会触发。
</ArgTableRow>
<ArgTableRow arg="interface-type" typ="alt { type: enum (any)
, type: ubit (ethernet, wifi, bridge)
 }" unset="1">
将 `interface-change` 警报限制为单一接口类型：
- `any`（默认）：任意类型的接口。
- `ethernet`：以太网端口。
- `wifi`：无线接口。
- `bridge`：网桥接口。
</ArgTableRow>

<ArgTableRow arg="upgrade-available" typ="bool" unset="1">
设备有可用的较新 RouterOS 版本时发出警报。
默认：否。
</ArgTableRow>
<ArgTableRow arg="disconnected-more-than" typ="time" unset="1">
当设备断开连接的时间超过指定时长时发出告警。
默认：未设置。
</ArgTableRow>
<ArgTableRow arg="upgrade-job-done" typ="alt { cond: enum (yes)
, cond: ubit (success, fail)
 }" unset="1">
当升级任务完成时发出警报；该规则针对整个任务只触发一次，即当任务中最后一台设备完成时：
- `yes`（默认）- 任何结果。
- `success` - 任务成功完成。
- `fail` - 任务失败。
未安装升级即结束的任务会被视为失败的任务，因此 `yes` 和 `fail` 两种变体都会触发。
</ArgTableRow>
<ArgTableRow arg="upgrade-done" typ="alt { cond: enum (yes)
, cond: ubit (success, fail)
 }" unset="1">
当设备升级完成时触发告警；每台完成升级的设备都会触发一次该规则：
- `yes`（默认）- 任意结果。
- `success` - 升级成功完成。
- `fail` - 升级失败。
当设备没有可用的新版本时，其升级仍会以失败状态结束（`[upgrade-error]` 为 `no upgrade available`），因此 `yes` 和 `fail` 两种取值都会触发。
</ArgTableRow>
<ArgTableRow arg="unpaired-device-connected" typ="bool" unset="1">
当未与控制器配对的设备连接时发出告警。
默认：否。
</ArgTableRow>
<ArgTableRow arg="rebooted" typ="bool" unset="1">
设备重新启动时触发的事件条件，包括作为升级一部分的重启，以及由 `/cmr/device/reboot` 发起的重启。
默认：否。
</ArgTableRow>
<ArgTableRow arg="log-topics" typ="multi { array-id, array-id, topic: super { !
, topic: enum
 }
 }" unset="1">要跟踪的日志主题；在主题前加 `!` 可将其排除。与 `log-regex` 一起定义日志消息事件条件。CMR 会自动指示设备转发匹配的日志消息。</ArgTableRow>
<ArgTableRow arg="log-regex" typ="string" unset="1">将日志消息与指定的正则表达式进行匹配。每条同时匹配已配置的主题和正则表达式的消息都会触发动作，但不会创建持续的活动告警。</ArgTableRow>
<ArgTableRow arg="action.log" typ="string" unset="1">当警报触发时，向日志写入一条消息。消息可以包含 `[device]` 或 `[cpu-usage]` 等占位符，这些占位符会被替换为触发警报的设备的值；不适用的占位符会显示为 `unknown`。</ArgTableRow>
<ArgTableRow arg="action.log-topics" typ="multi { array-id, topic: enum
 }" unset="1">
将消息写入的日志主题。
默认值：`cmr,info`；对于日志行条件，为 `cmr,warning`。
</ArgTableRow>
<ArgTableRow arg="action.log-prefix" typ="string" unset="1">日志消息的前缀。设置后，前缀会直接添加到消息前面，不加分隔符；未设置时，消息按原样写入。</ArgTableRow>
<ArgTableRow arg="action.script" typ="enum" unset="1">在警报触发时运行指定的系统脚本。脚本必须允许自身以缩减后的权限运行；否则该操作会失败并显示 `executing script ... from cmr failed ... (not enough permissions)`。将脚本的 `dont-require-permissions` 设置为 yes。</ArgTableRow>
<ArgTableRow arg="action.script-vars" typ="multi { array-id, script-var: string
 }" unset="1">为 `action.script` 提供的变量名列表：每个变量都会填入触发该动作的设备的对应值。例如，`device`、`identity`、`address`、`board`、`version` 在脚本中分别成为 `$device`、`$identity` 等。带连字符的名称（例如 `cpu-usage`）无法作为普通脚本变量读取。</ArgTableRow>
<ArgTableRow arg="action.http-url" typ="string" unset="1">当警报触发时调用的 HTTP webhook URL。如果调用失败，警报会向 `cmr` 主题写入 `alert "<name>" HTTP action failed: <reason>`，严重级别为 `warning`，并在 `action-failures` 中计入这次失败；其他操作仍会继续执行。</ArgTableRow>
<ArgTableRow arg="action.http-method" typ="enum (get | post | put | delete | head | patch)" unset="1">
Webhook 使用的 HTTP 方法：
- `get`
- `post`
- `put`
- `delete`
- `head`
- `patch`
</ArgTableRow>

<ArgTableRow arg="action.http-body" typ="string" unset="1">发送到 webhook 的 HTTP 请求正文。支持与日志消息相同的占位符，按设备进行替换（例如 `[device]` 和 `[version]`）。不会自动添加 `Content-Type` 标头；如果接收方需要，请使用 `action.http-headers` 添加，例如 JSON 正文需使用 `Content-Type: application/json`。</ArgTableRow>
<ArgTableRow arg="action.http-headers" typ="multi { header: string
 }" unset="1">随 webhook 发送的额外 HTTP 标头，每项格式为 `Header: value`。该请求还会携带控制器的 `RouterOS <version>` user-agent。</ArgTableRow>
<ArgTableRow arg="reset-on-disconnect" typ="enum (yes | no) { yes:0, no:-1 }" unset="1">当设备断开连接时清除（重置）状态告警，使重新连接的设备在仍匹配时再次触发规则：`yes` 或 `no`。默认值：`no`（断开连接期间保留状态）。事件告警没有可重置的持久状态。</ArgTableRow>
<ArgTableRow arg="severity" typ="enum (critical | high | medium | low)" unset="1">
警报严重程度：
- `critical`
- `high`
- `medium`（默认）
- `low`
</ArgTableRow>

<ArgTableRow arg="category" typ="multi { array-id, category: enum
 }" unset="1">分配给告警的类别。类别是分组标签：服务器根据规则的条件分配一个类别（例如 `performance`、`availability`、`version`、`network` 或 `logging`），可将其改为任意值。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="devices" typ="num">告警规则匹配的设备数量（即由 `labels` 选中的设备）。当规则覆盖所有设备时，该计数包含控制器本身。</ArgTableRow>
<ArgTableRow arg="devices-on" typ="num">处于活动状态的告警设备数量。事件发生不会计入此数量。</ArgTableRow>
<ArgTableRow arg="fired" typ="num">该告警已触发的总次数。</ArgTableRow>
<ArgTableRow arg="action-failures" typ="num">告警操作失败的次数，例如无法访问的 webhook。</ArgTableRow>
</ArgTable>
