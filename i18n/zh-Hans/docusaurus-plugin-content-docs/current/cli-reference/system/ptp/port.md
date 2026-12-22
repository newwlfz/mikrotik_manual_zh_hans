---
sidebar_key: "cli-reference/system/ptp/port"
sidebar_position: 2
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/system/ptp/port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/ptp/port 
**Conditions:** !smips
**系统能力：** ptp
**类型：** Directory
PTP 端口：加入 [`/system/ptp`](../ptp.md) 配置文件实例的接口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">未激活；`about` 属性说明原因（例如 `no ports added`、`ports are not running`）</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ptp" typ="enum" mandatory="1">该端口加入的 [`/system/ptp`](../ptp.md) 配置文件实例</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">用于 PTP 的接口（硬件必须支持 PTP 时间戳 — 请参阅[指南](../../../system-information-and-utilities/precision-time-protocol.md)中的受支持设备列表）</ArgTableRow>
<ArgTableRow arg="role" typ="enum (bmca | master | slave)">端口角色选择：`bmca`（由最佳主时钟算法在主时钟和从时钟之间决定），或固定的 `master` 或 `slave`，默认 `bmca`。请参阅[静态端口角色](../../../system-information-and-utilities/precision-time-protocol.md#static-port-roles)</ArgTableRow>
<ArgTableRow arg="announce-interval" typ="num">announce 报文之间的间隔，单位为秒，取 Log2 值。取值范围为 -6 到 1（-6：1/64 s，0：1 s，1：2 s），或 `default`（由配置文件定义的值）。每个配置文件的取值范围相同。</ArgTableRow>
<ArgTableRow arg="sync-interval" typ="num">sync 报文之间的间隔，单位为秒，取 Log2 值。取值范围为 -6 到 1（-6：1/64 s，0：1 s，1：2 s），或 `default`（由配置文件定义的值）。每个配置文件的取值范围相同。</ArgTableRow>
<ArgTableRow arg="delay-interval" typ="num">delay request 报文之间的间隔，单位为秒，取 Log2 值（E2E 模式）。取值范围为 -6 到 1（-6：1/64 s，0：1 s，1：2 s），或 `default`（由配置文件定义的值）。每个配置文件的取值范围相同。</ArgTableRow>
<ArgTableRow arg="pdelay-interval" typ="num">peer delay 报文之间的间隔，单位为秒，取 Log2 值（P2P 模式）。取值范围为 -6 到 1（-6：1/64 s，0：1 s，1：2 s），或 `default`（由配置文件定义的值）。每个配置文件的取值范围相同。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">当接口承载带标签的 PTP 流量时，端口参与 PTP 所使用的 VLAN ID。取值范围 1-4094。使用 `unset` 可停止添加标签。在启用 IGMP snooping 的 VLAN-aware 网桥配置中，请设置 `vlan-id`，以便 RouterOS 在正确的 VLAN 中创建 PTP MDB 表项</ArgTableRow>
</ArgTable>
