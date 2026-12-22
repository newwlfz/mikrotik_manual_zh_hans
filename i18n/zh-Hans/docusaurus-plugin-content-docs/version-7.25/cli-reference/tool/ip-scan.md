---
title: "ip-scan"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/ip-scan
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/ip-scan 
**条件：** !smips
**类型：** 命令

查找网络中的主机，仅支持 IPv4。使用 `address-range` 时，路由器探测范围内每个地址，并列出响应的主机；仅使用 `interface` 时，路由器不发送探测数据包，仅列出在该接口流量中观察到的地址。扫描将持续运行，直至手动停止或达到 `duration` 所指定的时长。示例请参阅 [IP 扫描](../../diagnostics-monitoring-and-troubleshooting/ip-scan.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dhcp">dhcp</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">用于监听流量的接口。未指定 `address-range` 时，路由器不会向主机发送探测，而是列出在该接口流量中看到的地址，包括来自其他子网的地址。</ArgTableRow>
<ArgTableRow arg="address-range" typ="ipRange">要扫描的地址：可以是前缀（如 `192.168.88.0/24`）、范围（如 `192.168.88.1-192.168.88.254`），或单个地址。在直连子网上，路由器通过 ARP 请求发现主机；在其他网络上，则通过 ICMP 回显请求发现主机。同时指定 `interface` 时，路由器会扫描该范围。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ipAddr">主机的地址。该范围内的路由器自身地址也会列出。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">主机的 MAC 地址，来自其 ARP 应答。仅适用于直连子网上的主机。</ArgTableRow>
<ArgTableRow arg="time" typ="num">对 ICMP 回显请求的响应时间。主机不响应 Ping 时为空。</ArgTableRow>
<ArgTableRow arg="dns" typ="string">通过路由器的 DNS 解析器对该地址执行反向 DNS 查询得到的名称。</ArgTableRow>
<ArgTableRow arg="snmp" typ="string">主机使用团体字符串 `public` 应答 SNMPv1 请求时的系统名称（`sysName`）。</ArgTableRow>
<ArgTableRow arg="netbios" typ="string">主机响应 UDP 端口 137 上的 NetBIOS 名称查询时的 NetBIOS 名称。</ArgTableRow>
</ArgTable>
