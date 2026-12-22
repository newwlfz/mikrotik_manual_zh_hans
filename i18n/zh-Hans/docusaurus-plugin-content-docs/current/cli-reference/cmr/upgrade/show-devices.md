---
sidebar_key: "cli-reference/cmr/upgrade/show-devices"
sidebar_position: 2
title: "show-devices"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/upgrade/show-devices
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/upgrade/show-devices
**包：** cmr
**类型：** Command

列出所选升级规则覆盖的设备。设备归属于列表中第一条覆盖它的规则，因此若靠前的规则已覆盖全部设备，该规则可能不列出任何设备。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="p" typ="remote-pending">控制器请求配对。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">设备未激活。</ArgTableRow>
<ArgTableRow arg="S" typ="stale">无连接（已失效）。</ArgTableRow>
<ArgTableRow arg="L" typ="controller">CMR 服务器自身（自客户端）。</ArgTableRow>
<ArgTableRow arg="C" typ="connected">设备已连接。</ArgTableRow>
<ArgTableRow arg="U" typ="upgrade-available">有较新的更新可用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="only-upgradable" typ="bool">仅显示实际可升级的设备。</ArgTableRow>
</ArgTable>
