---
sidebar_key: "cli-reference/interface/wifi/channel"
sidebar_position: 5
title: "channel"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/channel
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/channel 
**类型：** Directory

信道配置文件：接口所使用的频段、信道宽度和频率。可通过在接口或配置文件中设置 `channel=` 来分配配置文件，也可内联设置其参数，如 `channel.<parameter>`。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该配置文件已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="frequency" typ="object" unset="1">在 AP 模式下，接口从中选择控制信道的频率（MHz）。在 station 模式下，接口用于扫描 AP 的频率。接受一个或多个以逗号分隔的值或范围，格式为 `start-end:step`，例如 `2412`、`2412,2432,2472` 或 `5180-5240:20,5500-5580:20`。未设置时，接口使用射频支持且监管域允许的所有频率。</ArgTableRow>
<ArgTableRow arg="secondary-frequency" typ="multi { array-id, secondary-frequency: alt { secondary-frequency-disable: enum (disabled)
, secondary-frequency-num: num
 }
 }" unset="1">对于 80+80 MHz 信道，指定辅助 80 MHz 段允许的中心频率。对于 320 MHz 信道，指定允许的 320 MHz 信道中心。未设置时，不限制信道选择。使用 `width=20/40/80+80mhz frequency=5180` 时，AP 将信道 42 与任何其他受支持的 80 MHz 信道组合，添加 `secondary-frequency=5530` 后仅允许信道 42 和 106。使用 `width=20/40/80/160/320mhz frequency=6115` 时，AP 使用信道 31 或 63，添加 `secondary-frequency=6265` 后仅允许信道 63。默认：禁用。</ArgTableRow>
<ArgTableRow arg="band" typ="enum (60ghz-ad | 5ghz-a | 5ghz-n | 5ghz-ac | 5ghz-ax | 5ghz-be | 2ghz-g | 2ghz-n | 2ghz-ax | 2ghz-be | s1ghz-ah | 6ghz-ax | 6ghz-be)" unset="1">频段和无线标准，例如 `5ghz-ax` 表示 5 GHz 频段中的 802.11ax。射频限制可用的频段（请参阅 `/interface/wifi/radio` 中的 `bands`）。默认：射频支持的最新标准。</ArgTableRow>
<ArgTableRow arg="width" typ="enum (20mhz | 20/40mhz | 20/40mhz-Ce | 20/40mhz-eC | 20/40/80mhz | 20/40/80+80mhz | 20/40/80/160mhz | 20/40/80/160/320mhz | 1mhz | 1/2mhz | 1/2/4mhz | 1/2/4/8mhz | 1080mhz | 2160mhz)" unset="1">信道宽度。默认：射频支持的最大宽度。</ArgTableRow>
<ArgTableRow arg="skip-dfs-channels" typ="enum (disabled | all | 10min-cac)" unset="1">
是否避免使用需要信道可用性检查（CAC，使用前监听雷达）的信道。
- `disabled`（默认）- 任何受支持的信道，无论是否需要 CAC。
- `all` - 避免所有需要 CAC 的信道。
- `10min-cac` - 避免需要 10 分钟 CAC 的信道。
</ArgTableRow>
<ArgTableRow arg="deprioritize-unii-3-4" typ="bool" unset="1">控制频率为 5720 MHz 或 5825-5885 MHz 的信道在自动信道选择中是否获得较低优先级。部分客户端不支持这些信道。默认：在 ETSI 法规域中为 yes，其他地区为 no。</ArgTableRow>
<ArgTableRow arg="reselect-interval" typ="super { reselect-interval-min: time [1 .. 60*60*24*300]
, [reselect-interval-max] ..time [1 .. 60*60*24*300]
 }" unset="1">接口通过后台扫描重新检查信道可用性并移动到最合适信道的间隔时间，依据网络数量、信道使用情况以及与相邻信道网络的重叠情况。使用范围可使每次运行在该范围内随机时间开始，从而避免所有 AP 同时重新扫描并选择同一信道：`01:00..01:30` 表示每 1 小时加上最多 30 分钟的随机时间重新扫描一次。适用于 `frequency` 列表或所有受支持的频率。默认：disabled。</ArgTableRow>
<ArgTableRow arg="reselect-time" typ="super { reselect-time-min: date
, [reselect-time-max] ..date
 }" unset="1">接口通过后台扫描重新检查信道可用性并移动到最合适信道的时间。使用范围时，每天按系统时钟在该范围内随机选择一个时间：`01:00..01:30` 表示每晚在 01:00 至 01:30 之间重新扫描一次。适用于 `frequency` 列表或所有受支持的频率。默认：disabled。</ArgTableRow>
<ArgTableRow arg="preamble-puncturing" typ="alt { preamble-puncturing: enum (yes | no) { yes:-1, no:0 }
 }" unset="1">AP 是否仅在检测到雷达的 80 或 160 MHz 信道中停用 20 MHz 部分（打孔），而不是放弃整个信道（仅限 802.11be）。在 80 MHz 信道上，AP 对一个 20 MHz 子信道打孔；在 160 MHz 信道上，AP 对一个 20 MHz 子信道或一个 40 MHz 块打孔。`/interface/wifi/monitor` 用 `o` 标记被打孔的子信道。默认：否。</ArgTableRow>
<ArgTableRow arg="afc" typ="bool" unset="1"></ArgTableRow>
</ArgTable>
