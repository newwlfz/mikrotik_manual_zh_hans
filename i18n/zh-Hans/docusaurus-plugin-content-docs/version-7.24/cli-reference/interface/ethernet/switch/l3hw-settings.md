---
title: "l3hw-settings"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/ethernet/switch/l3hw-settings
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T17:38:38.221Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/l3hw-settings
**系统能力：** rbswitch 和 crs_prestera
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="autorestart" typ="bool" syscap="!prestera-cpss">Automatically restarts L3HW in case of driver failure</ArgTableRow>
<ArgTableRow arg="fasttrack-hw" typ="bool" syscap="!prestera-ac3">Hardware offloading of FastTrack connections</ArgTableRow>
<ArgTableRow arg="ipv6-hw" typ="bool">IPv6 hardware offloading</ArgTableRow>
<ArgTableRow arg="icmp-reply-on-error" typ="bool">In case of a packet error (TTL, MTU, etc.), either redirect the packet to the CPU for ICMP reply (yes) or silently drop (no)</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-supports-fasttrack" typ="bool">Does the hardware supports FastTrack offloading?</ArgTableRow>
</ArgTable>
