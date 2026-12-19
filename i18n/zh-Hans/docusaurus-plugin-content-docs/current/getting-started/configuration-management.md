---
sidebar_key: "getting-started/configuration-management"
title: "配置管理"
description: "管理 RouterOS 配置：撤销和重做更改，使用 safe mode 避免将自己锁在外面，将配置导出为脚本并在另一台路由器上导入，上传后自动运行脚本，以及重置配置。"
tags:
  - 'configuration-management'
  - 'system-backup'
  - 'safe-mode'
source: https://manual.mikrotik.com/docs/getting-started/configuration-management
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:45:46.251Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "配置管理"
---

RouterOS 会记录每次配置更改，因此可以撤销这些更改；它还提供安全模式，当与路由器的连接丢失时会撤销你的更改。配置可以导出为脚本，导入到同一台或另一台路由器，也可以重置为默认值。如需整个配置的二进制副本，请参阅 [Backup](/docs/getting-started/configuration-management/backup)。

## 撤销和重做更改 {#undo-and-redo-changes}

从 CLI、WinBox、WebFig 或 API 进行的每次配置更改，都会记录在 `/system/history` 中。`/undo` 和 `/redo` 命令，或 WinBox 中的 Undo 和 Redo 按钮，会撤销上一次更改或再次应用该更改。每再执行一次 `/undo`，就会撤销再往前的一次更改。历史记录保留最近 100 次更改，并在路由器重启时清空。

添加一条防火墙规则并查看历史记录：

```routeros
/ip/firewall/filter/add chain=forward action=drop
/system/history/print
```

```text
Flags: U - UNDOABLE
Columns: ACTION, BY, POLICY, TIME
  ACTION              BY     POLICY  TIME
U filter rule added   admin  write   2026-11-23 09:39:35
U user admin changed  admin  write   2026-11-23 09:39:34
                             policy
```

撤销该更改。规则已被移除，历史记录将该操作标记为可重做（`R`）：

```routeros
/undo
/system/history/print
```

```text
Flags: U - UNDOABLE, R - REDOABLE
Columns: ACTION, BY, POLICY, TIME
  ACTION              BY     POLICY  TIME
R filter rule added   admin  write   2026-11-23 09:39:35
U user admin changed  admin  write   2026-11-23 09:39:34
                             policy
```

`/redo` 会再次添加该规则。详细历史记录显示用于撤销和重做各项操作的命令，通过 API 或 GUI 所做的更改也是如此：

```routeros
/redo
/system/history/print detail proplist=action,redo,undo
```

```text
Flags: U - UNDOABLE
U action="filter rule added"
  redo=/ip firewall filter add action=drop chain=forward
  undo=/ip firewall filter remove *1

U action="user admin changed"
```

## 使用 safe mode 安全操作 {#work-safely-with-safe-mode}

配置更改可能会切断你自己与路由器的连接，例如防火墙规则或错误的地址。safe mode 可防止这种情况：如果持有 safe mode 的会话在未释放的情况下结束，路由器会撤销在 safe mode 开启期间所做的每项更改，包括从其他会话所做的更改。

- 在 CLI 中，按 <kbd>Control</kbd>+<kbd>X</kbd>（或 <kbd>F4</kbd>）。路由器会返回 `Taking Safe Mode session... Success!`，提示符中显示 `<SAFE>`，例如 `[admin@MikroTik] <SAFE>`。
- 在 WinBox 中，在工具栏中选择 **Safe Mode**。

![WinBox window with the Safe Mode button in the toolbar and an open terminal](/img/d2844c416723a8ed.webp)

在安全模式下所做的更改会在 `/system/history/print` 中以 `F`（floating-undo）标志列出。会话结束的方式决定这些更改的处理结果：

