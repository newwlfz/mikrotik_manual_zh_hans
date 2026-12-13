---
title: "配置管理"
description: "本页介绍 MikroTik RouterOS 中的配置管理，详细说明如何通过 `/system/history` 接口或 CLI 命令撤销和重做操作，并给出防火墙规则修改示例。"
tags:
  - 'configuration-management'
  - 'system-backup'
  - 'safe-mode'
source: https://manual.mikrotik.com/docs/7.24/getting-started/configuration-management
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "配置管理"
translated_at: "2026-12-13T12:38:02.423Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本文介绍用于配置管理的一组命令。

## 配置撤销与重做 {#configuration-undo-and-redo}

在 GUI 中执行的任何操作或在 CLI 中执行的任何命令都会记录在 `/system/history` 中。可以通过在 CLI 中运行 undo 或 redo 命令，或在 GUI 中单击 Undo 和 Redo 按钮，来撤销或重做任何操作。

以下简单示例演示如何添加防火墙规则，以及如何撤销和重做该操作：

```ros
[admin@v7_ccr_bgp] /ip/firewall/filter> add chain=forward action=drop 

[admin@v7_ccr_bgp] /ip/firewall/filter> print 
Flags: X - disabled, I - invalid; D - dynamic 
0 X chain=input action=drop protocol=icmp src-address=10.155.101.1 log=no 
log-prefix=""

1 chain=forward action=drop

[admin@v7_ccr_bgp] /ip/firewall/filter> /system/history/print 
Flags: U - undoable, R - redoable, F - floating-undo
Columns: ACTION, BY, POLICy
ACTION BY POLIC
F filter rule added admin write
U --- write
[admin@v7_ccr_bgp] /ip/firewall/filter>
```

已添加一条防火墙规则，在 `/system/history` 中可以看到执行过的所有操作。

现在撤销全部操作：

```ros
[admin@v7_ccr_bgp] /ip/firewall/filter> /undo 
[admin@v7_ccr_bgp] /ip/firewall/filter> print 
Flags: X - disabled, I - invalid; D - dynamic 
0 X chain=input action=drop protocol=icmp src-address=10.155.101.1 log=no 
log-prefix=""

[admin@v7_ccr_bgp] /ip/firewall/filter>
```

如您所见，防火墙规则已消失。  
现在重做上一次更改：

```ros
[admin@v7_ccr_bgp] /ip/firewall/filter> /redo 
[admin@v7_ccr_bgp] /ip/firewall/filter> print 
Flags: X - disabled, I - invalid; D - dynamic 
0 X chain=input action=drop protocol=icmp src-address=10.155.101.1 log=no 
log-prefix=""

1 chain=forward action=drop 

[admin@v7_ccr_bgp] /ip/firewall/filter>
```

系统历史记录能够显示在执行“Undo”或“Redo”操作期间将要执行的确切 CLI 命令，即使通过 GUI 执行该操作也是如此。例如，从 WinBox 添加一条 TCP accept 规则后的详细历史输出：

```ros
[admin@v7_ccr_bgp] /system/history> print detail 
Flags: U - undoable, R - redoable, F - floating-undo 
 F redo=
      /ip/firewall/filter/add action=accept chain=forward disabled=no log=no \
          log-prefix="" protocol=tcp
    undo=/ip/firewall/filter/remove *4 action="filter rule added" by="admin" 
    policy=write time=2019-10-10 18:51:05 

 F redo=/ip/firewall/filter/add action=accept chain=forward 
    undo=/ip/firewall/filter/remove *3 action="filter rule added" by="admin" 
    policy=write time=2019-10-10 18:49:03 

U redo="" undo="" action="---" by="" policy=write time=2019-09-27 13:07:35 
[admin@v7_ccr_bgp] /system/history> 
```

## 安全模式 {#safe-mode}

有时，更改路由器配置可能会使路由器无法访问（本地控制台除外）。这通常是误操作造成的，但连接已断开时，无法撤销上一次更改。可使用安全模式将此类风险降至最低。

WinBox GUI 中的 **“Safe Mode”** 按钮可用于进入安全模式；在 CLI 中，可通过键盘快捷键 <kbd>F4</kbd> 或按 **[CTRL]+[X]** 进入。若要不保存 CLI 中所做的更改并退出，请按 **[CTRL]+[D]**。

![](/img/dccbcfe9483d3bf9.webp)

```ros
[admin@MikroTik] /ip/route>[CTRL]+[X] 
[Safe Mode taken] 
[admin@MikroTik] /ip/route<SAFE>
```

显示 **Safe Mode taken** 消息，提示符也会随之变化，以表明当前会话已处于安全模式。在路由器处于安全模式期间所做的所有配置更改（包括来自其他登录会话的更改），若安全模式会话异常终止，都会被自动撤销。在系统历史记录中，可以查看所有此类将被自动撤销并带有 **F** 标志的更改：

