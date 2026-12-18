---
sidebar_key: "cli-reference/interface/wifi/capsman/remote-cap"
title: "remote-cap"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/capsman/remote-cap
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T02:19:01.268Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wifi/capsman/remote-cap
**类型：** 目录

连接到此 CAPsMAN 的 CAP。请参阅 [WiFi CAPsMAN](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="address (flags=46mi)">Address the CAP connected from: an IP address, or a MAC address and interface for a Layer 2 connection.</ArgTableRow>
<ArgTableRow arg="identity" typ="string">System identity of the CAP.</ArgTableRow>
<ArgTableRow arg="board-name" typ="string">Model of the CAP.</ArgTableRow>
<ArgTableRow arg="serial" typ="string">Serial number of the CAP.</ArgTableRow>
<ArgTableRow arg="version" typ="string">RouterOS version of the CAP.</ArgTableRow>
<ArgTableRow arg="base-mac" typ="macAddr">Base MAC address of the CAP.</ArgTableRow>
<ArgTableRow arg="common-name" typ="string">Common name of the CAP's certificate, for example `CAP-48A98AE02BFE`. Empty for a CAP without a certificate.</ArgTableRow>
<ArgTableRow arg="state" typ="string">State of the connection, `Ok` for a connected CAP.</ArgTableRow>
<ArgTableRow arg="connected-time" typ="time">Time since the CAP connected.</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">Time since the CAP started.</ArgTableRow>
</ArgTable>
