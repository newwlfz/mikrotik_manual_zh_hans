---
title: "clock"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/clock
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/clock
**类型：** 设置目录

系统时钟设置：本地日期和时间、时区选择和自动时区检测。有关时间源、夏令时配置和故障排除，请参阅 [时钟](../../system-information-and-utilities/clock.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="time" typ="date">HH:MM:SS，其中 HH 为小时 00..23，MM 为分钟 00..59，SS 为秒 00..59。设置或显示路由器当前的本地时间。当在同一条命令中设置 `date` 和 `time` 时，时间按更改前生效的 GMT 偏移量解释。</ArgTableRow>
<ArgTableRow arg="date" typ="date">YYYY-MM-DD，其中 YYYY 为年，MM 为月 01..12，DD 为日 01..31。设置或显示路由器当前的本地日期。日期不能设置为早于所安装 RouterOS 版本的构建日期，晚于 2038-01-19 03:14:07 UTC 的日期会被忽略且不报错。本地时间无法导出，也不会与其余配置一同存储。</ArgTableRow>
<ArgTableRow arg="time-zone-autodetect" typ="bool">如果启用，MikroTik 云服务会在启动时根据路由器公网 IP 地址所在位置查找时区，并将其应用于 `time-zone-name`，包括夏令时。再次启用该设置时也会运行检测，随后检测到的时区会在数秒内替换手动设置的时区。在检测开启期间手动设置的 `time-zone-name` 会保留到下一次检测。默认值：yes。</ArgTableRow>
<ArgTableRow arg="time-zone-name" typ="enum">IANA 时区数据库中的时区名称，例如 `Europe/Riga`。区分大小写。该时区的夏令时规则会自动应用。特殊值 `manual` 会应用在 [`/system/clock/manual`](./clock/manual.md) 中配置的 GMT 偏移量和夏令时时间段。默认值：manual。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="gmt-offset" typ="timezone">系统使用的 GMT 偏移当前值，已应用基础时区偏移和生效的夏令时偏移。`print` 将其显示为 `+03:00`；在脚本中，`get gmt-offset` 返回以秒为单位的偏移，例如 `10800`。</ArgTableRow>
<ArgTableRow arg="dst-active" typ="bool">当前时区的夏令时期间生效时为 `yes`。</ArgTableRow>
</ArgTable>
