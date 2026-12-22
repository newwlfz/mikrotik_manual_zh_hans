---
sidebar_key: "cli-reference/ip/kid-control"
title: "kid-control"
source: https://manual.mikrotik.com/docs/cli-reference/ip/kid-control
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/kid-control 
**类型：** 目录

Kid Control 的 Profiles：每天允许的时间以及孩子设备的速率限制。参见 [Kid Control](./kid-control.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该配置文件已禁用，不会限制其设备。</ArgTableRow>
<ArgTableRow arg="P" typ="paused">该配置文件已暂停：其设备已被阻止。</ArgTableRow>
<ArgTableRow arg="B" typ="blocked">该配置文件中的设备现已被阻止。</ArgTableRow>
<ArgTableRow arg="L" typ="rate-limited">该配置文件中的设备现已被限速。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">配置文件的名称，通常为子项的名称。</ArgTableRow>
<ArgTableRow arg="sun" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">星期日允许访问互联网的时段，例如 `8h-20h`。空值（`""`）表示当天不允许访问。默认值：6h-21h。</ArgTableRow>
<ArgTableRow arg="mon" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">星期一允许访问互联网的时段，例如 `8h-20h`。空值（`""`）表示当天不允许访问。默认值：7h-21h。</ArgTableRow>
<ArgTableRow arg="tue" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">星期二允许访问互联网的时段，例如 `8h-20h`。空值（`""`）表示当天不允许访问。默认值：7h-21h。</ArgTableRow>
<ArgTableRow arg="wed" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">周三允许互联网访问的时间段，例如 `8h-20h`。空值（`""`）表示当天不允许访问。默认值：7h-21h。</ArgTableRow>
<ArgTableRow arg="thu" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">周四允许互联网访问的时间段，例如 `8h-20h`。空值（`""`）表示当天不允许访问。默认值：7h-21h。</ArgTableRow>
<ArgTableRow arg="fri" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">周五允许互联网访问的时间段，例如 `8h-20h`。空值（`""`）表示当天不允许访问。默认值：7h-22h。</ArgTableRow>
<ArgTableRow arg="sat" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">周六允许互联网访问的时间段，例如 `8h-20h`。空值（`""`）表示当天不允许访问。默认值：6h-22h。</ArgTableRow>
<ArgTableRow arg="rate-limit" typ="string">该配置文件下每个设备在允许时间内的速率限制，例如 `3M`，或分别指定上下行时使用 `2M/1M`。路由器通过动态简单队列应用该限制。默认：空（无限制）。</ArgTableRow>
<ArgTableRow arg="tur-sun" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">星期日一天中不应用 `rate-limit` 的时间段（不限速时间）。该时间段本身不授予访问权限：在允许时间之外，设备仍保持封锁状态。默认：空。</ArgTableRow>
<ArgTableRow arg="tur-mon" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">星期一一天中不应用 `rate-limit` 的时间段（不限速时间）。该时间段本身不授予访问权限：在允许时间之外，设备仍保持封锁状态。默认：空。</ArgTableRow>
<ArgTableRow arg="tur-tue" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">星期二一天中不应用 `rate-limit` 的时间段（不限速时间）。该时间段本身不授予访问权限：在允许时间之外，设备仍保持封锁状态。默认：空。</ArgTableRow>
<ArgTableRow arg="tur-wed" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">周三中 `rate-limit` 不适用的时间段（不限制速率的时段）。该设置本身不授予访问权限：在允许的时间段之外，设备仍保持封锁状态。默认值：空。</ArgTableRow>
<ArgTableRow arg="tur-thu" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">周四中 `rate-limit` 不适用的时间段（不限制速率的时段）。该设置本身不授予访问权限：在允许的时间段之外，设备仍保持封锁状态。默认值：空。</ArgTableRow>
<ArgTableRow arg="tur-fri" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">周五中 `rate-limit` 不适用的时间段（不限制速率的时段）。该设置本身不授予访问权限：在允许的时间段之外，设备仍保持封锁状态。默认值：空。</ArgTableRow>
<ArgTableRow arg="tur-sat" typ="multi { time: composite { start: time [0 .. 86400]
, end: time [0 .. 86400]
 }
 }">周六中 `rate-limit` 不适用的时间段（不限制速率的时段）。该设置本身不授予访问权限：在允许的时间段之外，设备仍保持封锁状态。默认值：空。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="pause-left" typ="time"></ArgTableRow>
<ArgTableRow arg="pause-till" typ="date"></ArgTableRow>
</ArgTable>
