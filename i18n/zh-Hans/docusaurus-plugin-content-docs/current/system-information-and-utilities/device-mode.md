---
sidebar_key: "system-information-and-utilities/device-mode"
sidebar_position: 2
title: "设备模式"
description: "Device-mode 将 RouterOS 功能限制在可控范围内，以防路由器被滥用；更改它需要物理确认。内容涵盖各模式、按功能划分的开关、允许的版本以及标记状态。"
tags:
  - 'device-mode'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/device-mode
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T10:14:42.937Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "设备模式"
---

**device-mode** 限制对特定配置选项的访问。它保护路由器及网络，防止获得未授权访问的攻击者将设备用作攻击其他网络的网关。

可用的模式有 `advanced`、`home`、`basic` 和 `rose`。新设备出厂时已配置好模式：CCR 和 1100 系列设备为 `advanced`（此前为 `enterprise`），家用路由器为 `home`，其他设备为 `basic`。在引入出厂模式之前生产的设备使用 `advanced`，升级 RouterOS 后仍保持该模式。

在 [`/system/device-mode`](/docs/system-information-and-utilities/device-mode) 菜单中检查当前设置。

```ros
[admin@MikroTik] > /system/device-mode/print 
                 mode: advanced     
     allowed-versions: 7.24.4..7.*,7.23.7..7.23.*,6.49.22..6.49.*
              flagged: no           
     flagging-enabled: yes          
            scheduler: yes          
                socks: yes          
                fetch: yes          
                 pptp: yes          
                 l2tp: yes          
       bandwidth-test: yes          
          traffic-gen: no           
              sniffer: yes          
                ipsec: yes          
                romon: yes          
                proxy: yes          
              hotspot: yes          
                  smb: yes          
                email: yes          
             zerotier: yes          
            container: no           
  install-any-version: no           
           partitions: no           
          routerboard: no          
        attempt-count: 0   
```

已授权用户可以更改 device-mode 参数，但批准更改需要物理操作。请通过设备上的 reset 或 mode 按钮确认更改，或执行“冷重启”——拔掉电源。常规重启不会确认更改，而是会取消更改。确认后，无论采用哪种方式，**设备都会重启**。

## 在 WinBox 中检查 Device-mode {#check-device-mode-in-winbox}

打开 **System > Device Mode** 以查看限制：

1. **Mode** 和 **Allowed Versions** 用于标识已配置的模式以及允许的 RouterOS 版本。
2. 各工具字段显示允许的操作。例如，当 **Scheduler**、**Fetch** 或 **Email** 中某个工具报告 Device-mode 限制时，请检查对应项。

![WinBox Device Mode overview with the current mode and per-tool restrictions](/img/8bc9340a46cf09de.webp)

截图显示的是路由器已存在 `rose` 配置，并非出厂默认配置。概览为只读。**Update** 操作将启动模式变更，该操作需要物理确认并重启设备（请参阅下一节）。

## 更改 device-mode {#change-device-mode}

使用 [`update`](/docs/cli-reference/system/device-mode/update) 命令更改模式或单个功能。

将模式更改为 `home`：

```ros
[admin@MikroTik] > /system/device-mode/update mode=home
  update: turn off power or reboot by pressing reset or mode button in 5m to activate changes
```

如果未及时确认更新，模式变更将被取消。要自行取消待处理的更新，请运行不带参数的 `/system/device-mode/update`；它会报告 `canceled previous update`。在另一个更新待处理时带参数运行 `update` 会取消该待处理的更新，且其自身不会被应用；请再次运行以启动新的更新。

:::note
部分 EOL 产品仅通过断电重启确认模式更改，而不是通过按下按钮确认。
:::

拥有访问权限的攻击者可准备一项 device-mode 更改并使其保持待处理状态。该项更改会在下一次按下按钮或断电重启时激活，即使管理员并不知道更改内容。为降低该风险，在未重置的情况下仅允许三次更新尝试。每个带参数的 `update` 请求都会增加 **attempt-count** 计数器，包括被拒绝的请求在内；取消待处理更新的请求则不会。当计数器达到 3 时，后续请求将被拒绝，并开启一个时长等于该请求的 `activation-timeout` 的重置窗口。在确认更新后，或在重置窗口内按下按钮或断电重启后，计数器会重置。过期的请求和普通重启不会重置该计数器。

```ros
[admin@MikroTik] > /system/device-mode/update container=yes 
  update: too many unsuccessful attempts, turn off power or reboot by pressing reset or mode button in 5m to reset attempt-count
```

指定 `mode` 的命令会替换整个 device-mode 配置：除同一命令中给出的设置外，所有按功能划分的设置都会丢失。`print config` 的输出仅显示与模式默认值不同的设置。

