---
title: "Documentation updates - October 30, 2026"
date: 2026-10-30T00:00:00.000Z
slug: /changelog-2026-10-30
source: https://manual.mikrotik.com/changelog/changelog-2026-10-30
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 10 月 30 日的文档变更摘要。

## 桥接与交换 {#bridging--switching}

-   **[L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading/)**：更正了 ECMP 哈希说明。启用 L3 硬件卸载后，硬件转发的 ECMP 使用交换芯片自身的哈希掩码（其中包含 TCP/UDP 端口），并忽略已配置的哈希策略；由 FastTrack 卸载的连接遵循内核 FIB 查找，可能选择不同的下一跳。新增警告指出，同一流的硬件转发数据包与 FastTrack/CPU 转发数据包混用可能导致非对称路由和连接重置。[RouterOS 中的数据包流](/docs/firewall-and-quality-of-service/packet-flow-in-routeros/) 说明了 FastPath 按目标地址缓存路由，因此 `l4` 和 `l3-inner` 策略不会按流分散 FastPath 缓存的流量；[路由决策](/docs/user-guides/routing-and-networking-protocols/routing-decision/) 以及 [`/ip/settings`](/docs/cli-reference/ip/settings/) 和 [`/ipv6/settings`](/docs/cli-reference/ipv6/settings/) 参考文档与此一致。7.25 和 7.24 手册中也有此内容。

## 高可用性解决方案 {#high-availability-solutions}

-   **[VRRP](/docs/high-availability-solutions/vrrp/#hardware-offloading)**：新增“Hardware offloading”章节。启用 L3 hardware offloading 后，处于 master 状态的 VRRP 实例会被卸载：交换机会对发往虚拟 MAC 地址的帧进行路由，并将其用作路由流量的源 MAC 地址，该实例会显示 `H`（`hw-offloaded`）标志，具体说明见 [`/interface/vrrp`](/docs/cli-reference/interface/vrrp/) 参考文档。[L3 Hardware Offloading](/docs/bridging-and-switching/l3-hardware-offloading/) 和 [Marvell Prestera switch chip features](/docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 已将 VRRP 列为可卸载，但 98DX3236、98DX224S、98DX226S 和 98DX2528 交换芯片除外。

## 用户指南 {#user-guides}

-   **[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering/#community-regexp-matching)**：更多团体属性正则表达式细节：反斜杠转义一个字面字符（`\d` 匹配字母 `d`，因此匹配数字应使用 `[0-9]`），并且匹配区分大小写且不锚定。[`community-list`](/docs/cli-reference/routing/filter/community-list/)、[`community-ext-list`](/docs/cli-reference/routing/filter/community-ext-list/) 和 [`community-large-list`](/docs/cli-reference/routing/filter/community-large-list/) 中的 `regexp` 说明指出，正则表达式条目用于匹配以及 `delete`/`filter`，而 `append`/`set` 仅使用具体值。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch/)**、**[接口统计与 monitor-traffic](/docs/diagnostics-monitoring-and-troubleshooting/interface-stats-and-monitor-traffic/)**：新增警告，说明脚本策略：Netwatch 脚本使用 `read`、`write`、`test` 和 `reboot` 运行，`/tool/traffic-monitor` 脚本使用 `ftp`、`reboot`、`read`、`write` 和 `test` 运行。两者均链接到 Scripting 页面的脚本权限部分。该 Netwatch 警告也出现在 7.25 和 7.24 手册中。

## CLI Reference

-   **[`/routing/pimsm/interface-template`](/docs/cli-reference/routing/pimsm/interface-template/)**、**[`/routing/pimsm/igmp-interface-template`](/docs/cli-reference/routing/pimsm/igmp-interface-template/)**：这两个菜单需要分别配置：`interface-template` 仅启用 PIM，`igmp-interface-template` 运行 IGMP/MLD 查询器，因此一个接口可以运行 PIM、IGMP/MLD 或两者同时运行。
-   **[CLI 参考](/docs/cli-reference/#standard-list-entry-properties)**：`comment` 属性限制为 16 KB。

## 物联网 {#internet-of-things}

-   **[TG-LR Setup](/hardware/tg-lr-setup-guide/)**: Regenerated from the TG-LR source manual. The device command descriptions are much more detailed, Configuring Sensors and Data Rules moved under Telemetry, and the Magnet Switch and Known Issues sections are expanded. The page links the uplink payload decoder script and a download of the factory default configuration commands; the TG-LRX2 utilities are now installed from PyPI (`pip install tg-lrx2-utils`) instead of a bundled archive.

## Hardware

-   **[FTC21-ups](/hardware/ftc21-ups/)**: New manual for the weatherproof fiber-to-copper converter with a 2.5G SFP port, two Gigabit Ethernet ports (PoE-out on Ether2) and an integrated battery that rides through short power interruptions.
-   **[KNOT Gateway LR8](/hardware/l14g-2ax-bt5-lr8-and-eg800k/)**, **[KNOT Gateway HL9](/hardware/l14g-2ax-bt5-hl9-and-eg800q/)**: New manuals with specifications, Quickstart, wall and pole mounting, powering, cellular modem configuration and reset button sections. The HL9 is an IP66 IoT gateway with BLE 5.1, 915 MHz Wi-Fi HaLow, Wi-Fi, Gigabit Ethernet, LTE Cat 1 bis and GNSS.
-   **[IAQM-THC2PV-W and IAQM-THC2PV-G](/hardware/iaqm-thc2pv-w-and-iaqm-thc2pv-g/)**: The security screw takes a T9 Torx bit, not a TA23 triangle bit.
-   **[CRS326-24G-2S+RM](/hardware/crs326-24g-2s-plus-rm/)**, **[CRS317-1G-16S+RM](/hardware/crs317-1g-16s-plus-rm/)**, **[CRS309-1G-8S+IN](/hardware/crs309-1g-8s-plus-in/)** and 11 other CRS switch pages: Aligned with the hardware page template: a heading linked to the product page, the safety warnings as a list, Quickstart steps that link to the Mounting and Powering sections, a new specifications table on 12 of the pages, and a Reset button section where it was missing. The RouterOS/SwOS boot instructions and the Marvell Prestera features reference are now formatted as steps and links.
-   **[RouterBOARD](/docs/hardware/routerboard/)**: Scripts started by the Mode or Reset button run with the `ftp`, `reboot`, `read`, `write`, `test` and `romon` policies. Also in the 7.25 and 7.24 manuals.
