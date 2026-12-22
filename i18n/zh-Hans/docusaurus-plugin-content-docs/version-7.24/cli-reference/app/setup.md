---
title: "setup"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/app/setup
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## app/setup 
**系统能力：** app
**软件包：** container
**类型：** 命令

启动设置向导，该向导可自动完成 App 系统的网络、存储和镜像仓库配置。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="disk" typ="enum (none)">应用程序安装所用的已选存储磁盘</ArgTableRow>
<ArgTableRow arg="lan-bridge" typ="iface_enum { none }">Container 网络所用的已选 LAN 网桥接口</ArgTableRow>
<ArgTableRow arg="router-ip-alt" typ="alt { router-ip-enum: enum
, router-ip: ipAddr
 }">RouterOS 设备手动指定的 IP 地址</ArgTableRow>
</ArgTable>
