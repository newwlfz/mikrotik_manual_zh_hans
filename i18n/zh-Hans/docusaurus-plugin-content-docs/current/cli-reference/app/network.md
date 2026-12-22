---
sidebar_key: "cli-reference/app/network"
sidebar_position: 3
title: "network"
source: https://manual.mikrotik.com/docs/cli-reference/app/network
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## app/network
**系统能力：** app
**软件包：** container
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="e" typ="external">该网络是现有网桥或 LAN 网桥。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">网络配置无效。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">网络名称。`internal` 是应用创建的网络；外部网络使用网桥名称和 `lan` 别名。</ArgTableRow>
<ArgTableRow arg="allow-outgoing-access" typ="bool">该网络上的应用是否可以访问其外部的目标地址。默认：是。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="network" typ="ipAddr">由应用创建的内部网络的网络地址。</ArgTableRow>
<ArgTableRow arg="ip" typ="ipAddr">该网络上路由器的 IP 地址。</ArgTableRow>
<ArgTableRow arg="status" typ="string">当前网络状态，例如 `ready`。</ArgTableRow>
<ArgTableRow arg="used-ips" typ="multi { array-id, array-id, ip-and-name: composite { ip: ipAddr
, name: string
 }
 }">网络上已分配的 IP 地址，以及使用各个地址的应用或主机。</ArgTableRow>
<ArgTableRow arg="bridge-interface" typ="iface_enum { none }">承载该网络的网桥接口。</ArgTableRow>
<ArgTableRow arg="cmds" typ="multi { cmd: string
 }">用于创建该网络的 RouterOS 命令。</ArgTableRow>
</ArgTable>
