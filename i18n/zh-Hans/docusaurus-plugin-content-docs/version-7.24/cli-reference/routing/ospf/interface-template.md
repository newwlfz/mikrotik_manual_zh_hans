---
title: "interface-template"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/ospf/interface-template
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/ospf/interface-template 
**类型：** Directory

接口模板定义通用的网络与接口匹配项，并规定为匹配的接口分配哪些参数。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="area" typ="enum" mandatory="1">匹配接口将关联到的 OSPF 区域。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">匹配项。要匹配的接口。接受具体接口名称或接口列表名称。</ArgTableRow>
<ArgTableRow arg="instance-id" typ="num"></ArgTableRow>
<ArgTableRow arg="networks" typ="object { network: address (flags=46/)
 }" unset="1">匹配项。与该区域关联的网络前缀。OSPF 将在所有至少有一个地址落在该范围内的接口上启用。请注意，此检查使用地址的网络前缀（即不是本地地址）。对于点对点接口，这意味着远程端点的地址。</ArgTableRow>
<ArgTableRow arg="prefix-list" typ="enum" unset="1">包含应通告到 v3 接口的网络的地址列表名称。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (broadcast | nbma | ptp | ptp-unnumbered | ptmp | ptmp-broadcast)">
此接口上的 OSPF 网络类型。请注意，如果不存在接口配置，则 PtP 接口的默认网络类型为 `ptp`，其他所有接口为 `broadcast`。
- `broadcast` - 适用于以太网和其他支持多播的链路层的网络类型。会选举指定路由器。
- `nbma` - 非广播多路访问（Non-Broadcast Multiple Access）。协议数据包发送到每个邻居的单播地址。需要手动配置邻居。会选举指定路由器。
- `ptp` - 适用于仅由两个节点组成的网络。不选举指定路由器。
- `ptmp` - 点到多点（Point-to-Multipoint）。比 NBMA 更易于配置，因为无需手动配置邻居。不选举指定路由器。这是最稳健的网络类型，因此如果 `broadcast` 模式效果不够理想，它适用于无线网络。
- `ptp-unnumbered` - 与 ptp 的工作方式相同，区别在于远端邻居没有与特定 PTP 接口关联的 IP 地址。例如，在 Cisco 设备上使用 IP unnumbered 的情况。
</ArgTableRow>
<ArgTableRow arg="retransmit-interval" typ="time">丢失的链路状态通告将被重发的时间间隔。当路由器向其邻居发送链路状态通告（LSA）时，该 LSA 会一直保留到收到确认为止。如果未及时收到确认（请参阅 transmit-delay），路由器将尝试重传该 LSA。</ArgTableRow>
<ArgTableRow arg="transmit-delay" typ="time">链路状态传输延迟是指在该接口上传输链路状态更新数据包所需的估计时间。</ArgTableRow>
<ArgTableRow arg="hello-interval" typ="time">路由器在此接口上发送 **HELLO** 数据包的时间间隔。该间隔越小，检测到拓扑变化的速度越快；代价是 OSPF 协议流量增加。特定网络上所有路由器的该值必须相同，否则它们之间无法形成邻接关系。</ArgTableRow>
<ArgTableRow arg="dead-interval" typ="time">指定将邻居声明为失效的间隔时间。该间隔通过 hello 数据包通告。在特定网络上，所有路由器的该值必须相同，否则它们之间无法形成邻接关系。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">
路由器优先级。用于确定广播网络中的指定路由器。优先级值最高的路由器优先。优先级值为 0 表示该路由器完全不具备成为指定路由器或备份指定路由器的资格。
默认值为 128。如果曾为 DR/BDR 选举设置严格的优先级，请注意这一点。
</ArgTableRow>
<ArgTableRow arg="cost" typ="num">接口开销以链路状态度量值表示。</ArgTableRow>
<ArgTableRow arg="passive" typ="switch">如果启用，则路由器不会在匹配的接口上发送或接收 OSPF 流量。</ArgTableRow>
<ArgTableRow arg="auth" typ="enum (simple | md5 | sha1 | sha256 | sha384 | sha512)" unset="1">
指定 OSPF 协议消息的认证方式。
- `simple` - 明文认证。
- `md5` - 带密钥的 Message Digest 5 认证。
- `sha*` - HMAC-SHA 认证 RFC5709。
如果未设置该参数，则不使用认证。
</ArgTableRow>
<ArgTableRow arg="auth-key" typ="string" unset="1">用于认证的密钥，同一网段内所有邻居的该密钥必须保持一致。</ArgTableRow>
<ArgTableRow arg="auth-id" typ="num" unset="1">key id 用于计算消息摘要（在启用 MD5 或 SHA 认证时使用）。该值应与同一区域内的所有 OSPF 路由器保持一致。</ArgTableRow>
<ArgTableRow arg="use-bfd" typ="bool" unset="1"></ArgTableRow>
</ArgTable>
