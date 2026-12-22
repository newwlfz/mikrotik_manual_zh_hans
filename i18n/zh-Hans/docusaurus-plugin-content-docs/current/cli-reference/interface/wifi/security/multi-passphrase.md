---
sidebar_key: "cli-reference/interface/wifi/security/multi-passphrase"
sidebar_position: 1
title: "multi-passphrase"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/security/multi-passphrase
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wifi/security/multi-passphrase 
**类型：** 目录

私有预共享密钥（PPSK）：命名组中的密码短语，每个组都有自己的 VLAN、隔离和过期时间。在安全配置文件或访问列表规则中使用带 `multi-passphrase-group` 的组。所有接口共享 10000 个密码短语的上限。接口会缓存其所属组的密码短语，缓存完成前认证较慢；对于数千个条目，缓存可能需要数分钟。使用访问列表规则时，缓存从该组的首次匹配开始。Multi-passphrase 无法与 WPA3-PSK 配合使用。请参阅 [WiFi](../../wireless.md) 和 [在单个 SSID 上使用按设备的密码短语和 VLAN](../../../../wireless/wifi/configuring-ppsk.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
<ArgTableRow arg="E" typ="expired">口令已超过其 `expires` 时间。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="group" typ="string" mandatory="1">条目的分组。将分组分配给安全配置文件或访问列表规则后，即可使用该分组中的所有口令。</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string" mandatory="1">用于 PSK 认证的口令，最长 63 个字符。多个客户端可以使用同一口令。该口令不适用于 WPA3-PSK。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" unset="1">使用此密码短语的客户端的 VLAN ID，范围 0..4095。不支持 VLAN 卸载的设备（例如 HaLow 或 wifi-qcom-ac AP）会拒绝带有 VLAN ID 的客户端。默认值：无。</ArgTableRow>
<ArgTableRow arg="expires" typ="date" unset="1">此密码短语失效的日期和时间（`YYYY-MM-DD HH:MM:SS`）。使用该密码短语的客户端会被断开连接，新客户端无法使用该密码短语连接。该组的其他密码短语不受影响。未设置时，密码短语不会过期。</ArgTableRow>
<ArgTableRow arg="isolation" typ="bool" unset="1">使用此密码短语的客户端是否与 AP 的其他客户端隔离。AP 不会将隔离客户端的流量转发给其他客户端，也不会将其他客户端的单播流量转发给该隔离客户端。默认值：否。</ArgTableRow>
</ArgTable>
