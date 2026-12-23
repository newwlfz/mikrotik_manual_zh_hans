---
sidebar_key: "cli-reference/routing/ospf/interface"
sidebar_position: 4
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/ospf/interface 
**类型：** Directory

OSPF 接口。路由器根据[接口模板](/docs/cli-reference/routing/ospf/interface-template)创建动态条目。虚拟链路在此处通过 `type=virtual-link` 手动添加，请参阅[区域和虚拟链路](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" unset="1">此 OSPF 接口所运行的接口。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=4i)" unset="1">接口的地址，后接 `%` 和接口名称。</ArgTableRow>
<ArgTableRow arg="area" typ="enum">此接口所属的 OSPF 区域。</ArgTableRow>
<ArgTableRow arg="instance-id" typ="num" unset="1">Default: 0.</ArgTableRow>
<ArgTableRow arg="type" typ="enum (broadcast | nbma | ptp | ptp-unnumbered | ptmp | ptmp-broadcast | virtual-link)">
此接口上的 OSPF 网络类型。如果不存在接口配置，则在 PtP 接口上默认网络类型为 `ptp`，在其他所有接口上为 `broadcast`。
- `broadcast` - 适用于以太网及其他支持多播的链路层的网络类型。选举指定路由器。
- `nbma` - 非广播多路访问。协议数据包发送到每个邻居的单播地址。需要在两端手动配置邻居，使用 [`/routing/ospf/static-neighbor`](/docs/cli-reference/routing/ospf/static-neighbor) 条目。选举指定路由器。
- `ptp` - 适用于仅由两个节点组成的网络。不选举指定路由器。
- `ptmp` - 点到多点。协议数据包发送到每个邻居的单播地址，因此必须在两端使用 [`/routing/ospf/static-neighbor`](/docs/cli-reference/routing/ospf/static-neighbor) 条目配置邻居。不选举指定路由器。适用于 `broadcast` 模式效果不够理想的无线网络。
- `ptmp-broadcast` - 通过多播 Hello 数据包发现邻居的点到多点。不选举指定路由器。接口状态显示为 `ptp`。
- `ptp-unnumbered` - 工作方式与 `ptp` 相同，区别在于远端邻居没有与特定 PTP 接口关联的 IP 地址。例如，在 Cisco 设备上使用 IP unnumbered 的情况。
- `virtual-link` - 用于虚拟链路的接口。在两台路由器上使用 `vlink-transit-area` 和 `vlink-neighbor-id` 在此菜单中添加。路由器需要骨干区域。
</ArgTableRow>
<ArgTableRow arg="auth" typ="enum (simple | md5 | sha1 | sha256 | sha384 | sha512)" unset="1">
指定 OSPF 协议消息的认证方法。
- `simple` - 明文认证。
- `md5` - 带密钥的 Message Digest 5 认证。
- `sha*` - HMAC-SHA 认证 RFC5709。
如果未设置该参数，则不使用认证。双方邻居必须使用相同的认证类型、密钥和 `auth-id`。如果只有一侧使用认证，日志会显示 `message has no authentication`。
</ArgTableRow>
<ArgTableRow arg="auth-key" typ="string" unset="1">用于身份验证的密钥应在该网段的所有邻居上保持一致。print 输出中不显示该密钥。</ArgTableRow>
<ArgTableRow arg="auth-id" typ="num" unset="1">密钥 ID 用于计算消息摘要（在启用 MD5 或 SHA 身份验证时使用）。该值必须在网段内所有 OSPF 路由器上保持一致。如果 `auth-id` 不同，则不会形成邻接关系，日志中会显示 `authentication failed from <ip> wrong SA ID`。</ArgTableRow>
<ArgTableRow arg="cost" typ="num">接口开销以链路状态度量值表示。该开销仅适用于离开此接口的流量：只更改一端的开销，仅会改变该方向路由的度量值。开销是固定的，不由链路速度推导得出。默认值：1。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">路由器优先级。用于确定广播和 NBMA 网络上的指定路由器（DR）和备份指定路由器（BDR）。优先级值最高的路由器优先。选举是非抢占式的：后来启动的优先级更高的路由器不会接管当前 DR。优先级值 0 表示该路由器完全无资格成为指定路由器或备份指定路由器，且接口状态显示 `dr-other`。详情请参阅[邻居关系](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship)。默认值：128。</ArgTableRow>
<ArgTableRow arg="passive" typ="switch">如果启用，路由器在匹配的接口上不发送 Hello 数据包，也不在那里建立邻接关系，但仍通告该接口前缀。接口状态显示 `passive`。</ArgTableRow>
<ArgTableRow arg="use-bfd" typ="bool" unset="1">是否对此接口上的邻居使用 BFD。BFD 需要一条允许该接口的 [`/routing/bfd/configuration`](/docs/cli-reference/routing/bfd/configuration) 条目。若没有，BFD 会话保持非活动状态，并带有注释 `BFD forbidden for interface`。如果未设置，则不使用 BFD。</ArgTableRow>
<ArgTableRow arg="retransmit-interval" typ="time">丢失的链路状态通告将在此时间间隔后重新发送。当路由器向邻居发送链路状态通告（LSA）时，该 LSA 会一直保留，直到收到确认。如果未及时收到确认（参见 `transmit-delay`），路由器将尝试重传该 LSA。默认值：5s。</ArgTableRow>
<ArgTableRow arg="transmit-delay" typ="time">链路状态传输延迟是指在该接口上传输链路状态更新数据包所需的估计时间。默认值：1s。</ArgTableRow>
<ArgTableRow arg="hello-interval" typ="time">路由器在该接口上发送 **HELLO** 数据包的时间间隔。该间隔越小，拓扑变化被检测到的速度越快，但代价是 OSPF 协议流量增加。对于特定网络上的所有路由器，该值必须相同，否则它们之间无法建立邻接关系。默认值：10s。</ArgTableRow>
<ArgTableRow arg="dead-interval" typ="time">指定邻居被判定为失效之前的时间间隔。该间隔会在 hello 数据包中通告。对于特定网络上的所有路由器，该值必须相同，否则它们之间无法建立邻接关系。默认值：40s。</ArgTableRow>
<ArgTableRow arg="vlink-transit-area" typ="enum" unset="1">两台路由器共同拥有的非骨干区域，虚拟链路将建立在该区域之上。虚拟链路不能通过末节区域建立。</ArgTableRow>
<ArgTableRow arg="vlink-neighbor-id" typ="ipAddr" unset="1">指定应通过虚拟链路连接的邻居的 **router-id**。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (down | loopback | ptp | passive | waiting | standby | dr-other | bdr | dr)">当前接口状态。常见值：`waiting`（在广播或 NBMA 网络上接口启用后、DR 选举前等待失效间隔期间）、`dr`、`bdr`、`dr-other`（广播和 NBMA 网络）、`ptp`（点对点类型、`ptmp-broadcast` 和虚链路）和 `passive`（`passive` 接口）。</ArgTableRow>
<ArgTableRow arg="dr" typ="ipAddr">广播和 NBMA 网络上的指定路由器：OSPFv2 为其接口地址，OSPFv3 为其 Router ID。</ArgTableRow>
<ArgTableRow arg="bdr" typ="ipAddr">广播和 NBMA 网络上的备份指定路由器：OSPFv2 为其接口地址，OSPFv3 为其 Router ID。</ArgTableRow>
<ArgTableRow arg="vlink-remote-address" typ="address (flags=46)">对于虚链路，为远端地址，通过传输区域获知。</ArgTableRow>
</ArgTable>
