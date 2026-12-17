---
sidebar_key: "cli-reference/app/setup"
sidebar_position: 7
title: "setup"
source: https://manual.mikrotik.com/docs/cli-reference/app/setup
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T16:12:16.943Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## app/setup 
**系统能力：** app
**软件包：** container
**类型：** 命令

启动交互式设置向导。该向导用于选择应用磁盘、LAN 网桥，以及应用 URL 和端口转发所使用的路由器 IP 地址。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="disk" typ="enum (none)">Selected storage disk for application installation</ArgTableRow>
<ArgTableRow arg="lan-bridge" typ="iface_enum { none }">Selected LAN bridge interface for container networking</ArgTableRow>
<ArgTableRow arg="router-ip-alt" typ="alt { router-ip-enum: enum
, router-ip: ipAddr
 }">Manual IP address override for the RouterOS device</ArgTableRow>
</ArgTable>
