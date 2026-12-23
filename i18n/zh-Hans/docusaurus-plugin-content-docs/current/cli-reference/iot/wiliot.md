---
sidebar_key: "cli-reference/iot/wiliot"
title: "wiliot"
source: https://manual.mikrotik.com/docs/cli-reference/iot/wiliot
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/wiliot
**软件包：** iot
**类型：** 设置目录

Wiliot 网关的常规设置和状态。在禁用 Wiliot 时更改设置。请参阅 [Wiliot](./wiliot.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="spoof-gps" typ="bool">是否将 `lat` 和 `long` 中的坐标发送到服务器。默认：否。</ArgTableRow>
<ArgTableRow arg="lat" typ="num">当 `spoof-gps=yes` 时发送到服务器的 GPS 纬度。</ArgTableRow>
<ArgTableRow arg="long" typ="num">当 `spoof-gps=yes` 时发送到服务器的 GPS 经度。</ArgTableRow>
<ArgTableRow arg="server" typ="enum (none)">用于 MQTT 连接的服务器，来自 `/iot/wiliot/servers`。默认值：none。</ArgTableRow>
<ArgTableRow arg="scanner" typ="enum (none)">捕获 IoT Pixel 载荷的蓝牙设备，例如 `bt1`。默认值：none。</ArgTableRow>
<ArgTableRow arg="advertiser" typ="enum (none)">广播从 MQTT 服务器接收到的命令的蓝牙设备，例如 `bt1`。默认值：none。</ArgTableRow>
<ArgTableRow arg="wi-fi" typ="iface_enum { none }"></ArgTableRow>
<ArgTableRow arg="features" typ="ubit (gateway, bridge)">
设备角色。默认值：gateway。
- `gateway` - 设备连接到 MQTT 服务器，并转发扫描器捕获的 IoT Pixel 信标。它还会将订阅主题接收到的命令广播给附近的网桥设备。
- `bridge` - 设备为周围的 IoT Pixel 供电。尚未实现。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">网关状态：Wiliot 禁用时为 `inactive`，设备已获授权并连接到 MQTT 服务器时为 `active`。</ArgTableRow>
<ArgTableRow arg="gateway-id" typ="string">在 Wiliot 门户上注册网关时要输入的标识符。</ArgTableRow>
<ArgTableRow arg="type" typ="string">设备上报的网关类型，例如 `mikrotik-knot`。</ArgTableRow>
<ArgTableRow arg="owner" typ="string">Wiliot 平台分配给该网关的所有者 ID。</ArgTableRow>
</ArgTable>
