---
sidebar_key: "cli-reference/system/ptp"
title: "ptp"
source: https://manual.mikrotik.com/docs/cli-reference/system/ptp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/ptp
**Conditions:** !smips
**系统能力：** ptp
**类型：** Directory
PTP（IEEE 1588-2008，PTPv2）实例配置。每个条目为一个 PTP 配置文件实例；端口通过 [`/system/ptp/port`](./ptp/port.md) 加入该实例。仅特定交换机/路由器硬件支持（请参阅 [Precision Time Protocol](../../system-information-and-utilities/precision-time-protocol.md) 指南）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">非活动；`about` 属性会说明原因（例如 `no ports added`、`ports are not running`）</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">PTP 配置文件实例的名称</ArgTableRow>
<ArgTableRow arg="priority1" typ="enum (auto) { auto:0 }">主时钟选举的第一个值；数值越小越优先。范围 0-255，或 `auto`。设为 `auto` 时，采用所选配置文件的值（802.1AS：246，其他配置文件：128）。G.8275.1 要求使用 `auto`，RouterOS 会拒绝其他任何值</ArgTableRow>
<ArgTableRow arg="priority2" typ="enum (auto)">主时钟选举的第二个值，用于平局判定。范围 0-255，或 `auto`。设为 `auto` 时，采用所选配置文件的值（802.1AS：248，其他配置文件：128）。所有配置文件均接受该值</ArgTableRow>
<ArgTableRow arg="delay-mode" typ="enum (auto | e2e | p2p)">延迟测量机制：`e2e`（请求-响应）或 `p2p`（对等延迟）。使用 `auto` 时，采用配置文件默认值（802.1AS：p2p，其他配置文件：e2e）。802.1AS 仅接受 `auto`，RouterOS 会拒绝其他任何值</ArgTableRow>
<ArgTableRow arg="transport" typ="enum (auto | ipv4 | l2-non-forwardable | l2-forwardable)">PTP 消息使用的传输方式：`ipv4`（PTP 主消息使用组播 224.0.1.129，对等延迟消息使用组播 224.0.0.107）、`l2-forwardable`（组播 MAC 01-1B-19-00-00-00，可由不感知 PTP 的网桥转发）或 `l2-non-forwardable`（01-80-C2-00-00-0E，合规网桥不会转发）。使用 `auto` 时，采用配置文件默认值（802.1AS 和 G.8275.1 使用 `l2-non-forwardable`；AES67、SMPTE 和默认配置文件使用 `ipv4`）。G.8275.1 仅接受二层模式，`ipv4` 会被拒绝。802.1AS 仅接受 `auto`，RouterOS 会拒绝其他任何值</ArgTableRow>
<ArgTableRow arg="profile" typ="enum (default | 802.1as | g8275.1 | aes67 | smpte-2059)">工作配置文件：`default`（普通 PTPv2）、`802.1as`（AVB/TSN，IEEE 802.1AS-2020）、`aes67`（IP 音频）、`g8275.1`（电信频率和相位）、`smpte-2059`（专业广播）。该配置文件还会预设 domain、priority1/2、transport 和 delay-mode 的 auto 值</ArgTableRow>
<ArgTableRow arg="domain" typ="enum (auto)">PTP 域编号，用于区分同一网络上的独立 PTP 实例。范围为 0-127，或 `auto`。各配置文件允许的范围不同（大多数为 0-127，G.8275.1 为 24-43）。使用 `auto` 时，采用配置文件默认值（默认配置文件/AES67：0，G.8275.1：24，SMPTE：127）</ArgTableRow>
<ArgTableRow arg="ptp-mode" typ="enum (ordinary-clock | transparent-clock)">实例的时钟模式：普通时钟（终端设备；grandmaster 或 slave）或透明时钟（测量并转发驻留时间，但不充当终端设备）。透明时钟模式为 E2E，需要 RouterOS 7.27 或更高版本，且仅在支持该模式的设备上工作，详情请参阅 [Precision Time Protocol](../../system-information-and-utilities/precision-time-protocol.md#supported-devices) 页面的“支持的设备”。</ArgTableRow>
</ArgTable>
