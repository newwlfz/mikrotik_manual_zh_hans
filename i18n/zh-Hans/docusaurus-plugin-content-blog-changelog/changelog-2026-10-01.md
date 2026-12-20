---
title: "文档更新 - 2026 年 10 月 1 日"
date: 2026-10-01T00:00:00.000Z
slug: /changelog-2026-10-01
source: https://manual.mikrotik.com/changelog/changelog-2026-10-01
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 1 日"
---

2026 年 10 月 1 日文档变更摘要。

## 入门 {#getting-started}

-   **[Supout.rif](/docs/getting-started/supout-rif/)**：已重写。修正：该文件是包含编码区段的文本文件，而非二进制文件。新增：文件包含的内容及创建时机、将其写入文件夹、使用 scheduler 在设定时间创建、使用 Files 或 `scp` 下载、崩溃后自动生成的 `autosupout.rif`，以及文件格式。截图现已置于正确的 WinBox 和 WebFig 章节中，并配有替代文本。[RMA 前试用](/docs/hardware/try-before-rma/)现在链接到此处，而非 Resource 页面。

## 存储 {#storage}

-   **[Tmpfs](/docs/storage/tmpfs/)**：已重写并在 RouterOS 7.26 上测试。已更正：tmpfs 是 RouterOS 基础软件包的一部分，不需要 Storage 软件包（SMIPS 设备上不可用）。新增章节：
    
    -   创建 RAM 文件夹，并说明大小含义：十进制单位；是上限而非预留 RAM；未设置 `tmpfs-max-size` 时约为 RAM 的一半；以及总大小检查。
    -   检查文件夹共享了哪些内容：在默认配置启用自动磁盘共享的路由器上（例如 hAP ax²），新文件夹会通过 SMB 共享给无需密码的 `guest` 用户，并通过 DLNA 共享。介绍如何检查，以及如何创建不共享的文件夹或停止共享。
    -   将数据包捕获内容保存在 RAM 中并下载，检查文件夹已满程度（文件夹已满会导致写入失败），调整其大小并删除。
    -   技术细节：重启后该文件夹会重新挂载且为空，tmpfs 无法格式化（块设备请使用 Ramdisk）。
    -   [磁盘](/docs/hardware/disks/) 的“基于 RAM 的文件夹”章节现在链接到此处。
-   **[DLNA 媒体服务器](/docs/storage/dlna/)**：已重写，并使用计算机和另一台路由器作为播放器进行了测试：
    
    -   将 USB 磁盘共享给 LAN 中的电视，并通过 `allowed-ip` 或 `allowed-hostname` 将服务器限制到单个设备（DHCP 主机名，须完全匹配且区分大小写；两者只能设置一个）。有一条说明指出，这些限制不是访问控制。
    -   自动磁盘共享创建的动态服务器（hAP ax² 默认配置会启用该功能）。这些服务器无法编辑，因此在添加受限服务器之前，请关闭该磁盘的媒体共享。
    -   列出哪些文件：仅列出扩展名为小写的媒体文件，视频旁边的 `.srt` 文件会成为其字幕。未设置 `path` 的服务器会共享路由器的整个文件列表。
    -   故障排查和技术细节：SSDP 发现、TCP 端口 2828 上的 HTTP、缩略图，以及服务器为何仅在其自身接口上响应。

## Firewall & QoS

-   **[地址列表](/docs/firewall-and-quality-of-service/firewall/address-lists/)**：已从单个 v6 时代的示例重写为多项任务，每项均按原文导入并在 RouterOS 7.26 上测试：
    -   使用 raw 规则阻止来自地址列表的流量，适用于 IPv4 和 IPv6。
    -   通过动态地址的 DNS 名称允许 SSH 和 WinBox，并将规则放在默认 drop 规则之前，同时警告该规则会开放哪些访问。
    -   阻止探测关闭端口的主机一天，并使用规则会跳过的 `trusted` 列表，因为仅需一个伪造源地址的数据包就足以将其列入列表。
    -   查看、删除、导出和导入条目。`file=` 必须位于 `where` 之前，否则导出内容会打印到终端且不会写入文件。
    -   条目行为：静态和动态条目以及重启后保留的内容、超时（最长 `35w3d13h13m56s`，每次新匹配都会重置）、前缀和范围的存储方式，以及 DNS 名称的解析方式。
    -   已更正：以简写形式（如 `203.0.113.1-254`）写入的范围会被存储为 DNS 名称且不匹配任何内容，IPv6 列表不接受范围。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Speed Test](/docs/diagnostics-monitoring-and-troubleshooting/speed-test/)**：已重写，包含两台路由器之间以及针对路由器自身带宽服务器的测试。
    -   前提条件：远程路由器的带宽测试服务器、所属组具有 `test` 和 `winbox` 策略的用户、设备模式，以及两个路由器上的防火墙规则。如果测试路由器上没有规则，其防火墙会丢弃 UDP 下载流量。
    -   新增章节，包含经过测试的、用于通过互联网进行测试的防火墙规则。要限制谁可以运行测试，请使用服务器的 `allowed-addresses4` 和 `allowed-addresses6`：用户的 `address` 设置不会限制带宽测试登录。
    -   一个解释结果行的表格，并对 CPU 警告进行说明。
    -   针对 `authentication failed`、缺少吞吐量或 UDP 行以及设备模式的故障排查。
    -   技术细节：`test-duration` 分为五个部分（默认 10 秒，至少 5 秒）、每秒 20 次 Ping、使用的 TCP 连接和端口。
    -   更正了旧的参数说明。`connection-count` 默认为 20；如果运行测试的路由器的 CPU 核心数超过 20，则为该核心数（在 64 核路由器上测试）。