```ros
[admin@MikroTik] /ip/route> 
[Safe Mode taken] 
[admin@MikroTik] /ip/route<SAFE> add 
[admin@MikroTik] /ip/route<SAFE> /system/history/print 
Flags: U, F - FLOATING-UNDO 
Columns:
 ACTION, BY, POLICY ACTION BY POLICY 
F route 0.0.0.0/0 added admin write 
```

如果 telnet 连接（或 WinBox 终端）被断开，那么一段时间后（TCP 超时为 **9** 分钟），在安全模式下所做的所有更改都会被撤销。使用 **[Ctrl]+[D]** 退出会话也会撤销所有安全模式更改，而 **/quit** 则不会。

如果其他用户尝试进入安全模式，系统会显示以下消息：

```ros
[admin@MikroTik] >
Hijacking Safe Mode from someone - unroll/release/don't take it [u/r/d]:
```

- [u] - 撤销安全模式下的所有更改，并将当前会话置于安全模式。
- [r] - 保留安全模式下的当前所有更改，并将当前会话置于安全模式。安全模式的原持有者会收到相关通知。

```ros
[admin@MikroTik] >
[Safe mode released by another user]
```

- [d] - 保持一切原样。

如果在 safe mode 下进行了过多更改，而历史记录中没有足够空间保存全部更改（目前历史记录最多保留最近 100 个操作），则会话将自动退出 safe mode，且不会自动撤销任何更改。因此，在 safe mode 下最好分小步更改配置。连续按两次 **[Ctrl]**+**[X]** 是清空 safe mode 操作列表的简便方法。

## 系统备份与恢复 {#system-backup-and-restore}

[系统备份](/docs/getting-started/configuration-management/backup)是以二进制格式完整克隆路由器配置的方式。

有关备份与恢复的更多信息，请参阅[此处](/docs/getting-started/configuration-management/backup)。

## 配置的导出与导入 {#configuration-export-and-import}

RouterOS 支持以纯文本格式导出和导入部分配置。该方法可用于在不同设备之间复制配置片段，例如将整台路由器的防火墙配置克隆到另一台路由器。

导出命令可在各个菜单中执行（此时仅导出该菜单及其所有子菜单的配置），也可在根菜单中执行以导出完整配置；该命令仅在 CLI 中可用。

:::danger
Export 命令不会导出系统用户密码、已安装的证书、SSH 密钥、Dude 或 User-manager 数据库。

