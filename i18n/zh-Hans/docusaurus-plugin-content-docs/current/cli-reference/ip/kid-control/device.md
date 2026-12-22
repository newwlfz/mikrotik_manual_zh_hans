---
sidebar_key: "cli-reference/ip/kid-control/device"
title: "device"
source: https://manual.mikrotik.com/docs/cli-reference/ip/kid-control/device
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/kid-control/device
**类型：** 目录

Kid Control 的设备。设备通过其 MAC 地址识别。该列表还会以动态条目的形式显示路由器已发现的其他设备。请参阅 [Kid Control](../../../firewall-and-quality-of-service.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该设备条目已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该条目为动态条目：路由器已发现但未添加到配置文件中的设备。</ArgTableRow>
<ArgTableRow arg="B" typ="blocked">该设备现已被阻止。</ArgTableRow>
<ArgTableRow arg="L" typ="limited">该设备现已被限速。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="all" typ="switch"></ArgTableRow>
<ArgTableRow arg="static" typ="switch"></ArgTableRow>
<ArgTableRow arg="dynamic" typ="switch"></ArgTableRow>
<ArgTableRow arg="name" typ="string">设备名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr" mandatory="1">设备的 MAC 地址。路由器从 ARP 表中获取该设备的 IP 地址。</ArgTableRow>
<ArgTableRow arg="user" typ="enum () { :0xffffffff }" mandatory="1">设备所属的 `/ip/kid-control` 配置文件。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="ip-address" typ="object { server: alt { ip: ipAddr
, ipv6: ip6Addr
 }
 }">设备的 IP 地址，从 ARP 表中获取。</ArgTableRow>
<ArgTableRow arg="activity" typ="string"></ArgTableRow>
<ArgTableRow arg="rate-down" typ="num">设备当前的下行数据速率。</ArgTableRow>
<ArgTableRow arg="rate-up" typ="num">设备当前的上行数据速率。</ArgTableRow>
<ArgTableRow arg="bytes-down" typ="num">自计数器重置以来设备已下载的字节数。</ArgTableRow>
<ArgTableRow arg="bytes-up" typ="num">自计数器重置以来设备已上传的字节数。</ArgTableRow>
<ArgTableRow arg="idle-time" typ="time">自路由器上次检测到该设备流量以来经过的时间。</ArgTableRow>
</ArgTable>
