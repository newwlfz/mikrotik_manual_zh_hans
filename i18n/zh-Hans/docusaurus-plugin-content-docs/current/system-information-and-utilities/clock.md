---
sidebar_key: "system-information-and-utilities/clock"
sidebar_position: 1
title: "时钟"
description: "RouterOS 系统时钟：时间源（NTP 客户端、MikroTik 云服务、GPS）、时区选择与自动检测、手动 GMT 偏移和夏令时规则，以及启动时的时钟行为。"
tags:
  - 'time-zone'
  - 'clock'
  - 'ntp'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/clock
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "时钟"
---

RouterOS 系统时钟为日志条目、[scheduler](/docs/system-information-and-utilities/scheduler)、文件创建时间、证书有效性检查以及其他依赖时间的功能提供本地日期和时间。RouterOS 以 UTC 保存时间，并在显示时间时应用已配置的 GMT 偏移量，其中包括夏令时（DST）。

可访问互联网的路由器无需配置：系统会自动检测时区，MikroTik 云服务会在路由器启动时设置时钟。如需准确计时，请启用 [NTP 客户端](/docs/system-information-and-utilities/ntp)。

:::note
路由器的内部 CPU 时钟并非精确计时操作的可靠时间源，因为其频率会随电源管理、温度条件和硬件差异而变化，即使是相同型号之间也会如此。这种变化不会影响路由器转发流量或运行服务。如需准确计时，请使用基于网络的时间同步，例如 [NTP](/docs/system-information-and-utilities/ntp)。
:::

## 检查与故障排除 {#check-and-troubleshoot}

当前时钟状态：

```ros
[admin@MikroTik] > /system/clock/print
                  time: 09:43:19
                  date: 2026-09-29
  time-zone-autodetect: yes
        time-zone-name: Europe/Riga
            gmt-offset: +03:00
            dst-active: yes
```

`gmt-offset` 是当前使用的偏移量，已包含夏令时。`dst-active` 显示时区的夏令时段是否生效。

时钟错误的常见原因：

