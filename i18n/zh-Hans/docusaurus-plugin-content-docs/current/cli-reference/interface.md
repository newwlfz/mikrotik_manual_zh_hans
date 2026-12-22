---
sidebar_key: "cli-reference/interface"
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface {#interface}
**类型：** 目录
带计数器和状态的接口列表。每个接口行统计自身的数据包和字节数；以 `fp` 开头的数值表示该流量中 Fast Path 所占的比例（由 CPU 精简转发的流量；硬件卸载的流量不计入其中），`tx-queue-drop` 统计因接口队列而丢弃的数据包数。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic（自动创建）</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="R" typ="running">running</ArgTableRow>
<ArgTableRow arg="S" typ="slave">slave（网桥或 bond 的成员）</ArgTableRow>
<ArgTableRow arg="P" typ="passthrough">passthrough</ArgTableRow>
<ArgTableRow arg="w" typ="power-limited">power-limited（在 PoE-out 板上功率预算生效）</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">Configured MTU: the IP (Layer-3) MTU, the largest IP packet the interface sends without fragmentation. See [RouterOS 中的 MTU](../hardware/mtu-in-routeros.md).</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num">配置的二层 MTU：接口发送的不含 MAC 头的最大帧。VLAN 接口的 L2MTU 比其父接口低 4 字节。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string">接口的出厂名称</ArgTableRow>
<ArgTableRow arg="type" typ="string">接口类型</ArgTableRow>
<ArgTableRow arg="actual-mtu" typ="num">生效的 MTU（硬件/驱动程序协商）</ArgTableRow>
<ArgTableRow arg="max-l2mtu" typ="num">硬件/驱动程序支持的最大二层 MTU。同一设备的不同端口可能有所不同（在 CCR2116 上，ether13 支持 9586，其他端口支持 9570）。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">接口所绑定的 VRF（主路由表留空）</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">接口的 MAC 地址</ArgTableRow>
<ArgTableRow arg="last-link-down-time" typ="date">链路最后一次断开的时间</ArgTableRow>
<ArgTableRow arg="last-link-up-time" typ="date">链路上次连通的时间</ArgTableRow>
<ArgTableRow arg="link-downs" typ="num">链路断开的次数</ArgTableRow>
<ArgTableRow arg="rx-byte" typ="num">接收字节数</ArgTableRow>
<ArgTableRow arg="tx-byte" typ="num">发送字节数</ArgTableRow>
<ArgTableRow arg="rx-packet" typ="num">接收的数据包</ArgTableRow>
<ArgTableRow arg="tx-packet" typ="num">发送的数据包</ArgTableRow>
<ArgTableRow arg="rx-drop" typ="num">接收并丢弃的数据包</ArgTableRow>
<ArgTableRow arg="tx-drop" typ="num">传输期间丢弃的数据包</ArgTableRow>
<ArgTableRow arg="tx-queue-drop" typ="num">被接口队列丢弃的数据包（拥塞信号）</ArgTableRow>
<ArgTableRow arg="rx-error" typ="num">接收帧损坏</ArgTableRow>
<ArgTableRow arg="tx-error" typ="num">传输错误</ArgTableRow>
<ArgTableRow arg="fp-rx-byte" typ="num">通过 Fast Path 接收的字节数</ArgTableRow>
<ArgTableRow arg="fp-tx-byte" typ="num">通过 Fast Path 传输的字节数</ArgTableRow>
<ArgTableRow arg="fp-rx-packet" typ="num">通过 Fast Path 接收的数据包数</ArgTableRow>
<ArgTableRow arg="fp-tx-packet" typ="num">通过 Fast Path 发送的数据包数</ArgTableRow>
<ArgTableRow arg="fp-rps-drop" typ="num">在接收数据包引导路径中丢弃的数据包数</ArgTableRow>
</ArgTable>
