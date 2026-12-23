---
sidebar_key: "cli-reference/interface/wifi/provisioning"
sidebar_position: 18
title: "provisioning"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/provisioning
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/provisioning 
**类型：** Directory

为 CAP 的 radio 分配接口的规则。CAPsMAN 使用第一条与 radio 匹配的规则。请参阅 [WiFi CAPsMAN 中的 Provisioning](/docs/cli-reference/interface/wifi/capsman)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="radio-mac" typ="macAddr" unset="1">匹配具有此 MAC 地址的射频，如 `/interface/wifi/radio` 所示。</ArgTableRow>
<ArgTableRow arg="identity-regexp" typ="string" unset="1">匹配系统标识与此正则表达式匹配的 CAP 的射频。</ArgTableRow>
<ArgTableRow arg="common-name-regexp" typ="string" unset="1">匹配证书通用名称与此正则表达式匹配的 CAP 的射频。`/interface/wifi/capsman/remote-cap` 显示通用名称。</ArgTableRow>
<ArgTableRow arg="address-ranges" typ="object { address-range: super { address-range-start: address (flags=46)
, [address-range-end] -address (flags=46)
 }
 }" unset="1">匹配 IP 地址位于这些范围内的 CAP 的射频。通过 MAC 地址连接的 CAP 不匹配。</ArgTableRow>
<ArgTableRow arg="supported-bands" typ="multi { array-id, supported-band: enum ()
 }" unset="1">匹配支持所有列出的频段的射频，例如 `5ghz-ax`。`ax` 射频还支持其频率下较旧的频段（`5ghz-ac`、`2ghz-n` 等），因此针对较旧射频的规则也会匹配它；请将较新射频的规则放在前面。</ArgTableRow>
<ArgTableRow arg="supported-hw-caps" typ="multi { array-id, supported-hw-cap: enum ()
 }" unset="1">匹配具备所有列出的能力的射频，能力信息可在 `/interface/wifi/radio` 的 `hw-caps` 中查看。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (none | create-enabled | create-disabled | create-dynamic-enabled | use-network-config)" mandatory="1">
对匹配的射频执行的操作。
- `create-dynamic-enabled` - 创建已启用的动态接口；这些接口无法编辑，也无法在其他菜单中引用，并且在 CAP 重新连接时会再次创建。
- `create-enabled` - 创建已启用的静态接口。
- `create-disabled` - 创建已禁用的静态接口。
- `use-network-config` - 为射频应用 `/interface/wifi/network` 的设置。
- `none` - 使射频保持未配置状态。
</ArgTableRow>
<ArgTableRow arg="master-configuration" typ="enum" unset="1">为射频创建的主接口的配置模板。</ArgTableRow>
<ArgTableRow arg="slave-configurations" typ="multi { array-id, slave-configuration: enum
 }" unset="1">从属接口的配置模板（同一射频上的更多 SSID）；每个从属接口对应一个模板。</ArgTableRow>
<ArgTableRow arg="multi-link-mode" typ="enum (auto | disabled | master | all)" unset="1">
Wi-Fi 7 射频的多链路操作（MLO）。
- `disabled`（默认）- 不创建 MLD 接口。
- `auto`、`all` - 主接口和从属接口成为 MLD 接口的链路；若 MLD 接口不存在，CAPsMAN 会创建它。
- `master` - 仅主接口成为 MLD 链路。
</ArgTableRow>
<ArgTableRow arg="name-format" typ="string">主接口的名称。`%I` 为 CAP 的身份标识，`%C` 为其证书的通用名称，`%R` 为射频 MAC 地址（`%r` 为小写）。名称不唯一时会追加数字。从属接口使用相同名称并追加数字，例如 `ap-meeting-5g2`。默认值：`cap-wifi`。</ArgTableRow>
<ArgTableRow arg="slave-name-format" typ="string">从属接口的名称。`%v` 替换为 `virtual`，`%m` 替换为主接口名称，`%I`、`%C`、`%R`、`%r` 的用法与 `name-format` 相同。未设置 `name-format` 和 `slave-name-format` 时，从属接口命名为 `<master>-virtual1`，依此类推。</ArgTableRow>
</ArgTable>
