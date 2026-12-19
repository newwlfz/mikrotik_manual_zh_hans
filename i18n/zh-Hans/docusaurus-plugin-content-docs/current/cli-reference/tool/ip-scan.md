---
sidebar_key: "cli-reference/tool/ip-scan"
sidebar_position: 10
title: "ip-scan"
source: https://manual.mikrotik.com/docs/cli-reference/tool/ip-scan
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T00:52:40.029Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## tool/ip-scan 
**条件：** !smips
**类型：** 命令

查找网络中的主机，仅支持 IPv4。指定 `address-range` 时，路由器会探测该范围内的每个地址，并列出应答的主机；仅指定 `interface` 时，它会将接口上看到的第一个数据包的 /24 作为范围，并扫描该子网。扫描会持续运行，直到你停止它，或运行 `duration` 指定的时长。示例请参阅 [IP Scan](/docs/cli-reference/tool/ip-scan)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dhcp">dhcp</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Interface to scan out of. Without `address-range`, the router takes the /24 of the first packet it sees on the interface as the range and scans it, so hosts of that subnet appear even when they send nothing.</ArgTableRow>
<ArgTableRow arg="address-range" typ="ipRange">Addresses to scan: a prefix such as `192.168.88.0/24`, a range such as `192.168.88.1-192.168.88.254`, or a single address. On a directly connected subnet, the router finds hosts with ARP requests; on other networks, with ICMP echo requests. When `interface` is also given, the router scans the range.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ipAddr">Address of the host. The router's own address in the range is listed too.</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">MAC address of the host, from its ARP reply. Only for hosts on a directly connected subnet.</ArgTableRow>
<ArgTableRow arg="time" typ="num">Response time to an ICMP echo request. Empty when the host does not answer ping.</ArgTableRow>
<ArgTableRow arg="dns" typ="string">Name from a reverse DNS lookup of the address through the router's DNS resolver.</ArgTableRow>
<ArgTableRow arg="snmp" typ="string">System name (`sysName`) of the host, when it answers an SNMPv1 request with the community `public`.</ArgTableRow>
<ArgTableRow arg="netbios" typ="string">NetBIOS name of the host, when it answers a NetBIOS name query on UDP port 137.</ArgTableRow>
</ArgTable>
