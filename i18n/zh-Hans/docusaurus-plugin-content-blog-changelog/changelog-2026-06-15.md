---
title: "文档更新 - 2026 年 6 月 15 日"
date: 2026-06-15T00:00:00.000Z
slug: /changelog-2026-06-15
source: https://manual.mikrotik.com/changelog/changelog-2026-06-15
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 6 月 15 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 6 月 15 日文档变更摘要。

## 认证和 AAA {#authentication--aaa}

-   **[Certificates](/docs/authentication-authorization-accounting/certificates)**：澄清了证书属性的说明——`digest-algorithm` 现描述为用于对证书签名的哈希算法，`invalid-before`/`invalid-after` 描述为有效期的开始和到期日期；同时更正了 `key-usage` 值的格式。这是 dot1x、PPP AAA、RADIUS 和 User Manager 页面更广泛措辞修正的一部分。
-   **[HotSpot Customisation](/docs/authentication-authorization-accounting/hotspot-captive-portal/hotspot-customisation)**：对 HotSpot 自定义指南的小幅更正。

## 桥接与交换 {#bridging--switching}

-   **[无法升级 SwOS](/docs/bridging-and-switching/swos/troubleshooting)**：新增故障排查指南，涵盖 SwOS 升级失败后的恢复。包括针对仅运行 SwOS 的设备（CSS106、CSS326、CSS610）使用硬件复位启动到备份固件的分步操作步骤，以及针对双启动设备（CRS3xx）的串口控制台恢复、通过 `/system swos upgrade` 执行 RouterOS CLI 升级，以及 RouterOS 7.17+ 中的 device-mode 限制。
-   **[CRS1xx/2xx 系列交换机](/docs/bridging-and-switching/user-guides/crs1xx-2xx-series-switches-examples)**：更正单播 FDB 容量的表述（最多 16k 个 MAC 条目）和巨型帧数值。相关修正涉及 L3 Hardware Offloading（默认值、`lpm-usage` 的表述）、MACsec 示例和 VLAN（`disabled` 属性说明）页面。
-   **[网桥和交换案例研究](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)**：展开 SDVoE 缩写（Software Defined Video over Ethernet），并更正 IGMP/MLD snooping 及相关案例示例中的 VLAN 优先级数值。

## 容器 {#containers}

-   **[Container 应用](/docs/containers/apps/available-apps)**：更正可用应用列表中若干应用的描述（conduit、mediamanager、prowlarr、webtop），并明确 `network-outgoing-access` 参数——设为 `no` 时会创建一条 mangle drop 规则。对 HAProxy、Home Assistant、Matrix Synapse、Mosquitto、ThingsBoard 和 FreeRADIUS 示例进行了小幅格式修正。
-   **[Mosquitto MQTT 服务器](/docs/containers/user-guides/container-mosquitto-mqtt-server)**：修复了失效的 Firewall 文档链接。

## 物联网 {#internet-of-things}

-   **[The Things Stack](/docs/internet-of-things/lora/user-guides/the-things-stack)**：新增网关注册步骤，涵盖传统 UDP 场景和现代 LNS/CUPS（LoRa Basics Station）场景，包括相应的 RouterOS 配置，以及关于为 `lora` 服务使用内置信任存储的说明。

## 无线 {#wireless}

-   **[Wireless](/docs/wireless)**：按产品/技术系列重新组织 Wireless 章节——划分出独立的 Wi-Fi 6/6E (802.11ax)、Wi-Fi 5 (802.11ac) 和 802.11 a/b/g/n 区域——在概览页面加入设备路由指南，统一章节简介，添加入门链接，建立双向 CAPsMAN 交叉引用，并移除过时的版本说明。
-   **[Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac)**：新增警告，说明 `wifi-qcom-ac` 驱动占用资源较多，建议 802.11ac 设备使用原有的轻量级 `wireless` 驱动。
