---
title: "文档更新 - 2026 年 11 月 23 日"
date: 2026-11-23T00:00:00.000Z
slug: /changelog-2026-11-23
source: https://manual.mikrotik.com/changelog/changelog-2026-11-23
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 23 日"
---

2026 年 11 月 23 日文档变更摘要。

## 管理工具 {#management-tools}

-   **[TR-069](/docs/management-tools/tr-069/)**: 围绕任务重写：通过 HTTPS 使用 connection-request 防火墙规则连接 ACS，检查与故障排查，会话如何工作（事件代码、Inform、连接请求），数据模型，更改配置，升级 RouterOS，上传文件，恢复出厂设置，以及使用自定义默认脚本准备路由器。`reset-tr069-config` 已被移除，因为该命令将被移除。已在 CHR 上针对 GenieACS 和最小 CWMP ACS 进行测试，包括 CA 检查、客户端证书、错误文本、重试退避、Digest 认证，以及配置、日志和出厂文件的 Upload 和 Download。路由器报告的数据模型版本为 2.15，而不是第 11 号修正案。
-   **[控制台](/docs/management-tools/console/)**: 验证了提示符、使用 `/` 和 `..` 导航、多行续行提示符、`/password` 提示符、Tab 补全和缩写、使用 F7 的 HotLock、`:lock`、Control+R 搜索、F1 帮助，以及实时 SSH 会话中的会话间聊天。安全模式现在会列出其他会话、`/quit n` 和 100 次更改限制。旧的 v6 演示许可证提示符、v6 路由打印输出和 v3 安全模式截图已移除。
-   **[WinBox](/docs/management-tools/winbox/)、[WebFig](/docs/management-tools/webfig/)、[Dude](/docs/management-tools/dude/)**: 已对照 WinBox 4.5 进行检查，并重新进行了审阅。WinBox 选项卡工具栏包含 Find 和 Filter，但没有 Sort；筛选以 Apply 结束；设置包括 Theme（Auto、Dark、Light）、Confirm item removal 和 GUI 文件缓存；修复了悬空的表格和图片引用以及 alt 文本拼写错误。WebFig HTTPS 示例使用 `ca=local-cert` 和 IP 主题备用名称签发 WebFig 证书，因为旧步骤在未使用 `ca=` 的情况下进行签发，并留下了自签名证书，而导出根 CA 无法修复该问题；导出命令现在会指定文件名。Design Skin 位于右上角菜单中，对于没有 `policy` 策略的组则缺失。Dude 页面新增了如何运行 Dude 服务器（已在 CHR 上测试）以及动态 `dudes` 服务条目。
-   **[串口控制台](/docs/management-tools/serial-console/)**: 两个 CHR 通过串口对串口连接，展示了 `console disable`、端口设置、`/system/serial-terminal`，以及 special-login 连接到另一台路由器的串口控制台。x86 和 CHR 的默认值为 9600 波特，无流控制。

## 入门 {#getting-started}

-   **[配置管理](/docs/getting-started/configuration-management/)**：索引已围绕任务重写：撤销和重做、安全模式、导出、导入、自动导入和重置。所有输出均在 CHR 上按页面顺序捕获。安全模式在 `/quit` 时询问并回滚更改，被静默中断的会话稍后会被撤销，来自其他会话和 REST API 的更改也会被撤销。历史记录可逐步回退，并在重启时清除。导出不包括用户、证书和密码，而组和 SSH 公钥会被导出。导入采用追加方式，遇到现有条目时会失败；重置支持 `keep-users`、`skip-backup` 和 `run-after-reset`。
-   **[软件包](/docs/getting-started/installation-and-upgrade/packages/)和[升级](/docs/getting-started/installation-and-upgrade/upgrade/)**：从路由器安装和从文件安装，使用 `.auto.npk` 进行 `auto` 安装，禁用、卸载、降级以及日志消息均在 CHR 上捕获。针对每种架构从归档重建软件包表，新增 `hotspot`、`netinstall`、`openflow` 和 `wifi-halow-mm`，移除 `lora` 和 `lte`，并更正系统软件包文件名。升级页面涵盖状态文本、仅下载、额外软件包、通道降级、每周计划任务示例，以及仍运行 v6 的路由器一步升级到 v7。
-   **[CHR 安装](/docs/getting-started/installation-and-upgrade/install/chr-installation/)**：镜像以 ZIP 归档形式提供（OVA 除外），并更正免费许可证的措辞。
-   **[Linux 上的 Netinstall](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux/)**：选项表与 `netinstall-cli` 的帮助一致，并且记录了软件包文件名模式。

## 容器 {#containers}