-   **[Bandwidth test](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test/)**：现在链接到 Speed Test。
-   **[Detect Internet](/docs/diagnostics-monitoring-and-troubleshooting/detect-internet/)**：已重写，其中的状态规则在实验室链路上进行了测试。当路由器到 8.8.8.8 的活动路由经过某接口时，该接口会变为 `wan`；当到 `cloud.mikrotik.com` 的路由也经过该接口，并且云服务器在 UDP 端口 30000 上响应时，该接口会变为 `internet`。移除了“DHCP 会使接口成为 WAN”的旧规则，以及关于它会安装 DHCP 客户端和路由的警告，后者在实验室中并未发生。已验证并保留：一小时的 LAN 锁定，以及仅在链路变化后才返回 `lan`。新增：在默认配置的路由器上捕获的示例、它填充的接口列表及其为何不应属于信任规则、一条说明它不是故障转移健康检查的注释、故障排查和如何将其关闭。
-   **[Watchdog](/docs/diagnostics-monitoring-and-troubleshooting/watchdog/)**：在实验室路由器上有意进行 Ping Watchdog 重启后重写。路由器在 `ping-timeout` 时间内 Ping 该地址六次，如果六次均失败则重启，随后日志会显示 `System rebooted because of ping watchdog timeout`。`no-ping-delay` 现为 `ping-start-after-boot`。新增：一个实际示例、关于重复重启的警告、启动后需要等待多久，以及支持输出设置。
-   **[DNS update](/docs/diagnostics-monitoring-and-troubleshooting/dynamic-dns/)**：Dynamic DNS 页面现在介绍 `/tool/dns-update`，并针对常见情况指向 IP Cloud DDNS 和 Fetch。已针对测试 DNS 服务器进行测试：更新通过 TCP 端口 53 发送，使用 hmac-md5 签名，并替换该名称的 A 记录；`name` 相对于区域；默认 TTL 为一天。新增：前提条件、如何保持名称最新，以及每条错误消息的含义。

## 系统 {#system}

-   **[IP Packing](/docs/system-information-and-utilities/ip-packing/)**：已重写。移除了 v6 风格的发现命令；前提条件现在说明，邻居发现必须在两台路由器的接口上运行。新增：如何通过邻居列表的 `unpack` 字段进行检查，以及它会增加的延迟。警告指出，路由器在打包链路上发起的 TCP 连接会失败。

## CLI Reference

-   **[/disk](/docs/cli-reference/disk/)、[/disk/settings](/docs/cli-reference/disk/settings/)**：`tmpfs-max-size` 说明了单位、默认大小、总大小检查以及在线调整大小。自动共享相关行注明，hAP ax² 的默认配置会启用这些选项。
-   **[/ip/firewall/address-list](/docs/cli-reference/ip/firewall/address-list/)、[/ipv6/firewall/address-list](/docs/cli-reference/ipv6/firewall/address-list/)**：新增简介并修正了部分行。只有恰好为一个前缀的范围才会存储为前缀；带超时的条目为动态状态且不会保存；同时解释了 `dynamic=yes` 和 DNS 名称。
-   **[/ip/firewall/raw](/docs/cli-reference/ip/firewall/raw/) 以及其他 filter、Mangle、raw 和 NAT 表（IPv4 和 IPv6）**：`address-list-timeout` 现在支持时间值（每次新匹配都会重置）、`none-dynamic`（与 `0s` 相同）和 `none-static`。
-   **[/system/sup-output](/docs/cli-reference/system/sup-output/)、[/ip/media](/docs/cli-reference/ip/media/)、[/ip/media/settings](/docs/cli-reference/ip/media/settings/)**：所有行均已描述，包括媒体服务器的默认值、`allowed-ip` 和 `allowed-hostname`，以及 `thumbnails` 的效果。
-   **[/interface/detect-internet](/docs/cli-reference/interface/detect-internet/)、[/interface/detect-internet/state](/docs/cli-reference/interface/detect-internet/state/)、[/system/watchdog](/docs/cli-reference/system/watchdog/)、[/tool/dns-update](/docs/cli-reference/tool/dns-update/)、[/ip/packing](/docs/cli-reference/ip/packing/)**：所有行均已描述，包括默认值和指南页面中经过验证的行为。
-   **[/tool/speed-test](/docs/cli-reference/tool/speed-test/)**：全部 14 行均已描述：`connection-count` 和 `test-duration` 的范围与默认值、测试用户所需的策略、状态值以及结果行。
