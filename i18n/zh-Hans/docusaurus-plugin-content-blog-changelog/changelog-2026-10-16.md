---
title: "文档更新 - 2026 年 10 月 16 日"
date: 2026-10-16T00:00:00.000Z
slug: /changelog-2026-10-16
source: https://manual.mikrotik.com/changelog/changelog-2026-10-16
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 16 日"
---

2026 年 10 月 16 日文档变更摘要。

## 入门 {#getting-started}

-   **[备份](/docs/getting-started/configuration-management/backup/)**：全面改版，已在 hAP ax² 实验路由器上的 RouterOS 7.26beta1 中测试。已改为面向任务的页面：保存加密备份，在文件列表中验证备份，恢复备份（包括确切的确认流程），说明备份包含和不包含的内容（特定于设备，包含设备的 MAC 地址；The Dude 和 User Manager 数据库除外），并提供故障排除部分。已在实验环境中验证：仅设置密码即可使用 `aes-sha256` 加密，`dont-encrypt=yes` 即使设置了密码也会保持文件不加密，且未加密的备份会以可读形式存储配置。已用最新捕获内容替换 2018 年左右的示例输出，并链接到更轻量的替代方案（安全模式、撤销/重做）和 Files 页面。
-   **[默认配置密码](/docs/getting-started/configuration-management/default-configuration-passwords/)**：已更正：不存在可公开查询设备默认密码的途径；除贴纸外，唯一的数字来源是提供该设备的经销商所保存的密码数据库。
-   **[含敏感参数的菜单列表](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters/)**：新增介绍：除非使用 `show-sensitive`，否则敏感值不会包含在 `export` 和 `print` 输出中；除非关闭“Hide password”选项，否则 WinBox 会隐藏这些值；`user` 密码以哈希形式存储且绝不会被导出，即使使用 `show-sensitive` 也不例外。`/user` 行仅列出 `password`。

## CLI Reference

-   **[`/system/backup/save`](/docs/cli-reference/system/backup/save/)**，**[`/system/backup/load`](/docs/cli-reference/system/backup/load/)**：移除了“自 RouterOS v6.43 起”的版本限定语；参数描述已在实验环境中验证并重写（`save`：`name`、`password`、`encryption`，默认使用 `aes-sha256` 并支持旧版 `rc4`，以及 `dont-encrypt`；`load`：`name`、`password`、`force-v6-to-v7-configuration-upgrade`）。
-   **[`/tool/traffic-generator`](/docs/cli-reference/tool/traffic-generator/)**：为全部 14 个页面提供完整参数描述（见上文 Traffic Generator），包括默认值（`test-id` 为 0，`latency-distribution-max` 为 100us，`stats-samples-to-keep` 为 100）以及统计子菜单的列。

## 开发者指南 {#developer-guides}

-   **[API](/docs/developer-guides/api/)**：协议参考已全面修订，并在 7.26beta1 实验路由器上对照 API 服务逐项验证（明文登录和基于 8728 的旧版 challenge、标签、带 `category=2` 中断 trap 的 `listen`/`cancel`、`getall`、查询词、通过 `.proplist` 指定 OID、trap）。重写了初始登录章节，将明文方式作为登录方式，将 MD5 challenge-response 作为旧版 RouterOS 的方法（当前 RouterOS 拒绝旧版响应）；更新了 OID 示例（`cpu-load` 不再提供 OID）；修正了 trap 章节（并非每个 trap 都带 category 属性）和 `listen` 示例（布尔值现在打印为 `true`/`false`，已删除项报告 `=.dead=true`）；删除了 2006/2010 年代的示例记录；并说明无证书的 api-ssl 模式仅提供匿名 Diffie-Hellman 密码套件，当前 TLS 客户端会拒绝这些套件。
-   **[Python 3 示例](/docs/developer-guides/api/python3-example/)**：重写了示例客户端：优先使用明文登录，并自动回退到旧版 challenge-response；修复了输入关闭时的无限循环；使用 utf-8 编码；并添加了说明证书要求的安全模式注释。重写后的客户端已在实验 API 上测试。
-   **[开发人员指南](/docs/developer-guides/)**：精简了着陆页文本。
-   **[脚本](/docs/developer-guides/scripting/)**：已重写，并在 7.26beta1 实验路由器上逐条验证了每项陈述。修正了作用域规则（全局变量不限于其声明所在的代码块；在交互式 CLI 中，`:local` 在后续行仍可见；未声明的变量可读取并返回空值，但为其赋值会导致编译错误）、位运算符章节（`&`、`|`、`^`、`<<`、`>>` 适用于整数以及 IP/IPv6 地址；`~` 是唯一仅适用于 IP 的运算符——IPv6 移位可用）、十六进制转义规则（十六进制字母必须大写，且 `\ff` 解析为 `\f` + `f`）、`:nothing` 和 `:tolf` 参考行，以及 `!comments` 打印参数（它隐藏注释横幅，而不是筛选条目）。更新了 `:timestamp` 示例和保留变量名说明（与内置属性冲突的名称在 `where` 表达式中会解析为单个条目的属性）。
-   **[脚本示例](/docs/developer-guides/scripting/scripting-examples/)**：在实验环境中验证了文件创建/追加变通方法和 DNS 缓存站点屏蔽示例；添加了说明：ppp-secret 解析器需要 CR/LF 行尾；并提供了使用防火墙 `tls-host`（SNI、HTTPS）和 `content`（HTTP）匹配器进行站点屏蔽的替代方法。
-   **[脚本技巧与提示](/docs/developer-guides/scripting/scripting-tips-and-tricks/)**：修正了三条关于声明全局变量的提示，这些提示已不再符合当前 RouterOS——脚本或函数无需重新声明即可读取全局变量，或调用另一个脚本中定义的函数；仅在需要修改变量值时才需要声明。注明 `/interface wireless info hw-info` 提示仅适用于装有旧版 `wireless` 软件包的设备。