-   **[Containers](/docs/containers/)**：属性表已移至 CLI 参考，`/container` 的 83 行中有 77 行已作说明，此外还包括 `config`、`envs`、`mounts`、`save` 和 `log`。该指南已在配有 2 GB 数据磁盘的 CHR 上测试；测试中，一个网桥上的 Container 可通过路由器访问另一个网桥上的 Container，因此隔离网络需要在其子网之间配置 forward 丢弃规则，同时保留互联网访问。默认注册表为 `docker.io`，而非 `lscr.io`；属性名为 `envlists`，而非 `envlist`。
-   **[Postgres Container](/docs/containers/user-guides/container-postgres/) 和 [mosquitto Container](/docs/containers/user-guides/container-mosquitto-mqtt-server/)**：Postgres 通过 dst-nat 规则访问 pgAdmin，而不是禁用 WebFig；两个 Container 共用 veth1 地址。mosquitto 的 TLS 配置将 `listener 8883` 放在 `tls_version` 之前，这是 mosquitto 2.x 的要求；首次启动时，RouterOS 会将镜像默认的 `mosquitto.conf` 复制到空挂载中，因此应直接在该处编辑文件，而不是通过 SFTP 下载。
-   **[可用应用](/docs/containers/apps/available-apps/)**：补充了列表中缺失的 5 个目录应用及其说明。

## 网络管理 {#network-management}

-   **[OpenFlow](/docs/network-management/openflow/)**：该示例现已可直接按原文运行于两个 CHR 上的 Faucet 控制器：`ether2` 和 `ether3`、控制器的文档地址，以及跨越表 0 至表 4 的 23 条流。页面说明：OpenFlow 端口上的数据包会跳过常规协议栈，因此此类端口上的地址不会响应；控制器离开后，路由器会保留已安装的流；以及如何管理路由器并从非 OpenFlow 端口访问控制器。YAML 代码块和位于可折叠区块中的完整流表为新增内容，端口和流统计信息已重新采集，并描述了所有 `/openflow` CLI 行。

## 桥接与交换 {#bridging--switching}

-   **[服务质量](/docs/bridging-and-switching/quality-of-service/)、[L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading/)、[Loop Protect](/docs/bridging-and-switching/user-guides/loop-protect/)**：L3HW 监控行说明计数器和设置，QoS 页面给出要读取的丢弃计数器，Loop Protect 则说明其阻止的端口。
-   **[二层配置错误](/docs/bridging-and-switching/user-guides/layer2-misconfiguration/)**：新增了关于网桥从端口上 VLAN 的警告，以及未定义数据包接收的表现形式。
-   **[交换芯片功能](/docs/bridging-and-switching/marvell-prestera-switch-chip-features/)**：动态交换机 ACL 规则现在会显示其注释。
-   **[NVIDIA DGX Spark 集群](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/)**：新增“线缆和链路”章节，包含每个交换机型号对应的 DAC 线缆、拆分选项和链路检查，并新增链路故障排查条目。CRS504 示例不再使用 802.3x 流控，因为仅承载集群流量的 fabric 不需要流控；该示例还显式设置 `fec91`，因为 `auto` 会使 100 Gbit/s 链路缺少前向纠错。CRS804 示例改用无损类上带 ECN 的 PFC，使批量 RDMA 可以共享它，并新增阈值章节和批量传输表。主机设置改为一个 systemd 服务，该服务在 fabric 接口存在之后、Docker 之前运行，因此重启后的单元绝不会在缺少 DSCP 信任和 PFC 的情况下启动模型服务器。启动脚本会完整列出，当单元没有对应其地址的 RoCEv2 GID 时停止；另有一条注释说明所需的 SSH 隧道，因为 API 会以明文 HTTP 传输密钥和提示。

## 高可用性解决方案 {#high-availability-solutions}

-   **[VRRP](/docs/high-availability-solutions/vrrp/)**：更正了关于硬件卸载 VRRP 源 MAC 地址的说明。
-   **[Failover](/docs/high-availability-solutions/load-balancing/failover-wan-backup/)、[PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier/)**：在收到支持报告后，修订了这两个页面的措辞。

## 用户指南 {#user-guides}

-   **[BGP FAQ](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/faq/)**：新增了关于使用 SNMP 监控 BGP 的条目。

## 硬件 {#hardware}

-   **硬件快速指南**：已发布 CRS106-1C-5S、CRS112-8P-4S-IN、CRS305-1G-4S+OUT 和 CRS310-1G-5S-4S+IN 快速指南，以及 Chateau 5G、Chateau 5G ax、Chateau 5G R16、Chateau LTE6-US、Chateau LTE6 ax 和 Chateau LTE18 ax 指南，每份均提供 PDF。LTE 型号新增了移动连接的检查步骤。

## CLI Reference

-   **证书、绑定、QoS、MACsec、LoRa**：重新生成的页面会采用当前参数集。
