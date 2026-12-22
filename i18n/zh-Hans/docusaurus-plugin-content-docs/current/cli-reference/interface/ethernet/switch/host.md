---
sidebar_key: "cli-reference/interface/ethernet/switch/host"
sidebar_position: 6
title: "host"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/host
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/host
**系统能力：** rbswitch 和 oldswitch
**类型：** Directory

交换芯片主机表（MAC 地址到端口的映射）的静态条目，包含用于匹配帧的动作。该菜单仅存在于具有自身主机表的交换芯片上，Marvell Prestera 交换芯片不使用该菜单，而是使用网桥主机表（`/interface/bridge/host`）。详情请参阅[交换芯片功能](../../../../bridging-and-switching/switch-chip-features.md)的主机表章节。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">动态：由交换芯片学习到的条目，或网桥主机表的静态条目。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">无效：交换芯片不使用该条目。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum" mandatory="1">要分配 MAC 地址的交换机名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">主机的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="ports" typ="multi { array-id, port: alt { port: enum
, trunk: iface_enum
 }
 }" mandatory="1">接口名称。可以将一个静态 MAC 地址映射到多个端口，包括交换机 CPU 端口。</ArgTableRow>
<ArgTableRow arg="copy-to-cpu" typ="bool">是否将目的 MAC 地址匹配的帧复制一份发送到交换机 CPU 端口。默认：`no`。</ArgTableRow>
<ArgTableRow arg="redirect-to-cpu" typ="bool">是否将目的 MAC 地址匹配的帧重定向到交换机 CPU 端口。默认：`no`。</ArgTableRow>
<ArgTableRow arg="drop" typ="bool">是否丢弃在某端口收到的源 MAC 地址匹配的帧。默认：`no`。</ArgTableRow>
<ArgTableRow arg="mirror" typ="bool">是否将具有匹配 MAC 目的地址的帧的副本发送到 `mirror-target` 端口。默认：`no`。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">静态添加的 MAC 地址条目的 VLAN ID。范围：0..4095。</ArgTableRow>
<ArgTableRow arg="share-vlan-learned" typ="bool">静态主机 MAC 地址查找使用共享 VLAN 学习（SVL）还是独立 VLAN 学习（IVL）。对于不支持 IVL 或已禁用 IVL 的 VLAN 条目（在 `/interface/ethernet/switch/vlan` 中为 `independent-learning=no`），使用 SVL。默认：`no`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="timeout" typ="time">动态条目从主机表中移除之前的剩余时间。动态条目在交换机最后一次从该 MAC 地址收到帧后约 5 分钟超时。</ArgTableRow>
</ArgTable>
