---
title: "文档更新 - 2026 年 9 月 24 日"
date: 2026-09-24T00:00:00.000Z
slug: /changelog-2026-09-24
source: https://manual.mikrotik.com/changelog/changelog-2026-09-24
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 9 月 24 日"
---

2026 年 9 月 24 日所做文档更改的摘要。

## 网络管理 {#network-management}

-   **[Cloud](/docs/network-management/cloud/)**：围绕云服务的作用重写了概览，并加入服务、对应菜单及哪些服务默认运行的表，同时统一说明路由器如何连接 `cloud2.mikrotik.com`（UDP 端口 15252）和中继服务器。删除了危险提示框和六个警告框；保留一条关于可用性的说明（MikroTik 设备及拥有付费许可的 CHR，不包括 x86）。通过数据包捕获和重启在 RouterOS 7.25 上验证了 DDNS 和时间更新行为：DNS 名称为小写的序列号，TTL 为 60 秒；位于 NAT 后的路由器每分钟发送一次更新；`ddns-enabled=auto` 会删除名称；`use-local-address` 将其指向本地地址。时间更新在启动时设置一次时钟，不会在 `force-update` 时设置，也不会在 NTP 客户端启用时设置。删除了错误的 `update-time=auto` 说明以及 DNS 名称永久存储的说法。属性表已移至 CLI 参考。
-   **[Cloud backup](/docs/network-management/cloud/cloud-backup/)**：新页面，从 Cloud 概览中移出并重写，包含经测试的示例：上传、替换、删除、使用下载密钥在另一台路由器上下载，以及 `download-and-apply`。涵盖单槽限制及其错误消息、密码要求，以及拒绝未加密的备份文件。
-   **[Back To Home（远程回家）](/docs/network-management/cloud/back-to-home/)**：应用说明现为编号步骤。新增章节列出 Back To Home 添加到路由器的内容（`back-to-home-vpn` WireGuard 接口、192.168.216.0/24 和 fc00:0:0:216::/64 地址、动态防火墙和 NAT 规则，以及 `vpn.mynetname.net` 名称）、如何在 `/ip/cloud/back-to-home-user` 中管理用户及经测试的客户端配置，以及撤销会移除什么：所有用户，下次启用时生成新密钥。这取代了旧的手动删除 WireGuard 对等体的建议，以及不需要的 `ddns-enabled=yes` 步骤。
-   **[File Share](/docs/network-management/cloud/file-share/)**：根据通过中继进行的测试重写了页面，涵盖目录和文件共享、`?dl` 下载（目录为 `download.zip`）、上传（除非 `allow-uploads=yes`，否则以 403 拒绝）、到期、禁用、Let's Encrypt 证书和中继的工作方式，以及如何用 `remove-certificate` 停止服务并删除证书。修正了 WinBox 菜单名称，并从页面元数据中移除了不存在的菜单。
-   **[Communication with MikroTik Cloud Services](/docs/network-management/cloud/communication-mikrotik-cloud-servers/)**：更正了连接 MikroTik 服务器的表：云备份也会为 `print` 建立连接，File Share 在移除最后一个共享时停止，Back To Home 和 File Share 也使用中继服务器。
-   **[Cloud](/docs/network-management/cloud/)**、**[Cloud backup](/docs/network-management/cloud/cloud-backup/)**、**[Back To Home](/docs/network-management/cloud/back-to-home/)**、**[File Share](/docs/network-management/cloud/file-share/)**、**[Communication with MikroTik Cloud Services](/docs/network-management/cloud/communication-mikrotik-cloud-servers/)**：每个页面的正文现在以任务为导向，并以“技术细节”章节结尾。涵盖使用的服务器和端口、DDNS 更新和启动时时间更新的工作方式、Back To Home 添加到路由器的内容、File Share 证书和中继的工作方式，以及路由器无法连接云服务器时会发生什么。
-   **[DNS](/docs/network-management/dns/)**：围绕任务重写了页面，均在 RouterOS 7.25 上测试：将路由器用作网络的 DNS 服务器（含默认配置和防火墙）、静态条目（记录类型、正则表达式及其命令行转义、指向其他服务器的 FWD 条目、填充防火墙地址列表）、DNS over HTTPS、adlists、转发器和 mDNS 中继。技术细节章节说明查询如何被应答、上游服务器如何选择，以及缓存、DoH、adlists、转发器、VRF 和 mDNS 中继的工作方式。更正了静态条目的默认值（启用）和重叠条目的规则，并记录 DoH 没有回退、adlists 仅阻止 A 和 AAAA 查询且导入前需要足够大的缓存、转发器不会跳过失效服务器，以及 mDNS 中继仅处理 IPv4。属性表已移至 CLI 参考，17 条提示框改为纯文本。
-   **[DNS](/docs/network-management/dns/)**：为新手和高级读者重新组织了重写后的页面：简介说明 DNS 在默认配置下即可工作，且路由器功能仅适用于将其作为 DNS 服务器的设备；新增“检查与故障排除”章节，涵盖 `:resolve`、应答状态和 `dns` 日志主题；任务按读者所需顺序排列。补充了 adlists 默认验证服务器证书（`ssl-verify`）、达到 `max-concurrent-queries` 时丢弃新查询，并更正了关于设置更改（立即生效）和 mDNS 中继所需防火墙规则的措辞。
-   **[Proxy](/docs/network-management/proxy/)**：章节索引现为两个 Web 代理的简短概览：面向网络中客户端的 Web Proxy，以及面向路由器后方服务器的反向代理，并附有指向 SOCKS 的链接。原 Web Proxy 内容已移至其独立页面。
-   **[Web Proxy](/docs/network-management/proxy/web-proxy/)**：根据 RouterOS 7.25 上的测试重写页面，包含普通代理和透明代理、作为父代理的第二台路由器以及测试 Web 服务器。现说明 HTTPS：代理为普通客户端中继 `CONNECT` 隧道，仅按主机名、地址和端口过滤，无法缓存，且在透明模式下无法处理 HTTPS。新增章节涵盖防止代理成为开放代理（它监听所有 IPv4 和 IPv6 地址，并可为任意端口打开隧道）、使用 `monitor`、连接及 `web-proxy` 日志主题进行检查和故障排除、主机和路径规则如何匹配（主机名全字符串且不区分大小写、`path` 中的查询字符串、`:` 正则表达式）、`redirect` 操作、来自 `reset-html` 的可编辑错误页面、缓存存储哪些响应以及何时无需询问服务器即可应答、缓存命中时的 `X-Cache` 和 DSCP 标记、父代理和 direct 列表、代理添加的标头，以及 HTTP 方法的简表。删除了关于 `dst-host` 匹配 URL 中单词的错误说法、过时的 `redirect-to` 参数、Direct 列表自相矛盾的默认值以及复制的 RFC 2616 文本。属性表已移至 CLI 参考。
-   **Cloud 章节图片**：将截图转换为 WebP，删除九个未使用的重复文件，并为每张图片添加 alt 文本。
-   **[SOCKS](/docs/network-management/socks/)** 和 **[Socksify](/docs/network-management/socks/socksify/)**：根据 RouterOS 7.25 上的测试重写两个页面，并在两台路由器之间抓包记录了被代理的连接。SOCKS 页面现以启用服务器开头，并说明默认 `version=4` 拒绝 SOCKS5 客户端、访问列表如何决定（首个匹配生效，无匹配即允许，因此限制性列表以 `deny` 规则结尾）、用户创建后即为启用状态（旧的默认值有误），以及如何使用当前的 print 示例监控连接。Socksify 页面说明 NAT `action=socksify` 的作用、上游必须是位于 IPv4 地址的 SOCKS5 服务器、设置更改仅在记录禁用并重新启用后生效，以及服务拒绝代理 LAN（RFC 1918）目标，并记录 `cannot socksify LAN destination`。Tor 示例和警告框现使用 `dst-address-type=!local`，因为不含该条件的规则会重定向路由器自身的服务，并可能切断管理访问。属性表已移至 CLI 参考。

