---
title: "文档更新 - 2026 年 9 月 30 日"
date: 2026-09-30T00:00:00.000Z
slug: /changelog-2026-09-30
source: https://manual.mikrotik.com/changelog/changelog-2026-09-30
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 9 月 30 日"
---

2026 年 9 月 30 日的文档变更摘要。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Ping](/docs/diagnostics-monitoring-and-troubleshooting/ping/)**：围绕读者实际任务重写，所有输出均在 RouterOS 7.26 的三跳测试网络上捕获：
    -   按地址和按名称检查互联网连通性；无法解析的名称会以 `resolve failed` 失败。
    -   状态值表（`timeout`、`net unreachable`、`host unreachable`、`admin prohibited`、`TTL exceeded`、`no route to host`、两个 Don't Fragment 状态和 `echo reply`）及其各自含义。
    -   使用 `do-not-fragment` 查找路径 MTU：哪台路由器应答、为何更大的 Ping 随后立即失败，以及如何通过 MSS clamping 修复。
    -   从 LAN 地址发起 Ping 以测试 IPsec 隧道、从 VRF 发起 Ping，以及在策略路由表中结合 `src-address` 和路由规则进行 Ping。
    -   使用 ARP Ping 和 ND Ping 访问丢弃 ICMP 的主机，使用 `ff02::1` 发现 IPv6 主机，Ping 一个 MAC 地址，并在脚本中使用 Ping。
    -   已更正：`size` 是包含头部的整个 IP 数据包（因此 `size=1500` 相当于 Windows 上的 `ping -l 1472`），晚于 `interval` 到达的回复计为超时，并且 WinBox 4 和 WebFig 使用路由器的 DNS 解析名称（仅 WinBox 3 使用计算机的 DNS）。
-   **[Traceroute](/docs/diagnostics-monitoring-and-troubleshooting/traceroute/)**：从两跳示例重写为解读跟踪结果的指南。说明各列以及 RouterOS 执行跟踪的方式（ICMP 探测、最多 30 跳、重复轮次并统计逐跳信息）。新增故障排查案例，每个案例均附捕获输出：停止应答的跳、拒绝流量的路由器（状态列中为 `network unreachable`、`host unreachable` 和 `packet filtered`）、路由环路、某一跳出现丢包但并非路径丢包，以及往返时间不断上升。另新增：使用 `use-dns` 显示主机名、使用 `do-not-fragment` 查找 MTU 较小的跳，以及从 VRF 或选定源地址进行跟踪。
-   **[Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch/)**：已重写，说明输出的含义，并在 RouterOS 7.26 上使用已知大小和速率的流量进行了测试。每一行代表一个流。`SRC-ADDRESS` 始终是被监视接口的远端，因此在 LAN 网桥上，`TX` 是主机下载的内容，`RX` 是主机上传的内容。新增任务及捕获输出：找出占用带宽的主机、监视某个协议或端口、检查 VLAN 标签和 DSCP 标记（仅在一个方向标记的流会显示为两行）、查看被防火墙丢弃的流量，以及查看哪个 CPU 处理某个流。已更正：`port` 只接受一个端口（旧的 `port=80,443` 示例会失败），并且运行 Torch 时 IP fast path 和 FastTrack 处于关闭状态。
-   **[IP Scan](/docs/diagnostics-monitoring-and-troubleshooting/ip-scan/)**：围绕任务重写，输出在 RouterOS 7.26 上捕获：查找 LAN 上的设备、检查地址是否空闲、通过监听接口找出使用未知静态地址的设备（然后使用临时地址访问它），以及扫描远程网络。新增：扫描发送的内容（ARP、Ping、用于获取系统名称的 SNMP 查询、NetBIOS 查询、反向 DNS 查询和一个 BOOTP 请求）。已更正：同时设置 `interface` 和 `address-range` 会扫描该范围，因此删除了旧版关于结果不确定的警告。
-   **[Flood Ping](/docs/diagnostics-monitoring-and-troubleshooting/flood-ping/)**：围绕丢包测试重写。新增：Flood Ping 需要 `traffic-gen` device-mode 功能（否则命令会失败并显示 `not allowed by device-mode`）以及如何启用该功能，并从路由器读取参数限制（每次运行最多 1000 个请求，`size` 为 10 到 1500）。删除了关于发送速率的无法验证的说法和一段旧输出。
-   **[Graphing](/docs/diagnostics-monitoring-and-troubleshooting/graphing/)**：新增了带截图的 WinBox 步骤，用于接口、资源和队列规则以及 Graphing 设置，并将旧版 WinBox 图表截图替换为原生截图。

## 系统 {#system}

-   **[服务](/docs/system-information-and-utilities/services/)**：已重写，围绕路由器监听的内容展开：`/ip/service` 中的动态条目及其对防火墙的意义、一次为多个服务设置 `available-from`（仅含 IPv4 前缀的列表会拒绝 IPv6 客户端），以及 VRF 中的管理服务。协议和端口列表现分为三个表（TCP、UDP、IP 协议），并对照每项功能打开的监听端口进行了核对：
    -   移除了 RouterOS 7 不使用的端口：UDP 上的 MME 和 RSVP。
    -   更正：OpenFlow 连接到其控制器，不进行监听；TCP 端口 20 不是监听端口。
    -   新增：TFTP、OpenVPN、RADIUS 入站、IPsec NAT 穿透、用于 WiFi 的 CAPsMAN、WireGuard 和 ICMPv6。
    -   一条注释说明，IP 防火墙不会阻止 MAC Telnet、MAC WinBox 和 MAC ping，而 `/tool/mac-server` 中的 `allowed-interface-list` 会阻止。
