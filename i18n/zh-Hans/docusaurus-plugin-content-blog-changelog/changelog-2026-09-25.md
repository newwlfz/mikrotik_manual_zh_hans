---
title: "文档更新 - 2026 年 9 月 25 日"
date: 2026-09-25T00:00:00.000Z
slug: /changelog-2026-09-25
source: https://manual.mikrotik.com/changelog/changelog-2026-09-25
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 9 月 25 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 9 月 25 日的文档变更摘要。

## 身份验证和 AAA {#authentication--aaa}

-   **[用户](/docs/authentication-authorization-accounting/user)**：整页重写：分步示例现已提前（创建组和用户、密码更改与过期、SSH 密钥导入、使用 User Manager 进行 RADIUS 登录），属性表已移至 CLI 参考。经实验验证后更正了若干过时信息：`key-owner` SSH 密钥参数改为 `info`，会话通过 `/user/active/remove` 关闭（`request-logout` 已移除），修改自己的密码使用 `/password`，并准确记录了用户名的字符规则。补充了经核实的内容：密码规则（可包含任意字符、可为空密码）、不活动的 `logout`/`lockscreen` 行为、SSH 密钥文件格式、`Mikrotik-Group` RADIUS 属性、`exclude-groups` 保护以及 RADIUS 计费（Start/Stop 和 interim updates）。

## 桥接与交换 {#bridging--switching}

-   **[L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading)**: 文档已说明，配备 Marvell 98DX7xxx 交换芯片的设备还可以在直接创建于以太网交换机端口上的 VLAN 接口之间卸载路由，无需网桥；在所有其他 L3HW 设备上，VLAN 接口仍必须位于硬件卸载的网桥上。已更新 VLAN 间路由说明、功能表和每端口设置名称（`l3-hw-offloading`）以保持一致。

## CLI 参考 {#cli-reference}

-   **[`/system/ntp`](/docs/cli-reference/system/ntp/client)**: 补全了 NTP 菜单的所有说明，包括客户端、客户端服务器、服务器、对称密钥、`monitor-peers` 字段和 `reset-freq-drift`，并附有已验证的默认值和行为，例如轮询间隔范围（2 的幂，默认 64 s 至 1024 s）以及 `using-local-clock` 回退状态。
-   **[`/file`](/docs/cli-reference/file)**: 为 `/file` 及其 `copy`、`head`、`read` 和 `tail` 命令添加了菜单简介，并链接回指南。新增的已验证详细信息：`contents` 属性限制在略低于 60 KiB（更大的文件请使用 `/file/read`），`read` 需要 `chunk-size`，`head`/`tail` 默认显示 10 行，`copy` 会递归复制目录，`S` 标志和 `url` 属性用于描述 Back To Home（远程回家） File Share 条目。
-   **[`/user`](/docs/cli-reference/user)**: 补全了所有 `/user` 菜单和命令的说明，包括用户、组和全部 17 项策略、设置、活动会话、AAA、`expire-password` 以及 SSH 公钥/私钥，含已验证的默认值、范围和枚举值。
-   **[`/system/scheduler`](/docs/cli-reference/system/scheduler)**: 补全了所有说明：`start-date`/`start-time` 默认值、`startup` 在有/无 `interval` 时的行为、`days` 的取值（未设置、`always`、`never`、星期几）以及它们与 `interval` 的组合方式、运行与开始时间的对齐、默认 `policy`，以及 `next-run` 为空的情况。
-   **[`/disk`](/docs/cli-reference/disk)**: 补全了 `/disk` 菜单及其命令（`copy`、`format`、`check`、`repair`、`monitor-traffic`、`test`、`nvme-discover`、`settings`、`smart-info`、`blink`）的说明，包括每个标志（块设备、已挂载、交换分区、RAID 成员、SMB/NFS/iSCSI/NVMe-over-TCP 共享、TCG-Opal 自加密）、`copy` 偏移量和进度状态，以及 `check` 输出。
-   **[`/routing/igmp-proxy/interface`](/docs/cli-reference/routing/igmp-proxy/interface)、[`/routing/pimsm/interface`](/docs/cli-reference/routing/pimsm/interface)**: 补全了 IGMP Proxy 和 PIM-SM 的说明：全局和每接口的 `robustness` 与查询计时器（每接口值覆盖全局值）、查询器和流量计数器状态字段、IGMP 接口模板、DR 优先级和 hello 计时器，以及加入跟踪、指定路由器和 RP 本地标志。已从 IGMP Proxy 接口页面移除过时的 `print status` 示例。

