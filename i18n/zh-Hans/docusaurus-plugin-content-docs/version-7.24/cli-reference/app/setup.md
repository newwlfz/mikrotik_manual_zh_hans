---
title: "setup"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/app/setup
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T15:11:42.256Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## app/setup 
**系统能力：** app
**软件包：** container
**类型：** 命令

启动设置向导，该向导可自动完成 App 系统的网络、存储和镜像仓库配置。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="disk" typ="enum (none)">Selected storage disk for application installation</ArgTableRow>
<ArgTableRow arg="lan-bridge" typ="iface_enum { none }">Selected LAN bridge interface for container networking</ArgTableRow>
<ArgTableRow arg="router-ip-alt" typ="alt { router-ip-enum: enum
, router-ip: ipAddr
 }">Manual IP address override for the RouterOS device</ArgTableRow>
</ArgTable>
