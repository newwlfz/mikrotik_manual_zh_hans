---
title: "文档更新 - 2026 年 11 月 2 日"
date: 2026-11-02T00:00:00.000Z
slug: /changelog-2026-11-02
source: https://manual.mikrotik.com/changelog/changelog-2026-11-02
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 2 日"
---

2026 年 11 月 2 日的文档变更摘要。

## 无线 {#wireless}

-   **[WiFi CAPsMAN](/docs/wireless/wifi/capsman/)**：针对 Wi-Fi 7 CAP 新增 MLO 指南。组成 MLD 的所有接口必须使用相同的 SSID；新增示例通过 `multi-link-mode=auto`（或使用 `master` 使虚拟接口保持非 MLO）为射频进行配置，并且 MLO CAP 需要在 `/interface/wifi/cap` 下设置 `mld-datapath=capdp`。对于带 VLAN 的 MLO，仅启用 `wpa3-psk`，在配置规则中匹配 Wi-Fi 7 频段（或对所有频段使用一条规则），并设置 `multi-link-mode`。CAPsMAN 转发（`traffic-processing=on-capsman`）暂不支持 MLO，[Wi-Fi](/docs/wireless/wifi/) 的 `traffic-processing` 说明中也提到了这一点。CAP 示例同时涵盖 `wifi-qcom` 和 `wifi-mediatek` 软件包。

## VPN

-   **[IPsec](/docs/virtual-private-networks/ipsec/route-based-ipsec-xfrm/)**：新增“基于路由的 IPsec 与 XFRM 接口”一节。XFRM 接口绑定到 IPsec 策略组，流量被路由到该接口中，而不再仅由策略选择器匹配，因此可在隧道上运行动态路由协议，也可通过路由标记或 VRF 将流量引导至该接口。双路由器示例涵盖两端的配置及验证方法。[`/interface/xfrm`](/docs/cli-reference/interface/xfrm/) 参考文档介绍了各标志和参数（`mtu` 默认为 `1400`）。7.25 手册中也包含相关内容。

## 硬件 {#hardware}

-   **[NetMetal ax](/hardware/netmetal-ax/)**：更正供电说明：以太网端口支持无源 PoE（18–28 V），不支持 802.3af/at。新增规格表（IPQ-5010 CPU、256 MB RAM、128 MB NAND、2.4 GHz 和 5 GHz 802.11ax 射频、2.5G SFP 端口、miniPCIe 和 Nano SIM 插槽、工作温度 −40 °C 至 +70 °C）。
