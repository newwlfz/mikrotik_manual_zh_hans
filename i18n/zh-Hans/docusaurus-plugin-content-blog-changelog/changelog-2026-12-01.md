---
title: "文档更新 - 2026 年 12 月 1 日"
date: 2026-12-01T00:00:00.000Z
slug: /changelog-2026-12-01
source: https://manual.mikrotik.com/changelog/changelog-2026-12-01
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 12 月 1 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 12 月 1 日文档变更摘要。

## Site

-   **末尾斜杠地址**：每个页面的地址现在都以斜杠结尾，这也是 Web 服务器所提供的形式。Canonical 链接、站点地图和所有内部链接均使用带斜杠的形式。如果保留了书签或用于拼接手动地址的脚本，请补上该斜杠。

## 用户指南 {#user-guides}

-   **[路由](/docs/user-guides/routing-and-networking-protocols)**：路由指南已基于实验室路由器重新编写，每个示例均按原样导入并捕获了输出。[OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) 新增了经过验证的配置与故障排查页面，并修正了概念页面。[Moving from v6 to v7](/docs/user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7) 现在展示了当前的 BGP、OSPF、过滤器与 RPKI 语法。

## 防火墙与 QoS {#firewall--qos}

-   **[过滤器](/docs/firewall-and-quality-of-service/firewall/filter)**：在防火墙示例中为非 LAN 接口添加了路由协议，并在 [BFD](/docs/user-guides/routing-and-networking-protocols/unicast/bfd)、[BGP 对等会话](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions) 和 [RIP](/docs/user-guides/routing-and-networking-protocols/unicast/rip) 页面中添加了对应的行。
-   **[QoS](/docs/bridging-and-switching/quality-of-service)**：RoCE 示例现在使用默认的 TX 队列调度，其中流量类别 3 优先于默认类别，CNP 采用严格优先级，ETS 配置行保留为融合网络的可选项。它将 PFC 设为 10% 和 5%，而非 128 和 64 KiB；在队列 3 上保留 ECN 并设置 `wred-threshold=high`，且不手动设置 `egress-rate-queue3`，因为交换机会从链路速率获取该速率。`qos-hw-offloading` 已弃用且始终启用，因此 RoCE、Basic Configuration 和 Dante 示例不再设置它。
-   **[QoS](/docs/bridging-and-switching/quality-of-service)**：`wred-threshold` 是低于队列最大填充量的余量，Marvell 交换芯片通过 WRED 机制标记 ECN，因此在 WRED 本应丢弃数据包的位置，数据包会获得 CE 标记；即使未设置 `wred=yes`，阈值也会决定标记何时开始。在没有 Dynamic Buffers 的芯片上，启用 WRED 或 ECN 会按该余量降低队列的共享上限，因此丢弃或标记会在降低后的上限之上开始，`print usage` 会显示降低后的值。共享上限有最小值，因此在 `shared-buffers` 或 `lossless-buffers` 增大之前，`high` 可能等于 `medium`；而当填充级别只有几个时，所有值都可能映射到同一个级别。
-   **[QoS](/docs/bridging-and-switching/quality-of-service)**：以百分比表示的 PFC 阈值是无损池的占比，而非已被移除的 `shared-poolX-byte-cap` 的占比；PFC 接收端口的出方向速率取自链路速率。WRED 丢弃率在降低后的队列上限加上 `wred-packet-cap` 或 `wred-byte-cap` 时达到 100%，而不是在完整上限处。

## 有线连接 {#wired-connections}

-   **[Ethernet](/docs/wired-connections/ethernet)**：自动协商现已按端口类型分别说明。在 CRS8xx 交换机上，速率达到 25 Gbit/s 及更高的 DAC 端口使用带链路训练的 Clause 73 自动协商：它们会将混合通告解析为最快的共同模式，使用 `fec-mode=auto` 协商 FEC，并且不协商 10 Gbit/s，若需 10 Gbit/s 则两端都必须使用强制模式。该章节涵盖 RJ45 端口、CRS8xx DAC 端口以及其他 SFP 和 QSFP 链路，并附有 CRS804 示例。关于版本的相关说明以及已移除的全双工属性所在行均已删除。

## 管理工具 {#management-tools}

-   **[SSH](/docs/management-tools/ssh)**：记录了 ECDSA 密钥和主机密钥曲线，并包含对应的 `/ip/ssh` 行、用户页面和安全指南。

## 桥接与交换 {#bridging--switching}

-   **[NVIDIA DGX Spark clusters](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark)**：解释了为什么交换机端口保持 1500 的 MTU。硬件卸载网桥仅通过 L2MTU 限制转发的帧，而端口 MTU 适用于交换机路由或自身发送的数据包。

## CLI 参考 {#cli-reference}

-   **[OSPF](/docs/cli-reference/routing/ospf/instance)**：OSPF CLI 参考已根据实验室结果补充完整。

## 硬件 {#hardware}

-   **硬件类别**：每个类别现在都有独立的索引页，可从侧边栏和页面上的类别表访问，因此配件或天线等类别可直接打开，而无需仅通过其产品进入。
-   **硬件快速指南**：CCR2004-16G-2S+PC、g10a 和 CCR2216-1G-12XS-2XQ 指南已针对打印进行更新，并新增了标签占位符。三者的工作温度均已更正：CCR2004-16G-2S+PC 为 −20 °C 起，g10a 为 −40 °C 起，CCR2216-1G-12XS-2XQ 为 −20 °C 起。QG-314、QG-315 和 QG-316 的 A6 快速指南为新增内容。
