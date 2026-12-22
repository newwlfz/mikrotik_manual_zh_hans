---
sidebar_key: "cli-reference/app/setup"
sidebar_position: 7
title: "setup"
source: https://manual.mikrotik.com/docs/cli-reference/app/setup
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## app/setup 
**系统能力：** app
**软件包：** container
**类型：** 命令

启动交互式设置向导。该向导用于选择应用磁盘、LAN 网桥，以及应用 URL 和端口转发所使用的路由器 IP 地址。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="disk" typ="enum (none)">应用程序安装所用的已选存储磁盘</ArgTableRow>
<ArgTableRow arg="lan-bridge" typ="iface_enum { none }">Container 网络所用的已选 LAN 网桥接口</ArgTableRow>
<ArgTableRow arg="router-ip-alt" typ="alt { router-ip-enum: enum
, router-ip: ipAddr
 }">RouterOS 设备手动指定的 IP 地址</ArgTableRow>
</ArgTable>
