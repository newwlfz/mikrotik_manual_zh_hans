---
title: "文档更新 - 2026 年 11 月 19 日"
date: 2026-11-19T00:00:00.000Z
slug: /changelog-2026-11-19
source: https://manual.mikrotik.com/changelog/changelog-2026-11-19
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 11 月 19 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 19 日的文档变更摘要。

## 桥接与交换 {#bridging--switching}

-   **[VXLAN](/docs/bridging-and-switching/vxlan) 和 [L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading)**：页面围绕完整的 static-VTEP、VLAN 和组播配置重新组织，并提供分层故障排查以及 FDB 学习、BUM 复制、VRF 底层网络、MTU 和分片方面的指南。示例在实验室路由器上依次运行，包括无标记和带标记的 VLAN 流量以及 IPv4/IPv6 分片场景。修正了动态 EVPN VTEP 覆盖范围、条件性 L2MTU 行为以及带标记的 VLAN-aware 硬件卸载支持。将 VXLAN-VRF 卸载限定为运行 switch-marvell 包的交换机，并保留其他底层和覆盖网络限制。
-   **[MACsec](/docs/bridging-and-switching/macsec)**：新增直连和三节点加密链路示例，涵盖手动和自动生成的 CAK/CKN，以及密钥服务器选举、XPN 加密算法选择和 MTU 指南，并通过路由、网桥和非 IP 发现流量进行验证。新增针对协商、非对称加密算法状态、父接口错误和 SC/SA 计数器的监控与故障排查，并阐明软件运行、仅静态密钥配置、重放保护范围和硬件卸载限制。
-   **[网桥](/docs/bridging-and-switching) 和 [交换芯片功能](/docs/bridging-and-switching/switch-chip-features)**：记录了 hAP be³ Media 的 QCA8386 交换芯片实测能力。

## 身份验证和 AAA {#authentication--aaa}

-   **[RADIUS](/docs/authentication-authorization-accounting/radius)**：围绕服务器承担的任务重写：PPP 用户、路由器登录、DHCP 租约、使用 IKEv2 EAP 的 IPsec、Dot1X、第二台服务器和计费副本、CoA 和 Disconnect、RadSec，以及故障排查。每个示例均针对 FreeRADIUS 服务器运行，并依据其接收的数据包核对属性列表。修正内容：`/radius/incoming` 监听 UDP 3799；共享密钥错误会使请求超时；`bad-replies` 统计未通过签名校验的应答；`accounting-backup=yes` 仅复制计费请求；RadSec 路由器条目需要 `protocol=radsec`。`Acct-Input-Octets` 是客户端的上传流量。
-   **[PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)**：围绕任务重构：配置文件和用户、固定地址和路由、速率限制、每用户一个会话、流量配额、地址列表、防火墙链、脚本、IPv6 前缀、主叫 ID、活动会话、RADIUS 和 L2TP 隧道密钥。`rate-limit` 创建动态简单队列，`only-one` 将所有 PPP 服务器合并计数，并会关闭 RADIUS 用户的第二个会话，`dns-server` 随 IPCP DNS 选项发送，配额按会话计数。属性表已移至 CLI 参考。
-   **[User Manager](/docs/authentication-authorization-accounting/user-manager)**：围绕任务重构，属性表已移至 CLI 参考。新组初始不含认证方法，限制会对所有会话合并计数，`shared-users` 会断开最旧的会话，`otp-secret` 为 Base32，L2TP over IPsec 示例设置 `service=ppp`。

## 高可用性解决方案 {#high-availability-solutions}

-   **[PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier) 和 [Failover](/docs/high-availability-solutions/load-balancing/failover-wan-backup)**：已根据支持报告中参数有效的反馈进行更正。

## 管理工具 {#management-tools}

-   **[Console inspect](/docs/developer-guides/scripting/console-inspect)**：新增 `/console/inspect` 命令页面，并在 [console CLI 参考](/docs/cli-reference/console/inspect) 中添加对应行，同时从 [Console](/docs/management-tools/console) 页面添加链接。

## 硬件 {#hardware}

-   **[TG-LR 设置指南](/hardware/tg-lr-setup-guide/)**：扩充了所生成指南中的配置部分：如何仅更改所需的出厂值、为什么在应用自定义规则集之前应移除出厂配置文件的示例规则、在实验前提供可重复基线的恢复出厂设置，以及帧触发的传感器刷新。
-   **硬件快速指南**：发布了适用于 5 GHz RouterBOARD ax 系列、Audience 系列、cAP ax、cAP XL ac、ATL LTE18、CCR2004 和 CCR2116 型号的快速指南，并为现有指南添加了检查更新步骤。每份指南均注明其文档 ID，且各指南均已提供 PDF 文件。

## CLI 参考 {#cli-reference}

-   **[MACsec](/docs/cli-reference/interface/macsec)**：将属性详情移出指南，并补全了全部 47 个接口、配置文件、监视器和计数器描述，包括密钥生成、加密算法选择、父级限制和计数器重置。
-   **[VXLAN](/docs/cli-reference/interface/vxlan)**：将属性表移出指南，并补全了全部 39 个接口、VTEP、FDB 和标志描述，涵盖默认值、范围、参数关系和环路保护设置。
-   **[/radius](/docs/cli-reference/radius)、[/ppp/profile](/docs/cli-reference/ppp/profile)、[User Manager](/docs/cli-reference/user-manager)**：描述了当日重建页面的各行，包括 35 个 RADIUS 行中的 32 个、70 个 PPP profile、secret、active、aaa 和 l2tp-secret 行中的 69 个，以及 User Manager 条目。
