---
sidebar_key: "cli-reference/cmr/vlan"
sidebar_position: 7
title: "vlan"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/vlan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## cmr/vlan 
**软件包：** cmr
**类型：** Directory

`/cmr/vlan` 菜单用于在选定的 CMR 客户端上创建网桥和 VLAN 配置。每条规则通过 `labels` 选择设备，通过 `port-labels` 选择端口（与设备的接口名称以及 `/cmr/device` 中分配的端口标签进行匹配），列出 `vlan-ids`，并为每个端口分配 `role`。在选定的设备上，规则会将选定的端口及其 VLAN 条目添加到该设备已启用的网桥中。如果设备没有已启用的网桥，规则会创建一个名为 `cmr-bridge` 的网桥，并启用 VLAN 过滤。删除规则会移除该规则添加的端口和 VLAN 条目。请参阅 CMR 指南的 [VLAN 配置](/docs/management-tools#vlan-provisioning) 一节。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">VLAN 配置规则已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">选择此规则所配置的 CMR 客户端。支持将 + 和 - 符号分别用作 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。如果省略，则该规则适用于所有已连接的设备。</ArgTableRow>
<ArgTableRow arg="port-labels" typ="object" unset="1" mandatory="1">选择要在所选设备上配置的端口，可以按接口名称（例如 `ether1`）或按在 `/cmr/device` 中分配给该端口的端口标签（例如 `uplink`）进行选择。该参数为必填项，因此规则始终会指明其配置的端口。</ArgTableRow>
<ArgTableRow arg="vlan-ids" typ="multi { vlan-range: range [1 .. 4094]
 }" mandatory="1">分配给所选端口的 VLAN ID，以逗号分隔的列表或范围表示，例如 `100,200` 或 `100-200`。在中继端口上，每个 VLAN ID 都带标签；在接入端口上，仅使用第一个 VLAN ID 作为该端口的 PVID。</ArgTableRow>
<ArgTableRow arg="role" typ="enum (access | trunk)" unset="1">
为所选端口分配的端口角色：
- `access`（默认）：端口属于单个 VLAN，该 VLAN 设置为端口的 PVID，并传输不带标签的帧
- `trunk`：端口承载多个 VLAN；帧带有 802.1Q 标头标签，以便对端能够区分它们
</ArgTableRow>
</ArgTable>
