---
sidebar_key: "cli-reference/system/resource"
title: "resource"
source: https://manual.mikrotik.com/docs/cli-reference/system/resource
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/resource
**类型：** 设置目录
路由器的整体资源使用情况与身份信息：运行时间、内存、磁盘、版本、板卡。请参阅 [Resource](./resource.md) 指南。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="uptime" typ="time">自启动以来经过的时间间隔</ArgTableRow>
<ArgTableRow arg="version" typ="string">已安装的 RouterOS 版本号</ArgTableRow>
<ArgTableRow arg="build-time" typ="string">已安装的 RouterOS 版本构建时间</ArgTableRow>
<ArgTableRow arg="minimum-version" typ="string">板卡允许降级到的最低 RouterOS 版本（原为 factory-software）</ArgTableRow>
<ArgTableRow arg="free-memory" typ="num">未使用的 RAM 容量</ArgTableRow>
<ArgTableRow arg="total-memory" typ="num">已安装的 RAM 容量</ArgTableRow>
<ArgTableRow arg="cpu" typ="string">主板上搭载的 CPU 型号</ArgTableRow>
<ArgTableRow arg="cpu-count" typ="num">系统上的 CPU 数量；每个核心都是一个独立的 CPU，Intel HT 也计为一个 CPU</ArgTableRow>
<ArgTableRow arg="cpu-frequency" typ="num">当前 CPU 频率</ArgTableRow>
<ArgTableRow arg="cpu-load" typ="num">已用 CPU 资源百分比，为所有 CPU 的合计值；每个核心的数值位于 [`/system/resource/cpu`](./resource/cpu.md)</ArgTableRow>
<ArgTableRow arg="free-hdd-space" typ="num">硬盘或 NAND 的可用空间</ArgTableRow>
<ArgTableRow arg="total-hdd-space" typ="num">硬盘或 NAND 的容量</ArgTableRow>
<ArgTableRow arg="write-sect-since-reboot" typ="num">自路由器上次重启以来对驱动器/NAND 的扇区写入次数</ArgTableRow>
<ArgTableRow arg="write-sect-total" typ="num">扇区写入总次数</ArgTableRow>
<ArgTableRow arg="bad-blocks" typ="num">NAND 上坏块的百分比</ArgTableRow>
<ArgTableRow arg="architecture-name" typ="string">此构建的 CPU 架构（arm、arm64、x86、x86_64、tile ...）</ArgTableRow>
<ArgTableRow arg="board-name" typ="string">RouterBOARD 型号名称</ArgTableRow>
<ArgTableRow arg="platform" typ="string">平台名称</ArgTableRow>
</ArgTable>