```ros
[admin@MikroTik] > /system/device-mode/update mode=home email=yes fetch=yes
  update: turn off power or reboot by pressing reset or mode button in 5m to activate changes
-- reboot --
[admin@MikroTik] > /system/device-mode/print config
              mode: home
  allowed-versions: 7.24.4..7.*,7.23.7..7.23.*,6.49.22..6.49.*
             fetch: yes
             email: yes
[admin@MikroTik] > /system/device-mode/update mode=advanced sniffer=no
  update: turn off power or reboot by pressing reset or mode button in 5m to activate changes
-- reboot --
[admin@MikroTik] > /system/device-mode/print config
              mode: advanced
  allowed-versions: 7.24.4..7.*,7.23.7..7.23.*,6.49.22..6.49.*
           sniffer: no
```

`fetch` 和 `email` 覆盖项已被移除，因为第二次模式更改已将其替换。仅指定按功能划分的设置的命令只更改这些设置：

```ros
[admin@MikroTik] > /system/device-mode/update hotspot=no
  update: turn off power or reboot by pressing reset or mode button in 5m to activate changes
-- reboot --
[admin@MikroTik] > /system/device-mode/print config
              mode: advanced
  allowed-versions: 7.24.4..7.*,7.23.7..7.23.*,6.49.22..6.49.*
           sniffer: no
           hotspot: no
```

已禁用的功能会拒绝交互式命令：

```ros
[admin@MikroTik] > /system/device-mode/print config
              mode: advanced
  allowed-versions: 7.24.4..7.*,7.23.7..7.23.*,6.49.22..6.49.*
           sniffer: no
           hotspot: no
[admin@MikroTik] > /tool/sniffer/quick 
failure: not allowed by device-mode
```

仍可添加已禁用功能的配置；该条目在创建时处于禁用状态，并带有注释，说明 device-mode 不允许该操作：

```ros
[admin@MikroTik] > /ip/hotspot/add interface=ether1 
[admin@MikroTik] > /ip/hotspot/print 
Flags: X - DISABLED
Columns: NAME, INTERFACE, PROFILE, IDLE-TIMEOUT
#   NAME      INTERFACE  PROFILE  IDLE-TIMEOUT
;;; inactivated, not allowed by device-mode
0 X hotspot1  ether1     default  5m          
```

### 在 AWS 中的 CHR 上确认更改 {#confirm-the-change-on-a-chr-in-aws}

CHR 没有按钮，也没有电源线。在 [AWS EC2 实例](/docs/getting-started/installation-and-upgrade/install/chr-installation/aws) 上停止并启动实例以确认更改。EC2 **Reboot** 不会确认此更改。

1. 请求更改：

   ```ros
   [admin@MikroTik] > /system/device-mode/update container=yes
     update: turn off power in 5m to activate changes
   ```

2. 在超时之前，在 EC2 控制台中选择该实例，然后选择 **Instance state > Stop instance**，或使用 AWS CLI：

   ```bash
   aws ec2 stop-instances --instance-ids i-0123456789abcdef0
   ```

3. 等待实例状态变为 **Stopped**，然后选择 **Instance state > Start instance**：

   ```bash
   aws ec2 wait instance-stopped --instance-ids i-0123456789abcdef0
   aws ec2 start-instances --instance-ids i-0123456789abcdef0
   ```

4. 登录并检查结果：

   ```ros
   [admin@MikroTik] > /system/device-mode/print
   ...
               container: yes
   ...
           attempt-count: 0
   ```

实例停止再启动后，其公共 IPv4 地址会发生变化，除非已关联 Elastic IP 地址。如果停止操作耗时超过默认的 5 分钟，可通过 `update` 命令的 `activation-timeout` 参数给予更长时间。

## 使用 Netinstall 或 FlashFig 配置 device-mode {#configure-device-mode-with-netinstall-or-flashfig}

Netinstall 和 FlashFig 在配置设备时可以设置 **device-mode**、**protected-routerboot** 及其他设置。

详情请参阅 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 和 [FlashFig](/docs/management-tools/flashfig) 文档。

## 可用的 device-mode 模式 {#available-device-mode-modes}

共有四种模式可用（`advanced` 为默认模式），每种模式都会禁用一部分功能。没有任何模式会启用全部功能——即使在 `advanced` 模式下，某些功能也必须显式启用。`rose` 与 `advanced` 类似，面向 RDS 及类似设备，适用于大量使用磁盘且出厂即支持 Container 的场景。下表列出各功能所控制的内容。除非显式启用，否则 **traffic-gen**、**container**、**partitions** 和 **routerboard** 在所有模式下均处于禁用状态。

