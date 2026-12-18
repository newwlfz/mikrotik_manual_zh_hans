---
sidebar_key: "cli-reference/system/package/local-update"
title: "local-update"
source: https://manual.mikrotik.com/docs/cli-reference/system/package/local-update
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:22:48.478Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/package/local-update
**类型：** 目录

除了直接连接 MikroTik 服务器，还可以将软件包文件上传到本地的一台 RouterOS 设备，并将其用作本地软件包服务器。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="download" typ="bool">Whether to download available packages from the local package server.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="source" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">IP address of the local package server.</ArgTableRow>
<ArgTableRow arg="name" typ="string">Name of the package.</ArgTableRow>
<ArgTableRow arg="version" typ="string">Version of the package.</ArgTableRow>
<ArgTableRow arg="status" typ="enum (installed | downloaded | downloading | scheduled | available) { installed:0, downloaded:1, downloading:2, scheduled:3, available:4 }">Current status of the package.</ArgTableRow>
<ArgTableRow arg="completed" typ="num">Download completion percentage.</ArgTableRow>
</ArgTable>