- 日期为 **1970-01-02**（若处于 GMT 以西的时区则为 1970-01-01）：路由器启动时没有已保存的时间，且没有时间源设置过时钟。启用 NTP 客户端并检查其能否连接到服务器，检查路由器能否访问 MikroTik 云端（在 [`/ip/cloud`](/docs/network-management/cloud) 中设置 `update-time=yes`；NTP 客户端启用时，云端不会设置时钟），或手动设置时间。
- 时间正确但时区错误：自动检测使用了路由器公网 IP 地址的位置，而互联网服务提供商有时会将其注册在其他地区。请改为手动设置时区，并关闭检测。
- 重启后时间相差一小时：在 `time-zone-autodetect` 开启时手动设置的 `time-zone-name`，会在启动后不久被检测到的时区替换。自行设置时区时请关闭检测，如[设置时区](/docs/system-information-and-utilities/clock#set-the-time-zone)中所述。
- 设置日期后时间相差一小时：在跨越夏令时变更时，用一条命令同时设置 `date` 和 `time` 会使用旧的偏移量。请单独再次设置时间，例如 `/system/clock/set time=10:00:00`。
- 手动设置的时区在次年停止切换到夏令时：手动设置的 DST 时段不会重复生效。请更新 `dst-start` 和 `dst-end`，或使用命名的时区。

## 设置时间 {#set-the-time}

路由器可从多种来源获取时间：

- [NTP 客户端](/docs/system-information-and-utilities/ntp)，可精确同步时钟并保持其准确。时钟精度很重要时使用。
- [MikroTik 云服务](/docs/network-management/cloud)，当 NTP 客户端已禁用且 `/ip/cloud` 中已启用 `update-time` 时，在启动时设置一次时钟。云服务时间仅为近似值。
- [GPS](/docs/mobile-networking/gps)，在配备 GPS 硬件的设备上，当 `/system/gps` 中已启用 `set-system-time` 时使用。
- 手动设置：

```ros
/system/clock/set date=2026-10-01
/system/clock/set time=10:00:00
```

先设置日期，再用单独的命令设置时间。如果在一个命令中同时设置 `date` 和 `time`，时间会按更改前生效的 GMT 偏移量来解释，因此在跨越夏令时变更时，时钟最终会偏移 DST 差值。

本地时间不属于导出的配置：`/export` 只包含时区设置，从不包含当前日期和时间。

## 设置时区 {#set-the-time-zone}

在可能的情况下，请选择具名时区：

```ros
/system/clock/set time-zone-autodetect=no time-zone-name=Europe/Riga
```

在 WinBox 中，打开 **System > Clock**，然后使用 **Time** 选项卡：

1. 清除 **Time Zone Autodetect**，然后选择 **Time Zone Name**，例如 `Europe/Riga`。选择 **OK** 保存所选内容。如果希望由云服务选择时区，请保留自动检测选项。
2. 查看只读的 **GMT Offset** 和 **DST Active** 字段，了解当前生效的偏移量和夏令时状态。

![WinBox Clock Time tab with Time Zone Autodetect cleared, Time Zone Name Europe/Riga and the GMT Offset](/img/7224e476dc174a46.webp)

**Time** 和 **Date** 字段用于手动修改时钟；持续同步请使用 NTP 客户端。

RouterOS 包含 IANA 时区数据库中的大多数时区，名称与之相同。名称区分大小写，例如 `Europe/Riga`：在终端中于 `time-zone-name=` 之后按 <kbd>Tab</kbd> 即可列出。名称拼写错误时会报错 `input does not match any value of time-zone-name`。该时区的夏令时规则会自动应用；没有夏令时的时区（例如 `Asia/Dubai`）全年保持同一偏移量。由于路由器上的本地时间用于生成时间戳和依赖时间的配置，而非历史日期计算，因此过去年份的时区信息有限：仅包含 2005 年及以后的数据。

### 自动检测时区 {#automatic-time-zone-detection}

`time-zone-autodetect` 默认启用。启动时，MikroTik 云服务会根据路由器公网 IP 地址所在的位置查询时区并应用该时区，包括夏令时。再次启用该设置时也会运行检测：检测到的时区会在几秒内替换手动设置的时区。在检测开启期间设置的 `time-zone-name` 只保留到下一次检测，下一次检测会在下次启动后不久运行。

如果检测到的时区不正确，请按照[设置时区](/docs/system-information-and-utilities/clock#set-the-time-zone)中的示例，在设置时区时禁用检测。

## 手动设置时区和夏令时 {#set-a-manual-time-zone-and-daylight-saving}

如果没有匹配的命名时区，或者需要自定义 GMT 偏移，请将 `time-zone-name` 设为 `manual` 并配置 [`/system/clock/manual`](/docs/cli-reference/system/clock/manual) 子菜单。这些设置仅在 `time-zone-name` 为 `manual` 时生效，并且只能配置一个夏令时段。

设置 GMT+02:00 的偏移量，并启用一小时夏令时，时间为 3 月底至 10 月底：

```ros
/system/clock/set time-zone-autodetect=no time-zone-name=manual
/system/clock/manual/set time-zone=+02:00 dst-delta=+01:00 \
    dst-start="2026-03-29 03:00:00" dst-end="2026-10-25 04:00:00"
```

```ros
[admin@MikroTik] > /system/clock/manual/print
  time-zone: +02:00
  dst-delta: +01:00
  dst-start: 2026-03-29 03:00:00
    dst-end: 2026-10-25 04:00:00
```

手动设置的工作方式：

- 夏令时未生效时，GMT 偏移为 `time-zone`。夏令时生效时，GMT 偏移为 `time-zone` + `dst-delta`。对于冬令时即为夏令时期间的时区，`dst-delta` 可以为负值。
- 夏令时从 `dst-start` 生效到 `dst-end`，严格按照配置执行。该时段是单个日期范围，不会在后续年份重复：每年更新 `dst-start` 和 `dst-end`，或使用命名时区，使规则保持最新。
- 为 `dst-start` 和 `dst-end` 同时指定日期和时间。省略的部分会被重置：日期重置为 1970-01-01，时间重置为 00:00:00。例如，`dst-start=05:00:00` 会得到 `1970-01-01 05:00:00`。
- 如果 `dst-start` 晚于 `dst-end`，夏令时永远不会生效。对于夏季跨越年末的南半球，请将 `dst-start` 设置在较早年份，将 `dst-end` 设置在较晚年份，例如从 `2026-10-04 02:00:00` 到 `2027-04-04 03:00:00`。

## 技术细节 {#technical-details}

### 启动时的时钟 {#clock-at-startup}

RouterOS 在时间发生变更时、正常重启时以及每天一次保存当前时间，并在启动时恢复。因此，重启后即使没有网络时间源，时钟也会从已保存的时间开始，而时间源在响应后会对其进行校正。当路由器没有已保存的时间时（例如全新安装），日期从 1970-01-02 00:00:00 UTC 开始，并按所配置时区的 gmt-offset 显示。

### 时钟限制 {#clock-limits}

日期不能设置为早于所安装 RouterOS 版本的构建日期：路由器会返回 `cannot set time before package build time`。时钟可接受的最晚日期为 2038-01-19 03:14:07 UTC；更晚的日期会被忽略且不报错，时钟保持原有时间。

### 时区检测 {#time-zone-detection}

检测使用与其它 [MikroTik 云服务](/docs/network-management/cloud/communication-mikrotik-cloud-servers) 相同的到 `cloud2.mikrotik.com` 的连接。检测到的时区存储在配置中，并在 `/system/clock/export` 中显示为 `time-zone-name`。在首次成功检测之前，`time-zone-name` 为 `manual`，GMT 偏移为 +00:00。

所有属性的说明，请参阅 CLI 参考中的 [`/system/clock`](/docs/system-information-and-utilities/clock) 和 [`/system/clock/manual`](/docs/cli-reference/system/clock/manual)。
