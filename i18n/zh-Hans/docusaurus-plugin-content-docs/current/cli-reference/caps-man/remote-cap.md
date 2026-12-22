---
sidebar_key: "cli-reference/caps-man/remote-cap"
title: "remote-cap"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/remote-cap
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## caps-man/remote-cap
**软件包：** wireless-rep
**类型：** 目录

已连接到此 CAPsMAN 的 CAP。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="string">连接状态；已连接的 CAP 显示为 `Run`。</ArgTableRow>
<ArgTableRow arg="name" typ="string">CAP 的标识符：其证书的通用名称，或在无证书时方括号中的基础 MAC 地址。</ArgTableRow>
<ArgTableRow arg="radios" typ="num">CAP 的射频数量。</ArgTableRow>
<ArgTableRow arg="address" typ="super { address: alt { ip-address: ip6Addr
, mac-address: macAddr
 }
, [port] /num
 }">CAP 连接所用的地址和端口。</ArgTableRow>
<ArgTableRow arg="board" typ="string">CAP 的型号。</ArgTableRow>
<ArgTableRow arg="serial" typ="string">CAP 的序列号。</ArgTableRow>
<ArgTableRow arg="base-mac" typ="string">CAP 的基础 MAC 地址。</ArgTableRow>
<ArgTableRow arg="version" typ="string">CAP 的 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="identity" typ="string">CAP 的系统标识。</ArgTableRow>
</ArgTable>
