---
sidebar_key: "cli-reference/ipv6/address"
sidebar_position: 1
title: "address"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/address
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/address 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="G" typ="global">global</ArgTableRow>
<ArgTableRow arg="L" typ="link-local">link-local</ArgTableRow>
<ArgTableRow arg="S" typ="slave">该地址是否属于某个接口，且该接口为另一主接口的从端口。</ArgTableRow>
<ArgTableRow arg="d" typ="deprecated">deprecated</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="composite { address: ip6Addr
, netmask: [ num [ .. 128]]
 }">
IPv6 地址。如果指定了 `from-pool` 参数，地址也可以从地址池中构建。
例如，如果将地址设置为 `::1/64`，则地址将按如下方式构建：`<prefix_from_pool>::1/64`
</ArgTableRow>
<ArgTableRow arg="from-pool" typ="enum">用于构造 IPv6 地址的地址池名称，前缀取自该地址池，地址的最后一部分取自 address 属性。</ArgTableRow>
<ArgTableRow arg="from-pool-policy" typ="enum (recommended | strict | without-acquire)">
指定在设置了 `from-pool` 参数时如何从池中获取前缀。
- `recommended` 选项将使用 `address` 作为后缀；如果提供了 subnet-id，则使用 **subnet-id**。
- `strict` 将 **address** 用作严格后缀。
- `without-acquire` 不会从池中分配前缀，并允许其他服务使用完全相同的前缀。`without-acquire` 选项主要用于在路由器上创建 SLAAC 地址，同时该路由器又是为同一子网中的客户端提供地址的 DHCPv6 server。
</ArgTableRow>

<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">指定配置 IPv6 地址的接口。可以从路由器上可用的接口池中选择。</ArgTableRow>
<ArgTableRow arg="eui-64" typ="bool">是否计算 EUI-64 地址并将其用作 IPv6 地址的后 64 位。</ArgTableRow>
<ArgTableRow arg="advertise" typ="bool">是否启用无状态地址配置。该地址的前缀会通过 ICMPv6 协议自动向主机通告三次。对于前缀长度为 64 的地址，该选项默认启用。如果地址被删除或更改，则会通过 ICMPv6 协议自动向主机通告旧前缀三次，并将生存时间设置为 `0s`，从而使旧前缀被弃用。</ArgTableRow>
<ArgTableRow arg="no-dad" typ="bool">如果启用（yes），则禁用接口上 IPv6 地址的重复地址检测（DAD）。在需要为设备分配静态 IPv6 地址并避免 DAD 引起延迟的场景中，该选项很有用。</ArgTableRow>
<ArgTableRow arg="auto-link-local" typ="bool">
控制添加手动链路本地地址时，自动生成的链路本地地址是否保留在接口上。默认值：`yes`。
- `yes` - 在自动生成的地址之外，再添加手动链路本地地址。
- `no` - 使用手动链路本地地址替代自动生成的地址。删除手动地址后，将恢复自动生成的地址。
该属性会显示在每个 IPv6 地址上，但只有手动链路本地（`fe80::/64`）地址会使用它。在全局地址或唯一本地地址上设置为 `no` 会失败，并提示“selected address is not link local”。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-interface" typ="iface_enum">设置该地址的实际接口。例如，如果地址配置在以太网接口上，且该以太网接口已加入网桥，则实际接口为网桥，而不是以太网接口。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">指示该 IP 地址与哪个 VRF 关联。</ArgTableRow>
<ArgTableRow arg="valid" typ="alt { valid: enum (forever) { forever:-1 }
, valid: time
 }"></ArgTableRow>
<ArgTableRow arg="preferred" typ="alt { preferred: enum (forever) { forever:-1 }
, preferred: time
 }"></ArgTableRow>
</ArgTable>
