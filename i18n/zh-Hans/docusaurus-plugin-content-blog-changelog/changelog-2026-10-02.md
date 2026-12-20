---
title: "文档更新 - 2026 年 10 月 2 日"
date: 2026-10-02T00:00:00.000Z
slug: /changelog-2026-10-02
source: https://manual.mikrotik.com/changelog/changelog-2026-10-02
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 2 日"
---

2026 年 10 月 2 日的文档变更摘要。

## 诊断和监控 {#diagnostics--monitoring}

-   **[日志](/docs/diagnostics-monitoring-and-troubleshooting/log/)**: 已重写，并在 RouterOS 7.25 上针对 syslog、TLS 和 SMTP 服务器完成测试。两个属性表均已移至 CLI 参考。已更正：条目始终显示完整日期；`disk-lines-per-file` 默认值为 1000；TCP 和 TLS 支持所有格式；`critical` 条目仅在下次登录时打印一次，而非每次登录都打印。新增章节：
    -   读取日志：按主题、消息和时间筛选，使用 `follow-only`，通过 `with-extra-info` 显示额外字段，保存到文件，以及查明谁更改了配置。
    -   将某个功能的调试消息记录到其独立的内存缓冲区，并警告 SSH 调试消息包含会话密钥和会话内容。
    -   使用 `disk` 操作在重启后保留日志：文件轮转、其他磁盘上的文件夹，以及读取较早的文件。
    -   将日志发送到 syslog 服务器：`default`、`syslog`（RFC 3164）和 `cef` 格式，UDP、TCP 和 TLS，TCP 缓冲区，为何通过 TCP 和 TLS 使用 CEF，以及使用受信任 CA 的 TLS（`check-certificate` 不检查证书名称）。
    -   通过电子邮件发送日志消息，并在收到日志消息时运行脚本（示例将登录失败的源地址收集到地址列表中）。
    -   规则如何匹配条目（所有列出的主题都必须匹配，`!`、`regex`、`prefix`）、主题列表、故障排除，以及每种远程格式的报文格式。
-   **[CEF 与 Elasticsearch](/docs/diagnostics-monitoring-and-troubleshooting/log/cef-with-elasticsearch/)**, **[Syslog 与 Elasticsearch](/docs/diagnostics-monitoring-and-troubleshooting/log/syslog-with-elasticsearch/)**: 修复了指向重构后日志页面的链接，并用代码格式包裹 RouterOS 命令。CEF 指南不再重复添加相同规则。Kibana 和 JSON 代码块不再标记为 RouterOS 代码。
-   **[带宽测试](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test/)**: 已重写，并在 hAP ax²、CCR2116 和一台 64 核服务器之间完成测试。属性表已移至 CLI 参考。新增章节：
    -   前提条件：服务器、两台路由器上的 device 模式、具有 `test` 和 `winbox` 策略的测试用户、防火墙端口，以及为什么 UDP `receive` 测试在 NAT 后失败。
    -   以固定速率测试链路、测量最大吞吐量、以固定速率通过 UDP 检查链路是否存在数据包丢失，并逐个测试无线方向。
    -   读取结果：UDP 统计整个 IP 数据包，TCP 仅统计数据；`lost-packets` 统计最后一秒，而非总计；CPU 负载字段。
    -   通过由三台路由器组成的链测试路由器的转发能力，包括数据包大小以及何时使用流量生成器。
    -   使用 `allowed-addresses4` 和 `allowed-addresses6` 保护服务器，而不是关闭身份验证；`max-sessions` 统计测试数。
    -   按状态排查故障，以及“技术细节”中的端口和连接。

## CLI Reference