| 功能 / 属性 | 相关操作 / 不可用的菜单 | Home | Basic | Advanced | ROSE |
| :-- | :-- | :-- | :-- | :-- | :-- |
| [**带宽测试**](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test) | `/tool/bandwidth-test`, `/tool/bandwidth-server`, `/tool/speed-test` | 否 | 否 | 是 | 是 |
| [**容器**](/docs/containers) | 所有容器功能。 | 否 | 否 | 否 | 是 |
| [**邮件**](/docs/system-information-and-utilities/e-mail) | `/tool/e-mail` | 否 | 是 | 是 | 是 |
| [**Fetch**](/docs/system-information-and-utilities/fetch) | `/tool/fetch` | 否 | 是 | 是 | 是 |
| [**热点**](/docs/authentication-authorization-accounting/hotspot-captive-portal) | `/ip/hotspot` | 否 | 否 | 是 | 是 |
| **安装任意版本** | RouterOS 将不再允许安装 **allowed-versions** 列表之外的版本。 | 否 | 否 | 否 | 否 |
| [**IPsec**](/docs/virtual-private-networks/ipsec) | `/ip/ipsec` | 是 | 是 | 是 | 是 |
| [**L2TP**](/docs/virtual-private-networks/l2tp) | `/interface/l2tp-server`, `/interface/l2tp-client` | 是 | 是 | 是 | 是 |
| [**分区**](/docs/system-information-and-utilities/partitions) | `/partitions` — 不允许更改分区数量。如果路由器无法启动，仍可引导至其他分区。崩溃恢复不受限制。 | 否 | 否 | 否 | 否 |
| [**PPTP**](/docs/virtual-private-networks/pptp) | `/interface/pptp-server`, `/interface/pptp-client` | 是 | 是 | 是 | 是 |
| [**代理**](/docs/network-management/proxy/web-proxy) | `/ip/proxy` | 否 | 否 | 是 | 是 |
| [**RoMon**](/docs/management-tools/romon) | `/tool/romon` | 否 | 是 | 是 | 是 |
| [**RouterBOARD 设置**](/docs/hardware/routerboard) | `/system/routerboard/settings`（自动升级选项除外） | 否 | 否 | 否 | 否 |
| [**调度器**](/docs/system-information-and-utilities/scheduler) | `/system/scheduler` | 否 | 是 | 是 | 是 |
| [**SMB**](/docs/storage/smb) | `/ip/smb` | 是 | 是 | 是 | 是 |
| [**嗅探器**](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) | `/tool/sniffer` | 否 | 是 | 是 | 是 |
| [**SOCKS 代理**](/docs/network-management/socks) | `/ip/socks` | 否 | 否 | 是 | 是 |
| [**流量生成器**](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) | `/tool/traffic-generator`, `/tool/flood-ping`, `/tool/ping-speed` | 否 | 否 | 否 | 否 |
| [**ZeroTier**](/docs/virtual-private-networks/zerotier) | `/zerotier` | 否 | 否 | 是 | 是 |

由 device-mode 控制的每项功能均可单独启用或禁用。

例如，当 **scheduler** 被禁用时，`/system/scheduler` 无法执行任何操作。如果设备运行在 `home` 模式，但配置中需要 `zerotier`，请运行 `/system/device-mode/update zerotier=yes`，并通过物理接触设备进行确认。在双启动设备上，device-mode 会限制 SwOS/RouterOS 之间的切换；可使用 `/system/device-mode/update routerboard=yes` 启用该切换。

## 允许的版本 {#allowed-versions}

**allowed-versions** 参数列出了 MikroTik 认为安全的 RouterOS 版本，这些版本不存在攻击者可利用的严重漏洞。

该列表作为独立于已安装版本之外的一层额外保护，用于防止攻击者逐步降级到已知存在漏洞的版本。升级到带有更新 **allowed-versions** 列表的版本会覆盖旧列表；降级则不会更改该列表。启用 **install-any-version** 时，该列表会被忽略。

## 标记状态 {#flagged-status}

RouterOS 在启动时会分析整个配置，检查是否存在未授权访问的迹象。如果发现可疑配置，设备会将其禁用，并将 **flagged** 设置为 *yes*，从而实施额外的限制。

```ros
[admin@MikroTik] > /system/device-mode/print 
     mode: advanced
  flagged: yes
...
```

在 flagged 状态下，当前配置仍可继续工作，但无法执行以下操作：

- bandwidth-test、traffic-generator 和 sniffer
- 在 system scheduler、SOCKS proxy、PPTP、L2TP、IPsec、proxy 和 SMB 中启用或创建条目的配置操作（禁用或删除这些条目仍然有效）。

尝试执行这些操作会返回错误：

```ros
[admin@MikroTik] > /tool/sniffer/quick 
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
[admin@MikroTik] > /interface/l2tp-client/add connect-to=192.0.2.1 user=user1
failure: configuration flagged, check all router configuration for unauthorized changes and update device-mode
```

要退出标记状态，请运行 `/system/device-mode/update flagged=no`，然后通过按下按钮或进行一次电源循环来确认：切断电源，或对虚拟机执行硬重启。

:::danger
尽管系统已禁用触发标记状态的任何看似恶意的规则，但在退出标记状态之前，请检查所有配置中是否存在其他未知条目。如果系统已被标记，应假定系统已被入侵，并在重新启用系统之前审核所有设置。审核完成后，请更改所有系统密码，并升级到最新 RouterOS 版本。
:::