## 诊断、监控与故障排除 {#diagnostics-monitoring--troubleshooting}

-   **[流量生成器](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator/)**：已改为面向任务的页面：属性表已移入 CLI 参考，后者补充了完整的参数说明（共 14 页，包括带 IPv4/IPv6/UDP/TCP 头字段的数据包模板构建器以及 stats 子菜单）。已将流属性 `num` 更正为 `id`（旧名称已不存在），新增了 `packet-count`、`cpu-core` 和只读的 `default-port` 流属性，使用 `ipv6` 和 `tcp` 头更新了 `header-stack`/`first-header` 枚举，并删除了快速命令的 `duration` 和 `freeze-frame-interval` 参数（在 7.26 中已不存在）。Device-mode 信息框现已说明流量生成器在所有 Device-mode 下默认禁用、如何检查，以及启用它需要物理确认（按键或断电重启）。修正了 IPsec 基准测试示例——`enc-algorithms=aes-128` 在 RouterOS 7 上是语法错误，现已改为 `aes-128-cbc`。
-   **[降级 RouterOS](/docs/diagnostics-monitoring-and-troubleshooting/downgrading-routeros/)**：已按当前 RouterOS 更正——`factory-software` 字段已重命名为 `minimum-version`，架构通过 `architecture-name` 报告；用真实的 `/system/resource/print` 捕获替换了虚构的示例输出，指出降级需要主 `routeros` 软件包以及所有已安装的额外软件包（例如 wireless 驱动程序），并且路由器会在重启期间降级到所上传软件包的版本。
-   **[使用 Elasticsearch 进行 NetFlow 分析](/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow/netflow-analysis-with-elasticsearch/)**、**[使用 Elasticsearch 的 CEF](/docs/diagnostics-monitoring-and-troubleshooting/log/cef-with-elasticsearch/)**、**[使用 Elasticsearch 的 Syslog](/docs/diagnostics-monitoring-and-troubleshooting/log/syslog-with-elasticsearch/)**：在实验环境中验证了 RouterOS 端命令（`/system/logging/action`，包含 `remote-log-format=syslog`/`cef`、`syslog-facility`、`cef-event-delimiter`、`syslog-time-format`；`/ip/traffic-flow`，包含接口列表和默认 2055/UDP 上的 `target`，NetFlow v9），修复了缺失的图片 alt 文本和格式错误的 `ros_paths`，并澄清了 CEF 示例操作名称和 Elastic 侧默认端口。

## 虚拟专用网络 {#virtual-private-networks}

-   **[GRE](/docs/virtual-private-networks/gre/)**：在一对通过 GRE 隧道连接的 7.26beta1 实验室路由器上逐条验证并重写。修正了 keepalive 章节——keepalive 默认启用（`10s,10`，最小间隔为 1 秒；0 秒设置会被拒绝，取消设置该属性会将其移除，但不会改变观察到的 running 标志行为），并且在已测试的版本上，即使对端不可达，隧道仍保留其 running 标志（running 标志仅保证对端曾响应过一次）；同时更新了围绕该点的无状态/黑洞说明。删除了 GRE 可用于网桥设计的说法——在 RouterOS 7 上该接口无法添加为网桥端口（EoIP 用于二层）。在实验室中确认了开销数值（在 1500 字节接口上，GRE over IPv4 的 `actual-mtu` 为 1476，GRE over IPv6 为 1456），验证了使用 `ipsec-secret` 时需禁用 fast-path 的要求，新增了故障排查章节，并更新了双站点示例（包括在实验室中运行完整设置）。
    
-   **[EoIP](/docs/virtual-private-networks/eoip/)**：在一对通过网桥化 EoIP 隧道连接的 7.26beta1 实验室路由器上逐条验证并重写。端到端确认了二层行为（跨隧道的网桥、ARP、RSTP 和 MAC 学习）以及 42 字节开销（带 key 的 8 字节 GRE 头、完整内层以太网帧、外层 IPv4 头）——在 1500 字节路径上，EoIP over IPv4 的 `actual-mtu` 为 1458，over IPv6 为 1444。记录了实际的 keepalive 行为：默认启用（`10s,10`），当对端在 interval × retries 时间内无响应时移除 running 标志；低于 1 秒的值会被拒绝，取消设置 `keepalive` 会关闭该机制（此时即使对端失效，标志仍保持开启）。记录了仅凭 running 标志不能证明 `tunnel-id` 匹配（ID 不匹配时两端都保持 running，但丢弃所有流量）、MAC 地址处理（默认使用本地管理地址，接受任意值——请确保每个网桥中的地址唯一）以及 IPsec 选项（`ipsec-secret`，IPv4 上需要 `allow-fast-path=no`；IPv6 菜单没有 fast-path 属性）。针对默认 RouterOS 配置（LAN 端口已加入网桥）重做了双站点无线示例，并在实验室中验证了完整设置。
