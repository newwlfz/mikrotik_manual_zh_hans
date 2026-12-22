---
sidebar_key: "cli-reference/system/clock"
title: "clock"
source: https://manual.mikrotik.com/docs/cli-reference/system/clock
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/clock
**类型：** 设置目录

系统时钟设置：本地日期和时间、时区选择和自动时区检测。有关时间源、夏令时配置和故障排除，请参阅 [时钟](./clock.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="time" typ="date">HH:MM:SS，其中 HH 为小时 00..23，MM 为分钟 00..59，SS 为秒 00..59。设置或显示路由器当前的本地时间。当在同一条命令中同时设置 `date` 和 `time` 时，时间按更改前生效的 GMT 偏移量解释。</ArgTableRow>
<ArgTableRow arg="date" typ="date">YYYY-MM-DD，其中 YYYY 为年，MM 为月份 01..12，DD 为日期 01..31。设置或显示路由器当前的本地日期。日期不能早于已安装 RouterOS 版本的构建日期，并且晚于 2038-01-19 03:14:07 UTC 的日期会被忽略而不报错。本地时间无法导出，也不会与其余配置一同存储。</ArgTableRow>
<ArgTableRow arg="time-zone-autodetect" typ="bool">如果启用，MikroTik 云服务会在启动时查找路由器公网 IP 地址所在位置的时区，并将其应用到 `time-zone-name`，包括夏令时。再次启用该设置时也会运行检测，检测到的时区随后会在几秒内替换手动设置的时区。检测开启期间手动设置的 `time-zone-name` 会保留到下一次检测。默认：yes。</ArgTableRow>
<ArgTableRow arg="time-zone-name" typ="enum">IANA 时区数据库中时区的名称，例如 `Europe/Riga`。区分大小写。会自动应用该时区的夏令时规则。特殊值 `manual` 会应用 [`/system/clock/manual`](./clock/manual.md) 中配置的 GMT 偏移量和夏令时时段。默认：manual。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="gmt-offset" typ="timezone">系统当前使用的 GMT 偏移值，已应用基础时区偏移和生效的夏令时偏移。`print` 将其显示为 `+03:00`；在脚本中，`get gmt-offset` 返回以秒为单位的偏移，例如 `10800`。</ArgTableRow>
<ArgTableRow arg="dst-active" typ="bool">当前时区的夏令时期间生效时，该值为 `yes`。</ArgTableRow>
</ArgTable>