-   **[Wake on LAN](/docs/system-information-and-utilities/wake-on-lan/)**：已重写并加入各项任务，且每个任务均已测试：在 LAN 中唤醒计算机、从网络外部通过 VPN 唤醒、在指定时间唤醒，以及通过脚本在工作日唤醒一组办公计算机。已说明：指定 `interface` 时，RouterOS 会将魔术数据包作为以太网帧从该接口发送；不指定时，则通过默认路由（通常是互联网连接）以 UDP 广播发送，因此务必指定 LAN 接口。
-   **[备注](/docs/system-information-and-utilities/note/)**：已重写，说明备注的显示位置，并逐项测试：在交互式 SSH、Telnet 和 MAC Telnet 登录的横幅之后显示；启用 `show-at-cli-login` 时，还会在 Telnet 登录提示符之前显示，任何连接者均可读取（新增警告）。更正：`sys-note.txt` 文件仅在下一次启动时设置备注。
-   **[身份](/docs/system-information-and-utilities/identity/)**：名称出现的位置（提示符、邻居发现、SNMP 系统名称、DHCP 主机名）、64 个字符的限制，以及更正后的 SNMP 示例：设置名称需要具有写权限的 community，因为 `public` 只能读取。新增关于写 community 权限范围的警告。
-   **[时钟](/docs/system-information-and-utilities/clock/)、[Device-mode](/docs/system-information-and-utilities/device-mode/)、[电子邮件](/docs/system-information-and-utilities/e-mail/)、[Fetch](/docs/system-information-and-utilities/fetch/)、[文件](/docs/system-information-and-utilities/files/)、[身份](/docs/system-information-and-utilities/identity/)、[IP 打包](/docs/system-information-and-utilities/ip-packing/)、[邻居发现](/docs/system-information-and-utilities/neighbor-discovery/)、[备注](/docs/system-information-and-utilities/note/)、[NTP](/docs/system-information-and-utilities/ntp/)、[分区](/docs/system-information-and-utilities/partitions/)、[调度器](/docs/system-information-and-utilities/scheduler/)、[服务](/docs/system-information-and-utilities/services/)、[TFTP](/docs/system-information-and-utilities/tftp/)、[Wake on LAN](/docs/system-information-and-utilities/wake-on-lan/)**：现在每个页面都有一个简短的 WinBox 章节，其中包含用于同一任务的 WinBox 原生窗口的带标注截图。

## 管理工具 {#management-tools}

-   **[MAC server](/docs/management-tools/mac-server/)**：围绕使用 MAC Telnet（或通过 MAC 地址使用 WinBox）连接、使用 MAC 扫描查找路由器，以及仅允许在受信任接口上进行 MAC 访问来重写，并已在两台路由器之间测试。新增并验证：
    -   MAC Telnet 未加密：命令和输出以明文经过链路，但密码不会以明文传输。
    -   IP 防火墙不会阻止 MAC 访问；`allowed-interface-list` 或单个端口上的网桥过滤规则会阻止。
    -   列表中应放入网桥，而不是其端口；`none` 会关闭访问；已建立的会话保持打开状态。
    -   用户的 `address` 设置不适用于 MAC 登录。
    -   已更正：无论其 MAC server 设置如何，MAC 扫描都会列出发送邻居发现的设备，并且关闭 MAC ping 不会影响 ARP ping。
-   **[Quick Set](/docs/management-tools/quick-set/)**：使用带标注的 WinBox 截图进行说明：Home AP Dual 模式的主要区域、网络名称和 Wi-Fi 密码、互联网连接类型以及本地网络设置。

## CLI Reference

-   **[/tool/ping](/docs/cli-reference/tool/ping/)**：现在每行都有其取值范围和默认值，并已通过数据包捕获核实：`size` 表示整个 IP 数据包（IPv4 为 28..65535，IPv6 为 48..65535）、`ttl`（IPv4 为 255，IPv6 的跳数限制为 64）、`interval`、`dscp`、源地址选择、`interface` 以及状态值。
-   **[/tool/traceroute](/docs/cli-reference/tool/traceroute/)**：已描述所有行：探测类型和大小、`max-hops`（30）、`timeout`（1 秒）、`port`（UDP 探测为 33434）、`use-dns`、`vrf`，以及跃点可报告的状态值。
-   **[/tool/mac-server](/docs/cli-reference/tool/mac-server/), [/tool/mac-telnet](/docs/cli-reference/tool/mac-telnet/), [/tool/mac-scan](/docs/cli-reference/tool/mac-scan/)**：已描述所有行和菜单简介：允许的接口列表（默认为 `all`，默认配置将其设置为 `LAN`）、MAC ping、会话列表、客户端的 `interface`，以及 MAC 扫描显示的内容。
-   **[/tool/torch](/docs/cli-reference/tool/torch/)**：已描述全部 24 行：过滤器及其匹配方式、每个 `port` 只能指定一个端口、`cpu=any`，以及 `tx` 和 `rx` 的方向和单位。
-   **[/tool/wol](/docs/cli-reference/tool/wol/), [/tool/ip-scan](/docs/cli-reference/tool/ip-scan/)**：描述了两种 Wake on LAN 数据包形式，以及每个 IP 扫描行及其各列的来源。
-   **[/system/note](/docs/cli-reference/system/note/), [/system/identity](/docs/cli-reference/system/identity/), [/tool/flood-ping](/docs/cli-reference/tool/flood-ping/)**：已描述所有行，包括 Flood Ping 的限制及其 Device-mode 要求。

## 硬件 {#hardware}

-   **[KNOT](/hardware/knot/) 及其他 IoT 产品页面**：每个页面现均提供 A4 PDF 版本，链接位于页面标题下方。
