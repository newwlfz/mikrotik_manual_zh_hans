---
sidebar_key: "cli-reference/routing/ospf/interface-template"
sidebar_position: 3
title: "interface-template"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/interface-template
captured_at: '2026-12-21T10:04:37.938Z'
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
<ArgTableRow arg="instance-id" typ="num">Default: 0.</ArgTableRow>
<ArgTableRow arg="networks" typ="object { network: address (flags=46/)
 }" unset="1">匹配项。与该区域关联的网络前缀。OSPF 将在所有至少有一个地址落在该范围内的接口上启用。请注意，此检查使用地址的网络前缀（即不是本地地址）。对于点对点接口，这意味着远程端点的地址。</ArgTableRow>
<ArgTableRow arg="prefix-list" typ="enum" unset="1">包含应通告到 v3 接口的网络的地址列表名称。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (broadcast | nbma | ptp | ptp-unnumbered | ptmp | ptmp-broadcast)">
此接口上的 OSPF 网络类型。如果不存在接口配置，则默认网络类型在 PtP 接口上为 `ptp`，在所有其他接口上为 `broadcast`。
- `broadcast` - 适用于以太网和其他支持多播的链路层的网络类型。选举指定路由器。
- `nbma` - 非广播多路访问。协议数据包发送到每个邻居的单播地址。需要在两端手动配置带有 [`/routing/ospf/static-neighbor`](/docs/cli-reference/routing/ospf/static-neighbor) 条目的邻居。选举指定路由器。
- `ptp` - 适用于仅由两个节点组成的网络。不选举指定路由器。
- `ptmp` - 点对多点。协议数据包发送到每个邻居的单播地址，因此必须在两端为邻居配置 [`/routing/ospf/static-neighbor`](/docs/cli-reference/routing/ospf/static-neighbor) 条目。不选举指定路由器。适用于 `broadcast` 模式效果不够理想的无线网络。
- `ptmp-broadcast` - 通过多播 Hello 数据包发现邻居的点对多点。不选举指定路由器。接口状态显示为 `ptp`。
- `ptp-unnumbered` - 与 `ptp` 工作方式相同，区别在于远端邻居没有与特定 PTP 接口关联的 IP 地址。例如，在 Cisco 设备上使用 IP unnumbered 的情况。
</ArgTableRow>
<ArgTableRow arg="retransmit-interval" typ="time">丢失的链路状态通告将在此时间间隔后重新发送。当路由器向邻居发送链路状态通告（LSA）时，该 LSA 会一直保留，直到收到确认。如果未及时收到确认（参见 `transmit-delay`），路由器将尝试重传该 LSA。默认值：5s。</ArgTableRow>
<ArgTableRow arg="transmit-delay" typ="time">链路状态传输延迟是指在该接口上传输链路状态更新数据包所需的估计时间。默认值：1s。</ArgTableRow>
<ArgTableRow arg="hello-interval" typ="time">路由器在该接口上发送 **HELLO** 数据包的时间间隔。该间隔越小，拓扑变化被检测到的速度越快，但代价是 OSPF 协议流量增加。对于特定网络上的所有路由器，该值必须相同，否则它们之间无法建立邻接关系。默认值：10s。</ArgTableRow>
<ArgTableRow arg="dead-interval" typ="time">指定邻居被判定为失效之前的时间间隔。该间隔会在 hello 数据包中通告。对于特定网络上的所有路由器，该值必须相同，否则它们之间无法建立邻接关系。默认值：40s。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">路由器优先级。用于确定广播和 NBMA 网络上的指定路由器（DR）和备份指定路由器（BDR）。优先级值最高的路由器优先。选举是非抢占式的：后来启动的优先级更高的路由器不会接管当前 DR。优先级值 0 表示该路由器完全无资格成为指定路由器或备份指定路由器，且接口状态显示 `dr-other`。详情请参阅[邻居关系](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship)。默认值：128。</ArgTableRow>
<ArgTableRow arg="cost" typ="num">接口开销以链路状态度量值表示。该开销仅适用于离开此接口的流量：只更改一端的开销，仅会改变该方向路由的度量值。开销是固定的，不由链路速度推导得出。默认值：1。</ArgTableRow>
<ArgTableRow arg="passive" typ="switch">如果启用，路由器在匹配的接口上不发送 Hello 数据包，也不在那里建立邻接关系，但仍通告该接口前缀。接口状态显示 `passive`。</ArgTableRow>
<ArgTableRow arg="auth" typ="enum (simple | md5 | sha1 | sha256 | sha384 | sha512)" unset="1">
指定 OSPF 协议消息的认证方法。
- `simple` - 明文认证。
- `md5` - 带密钥的 Message Digest 5 认证。
- `sha*` - HMAC-SHA 认证 RFC5709。
如果未设置该参数，则不使用认证。双方邻居必须使用相同的认证类型、密钥和 `auth-id`。如果只有一侧使用认证，日志会显示 `message has no authentication`。
</ArgTableRow>
<ArgTableRow arg="auth-key" typ="string" unset="1">用于身份验证的密钥应在该网段的所有邻居上保持一致。print 输出中不显示该密钥。</ArgTableRow>
<ArgTableRow arg="auth-id" typ="num" unset="1">密钥 ID 用于计算消息摘要（在启用 MD5 或 SHA 身份验证时使用）。该值必须在网段内所有 OSPF 路由器上保持一致。如果 `auth-id` 不同，则不会形成邻接关系，日志中会显示 `authentication failed from <ip> wrong SA ID`。</ArgTableRow>
<ArgTableRow arg="use-bfd" typ="bool" unset="1">是否对此接口上的邻居使用 BFD。BFD 需要一条允许该接口的 [`/routing/bfd/configuration`](/docs/cli-reference/routing/bfd/configuration) 条目。若没有，BFD 会话保持非活动状态，并带有注释 `BFD forbidden for interface`。如果未设置，则不使用 BFD。</ArgTableRow>
</ArgTable>