[已安装的证书](/docs/authentication-authorization-accounting/certificates#export-certificate)、[Dude](/docs/management-tools/dude) 和 [User Manager](/docs/authentication-authorization-accounting/user-manager#database) 数据库必须手动导出，再导入到新设备。

系统用户密码和用户 SSH 密钥无法导出。

**警告：** 导入配置时，建议使用与导出配置时相同的 RouterOS 版本，以免某些命令在其中一个 RouterOS 版本中不存在。
:::

### 配置导出 {#configuration-export}

The following command parameters are accepted:

| 属性 | 说明 |
| :-- | :-- |
| **compact** | 仅输出已修改的配置。从 v6rc1 开始，“export compact” 成为默认行为，因此 “export” 和 “export compact” 现在会产生相同的输出。 |
| **file** | 将配置导出到指定文件。未指定文件时，导出输出会打印到终端。 |
| **path** | 该参数允许从路由器的整体配置中纳入或排除特定的配置菜单。 |
| **show-sensitive** | 显示敏感信息，例如密码、密钥等。默认情况下，敏感信息会被隐藏。[包含敏感参数的菜单列表](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters) |
| **terse** | 使用该参数时，export 命令会将配置输出为独立行上的完整命令，每行都包含相应的菜单路径。 |
| **verbose** | 使用该参数时，export 命令会输出全部配置参数和项目，包括默认值。 |

例如，从 `/ip/address` 菜单导出配置并将其保存到文件：

```ros
    [admin@MikroTik] > /ip/address/print
    Flags: X - disabled, I - invalid, D - dynamic
    #   ADDRESS            NETWORK         BROADCAST       INTERFACE
    0   10.1.0.172/24      10.1.0.0        10.1.0.255      bridge1
    1   10.5.1.1/24        10.5.1.0        10.5.1.255      ether1
    [admin@MikroTik] > /ip/address/export file=address
    [admin@MikroTik] > /file/print
    # NAME                            TYPE         SIZE       CREATION-TIME
    0  address.rsc                     script       315        2003-12-23 13:21:48
    [admin@MikroTik] >
```

默认情况下，export 命令仅写入用户修改过的配置，RouterOS 的默认值会被省略。

例如，IPSec 默认策略不会被导出；如果修改了某个属性，则只会导出修改的内容：

```ros
    [admin@rack1_b4] /ip/ipsec/policy> print
    Flags: T - template, X - disabled, D - dynamic, I - inactive, * - default
    0 T * group=default src-address=::/0 dst-address=::/0 protocol=all
          proposal=default template=yes
    [admin@rack1_b4] /ip/ipsec/policy> export
    # 1970-04-02 17:59:14 by RouterOS 6.22
    # software id = DB0D-LK67
    #
    [admin@rack1_b4] /ip/ipsec/policy> set 0 protocol=gre
    [admin@rack1_b4] /ip/ipsec/policy> export
    # 1970-04-02 17:59:30 by RouterOS 6.22
    # software id = DB0D-LK67
    #
    /ip/ipsec/policy
    set 0 protocol=gre
```

导出整个 `/ip/firewall` 配置（`/ip/firewall/nat` 除外）的示例

```routeros
/export path=/ip/firewall,!/ip/firewall/nat

/ip/firewall/address-list
add address=1.1.1.1 list=dns
/ip/firewall/filter
add action=passthrough chain=unused-hs-chain comment="place hotspot rules here" disabled=yes
add action=add-src-to-address-list address-list=12345 address-list-timeout=15s chain=input disabled=yes
add action=accept chain=output dst-port=80,443 log=yes protocol=tcp
/ip/firewall/mangle
add chain=prerouting
add action=accept chain=prerouting
add action=accept chain=prerouting dst-address=192.168.88.0/24 in-interface=ether2
```

:::info
Note:

**\*** 标记表示该条目为系统默认，无法手动删除。
:::

以下是包含默认系统条目的所有菜单列表

| 菜单 | 默认条目 |
| :-- | :-- |
| `/interface/wireless/security-profiles` | default |
| `/ppp/profile` | "default", "default-encryption" |
| `/ip/hotspot/profile` | default |
| `/ip/hotspot/user/profile` | default |
| `/ip/ipsec/policy` | default |
| `/ip/ipsec/policy/group` | default |
| `/ip/ipsec/proposal` | default |
| `/ip/ipsec/mode-conf` | read-only |
| `/ip/smb/shares` | pub |
| `/ip/smb/users` | guest |
| `/ipv6/nd` | any |
| `/mpls/interface` | all |
| `/routing/bfd/interface` | all |
| `/routing/bgp/instance` | default |
| `/routing/ospf/instance` | default |
| `/routing/ospf/area` | backbone |
| `/routing/ospf-v3/instance` | default |
| `/routing/ospf-v3/area` | backbone |
| `/snmp/community` | public |
| `/tool/mac-server/mac-winbox` | all |
| `/tool/mac-server` | all |
| `/system/logging` | "info", "error", "warning", "critical" |
| `/system/logging/action` | "memory", "disk", "echo", "remote" |
| `/queue/type` | "default", "ethernet-default", "wireless-default", "synchronous-default", "hotspot-default", "only-hardware-queue", "multi-queue-ethernet-default", "default-small" |

:::danger
如果某个特定菜单无法响应 export 命令，从 RouterOS v7.11 开始，export 命令输出中会在超时后打印一条错误消息（"#error exporting "/xxx" (timeout)"），然后继续处理下一个菜单。
:::

从 RouterOS 7.13 开始，可以导出特定菜单的部分内容。例如，可以导出路由器上多个地址列表中的某个特定地址列表。

```
[admin@MikroTik] > ip firewall address-list export where list=mylist

```

### 配置导入 {#configuration-import}

根菜单命令 import 可用于从指定文件运行配置脚本。脚本文件（扩展名为“.rsc”）可以包含任意控制台命令，包括复杂脚本。

例如，加载已保存的配置文件

```ros
[admin@MikroTik] > import address.rsc
Opening script file address.rsc

Script file loaded and executed successfully
[admin@MikroTik] >
```

`import` 命令允许指定以下参数：

| 属性 | 说明 |
| :-- | :-- |
| **from-line** | 从指定的行号开始执行脚本。该选项仅在 verbose 模式下可用。 |
| **file-name** | 要执行的脚本（.rsc）文件名。 |
| **verbose** | 逐行读取文件并逐行执行，便于更轻松地调试语法或其他错误。 |
| **dry-run** | 模拟导入而不进行任何配置更改，有助于发现语法错误。该选项仅在 verbose 模式下可用。 |

:::tip
如果设备具有需要替换的默认配置或现有配置，则必须执行配置重置。

这包括使用命令 `/system/reset-configuration` no-defaults=yes 应用干净的空配置，然后重启设备。
:::

### 自动导入 {#auto-import}

也可以通过 FTP 或 SFTP 将脚本上传到路由器后**自动**执行。脚本文件必须使用扩展名 \*.auto.rsc 命名。文件中的命令执行完毕后，会创建新的 \*.auto.log 文件，其中包含导入成功或失败的信息。

:::tip
要使文件自动执行，文件名中必须包含 .auto.rsc。
:::

### 导入故障排除 {#import-troubleshooting}

#### 导出的 .rsc 文件中需要注意的配置部分 {#configuration-parts-to-watch-out-for-in-exported-rsc-files}

在尝试导入到新设备之前，应从使用 /export 创建的导出文件中删除以下内容：

- 接口重命名会与默认的 ethernet 命名方案冲突。

```ros
/interface/ethernet
set [ find default-name=ether5 ] auto-negotiation=no name=ether1-gateway
set [ find default-name=ether6 ] name=ether2
set [ find default-name=ether7 ] name=ether3
set [ find default-name=ether8 ] name=ether4
set [ find default-name=ether1 ] name=ether5
set [ find default-name=ether2 ] name=ether6
set [ find default-name=ether3 ] name=ether7
set [ find default-name=ether4 ] name=ether8
```

- 在较旧版本中，“export”的默认条目可能会以“add”命令而不是“set”命令显示。导入前应先编辑，以避免出错。
- 检查物理接口的总数是否与新、旧设备一致。如果有缺失，.rsc 导入时将会出错。

如果导入出现问题，请尝试以下操作：

- 使用 **dry-run** 参数模拟导入，而不做任何配置更改。这有助于发现语法错误。该选项仅在 verbose 模式下可用。
- 重置该设备的配置。
- 使用“verbose=yes”参数再次运行导入命令。它会在遇到已出现过的问题时停止导入过程，同时也会显示导出失败的位置。这样就能看出需要在 .rsc 导入文件中修改的地方。

#### 启动延迟 {#startup-delay}

如果您的配置依赖于在执行命令时可能尚未启动的接口，建议引入延迟或监控，直到所有需要的接口都可用。以下示例脚本可让您设置预期需要的接口数量，以及等待这些接口可用的时长：

```ros
{
:local i 0
#Number of interfaces. It is necessary to reconfigure this number for each device (/interface/print count-only)
:local x 10
#Max time to wait
:local t 30
while ($i < $t && [:len [/interface/find]] < $x) do={
:put $i
:set $i ($i + 1)
:delay 1
}
if ($i = $t) do={
:log warning message="Could not load all physical interfaces"
} else={
#Rest of your script
}
}
```

上述脚本将等待直到可见 10 个接口，或等待 30 秒。如果此时没有 10 个接口，它会在日志中写入一条消息。请根据需求修改变量。

## 配置重置 {#configuration-reset}

RouterOS 允许使用 `/system/reset-configuration` 命令重置配置。

此命令会清除路由器的全部配置，并将其恢复为出厂默认设置，包括登录名和密码（用户名为 'admin'，密码为空；对于某些型号，则为贴纸上的用户密码和无线密码）。有关默认配置的更多详细信息，[请参阅列表](/docs/getting-started/configuration-management/default-configurations)。

执行配置重置命令后，路由器将重启并加载默认配置。从 7.13 版本开始，重置后将显示许可证提示，并提供查看最终用户许可协议的选项。

:::tip
重置前会保存现有配置的备份文件。这样，如果误执行了重置，也可以轻松恢复之前的任意配置。

**注意：** 如果路由器是使用 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 安装的，并且将某个脚本指定为初始配置，则重置命令在清除配置后会执行该脚本。若要阻止此行为，必须重新安装路由器。
:::

使用以下参数可覆盖默认重置行为：

| 属性 | 说明 |
| :-- | :-- |
| **keep-users** | 不从配置中删除现有用户 |
| **no-defaults** | 不加载默认配置，仅清除配置 |
| **skip-backup** | 重置前跳过自动生成备份文件 |
| **run-after-reset** | 重置后运行指定的 .rsc 文件。这样即可加载自定义配置。<br/><br/><strong>警告：</strong>如果执行特定 .rsc 文件耗时超过 2 分钟，脚本将失败，日志中将包含 <em>"runtime limit exceeded"</em>，或在极少数情况下包含 <em>"std failure: timeout"</em> 错误。<br/> |
| **caps-mode** | 配置重置后运行 <em>caps-mode</em> 脚本。<br/> |

例如，在不加载默认配置并跳过备份文件的情况下，执行硬重置配置：

```ros
[admin@MikroTik] > /system/reset-configuration no-defaults=yes skip-backup=yes
Dangerous! Reset anyway? [y/N]: y
```

使用 Winbox 执行相同操作：

![](/img/62a5962444b7942d.webp)

## 相关主题 {#related-topics}

<DocCardList />
