---
title: "文档更新 - 2026 年 9 月 29 日"
date: 2026-09-29T00:00:00.000Z
slug: /changelog-2026-09-29
source: https://manual.mikrotik.com/changelog/changelog-2026-09-29
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 9 月 29 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 9 月 29 日的文档变更摘要。

## 系统 {#system}

-   **[时钟](/docs/system-information-and-utilities/clock)**：已重写并在 RouterOS 7.26 上验证。该页面现在涵盖时间源（NTP 客户端、带 `update-time` 的 MikroTik 云、GPS、手动）、已命名和检测到的时区，以及手动夏令时。新增故障排除列表，涉及 1970 年日期、错误检测到的时区，以及重启后或设置日期后时钟相差一小时。更正：当 `time-zone-autodetect` 开启时，手动设置的时区会在下次启动后被替换，而不是立即替换；`dst-start`/`dst-end` 中省略的日期或时间部分会被重置，而不是保留。另更正：日期和时间需使用单独的命令分别设置；可接受的最新日期为 2038-01-19 03:14:07 UTC，之后的日期会被忽略。
    
-   **[Fetch](/docs/system-information-and-utilities/fetch)**：已重写，每个示例均在两台路由器之间以及针对记录每次请求的服务器进行了测试：
    
    -   FTP 和 SFTP 下载与上传、URL 格式，以及通过 `/ip/tftp` 使用 TFTP。
    -   使用 `check-certificate=yes` 进行证书检查（默认关闭），涵盖主机名、内置信任存储和时钟。
    -   新任务：通过 SFTP 上传备份、安全地下载并导入脚本，以及发送 JSON webhook 通知。
    -   更正：重定向计数（默认允许两次重定向）、`output=user`（64512 字节）和 `user-with-headers`（20480 字节）的大小限制，以及旧的 4 KB 文件限制（最大 60000 字节的文件可正常工作）。
    -   脚本示例现在会处理末尾换行符和失败请求。
-   **[TFTP](/docs/system-information-and-utilities/tftp)**：已按任务重写，每个示例均针对 TFTP 客户端运行：提供文件夹、每个请求提供一个文件、一个文件对应两个名称、接受上传和拒绝请求。新增：包含客户端错误码和 `tftp` 日志主题的故障排除列表、规则匹配方式（正则表达式、锚点、控制台中的 `\$`），以及有关块大小、流水线和超过 65535 个块的文件的技术细节。更正：`read-only` 默认为 `yes`，`ip-addresses` 为可选，服务器随第一条规则启动，并且旧的 `(aaa.bin)|(bbb.bin)` 示例匹配的名称远多于预期。一条警告说明了如何编写仅匹配所提供文件名的规则。
    
-   **[服务](/docs/system-information-and-utilities/services)**：API 示例现在使用 `available-from`，而不是已弃用的 `address`，输出在 RouterOS 7.26 上捕获。
    

## 防火墙与 QoS {#firewall--qos}

-   **[DDoS protection](/docs/firewall-and-quality-of-service/user-guides/ddos-protection)**：使用另一台路由器作为攻击方和服务器进行了测试。检测在默认配置的 forward 链中生效。但对于端口转发的服务，raw drop 规则从未匹配，因为它在目的 NAT 之前看到的是路由器的公网地址。该页面现已增加一条 forward 链规则，在 NAT 之后丢弃检测到的地址对，并在检查命令中显示其计数器。

## 诊断和监控 {#diagnostics--monitoring}

-   **[数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)**：围绕捕获到文件以供 Wireshark 使用、实时查看数据包、在控制台读取捕获内容以及通过 TZSP 流式传输到 Wireshark 进行重写，相关输出在 RouterOS 7.26 上捕获。现已测试并说明：传给 `start` 或 `quick` 的过滤器会在该次运行中替换已保存的过滤器；不同过滤器始终会组合生效；`memory-scroll` 保留最新或最早的数据包；嗅探器运行时会禁用 fast path 和 FastTrack；嗅探器所看到的 NAT 和 VLAN 标签；以及 `filter-stream=yes` 在使用流式传输服务器时也会隐藏 ICMP。已更正：`filter-stream` 默认为 `no`，旧页面的文件大小警告写错了参数。
-   **[图表](/docs/diagnostics-monitoring-and-troubleshooting/graphing)**：重写后包含接口和资源图表、按客户划分的队列图表及 PPPoE 用户的任务，并使用一台 PC、第二台路由器和一次 PPPoE 会话进行了测试。新增内容：图表无需登录；谁可以查看哪个图表；`allow-target` 如何通过子网或接口目标公开队列（包括每个动态 PPP 队列）；如何向客户隐藏 WebFig；对于接口和队列，`In` 和 `Out` 分别表示什么；以及 `store-on-disk` 在重启后保留哪些内容。已移除：图表对应的 WebFig 菜单项，该菜单项已不存在。

## 开发者指南 {#developer-guides}

-   **[REST API](/docs/developer-guides/rest-api)**：路由器到路由器的 `/tool/fetch` 示例现在会说明调用方路由器尚未导入 CA 证书时显示的错误（`no trusted CA certificate found`）。

## CLI 参考 {#cli-reference}

-   **[/system/clock](/docs/cli-reference/system/clock)、[/system/clock/manual](/docs/cli-reference/system/clock/manual)**：所有描述均已更正：包括启动时和重新启用时的自动检测、日期限制、`get gmt-offset` 返回秒数，以及 `dst-start` 和 `dst-end` 中省略部分的重置方式。
-   **[/tool/fetch](/docs/cli-reference/tool/fetch)**：已根据 fetch 发送的请求核对全部 35 行：
    -   标头字段语法，以及 POST 数据的默认内容类型。
    -   基本身份验证，以及 FTP 的 `anonymous` 登录。
    -   压缩、各模式的默认端口和默认文件名。
    -   `check-certificate` 的取值和错误。
    -   结果限制，以及 `downloaded` 和 `total` 的 KiB 舍入。
-   **[/ip/tftp](/docs/cli-reference/ip/tftp)、[/ip/tftp/settings](/docs/cli-reference/ip/tftp/settings)**：所有行均根据实验室测试加以说明，包括 `req-filename` 的匹配方式、`real-filename` 提供的内容、`read-only` 的默认值、超过 65535 个块后的回绕以及可接受的块大小。
-   **[/tool/sniffer](/docs/cli-reference/tool/sniffer)**：全部九个菜单均已说明（settings、`start`、`stop`、`save`、`quick`，以及 `packet`、`protocol`、`host` 和 `connection` 视图）。IP 和 MAC 协议列表再次完整，并包含从路由器读回的 EtherType 编号。
-   **[/tool/graphing](/docs/cli-reference/tool/graphing)**：设置以及 `interface`、`queue` 和 `resource` 规则均已完整说明，包括默认值、访问规则和每个图表的 `In`/`Out` 方向。
