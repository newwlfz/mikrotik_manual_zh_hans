---
sidebar_key: "cli-reference/cmr/upgrade/show-devices"
sidebar_position: 2
title: "show-devices"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/upgrade/show-devices
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## cmr/upgrade/show-devices
**包：** cmr
**类型：** Command

列出所选升级规则覆盖的设备。设备归属于列表中第一条覆盖它的规则，因此若靠前的规则已覆盖全部设备，该规则可能不列出任何设备。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="p" typ="remote-pending">Controller requests pairing.</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">Device is inactive.</ArgTableRow>
<ArgTableRow arg="S" typ="stale">No connection (stale).</ArgTableRow>
<ArgTableRow arg="L" typ="controller">The CMR server itself (self-client).</ArgTableRow>
<ArgTableRow arg="C" typ="connected">Device is connected.</ArgTableRow>
<ArgTableRow arg="U" typ="upgrade-available">A newer update is available.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="only-upgradable" typ="bool">Show only the devices that can actually be upgraded.</ArgTableRow>
</ArgTable>
