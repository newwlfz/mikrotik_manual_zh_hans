---
title: "interface"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/igmp-proxy/interface
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/igmp-proxy/interface
**类型：** 目录

配置路由器上哪些接口将作为 IGMP Proxy 接口参与。如果某个接口未配置为 IGMP Proxy 接口，则在该接口上接收到的所有 IGMP 流量都将被忽略。

使用 `print status` 命令可获取每个接口的详细状态信息。

```ros
[admin@MikroTik] /routing/igmp-proxy/interface/print status 
Flags: X - disabled, I - inactive, D - dynamic; U - upstream 
 0  U interface=ether2 threshold=1 alternative-subnets="" upstream=yes source-ip-address=192.168.10.10 rx-bytes=3018487500 rx-packets=2012325 tx-bytes=0 tx-packets=0 

 1    interface=ether3 threshold=1 alternative-subnets="" upstream=no querier=yes source-ip-address=192.168.20.10 rx-bytes=0 rx-packets=0 tx-bytes=2973486000 tx-packets=1982324 

 2    interface=ether4 threshold=1 alternative-subnets="" upstream=no querier=yes source-ip-address=192.168.30.10 rx-bytes=0 rx-packets=0 tx-bytes=152019000 tx-packets=101346 
```

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="U" typ="upstream">upstream</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum { all:0 }">接口名称。</ArgTableRow>
<ArgTableRow arg="threshold" typ="num">最小 TTL。接收到的 TTL 值低于此值的数据包将被忽略</ArgTableRow>
<ArgTableRow arg="alternative-subnets" typ="multi { numbers: super { as: ipAddr
, [netmask] /num
 }
 }">默认情况下，仅接受来自直连子网的数据包。该参数可用于指定其他有效的数据包源子网列表，同时适用于数据和 IGMP 数据包。仅对上联接口生效。当组播数据源经常位于不同的 IP 网络时，应使用该参数。</ArgTableRow>
<ArgTableRow arg="upstream" typ="bool">如果接口朝向组播树的根，则称为“上游”接口。IGMP 转发路由器必须恰好配置一个上游接口。上游接口用于发送 IGMP 成员关系请求。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="querier" typ="bool">接口是否充当 IGMP 查询器。</ArgTableRow>
<ArgTableRow arg="source-ip-address" typ="ipAddr">接口检测到的源 IP。</ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="num">接口上接收到的组播流量总量。</ArgTableRow>
<ArgTableRow arg="rx-packets" typ="num">接口上接收到的组播数据包总量。</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="num">The total amount of transmitted multicast traffic on the interface.</ArgTableRow>
<ArgTableRow arg="tx-packets" typ="num">接口上发送的多播数据包总量。</ArgTableRow>
</ArgTable>
