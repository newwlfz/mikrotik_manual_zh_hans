---
title: "文档更新 - 2026 年 11 月 10 日"
date: 2026-11-10T00:00:00.000Z
slug: /changelog-2026-11-10
source: https://manual.mikrotik.com/changelog/changelog-2026-11-10
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 10 日"
---

2026 年 11 月 10 日所做的文档更改摘要。

## 无线 {#wireless}

-   **[Wi-Fi](/docs/wireless/wifi/)**：频谱扫描仅由 `wifi-qcom` 驱动程序支持。在 `wifi-qcom-ac`、`wifi-mediatek` 或 `wifi-qcom-be` 上无法使用。

## VPN

-   **[GRE](/docs/virtual-private-networks/gre/)**：keepalive 说明现在会指出隧道何时会失去 running 标志。路由器每隔 `KeepaliveInterval` 秒发送一次 GRE 回显探测，最多发送 `KeepaliveRetries` 次，并在最后一次收到应答的探测之后，经过约为“间隔 × 重试次数”的时间移除 running 标志——默认值 `10s,10` 下约为 100 秒。如果没有 keepalive，则没有任何机制会移除该标志，因此通往不可达远端的隧道会保持 running 状态。