| 操作 | 更改 |
| :-- | :-- |
| 再次按 <kbd>Control</kbd>+<kbd>X</kbd>（`Releasing Safe Mode... Success!`） | 保留。安全模式结束。 |
| <kbd>Control</kbd>+<kbd>D</kbd> | 撤销。会话结束。 |
| 执行 `/quit`，然后在 `You are in Safe Mode. Quitting will unroll changes. Quit? [y/N]:` 处输入 `y` | 撤销。会话结束。 |
| 客户端关闭连接，例如终端窗口被关闭 | 撤销。 |
| 连接被切断而未正常关闭，例如由防火墙规则导致 | 路由器检测到会话已消失时撤销，这可能需要大约 15 分钟。 |

如果连接中断，而重新登录时旧会话仍占用安全模式，按 <kbd>Control</kbd>+<kbd>X</kbd>，并在随后的提问中回答 `u`，以立即撤销其更改。

连续按两次 <kbd>Control</kbd>+<kbd>X</kbd> 会保留到目前为止所做的更改，并以空列表重新启动 safe mode。请以较小的步骤更改配置：safe mode 最多记住 100 项更改。超过后，会话将退出 safe mode，且不会撤销任何更改。

同一时间只有一个会话能持有 safe mode。当另一个会话按下 <kbd>Control</kbd>+<kbd>X</kbd> 时，路由器会询问：

```text
Safe Mode is taken by current user in another session.
Unroll, release or abort [u/r]?
```

- `u` 撤销另一个会话的更改，并将 safe mode 交给当前会话。另一个会话将看到 `Safe Mode unrolled by another user`。
- `r` 保留另一个会话的更改，并将 safe mode 交给当前会话。另一个会话将看到 `Safe Mode released by another user`。
- <kbd>Control</kbd>+<kbd>C</kbd> 退出 safe mode，另一个会话的 safe mode 保持不变。

## 导出配置 {#export-the-configuration}

`export` 命令以 RouterOS 命令的形式打印配置，可在同一台或另一台路由器上导入。在根菜单下执行该命令可导出整个配置；在某个菜单下执行则只导出该菜单及其子菜单。export 是 CLI 命令。

默认情况下，导出内容仅包含与默认值不同的设置。参数：

- `file`：将导出内容写入文件（`.rsc`），而不是输出到终端。
- `verbose`：同时导出默认值。
- `terse`：将每条命令连同其完整菜单路径写在一行中。
- `show-sensitive`：包含密码、密钥和其他敏感信息，这些内容默认不会导出（参见[包含敏感参数的菜单列表](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)）。
- `hide-sensitive`：不导出敏感信息。这是默认行为，因此输出与直接执行 `export` 相同。
- `path`：仅导出所列出的菜单。在菜单前加 `!` 表示排除该菜单。
- `where`：仅导出满足条件的条目。
- `compact`：默认值，输出与直接执行 `export` 相同。

参数可以组合使用，例如 `/export path=/ip/firewall,!/ip/firewall/nat file=fw`。

将地址导出到文件 `address.rsc`：

```routeros
/ip/address/add address=192.0.2.1/24 interface=ether1
/ip/address/export file=address
/file/print where name=address.rsc
```

```text
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME         TYPE    SIZE  LAST-MODIFIED
0 address.rsc  script   146  2026-11-23 09:39:50
```

导出除 NAT 以外的整个防火墙配置：

```routeros
/ip/firewall/address-list/add list=mylist address=198.51.100.1
/ip/firewall/address-list/add list=other address=198.51.100.2
/ip/firewall/nat/add chain=srcnat action=masquerade out-interface=ether1
/export path=/ip/firewall,!/ip/firewall/nat
```

```text
# 2026-11-23 09:40:04 by RouterOS 7.25.1
# system id = aX+jcgZWr+J
#
/ip firewall address-list
add address=198.51.100.1 list=mylist
add address=198.51.100.2 list=other
/ip firewall filter
add action=drop chain=forward
```

导出单个地址列表：

```routeros
/ip/firewall/address-list/export where list=mylist
```

```text
# 2026-11-23 09:40:07 by RouterOS 7.25.1
# system id = aX+jcgZWr+J
#
/ip firewall address-list
add address=198.51.100.1 disabled=no dynamic=no list=mylist
```

