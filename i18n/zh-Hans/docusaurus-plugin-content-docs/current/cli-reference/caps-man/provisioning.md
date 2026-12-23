---
sidebar_key: "cli-reference/caps-man/provisioning"
sidebar_position: 9
title: "provisioning"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/provisioning
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## caps-man/provisioning 
**软件包：** wireless-rep
**类型：** Directory

为 CAP 的 radio 分配接口的规则。CAPsMAN 使用第一条与 radio 匹配的规则。当没有规则匹配时，它会创建已启用的静态接口，且不附带任何配置。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="radio-mac" typ="macAddr">匹配具有此 MAC 地址的无线电；`00:00:00:00:00:00` 匹配所有无线电。默认值：00:00:00:00:00:00。</ArgTableRow>
<ArgTableRow arg="hw-supported-modes" typ="multi { array-id, hw-supported-mode: enum (a | a-turbo | an | ac | b | g | g-turbo | gn) { a:1, a-turbo:2, an:3, ac:5, b:0x11, g:0x12, g-turbo:0x13, gn:0x14 }
 }">匹配支持这些无线模式的无线电，例如 `ac` 用于 802.11ac 无线电，`gn` 用于 2.4 GHz 802.11n 无线电。</ArgTableRow>
<ArgTableRow arg="identity-regexp" typ="string">匹配系统标识与此正则表达式匹配的 CAP 的射频。</ArgTableRow>
<ArgTableRow arg="common-name-regexp" typ="string">匹配证书通用名称（或无证书时的基础 MAC 地址）与此正则表达式匹配的 CAP 的无线电。</ArgTableRow>
<ArgTableRow arg="ip-address-ranges" typ="multi { ip-address-range: ipRange
 }">匹配 IP 地址位于这些范围内的 CAP 的射频。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (none | create-enabled | create-disabled | create-dynamic-enabled)">
对匹配的射频执行的操作。
- `create-dynamic-enabled` - 创建已启用的动态接口。
- `create-enabled` - 创建已启用的静态接口。
- `create-disabled` - 创建已禁用的静态接口。
- `none`（默认）- 使该射频保持未配置状态。
</ArgTableRow>
<ArgTableRow arg="master-configuration" typ="enum">为射频创建的主接口的配置模板。</ArgTableRow>
<ArgTableRow arg="slave-configurations" typ="multi { array-id, slave-configuration: enum
 }">从接口（虚拟接入点）的配置配置文件；每个配置文件对应一个从接口。</ArgTableRow>
<ArgTableRow arg="name-format" typ="enum (cap | prefix | identity | prefix-identity)">
所创建接口的名称。
- `cap`（默认）- `cap1`、`cap2` 等。
- `identity` - CAP 的身份。
- `prefix` - `name-prefix`。
- `prefix-identity` - `name-prefix`，后接一个连字符和身份，例如 `5g-ap-reception-1`。
会添加一个数字；从接口获得主接口的名称和一个数字。
</ArgTableRow>
<ArgTableRow arg="name-prefix" typ="string">用于 `name-format=prefix` 和 `prefix-identity` 的前缀。</ArgTableRow>
</ArgTable>