## 开发者指南 {#developer-guides}

-   **[脚本](/docs/developer-guides/scripting#script-permissions)**：修正了脚本权限章节：按名称调用脚本的调度表条目会以该条目的策略运行脚本，与直接执行 `/system script run` 相同；只有 `use-script-permissions` 使用脚本自身的策略。示例日志已在当前 RouterOS 版本上更新。

## 入门 {#getting-started}

-   **[保护路由器安全](/docs/getting-started/securing-your-router)**：新增“用户账户和组”步骤：每名管理员一个账户、自定义最小权限组（内置的 `read` 组可以重启路由器并查看敏感配置），以及 SSH 密钥登录，这会禁用该用户的 SSH 密码认证。

## 硬件 {#hardware}

-   **[磁盘](/docs/hardware/disks)**：页面已按任务重新组织为多个章节：磁盘检测方式（槽位名称和 `B`/`E`/`M` 标志）、格式化（涵盖所有文件系统选项，包括 `discard` 和 `wipe`）、挂载点和 `mount-point-template`、分区、交换空间（最高为 RAM 的 10 倍，供 Container 使用）、基于 RAM 的文件夹、镜像挂载、磁盘上的日志和 Web Proxy 缓存、`check` 和 `repair`、性能测试、`monitor-traffic`、`eject`、`scan` 和 `trim`（USB 驱动器不支持），以及 S.M.A.R.T.。属性、标志和设置表格已移至 CLI 参考，大多数示例现在显示当前 RouterOS 版本的输出。
-   **[S.M.A.R.T. 信息](/docs/hardware/disks/smart)**：围绕读取 `/disk/smart-info` 重写了页面：哪些值对驱动器健康重要、该输出与 Linux 上 `smartctl` 报告的结果相同，以及某些 USB 外置盒无法传递 S.M.A.R.T. 数据。

## 高可用性解决方案 {#high-availability-solutions}

-   **[Multi-chassis Link Aggregation Group](/docs/high-availability-solutions/multi-chassis-link-aggregation-group)**：删除了 MLAG 与 MVRP 不兼容的过时说明。

## 网络管理 {#network-management}

-   **[Web Proxy](/docs/network-management/proxy/web-proxy)**：新增示例，说明将 `cache-path` 设置为不存在的路径时会自动创建目录，并且缓存随后会在 `/file` 中显示为 `web-proxy store`。

## 系统 {#system}

-   **[NTP](/docs/system-information-and-utilities/ntp)**：围绕经验证的 RouterOS v7 行为重写了该页面：包含真实输出的客户端和服务器示例，`stopped`/`waiting`/`synchronized`/`using-local-clock` 状态含义，DHCP 提供的动态服务器，FQDN 解析为 `resolved-address`，对称密钥认证（密钥不匹配时出现 crypto NAK），以及解释 `monitor-peers` 输出。将 RouterOS v6 SNTP 日志部分替换为当前的 `ntp` 主题消息。
-   **[文件](/docs/system-information-and-utilities/files)**：经实验室验证后重新编写了该页面。更正了 `/file/read` 的说明（它在 `data` 中返回字符串，而不是数组），记录了实际的 `contents` 大小限制、`head`/`tail` 默认 10 行，以及目录复制为递归操作。所有示例均已使用当前 RouterOS 版本的输出更新，页面现在链接到 File Share 和 Rsync 指南，以获取相关的 `/file` 属性和菜单。
-   **[调度器](/docs/system-information-and-utilities/scheduler)**：围绕经验证的 RouterOS v7 行为重写了该页面。更正了若干表述：`days` 默认未设置（不是 `always`，后者每天在 `start-time` 重新开始），同一时间到期的条目按不固定顺序运行，`startup` 条目在接口和 DHCP 启动之前运行，并且 `days` 不支持一天或更长的间隔。新增了对运行次数如何计算以及权限如何应用的说明，并将写入日志的演示替换为实用示例：每晚备份和导出、夜间关闭 LED、每次重启后发送电子邮件、营业时间内启用访客 Wi-Fi、每周通过电子邮件发送备份、有关新 RouterOS 版本的通知、每周随机访客 Wi-Fi 密码，以及按一天中的时间限制访客带宽。

## 用户指南 {#user-guides}

-   **[IGMP Proxy](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy)**：将 `/routing/igmp-proxy/interface/print` 的输出更新为当前 RouterOS 格式，包含上游、健壮度和查询计时器列。
