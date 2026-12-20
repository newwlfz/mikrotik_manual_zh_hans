---
title: "文档更新 - 2026 年 11 月 24 日"
date: 2026-11-24T00:00:00.000Z
slug: /changelog-2026-11-24
source: https://manual.mikrotik.com/changelog/changelog-2026-11-24
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 24 日"
---

2026 年 11 月 24 日文档更改摘要。

## 容器 {#containers}

-   **[Containers](/docs/containers/)**：属性表已移至 CLI 参考，83 行 `/container` 中有 77 行已说明，另含 `config`、`envs`、`mounts`、`save` 和 `log`。容器指南已在带 2 GB 数据盘的 CHR 上测试：通过虚拟机断电重启启用 device-mode，原样运行 Pi-hole 示例，带健康检查的 nginx，低于 1 MB 的 `memory-max` 被拒绝，以及带提交和不带提交的 `save`。默认注册表为 `docker.io`，而非 `lscr.io`，属性名为 `envlists`，而非 `envlist`。隔离网络需要在其子网之间添加转发丢弃规则，因为一个网桥上的容器会经由路由器访问另一个网桥上的容器。对运行中的容器执行 `set` 会重启该容器。保存与重新导入示例现在包含完整程序、已定义的环境列表和捕获的输出；Docker 构建命令传入 `-f src/Dockerfile src`，因为仓库根目录没有 Dockerfile；页面要求使用较新的 Podman，因为旧版本无法构建 Pi-hole Dockerfile。
-   **[Container apps](/docs/containers/apps/)**：在 CHR 上测试：目录应用和自定义 iperf3 应用，包括状态值、UI URL、重启、更新、禁用、清理提示和全部移除。单服务应用的容器命名为 `app-<app>`。启用第一个应用会添加一个 1 GiB 的 `<disk>/swap` 文件，LAN 网络上的应用从 LAN DHCP 服务器获取地址，`use-https=yes` 且没有应用证书时，应用会等待反向代理。
-   **容器用户指南**：HAProxy、FreeRADIUS、Home Assistant、Matrix Synapse、ThingsBoard 和 RKE2 指南均已重新运行。HAProxy 具有可用的 Certbot 续订：选项位于 `cli.ini`，部署钩子通过其运行时 API 更新正在运行的代理。FreeRADIUS 移至独立子网，并新增针对未知客户端和错误密钥的故障排查。RKE2 以逗号列表形式传递 `cmd`，因为 RouterOS 会在内嵌双引号处拆分列表。ThingsBoard 使用 PEM 文件和環境变量，因为 RouterOS 的 PKCS#12 导出不再可用作 Java 密钥库。

## 存储 {#storage}

-   **[存储](/docs/storage/)**：已更正软件包内容。Btrfs、XFS、RAID、加密磁盘、NFS、iSCSI、NVMe over TCP 和 `/file/sync` 需要 rose-storage 软件包，而 SMB 客户端和 SSHFS 属于基础系统。
-   **[RAID](/docs/storage/raid/)、[热备盘](/docs/storage/raid/hot-spare/)**：已使用六块虚拟磁盘进行测试。更换的磁盘不会自行加入降级阵列，因此新增“更换故障磁盘”一节，标记故障成员、设置 `raid-master=none`，并以相同的 `raid-role` 添加新磁盘，从而启动重建。页面现在描述重建期间的状态，而不是 `raid-state`。
-   **[Btrfs](/docs/storage/btrfs/)、[RAID](/docs/storage/btrfs/raid/)、[快照](/docs/storage/btrfs/snapshots/)、[维护](/docs/storage/btrfs/maintenance/)**：已使用虚拟磁盘进行测试。RouterOS 设备之间的快照传输已改写为可行的方法：发送到文件、复制文件、从文件接收。`scrub-cancel` 和 `balance-cancel` 需要文件系统参数。保留了 `replace-device` 流程，并新增了经过测试的替代方案：使用 `add-device` 和 `remove-device`。
-   **[加密存储](/docs/storage/encrypted-storage/)**：已使用加密的 ext4 磁盘和 RAID 1 上的加密 Btrfs 进行测试。路由器存储密钥并在启动时打开设备，因此加密保护的是被移除的磁盘，而不是被盗的路由器。`export` 隐藏密钥，`show-sensitive` 显示密钥。
-   **[NVMe over TCP](/docs/storage/nvme-over-tcp/)**：客户端使用 `nvme-tcp-nqn` 并传入完整 NQN，而不是 `nvme-tcp-name`；服务器端口为 `nvme-tcp-server-port`。新增一节介绍如何通过 `nvme-tcp-server-allow-host-name` 和 `nvme-tcp-host-name` 仅允许指定主机。
-   **[iSCSI](/docs/storage/iscsi/)、[NFS](/docs/storage/nfs/)、[SMB](/docs/storage/smb/)、[rsync](/docs/storage/rsync/)、[SSHFS](/docs/storage/sshfs/)**：每个页面均已使用 Linux 和 RouterOS 客户端进行测试。NFS 导出一棵目录树，每块共享磁盘对应一个文件夹，`nfs-share` 挂载其中一个文件夹。SMB 访客用户默认启用且无需密码即可读取所有共享，因此示例将其禁用，并且共享文件夹不会自动创建。`/file/sync` 通过 WinBox 协议在 TCP 8291 上登录，无需 rsync 守护进程。SSHFS 属于基础系统。