## CLI Reference

-   **[/ip/dns](/docs/cli-reference/ip/dns/)**、**[/ip/dns/static](/docs/cli-reference/ip/dns/static/)**、**[/ip/dns/adlist](/docs/cli-reference/ip/dns/adlist/)**、**[/ip/dns/forwarders](/docs/cli-reference/ip/dns/forwarders/)**：描述了 DNS 解析器、静态条目、缓存、adlists 和转发器的全部 69 个参数、标志和命令（其中 51 个为空），并在 RouterOS 7.25 上验证了默认值和行为。
-   **[/ip/cloud](/docs/cli-reference/ip/cloud/)**、**[/ip/cloud/back-to-home-user](/docs/cli-reference/ip/cloud/back-to-home-user/)**、**[/ip/cloud/back-to-home-file](/docs/cli-reference/ip/cloud/back-to-home-file/)**、**[/system/backup/cloud](/docs/cli-reference/system/backup/cloud/)**：为 DDNS、时间更新、Back To Home 及其用户、File Share 及其设置、云备份的所有此前为空的参数、标志和命令编写了描述，均已在 RouterOS 7.25 上验证。包含其他文档未记录的行为，例如仅当 `vpn-status` 为 `running` 时才能添加 Back To Home 用户、创建用户后无法更改 `expires`、`client-address` 自动分配，以及每个命令的状态值和错误消息。
-   **[/ip/proxy](/docs/cli-reference/ip/proxy/)**、**[/ip/proxy/access](/docs/cli-reference/ip/proxy/access/)**、**[/ip/proxy/cache](/docs/cli-reference/ip/proxy/cache/)**、**[/ip/proxy/direct](/docs/cli-reference/ip/proxy/direct/)**：描述了 Web Proxy 设置、访问、缓存和 direct 列表、连接、缓存计数器、缓存内容、`monitor` 及命令（91 行中 85 行为空），包括旧页面未提及的 `redirect` 和 `url-append` 操作及 `action-data`。
-   **[/ip/socks](/docs/cli-reference/ip/socks/)**、**[/ip/socks/access](/docs/cli-reference/ip/socks/access/)**、**[/ip/socks/connections](/docs/cli-reference/ip/socks/connections/)**、**[/ip/socks/users](/docs/cli-reference/ip/socks/users/)**、**[/ip/socksify](/docs/cli-reference/ip/socksify/)**：描述了 SOCKS 服务器、其访问列表、活动连接和用户以及 socksify 服务的所有参数、标志和只读值，均在 RouterOS 7.25 上验证。包含其他文档未记录的行为，例如 `version=4` 仅接受 SOCKS4 客户端、`auth-method=password` 在没有用户时拒绝一切、访问列表域名仅匹配基于名称的请求，以及 `vrf` 选择服务器监听的 VRF。

## 入门 {#getting-started}

-   **[备份](/docs/getting-started/configuration-management/backup/)**、**[包含敏感参数的菜单列表](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters/)**：现链接到新的云备份页面和 Back To Home 页面。
