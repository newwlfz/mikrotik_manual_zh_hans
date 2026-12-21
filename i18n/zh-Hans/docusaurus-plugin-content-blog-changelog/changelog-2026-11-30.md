---
title: "文档更新 - 2026 年 11 月 30 日"
date: 2026-11-30T00:00:00.000Z
slug: /changelog-2026-11-30
source: https://manual.mikrotik.com/changelog/changelog-2026-11-30
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 11 月 30 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 30 日文档变更摘要

## 桥接与交换 {#bridging--switching}

-   **[Bridge](/docs/bridging-and-switching)**：DHCP snooping 不再禁用快速路径，[数据包流程](/docs/firewall-and-quality-of-service/packet-flow-in-routeros)页面也已相应更新。
-   **[QoS](/docs/bridging-and-switching/quality-of-service)**：说明了无损池份额的实际含义。`auto` 会在有损池和无损池之间平均分配共享缓冲区，且该分配仅在无损流量类别处于活动状态时生效。因此，无损池为一半大小时，显示的是较小的池容量，而非性能回退；`lossless-buffers=100%` 可恢复整个共享池。监控仅列出存在活动流量类别的池。QSFP 子接口共享同一个硬件端口，因此其使用率数值反映的是整个端口的使用情况。
-   **[L3 hardware offloading](/docs/bridging-and-switching/l3-hardware-offloading)、[MACsec](/docs/bridging-and-switching/macsec)、[VXLAN](/docs/bridging-and-switching/vxlan)**：交换机芯片软件包名为 `switch-marvell`，而不是 `prestera-cpss`。

## 诊断和监控 {#diagnostics--monitoring}

-   **[SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp)**：新增 BRIDGE-MIB 小节，涵盖整个已实现的组而不仅是最新对象，列出缺失的组，并将 STP 对象映射到网桥监视器字段。MIKROTIK-MIB 文件仅定义 `1.3.6.1.4.1.14988` 企业树，因此该页面将标准 MIB 指向其 IETF 文档。
-   **[流量生成器](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator)**：`packet-size` 受端口接口的 L2MTU 限制。

## 管理工具 {#management-tools}

-   **[CMR](/docs/management-tools/cmr)**：新增 TLS 和配对凭据、吊销设备以及 `forget`。TLS 从第一个数据包起便携带凭据，且配对在更改密码、禁用配对用户和删除配对用户后仍然有效。`/cmr/device/remove` 会清除已下发的配置，包括 Wi-Fi 网络和密码短语：对已连接设备立即生效，对离线设备在重新连接时生效，且跨重启保持。`forget` 会保留服务器端的批准。新增了关于设备被盗的段落。网络拓扑会显示 Wi-Fi 链路。未使用 `vlan-id` 时，动态 Wi-Fi 接口必须位于发现列表中，且 `include=LAN,dynamic` 在重新下发配置后仍然有效，即使留下了过期的 WiFi 7 MLD 条目。使用 `vlan-id` 时，网桥上的 VLAN 接口需加入发现列表。

## CLI 参考 {#cli-reference}

-   **CLI reference**：根据当前开发分支重新生成，其中显示 `switch-marvell` 而非 `prestera-cpss`，移除了未发布的 syscaps，并将交换机类型呈现为普通枚举。移除 `reset-tr069-config` 后，`tr069-client` 页面已移至扁平布局。

## 硬件 {#hardware}

-   **[ROSE Data Server](/hardware/rose-data-server/)**：添加了预装应用。
-   **[IAQM THC2PV](/hardware/iaqm-thc2pv-w-and-iaqm-thc2pv-g/)**：添加了 FCC 和 ISED 合规性章节。
-   **硬件快速指南**：对图片进行了去重。共享文件夹中的 30 个规范二维码替代了约 3,600 份逐页副本，规范徽标、EAC 和 UA 合规标志、FCC 和 UKCA 徽章以及安全象形图也替代了逐页副本。已重新生成全部 135 份快速指南 PDF。