## 桥接与交换 {#bridging--switching}

-   **[网桥](/docs/bridging-and-switching/)**：`/interface/bridge/port` 设置已移至 CLI 参考文档，已记录 `trusted-ipsg`，已说明 `parent`，priority 字段体现其实际含义。静态主机 VLAN 条目不再报告 external 标志，STP 监视器输出使用实际字段名，其中 `port-id` 表示端口优先级和唯一 ID。
-   **[邻居发现](/docs/system-information-and-utilities/neighbor-discovery/)**：只要启用 IPv6，MNDP 就会在 IPv4 通告之外同时发送 IPv6 通告，即使接口未配置 IPv6 地址也是如此，因此当只有主接口拥有 IPv6 地址时，网桥或 bonding 从端口仍会发送通告。通告从顶层主接口发出，优先使用链路本地地址，IPv6-Address 选项仅列出该主接口的有效单播地址。
-   **[SwOS](/docs/bridging-and-switching/swos/)**：SwOS 页面带有 SwitchOS 名称和标签。

## 无线 {#wireless}

-   **[CAPsMAN](/docs/wireless/wifi/capsman/)**：改进了关于配置管理器的说明。

## 管理工具 {#management-tools}

-   **[Branding](/docs/management-tools/branding/)、[FlashFig](/docs/management-tools/flashfig/)、[MikroTik 移动应用](/docs/management-tools/mikrotik-mobile-app/)、[Quick Set](/docs/management-tools/quick-set/)、[WinBox 旧版](/docs/management-tools/winbox-legacy/)**：对无法在实验室中测试的页面进行了渲染、替代文本和措辞检查。FlashFig 的 `flash-boot` 值不再包含不换行连字符，此前这些连字符会导致复制的值无效。WinBox 旧版为 21 张截图添加了替代文本，并将 v4 快捷方式链接到 WinBox 页面。

## 入门 {#getting-started}

-   **[AWS 上的 CHR](/docs/getting-started/installation-and-upgrade/install/chr-installation/aws/):** Marketplace AMI 确实存在。测试启动会使用 `/user/ssh-keys` 中的密钥以 `admin` 身份登录，admin 密码已过期，且密码登录被拒绝，因此密钥登录是唯一的登录方式。

## 硬件 {#hardware}

-   **[RouterOS 中的 MTU](/docs/hardware/mtu-in-routeros/)**：更正了 hAP ac2 的 `max-L2MTU`，并说明了大 MTU 的内存开销。
-   **硬件快速指南**：发布了 CRS310-8G+2S+IN、CRS312-4C+8XG-RM、CRS318-16P-2S+OUT、CRS326、CRS354、CRS504 和 CRS510 指南，以及 CSS610-1Gi-7R-2S+OUT、CSS610-8G-2S+IN、CSS610-8P-2S+IN 和 CSS610-8P-2S+OUT 指南，每个指南均附带 PDF。

## 有线连接 {#wired-connections}

-   **[有线接口兼容性](/docs/wired-connections/mikrotik-wired-interface-compatibility/)**：列出了 S+RJ10 修订版 3 的改进。

## CLI Reference

-   **[交换机 QoS](/docs/cli-reference/interface/ethernet/switch/qos/profile/)、[交换机规则](/docs/cli-reference/interface/ethernet/switch/rule/)**：`cpu-high-priority` 要求交换机规则中包含 to-CPU 动作，并说明了 QoS 动作参数。