如果某个菜单未能及时响应 export 命令，则会为其打印 `#error exporting "/<menu>" (timeout)`，并继续处理下一个菜单。

:::warning
导出文件不包含：

- 用户账户及其密码。用户组和 SSH 公钥（`/user/ssh-keys`）会被导出，因此请在导入前先在新路由器上创建用户。
- 证书。请单独导出和导入，详情请参阅[证书](/docs/authentication-authorization-accounting/certificates#export-certificates)。
- [The Dude](/docs/management-tools/dude) 和 [User Manager](/docs/authentication-authorization-accounting/user-manager) 的数据库。

尽可能在与导出来源相同的 RouterOS 版本上导入文件：如果某条命令或参数在另一版本中不存在，导入会中止。
:::

### 默认条目 {#default-entries}

部分菜单包含内置的默认条目，用 `*` 标记显示。它们无法删除，例如 `/ppp/profile/remove default` 会失败并提示 `can not remove default profile`。导出文件仅在您用 `set` 修改过它们时才列出这些条目，例如：

```text
/ppp profile
set *0 use-encryption=yes
```

| 菜单 | 默认条目 |
| :-- | :-- |
| `/interface/wireless/security-profiles` | default |
| `/ip/hotspot/profile` | default |
| `/ip/hotspot/user/profile` | default |
| `/ip/ipsec/mode-config` | request-only |
| `/ip/ipsec/policy` | 默认模板策略 |
| `/ip/ipsec/policy/group` | default |
| `/ip/ipsec/profile` | default |
| `/ip/ipsec/proposal` | default |
| `/ip/smb/shares` | pub |
| `/ip/smb/users` | guest |
| `/ipv6/nd` | 接口 `all` 对应的条目 |
| `/ppp/profile` | default、default-encryption |
| `/routing/bgp/template` | default |
| `/queue/type` | default、ethernet-default、wireless-default、synchronous-default、hotspot-default、pcq-upload-default、pcq-download-default、only-hardware-queue、multi-queue-ethernet-default、default-small |
| `/snmp/community` | public |
| `/system/logging` | info、error、warning 和 critical 对应的规则 |
| `/system/logging/action` | memory、disk、echo、remote |

## 导入配置 {#import-a-configuration}

`/import` 会逐行运行脚本文件（`.rsc`）。该文件可以包含任何控制台命令，包括脚本。

```routeros
/ip/address/remove [find address="192.0.2.1/24"]
/import address.rsc
```

```text
Script file loaded and executed successfully
```

导入操作会向现有配置中添加内容，不会删除任何内容。文件中的防火墙规则会添加到已有规则之后，即使规则相同也是如此；而如果某个条目已经存在，例如地址或 address-list 条目，导入就会失败。在采用默认配置的路由器上，导入前请先删除或调整文件中同样包含的默认条目。

导入会在第一行失败处停止并报告该行，例如：

```text
Script Error: failure: already have such address (/ip/address/add; line 5) (:import; line 1)
```

`line 5` 是文件中的行号。该行之前的各行仍会应用。要使用文件替换路由器的整个配置，请使用 `show-sensitive` 导出该文件，使其包含密码和密钥，然后重置路由器并运行该文件，而不是使用默认配置（添加 `keep-users=yes`，因为该文件不包含用户）：

```routeros
/system/reset-configuration no-defaults=yes keep-users=yes \
    run-after-reset=config.rsc
```

此类文件中失败的行会记录为 `error while running run-after-reset script:`，后面跟着错误信息。

### 导入前检查文件 {#check-a-file-before-you-import-it}

`verbose=yes` 会在每行运行前打印该行及其行号，因此可以查看导入停止的位置。使用 `dry-run` 时，路由器仅检查语法，不做任何更改：它不会查找已存在的条目。`from-line` 从文件的某一行开始导入，例如在修复失败的行后继续导入。`dry-run` 和 `from-line` 只能与 `verbose=yes` 一起使用。

```routeros
/import address.rsc verbose=yes dry-run
```

```text
#line 1
# 2026-11-23 09:39:50 by RouterOS 7.25.1
#line 2
# system id = aX+jcgZWr+J
#line 3
#
#line 4
/ip address
#line 5
add address=192.0.2.1/24 interface=ether1 network=192.0.2.0
No syntax errors found in the import file
```

### 上传后自动导入 {#import-automatically-after-upload}

文件名以 `.auto.rsc` 结尾的文件在通过 FTP 或 SFTP 上传后会立即运行。路由器会将结果写入同名文件，扩展名为 `.auto.log`，例如 `Script file loaded and executed successfully`，或脚本错误信息。在路由器上创建的文件或使用 `/tool/fetch` 下载的文件不会自动运行。

### 导入故障排查 {#troubleshoot-an-import}

在导入来自另一台路由器的导出文件之前，请检查该文件是否存在以下情况：

- 接口名称：重命名的接口可能会与新路由器上的默认名称冲突。在此
  导出中，ether6 被重命名为 ether2，而 ether2 仍然存在，因此第二行会失败：

  ```routeros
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

- 新路由器上不存在的接口：针对缺失接口的命令会失败。
- 旧版本使用 `add` 而不是 `set` 写入的默认条目：将其改为 `set`。

然后使用 `verbose=yes dry-run` 检查语法，使用 `verbose=yes` 运行导入以找出失败的
行，修复文件，并从该行起使用 `from-line` 继续。

#### 启动延迟 {#startup-delay}

在启动时运行的脚本（例如默认配置脚本，或重置后立即执行的导入）可能会在所有接口存在之前启动。在使用这些接口的命令之前，先等待这些接口就绪。以下脚本会等待至少存在 10 个接口（可在路由器上使用 `/interface/print count-only` 计数），或等待 30 秒，如果接口未出现则记录一条警告：

```routeros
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

## 重置配置 {#reset-the-configuration}

`/system/reset-configuration` 会删除配置、重启路由器并应用默认配置（请参阅 [默认配置](/docs/getting-started/configuration-management/default-configurations)）。在交互式会话中，它会先询问 `Dangerous! Reset anyway? [y/N]:`。若要使用路由器上的按钮重置，请参阅 [RouterOS 配置重置](/docs/getting-started/configuration-management/routeros-configuration-reset)。

- 用户会被移除，`admin` 会恢复其默认密码：无密码，或设备贴纸上打印的密码。如果没有密码，路由器会在首次登录时要求你设置一个密码。
- 重置前，路由器会将旧配置保存到 `auto-before-reset.backup`，因此误重置可通过[恢复该备份](/docs/getting-started/configuration-management/backup#restore-a-backup)撤销。路由器上的文件会保留。
- 重置后的首次交互式登录时，路由器会提示是否显示软件许可证。
- 如果安装了自定义默认配置脚本（例如通过 Netinstall 或 TR-069），重置会运行该脚本，而不是 MikroTik 的默认配置。

参数会改变重置操作的行为，例如：

- `keep-users=yes` 保留用户及其密码。
- `no-defaults=yes` 不应用默认配置。
- `skip-backup=yes` 不保存备份。
- `run-after-reset` 重置后运行脚本文件，而不是应用默认配置。运行时间超过两分钟的脚本会被停止，日志中会显示
  `error while running run-after-reset script: runtime limit exceeded`（极少数情况下显示
  `std failure: timeout`）。
- `caps-mode=yes` 重置后运行 CAPs 模式脚本。
- `shutdown=yes` 关闭路由器电源而不是重新启动。再次通电时，路由器以重置后的配置启动。

不应用默认配置且不保存备份的重置操作：

```routeros
/system/reset-configuration no-defaults=yes skip-backup=yes
```

在 WinBox 中的相同操作：

![WinBox Reset Configuration dialog with No Default Configuration and Do Not Backup selected](/img/a821560ff66c21e2.webp)

所有参数请参阅 [`/system/reset-configuration`](/docs/cli-reference/system/reset-configuration)。

## 相关主题 {#related-topics}

<DocCardList />
