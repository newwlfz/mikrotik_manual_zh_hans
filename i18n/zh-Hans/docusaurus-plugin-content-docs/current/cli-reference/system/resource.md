---
sidebar_key: "cli-reference/system/resource"
title: "resource"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:51:58.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/resource
**类型：** 设置目录
路由器的整体资源使用情况与身份信息：运行时间、内存、磁盘、版本、板卡。请参阅 [Resource](/docs/cli-reference/system/resource) 指南。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="uptime" typ="time">Time interval passed since boot-up</ArgTableRow>
<ArgTableRow arg="version" typ="string">Installed RouterOS version number</ArgTableRow>
<ArgTableRow arg="build-time" typ="string">Installed RouterOS version build-time</ArgTableRow>
<ArgTableRow arg="minimum-version" typ="string">Minimum RouterOS version the board allows downgrading to (was factory-software)</ArgTableRow>
<ArgTableRow arg="free-memory" typ="num">The unused amount of RAM</ArgTableRow>
<ArgTableRow arg="total-memory" typ="num">Amount of installed RAM</ArgTableRow>
<ArgTableRow arg="cpu" typ="string">CPU model that is on the board</ArgTableRow>
<ArgTableRow arg="cpu-count" typ="num">Number of CPUs present on the system; each core is a separate CPU, Intel HT also counts as one CPU</ArgTableRow>
<ArgTableRow arg="cpu-frequency" typ="num">Current CPU frequency</ArgTableRow>
<ArgTableRow arg="cpu-load" typ="num">Percentage of used CPU resources, combined for all CPUs; per-core values are in [`/system/resource/cpu`](/docs/cli-reference/system/resource/cpu)</ArgTableRow>
<ArgTableRow arg="free-hdd-space" typ="num">Free space on the hard drive or NAND</ArgTableRow>
<ArgTableRow arg="total-hdd-space" typ="num">Size of the hard drive or NAND</ArgTableRow>
<ArgTableRow arg="write-sect-since-reboot" typ="num">The number of sector writes to the drive/NAND since the router was last rebooted</ArgTableRow>
<ArgTableRow arg="write-sect-total" typ="num">The number of sector writes in total</ArgTableRow>
<ArgTableRow arg="bad-blocks" typ="num">Percentage of bad blocks on the NAND</ArgTableRow>
<ArgTableRow arg="architecture-name" typ="string">CPU architecture of this build (arm, arm64, x86, x86_64, tile ...)</ArgTableRow>
<ArgTableRow arg="board-name" typ="string">RouterBOARD model name</ArgTableRow>
<ArgTableRow arg="platform" typ="string">Platform name</ArgTableRow>
</ArgTable>
