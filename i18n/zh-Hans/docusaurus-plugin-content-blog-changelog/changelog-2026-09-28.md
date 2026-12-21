---
title: "文档更新 - 2026 年 9 月 28 日"
date: 2026-09-28T00:00:00.000Z
slug: /changelog-2026-09-28
source: https://manual.mikrotik.com/changelog/changelog-2026-09-28
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 9 月 28 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 9 月 28 日文档变更摘要。

## 开发者指南 {#developer-guides}

-   **[REST API](/docs/developer-guides/rest-api)**：已重写并在 RouterOS 7.25 上验证，每个示例均重新运行，每个输出也重新采集。新增章节涵盖：使用自有证书颁发机构设置 HTTPS、最小权限的 REST 用户、限制访问、读取和更改记录、运行命令，以及构建仪表板或集成（包括由 AI 助手编写的一个）。该页面现已说明，REST 用户需要同时具备 `rest-api` 和 `api` 策略，且请求体需要 `Content-Type: application/json`。页面还说明 `PATCH` 仅对记录有效（设置菜单使用 `POST .../set`）、60 秒限制及如何避免超时，以及同一用户的请求是逐个串行执行的。其他新增内容包括：10 分钟登录缓存、路由器不发送 CORS 响应头，以及状态码和错误详情的故障排除表。更正了旧错误示例（应为 400，而非 406）、带引号数字的解析方式，以及设置菜单的响应结构。仅适用于 LTE 的示例已替换为可在任何路由器上运行的示例：封禁一个地址一天、将配置保存到服务器，以及一个 Python 流量读取器。

## 防火墙和 QoS {#firewall--qos}

-   **[UPnP](/docs/firewall-and-quality-of-service/upnp)**：已重写并对照 RouterOS 7.25 验证。更正了 `allow-disable-external-interface` 的默认值（为 `no`），将 `forced-external-ip` 重命名为 `forced-ip`，删除了启用新接口条目的过时步骤（这些条目创建时即为启用状态），并说明多个外部接口可以并行提供映射，每个接口都作为独立的 WAN 连接设备进行通告。新增技术细节：服务端口（SSDP 使用 UDP 1900，控制在内部接口地址的 TCP 2828 上），仅接受永久映射，以及任何设置更改都会移除所有动态端口映射。
-   **[NAT-PMP](/docs/firewall-and-quality-of-service/nat-pmp)**：已按照 RFC 6886 重写。更正了端口说明（服务监听 UDP 5351，客户端在 UDP 5350 上监听外部地址通告），说明只接受一个外部接口，并将示例输出替换为文本（旧的端口映射注释不可能来自 NAT-PMP 请求，因为该请求不携带描述字段）。
-   **[SSH 暴力破解防护](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention)**：已使用可在默认防火墙中生效的规则集重写；旧规则位于默认丢弃规则之后，且自身没有丢弃规则。新增可信地址、解除封禁，以及这些规则仍允许的密码尝试次数。
-   **[端口敲门](/docs/firewall-and-quality-of-service/user-guides/port-knocking)**：敲门规则现在位于默认丢弃规则之前，无法工作的口令（layer 7）示例也已使用可正常工作的客户端重新构建。
-   **[DDoS 防护](/docs/firewall-and-quality-of-service/user-guides/ddos-protection)**：说明了检测的工作原理及其失效之处。删除了始终无法匹配的 SYN-ACK 规则，以及会留下 `0.0.0.0` 条目的列表创建行。

## 入门 {#getting-started}

-   **[保护路由器](/docs/getting-started/securing-your-router)**：修正了命令和表述：示例密码包含非拉丁字母，密码中的 `$` 必须转义，WAN 防火墙示例现在可在默认配置下正常工作，`available-from` 取代了已弃用的 `address`，并且 `strong-crypto` 的描述有误。

## 高可用性解决方案 {#high-availability-solutions}

-   **[MLAG](/docs/high-availability-solutions/multi-chassis-link-aggregation-group)**：说明了 `mlag-state` 的取值。

## 系统 {#system}

-   **[服务](/docs/system-information-and-utilities/services)**：`/ip/service` 和 Web 服务器属性表已移至 CLI 参考。该页面保留适用于多个参数的内容，包括 `available-from` 会使端口保持可见，因此仍需使用防火墙防范不受信任的网络。

## CLI 参考 {#cli-reference}

-   **[/ip/service](/docs/cli-reference/ip/service)，[/ip/service/webserver](/docs/cli-reference/ip/service/webserver)**：已补全所有参数说明：
    -   `tls-version` 接受的 TLS 版本。
    -   没有证书时，`www-ssl` 仅提供匿名加密套件。
    -   `available-from` 如何拒绝客户端。
    -   端口已被占用时的无效标志。
    -   每个 Web 服务器部分（`rest-plain`、`webfig-secure` 及其他部分）在关闭时返回 `403 Forbidden`，以及 `index-*` 何时生效。
-   **[/user/group](/docs/cli-reference/user/group)**：`policy` 描述现在说明，`set` 会保留其未列出的策略，因此使用 `!` 撤销策略。
-   **[/ip/upnp](/docs/cli-reference/ip/upnp)，[/ip/upnp/interfaces](/docs/cli-reference/ip/upnp/interfaces)，[/ip/nat-pmp](/docs/cli-reference/ip/nat-pmp)，[/ip/nat-pmp/interfaces](/docs/cli-reference/ip/nat-pmp/interfaces)**：已补全所有参数说明，包括默认值、`forced-ip` 的作用，以及 `allow-disable-external-interface` 的 `ForceTermination` 行为。
-   **[CLI 参考](/docs/cli-reference)**：从约 40 个命令页面中移除了 RouterOS 已不再具有的参数（例如 `/disk`、`/system/health` 和 `/lcd` 中的参数），并标记了已弃用的参数。