-   **[`/log`](/docs/cli-reference/log/)**, **[`/system/logging`](/docs/cli-reference/system/logging/)**, **[`/system/logging/action`](/docs/cli-reference/system/logging/action/)**, **[`clear`](/docs/cli-reference/system/logging/action/clear/)**: 描述了每个参数。已在一台路由器上核对默认值、范围和行为。`topics` 行列出了每个主题。已说明 `email-start-tls` 未使用：电子邮件操作遵循 `/tool/e-mail` 的 `tls` 设置。
-   **[`/tool/bandwidth-test`](/docs/cli-reference/tool/bandwidth-test/)**, **[`/tool/bandwidth-server`](/docs/cli-reference/tool/bandwidth-server/)**, **[`session`](/docs/cli-reference/tool/bandwidth-server/session/)**: 描述了每个参数和结果字段，例如默认值、最小 UDP 大小 52 字节、状态值，以及 `max-sessions` 统计的内容。
-   **[`/disk/btrfs/filesystem`](/docs/cli-reference/disk/btrfs/filesystem/)**, **[`/disk/btrfs/subvolume`](/docs/cli-reference/disk/btrfs/subvolume/)**, **[`/disk/btrfs/transfer`](/docs/cli-reference/disk/btrfs/transfer/)**: 补充了 Btrfs 命令和参数的描述。
-   **[`/disk`](/docs/cli-reference/disk/)**: 描述了 `sshfs-address`、`sshfs-port`、`sshfs-user`、`sshfs-password`、`sshfs-path` 和 `sshfs-local-user` 参数。
-   **[`/ip/smb`](/docs/cli-reference/ip/smb/)**, **[`shares`](/docs/cli-reference/ip/smb/shares/)**, **[`users`](/docs/cli-reference/ip/smb/users/)**: 补充了 SMB 服务器、共享和用户的描述。
-   **[`/file/sync`](/docs/cli-reference/file/sync/)**, **[`/file/rsync-daemon`](/docs/cli-reference/file/rsync-daemon/)**: 描述了同步条目（`mode`、`local-path`、`remote-path`、`user`、标志）和 rsync 守护进程。

## 存储 {#storage}

-   **[存储软件包](/docs/storage/)**：章节索引现在使用该软件包的当前名称“存储软件包”（`/system/package/print` 中的 `rose-storage`），而不再使用 ROSE。
-   **[Btrfs](/docs/storage/btrfs/)**、**[Btrfs RAID](/docs/storage/btrfs/raid/)**、**[Btrfs 维护](/docs/storage/btrfs/maintenance/)**、**[Btrfs 快照](/docs/storage/btrfs/snapshots/)**：已重写。概述三个 Btrfs 菜单、默认的 `<disk>-fs` 文件系统标签，以及转换为 RAID1 时 `add-device` 和 balance 的作用。RAID 命令现在通过 `devs` 而非 `present-devs` 查找文件系统。已移除版本说明。
-   **[SSHFS](/docs/storage/sshfs/)**：新页面。使用 `/disk/add type=sshfs` 从 SSH 服务器挂载文件夹为磁盘，并介绍挂载状态以及更改或移除挂载的方法。
-   **[SMB](/docs/storage/smb/)**：服务器、共享和用户属性表已移至 CLI Reference。页面说明添加第一个共享后服务器会自动启动。
-   **[RAID](/docs/storage/raid/)**、**[热备盘](/docs/storage/raid/hot-spare/)**、**[移动阵列](/docs/storage/raid/moving-array/)**：RAID 属性表已移至 CLI Reference，示例成为顶级章节，热备盘页面说明如何配置热备盘。
-   **[加密存储](/docs/storage/encrypted-storage/)**、**[自加密驱动器](/docs/storage/self-encrypting-drives/)**：重写了简介和示例，并移除属性表。RAID1 阵列上的加密存储。自加密驱动器需要直接连接符合 Opal 规范的驱动器（不通过 USB 桥接器），并解释 `o` 和 `O` 标志。
-   **[iSCSI](/docs/storage/iscsi/)**、**[NFS](/docs/storage/nfs/)**、**[NVMe over TCP](/docs/storage/nvme-over-tcp/)**、**[Rsync](/docs/storage/rsync/)**：移除属性表，并改进简介和示例：默认端口（iSCSI TCP 3260、NFS TCP 2049、NVMe over TCP 4420）、默认 iSCSI IQN，以及端口被阻止时的 NFS 状态。

## 硬件 {#hardware}

-   **[PoE-Out](/docs/hardware/poe-out/)**：新增了 `poe-out-status` 的 `no_valid_psu`、`lldp-power-off`、`low-voltage-pd-detected` 和 `power-limiting` 值。
