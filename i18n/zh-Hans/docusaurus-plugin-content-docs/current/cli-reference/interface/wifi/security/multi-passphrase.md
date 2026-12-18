---
sidebar_key: "cli-reference/interface/wifi/security/multi-passphrase"
sidebar_position: 1
title: "multi-passphrase"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/security/multi-passphrase
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T03:18:34.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wifi/security/multi-passphrase 
**类型：** 目录

私有预共享密钥（PPSK）：命名组中的密码短语，每个组都有自己的 VLAN、隔离和过期时间。在安全配置文件或访问列表规则中使用带 `multi-passphrase-group` 的组。所有接口共享 10000 个密码短语的上限。接口会缓存其所属组的密码短语，缓存完成前认证较慢；对于数千个条目，缓存可能需要数分钟。使用访问列表规则时，缓存从该组的首次匹配开始。Multi-passphrase 无法与 WPA3-PSK 配合使用。请参阅 [WiFi](/docs/cli-reference/interface/wireless) 和 [在单个 SSID 上使用按设备的密码短语和 VLAN](/docs/wireless/wifi/configuring-ppsk)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The entry is disabled.</ArgTableRow>
<ArgTableRow arg="E" typ="expired">The passphrase has passed its `expires` time.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="group" typ="string" mandatory="1">Group of the entry. Assigning the group to a security profile or an access list rule allows all passphrases of the group.</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string" mandatory="1">Passphrase for PSK authentication, up to 63 characters. Several clients can use the same passphrase. It does not work with WPA3-PSK.</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" unset="1">VLAN ID of the clients that use this passphrase, 0..4095. Devices without VLAN offloading (such as HaLow or wifi-qcom-ac APs) refuse clients that get a VLAN ID. Default: none.</ArgTableRow>
<ArgTableRow arg="expires" typ="date" unset="1">Date and time (`YYYY-MM-DD HH:MM:SS`) after which this passphrase stops working. Clients that use it are disconnected, and new clients cannot connect with it. Other passphrases of the group are not affected. When unset, the passphrase does not expire.</ArgTableRow>
<ArgTableRow arg="isolation" typ="bool" unset="1">Whether clients that use this passphrase are isolated from other clients of the AP. The AP does not forward traffic from an isolated client to other clients, nor unicast traffic from other clients to it. Default: no.</ArgTableRow>
</ArgTable>
