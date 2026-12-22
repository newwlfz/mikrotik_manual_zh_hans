---
sidebar_key: "cli-reference/ip/hotspot/host"
title: "host"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/host
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/host
**类型：** 目录

`/ip/hotspot/host` 菜单列出 HotSpot 服务器所看到的设备，无论其是否已登录。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="S" typ="static">静态主机。</ArgTableRow>
<ArgTableRow arg="H" typ="DHCP">主机从 DHCP Server 获取了地址。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">动态主机。</ArgTableRow>
<ArgTableRow arg="A" typ="authorized">主机已登录。</ArgTableRow>
<ArgTableRow arg="P" typ="bypassed">该主机会被 IP 绑定绕过。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr">设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">设备使用的 IP 地址。</ArgTableRow>
<ArgTableRow arg="to-address" typ="ipAddr">HotSpot 将设备地址转换到的 IP 地址。可以与 `address` 相同。</ArgTableRow>
<ArgTableRow arg="server" typ="enum">设备所连接的 HotSpot 服务器。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">自添加该主机以来经过的时间。</ArgTableRow>
<ArgTableRow arg="idle-time" typ="time">自上次收到该主机流量以来经过的时间。</ArgTableRow>
<ArgTableRow arg="idle-timeout" typ="time">应用于该主机的空闲超时。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="time">应用于该主机的 keepalive 超时。</ArgTableRow>
<ArgTableRow arg="host-dead-time" typ="time">该主机处于不可达状态的持续时间。</ArgTableRow>
<ArgTableRow arg="bridge-port" typ="iface_enum">当 HotSpot 运行在网桥上时，设备所连接的网桥端口。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">设备的数据包到达时所携带的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="http-proxy" typ="composite { address: ipAddr
, port: num
 }">设备的浏览器被设置为使用的代理服务器。</ArgTableRow>
<ArgTableRow arg="bytes-in" typ="num">从主机接收的字节数。</ArgTableRow>
<ArgTableRow arg="bytes-out" typ="num">发送到主机的字节数。</ArgTableRow>
<ArgTableRow arg="packets-in" typ="num">从主机接收的数据包数。</ArgTableRow>
<ArgTableRow arg="packets-out" typ="num">发送到主机的数据包数。</ArgTableRow>
<ArgTableRow arg="found-by" typ="string">创建该条目的数据包，例如 `UDP :48767 -> 192.168.88.1:53`。</ArgTableRow>
</ArgTable>
