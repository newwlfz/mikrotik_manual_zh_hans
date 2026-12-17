---
sidebar_key: "cli-reference/caps-man/radio"
title: "radio"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/radio
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T16:41:35.670Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## caps-man/radio 
**软件包：** wireless-rep
**类型：** 目录

已连接 CAP 的射频。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="L" typ="local">Whether the radio is a local radio of the CAPsMAN router.</ArgTableRow>
<ArgTableRow arg="P" typ="provisioned">Whether the radio is provisioned.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="radio-mac" typ="macAddr">MAC address of the radio.</ArgTableRow>
<ArgTableRow arg="remote-cap-name" typ="string">Identifier of the CAP of the radio.</ArgTableRow>
<ArgTableRow arg="remote-cap-identity" typ="string">Identity of the CAP of the radio.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">Master interface of the radio.</ArgTableRow>
</ArgTable>
