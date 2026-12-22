---
sidebar_key: "cli-reference/interface/wireless/sniffer"
title: "sniffer"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/sniffer
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wireless/sniffer
**软件包：** wireless-rep
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="multiple-channels" typ="bool">是嗅探多个信道还是单个信道。**No** 表示所有信道设置均取自 **/interface/wireless**。**Yes** 表示所有信道设置均取自 **/interface/wireless** 下的 **scan-list**。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="channel-time" typ="time">每个信道的嗅探时长。仅在 **multiple-channels=yes** 时使用。默认值：`200ms`。</ArgTableRow>
<ArgTableRow arg="only-headers" typ="bool">如果设置为 yes，则嗅探器仅捕获存储在帧头中的信息。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="receive-errors" typ="bool">是否处理根据 FCS 判断为接收时存在错误的数据包。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="memory-limit" typ="num">用于存储捕获数据的内存缓冲区，以千字节为单位。默认：`10`。</ArgTableRow>
<ArgTableRow arg="file-name" typ="string">用于存储捕获数据的文件名。默认：`""`。</ArgTableRow>
<ArgTableRow arg="file-limit" typ="num">用于存储捕获数据的已分配文件大小，以字节为单位。仅在指定 **file-name** 时适用。默认：`10`。</ArgTableRow>
<ArgTableRow arg="streaming-enabled" typ="bool">是否将捕获的数据流式传输到指定的流式服务器。默认：`no`。</ArgTableRow>
<ArgTableRow arg="streaming-server" typ="super { ip: ipAddr
, [port] [ :num [1 .. 65535]]
 }">流媒体服务器的 IP 地址。默认值：`0.0.0.0`。</ArgTableRow>
<ArgTableRow arg="streaming-max-rate" typ="num">每秒允许的最大数据包数。**0** 表示不限制。默认值：`0`。</ArgTableRow>
</ArgTable>
