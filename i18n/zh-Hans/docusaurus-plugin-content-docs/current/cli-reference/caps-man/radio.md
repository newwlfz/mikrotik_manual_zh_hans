---
sidebar_key: "cli-reference/caps-man/radio"
title: "radio"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/radio
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## caps-man/radio 
**软件包：** wireless-rep
**类型：** 目录

已连接 CAP 的射频。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="L" typ="local">该射频是否为 CAPsMAN 路由器的本地射频。</ArgTableRow>
<ArgTableRow arg="P" typ="provisioned">该射频是否已配置。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="radio-mac" typ="macAddr">射频的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="remote-cap-name" typ="string">该射频所属 CAP 的标识符。</ArgTableRow>
<ArgTableRow arg="remote-cap-identity" typ="string">radio 的 CAP 身份标识。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">radio 的主接口。</ArgTableRow>
</ArgTable>
