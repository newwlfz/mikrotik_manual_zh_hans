---
sidebar_key: "cli-reference/interface/wifi/capsman/remote-cap"
title: "remote-cap"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/capsman/remote-cap
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wifi/capsman/remote-cap
**类型：** 目录

连接到此 CAPsMAN 的 CAP。请参阅 [WiFi CAPsMAN](../../wireless.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="address (flags=46mi)">指定 CAP 的连接地址：IP 地址，或用于二层连接的 MAC 地址和接口。</ArgTableRow>
<ArgTableRow arg="identity" typ="string">CAP 的系统标识。</ArgTableRow>
<ArgTableRow arg="board-name" typ="string">CAP 的型号。</ArgTableRow>
<ArgTableRow arg="serial" typ="string">CAP 的序列号。</ArgTableRow>
<ArgTableRow arg="version" typ="string">CAP 的 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="base-mac" typ="macAddr">CAP 的基础 MAC 地址。</ArgTableRow>
<ArgTableRow arg="common-name" typ="string">CAP 证书的通用名称，例如 `CAP-48A98AE02BFE`。无证书的 CAP 此值为空。</ArgTableRow>
<ArgTableRow arg="state" typ="string">连接状态，已连接的 CAP 为 `Ok`。</ArgTableRow>
<ArgTableRow arg="connected-time" typ="time">CAP 连接后的时长。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">CAP 启动后的时长。</ArgTableRow>
</ArgTable>
