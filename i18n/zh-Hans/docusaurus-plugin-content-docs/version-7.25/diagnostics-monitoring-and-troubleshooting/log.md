---
title: "Log"
description: 'RouterOS logs system events in topics; rules in /system/logging send them to memory, a disk, the console, a syslog server (UDP, TCP or TLS; syslog or CEF format), email or a script. Read the log with /log/print.'
tags:
  - 'logging'
  - 'syslog'
  - 'system-management'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/log
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T04:04:47.348Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

RouterOS 将事件写入系统日志：登录和登录失败、配置更改及更改者、接口的启用和停用、DHCP 租约、协议状态变化和错误。每条记录包含时间、一个或多个主题和一条消息，主题表明记录的来源和重要程度（例如 `dhcp,info` 或 `system,error,critical`）。

两个菜单决定保留哪些条目以及将其发送至何处：

- `/system/logging` 中的规则按主题选择条目，并将其传递给操作。
- `/system/logging/action` 中的操作将条目存储在内存或磁盘上的文件中，在控制台打印，发送至 syslog 服务器或通过电子邮件发送，或者运行脚本。

默认配置包含四条规则：

| 主题 | 操作 | 结果 |
| :-- | :-- | :-- |
| `info` | `memory` | 保存在 RAM 中。 |
| `error` | `memory` | 保存在 RAM 中。 |
| `warning` | `memory` | 保存在 RAM 中。 |
| `critical` | `echo` | 在已打开的终端上输出；若无终端打开，则在下次登录时输出。 |

`memory` 操作保留最新的 1000 条记录，路由器重启后这些记录将丢失。默认不记录 Debug 消息。若需跨重启保留日志，请将日志写入磁盘或 syslog 服务器。

有关视频介绍，请参阅 [日志基础](https://www.youtube.com/watch?v=E-QAhaWtsnU)。

## 查看日志 {#read-the-log}

`/log/print` 按从旧到新的顺序显示内存中保留的条目。使用 `where` 过滤这些条目：`topics~` 按主题匹配模式，`message~` 按消息文本匹配模式。

```ros
[admin@MikroTik] > /log/print where topics~"interface|dhcp"
 2026-10-02 17:34:34 interface,info lo link up
 2026-10-02 17:34:42 interface,info ether2 link up (speed 1G, full duplex)
 2026-10-02 17:34:47 dhcp,info bridge on bridge got IP address 192.168.88.36
```

若要实时查看新到达的条目，添加 `follow`（先打印现有条目）或 `follow-only`（仅打印新条目）。按 <kbd>Space</kbd> 打印分隔线，按 <kbd>Control</kbd>+<kbd>C</kbd> 停止。例如，查看登录失败条目：

```ros
[admin@MikroTik] > /log/print follow-only where topics~"critical"
 = = =   = = =   = = =      = = =   = = =   = = =      = = =   = = =   = = =
2026-10-02 17:35:45 system,error,critical login failure for user admin from 192.168.88.17 via ssh
2026-10-02 17:35:45 system,error,critical login failure for user root from 192.168.88.17 via ssh
-- Ctrl-C to quit. Space prints separator. New entries will appear at bottom.
```

登录条目和防火墙条目带有额外字段，例如用户、服务和源地址。`with-extra-info` 将这些字段添加到同一行中：

```ros
[admin@MikroTik] > /log/print with-extra-info where message~"login failure"
 2026-10-02 17:35:45 system,error,critical login failure for user admin from 192.168.88.17 via ssh app=ssh duser=admin outcome=failure src=192.168.88.17
 2026-10-02 17:35:45 system,error,critical login failure for user root from 192.168.88.17 via ssh app=ssh duser=root outcome=failure src=192.168.88.17
```

`/log/print` 还会列出其他内存操作的缓冲区以及磁盘操作中最新的条目，因此，由多个操作存储的同一条目将按操作逐个显示。添加 `where buffer=memory` 仅查看默认缓冲区。

要将打印的条目保存到文件，请添加 `file=`：`/log/print file=log-before-upgrade` 将写入 `log-before-upgrade.txt`。

### 查找特定时刻发生的情况 {#find-what-happened-at-a-certain-time}

将 `time` 与日期和时间进行比较，即可查看某个时段（例如夜间）的日志条目：

```ros
/log/print where time>"2026-10-02 01:00:00" and time<"2026-10-02 06:00:00"
```

上行链路中断通常会显示为 WAN 接口的 `interface,info ether1 link down` 和 `link up` 条目，以及 DHCP Client 或 PPP 条目。当上行链路保持连通，但运营商停止转发流量时，不会记录任何日志；请使用 [Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch) 记录此类中断。默认缓冲区中 1000 条日志条目的时间跨度取决于路由器的日志量。如需保留更多日志，请将日志记录到磁盘或 syslog 服务器。

### 查找配置更改者 {#find-out-who-changed-the-configuration}

每项配置更改都会记录到日志中，包含主题 `system,info`、操作者（用户及其连接方式，或 scheduler 条目）以及命令：

```ros
[admin@MikroTik] > /log/print where topics~"system" and message~" by "
 2026-10-02 17:33:27 system,info static dns entry added by scheduler:add-nas-dns (*2 = /ip dns static add address=192.168.88.20 name=nas.lan)
```

### 写入自定义日志条目 {#write-your-own-entries}

脚本通过 `:log info`、`:log warning`、`:log error` 和 `:log debug` 向日志写入内容。在命令行中，`/log/info`、`/log/warning`、`/log/error` 和 `/log/debug` 执行相同操作。这些条目的主题为 `script,info`、`script,warning` 等。详情请参阅 [脚本编写](/docs/developer-guides/scripting)。

## 为单个功能记录 debug 日志 {#log-debug-messages-for-one-feature}

许多功能会写入 debug 消息，但仅在规则选中这些消息时才记录日志。要排查单个功能，请将其 `debug` 消息记录到单独的内存缓冲区，以免挤出默认缓冲区中的其他条目。例如，客户端未从 DHCP Server 获取地址时：

```ros
/system/logging/action/add name=dhcpdebug target=memory \
    memory-lines=2000
/system/logging/add topics=dhcp,debug action=dhcpdebug
```

读取缓冲区，并在两次测试之间清空该缓冲区：

```ros
/log/print where buffer=dhcpdebug
/system/logging/action/clear action=dhcpdebug
```

规则仅匹配同时包含其全部主题的条目，因此 `topics=dhcp,debug` 仅选中 DHCP debug 消息，不会选中其他消息。要排除某些功能添加的数据包转储，请使用 `!` 排除某个主题，例如 `topics=ntp,debug,!packet`。

完成后，将缓冲区保存到文件，然后删除规则和操作。删除规则将清空缓冲区：

```ros
/log/print where buffer=dhcpdebug file=dhcp-debug
/system/logging/remove [find action=dhcpdebug]
/system/logging/action/remove dhcpdebug
```

:::warning
调试信息可能包含机密信息。例如，`ssh,debug` 记录会话加密密钥，`ssh,debug,packet` 记录会话内容。将调试信息保留在本地缓冲区，不要发送到 syslog 服务器，也不要通过电子邮件发送。
:::

## 在重启后保留日志 {#keep-the-log-across-reboots}

默认的 `disk` 操作会将日志写入路由器存储中的文件。为每个要保留的主题添加一条规则：

```ros
/system/logging/add topics=info action=disk
/system/logging/add topics=warning action=disk
/system/logging/add topics=error action=disk
/system/logging/add topics=critical action=disk
```

该操作向 `log.0.txt` 写入，直至文件达到 `disk-lines-per-file` 行（默认 1000 行）。随后将该文件重命名为 `log.1.txt`，并开始写入新的 `log.0.txt`。该操作保留 `disk-file-count` 个文件（默认 2 个），并删除最旧的文件。这些文件位于 `/file`：

```ros
[admin@MikroTik] > /file/print where name~"^log"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME       TYPE       SIZE  LAST-MODIFIED
0 log.0.txt  .txt file  1956  2026-10-02 17:32:13
```

最新条目还会显示在 `/log/print` 中，位于该操作名称下，因此每条条目会在该处显示两次；添加 `where buffer=memory` 或 `where buffer=disk`。重启后，当前文件中的条目还会再次在 `buffer=disk` 下显示。要读取较旧的文件，打印其内容，或从 `/file` 下载：

```ros
:put [/file/get log.1.txt contents]
```

要保留更多历史记录，提高这两个值。要写入 USB 驱动器或其他磁盘，将该磁盘的文件夹置于文件名之前；该文件夹必须存在：

```ros
/system/logging/action/set disk disk-file-name=usb1/log \
    disk-lines-per-file=5000 disk-file-count=5
```

仅将所需的主题记录到磁盘，或使用外部磁盘，以减少对内置闪存的写入。

## 将日志发送到 syslog 服务器 {#send-the-log-to-a-syslog-server}

默认的 `remote` 操作通过 UDP 端口 514 将日志条目发送到 syslog 服务器。该操作未设置服务器地址（`remote=0.0.0.0`），且无默认规则使用该操作。设置服务器和格式，并为每个主题添加一条规则：

```ros
/system/logging/action/set remote remote=192.0.2.10 \
    remote-log-format=syslog
/system/logging/add topics=info action=remote
/system/logging/add topics=warning action=remote
/system/logging/add topics=error action=remote
/system/logging/add topics=critical action=remote
```

使用单独的规则：一条带有 `topics=info,warning,error` 的规则仅匹配同时具有这三个主题的日志条目，实际上不存在此类条目。若只发送登录和退出，请使用 `topics=account`；登录失败的日志条目带有主题 `system,error,critical`，因此应使用 `error` 或 `critical` 发送。

要检查服务器是否接收到日志条目，请自行编写一个服务器：

```ros
/log/warning "syslog test"
```

`remote-log-format` 选择服务器接收的内容（示例见技术详情）：

- `default` - 主题和消息，不包含时间和主机名。
- `syslog` - BSD syslog（RFC 3164），即大多数 syslog 服务器通过 UDP 期望的格式：在消息前添加优先级、时间和路由器的标识（`/system/identity`）。设施为 `daemon`，严重程度根据主题确定；设置 `syslog-facility` 和 `syslog-severity` 可更改这两项。主题不会发送；设置 `add-topics-string=yes` 可将主题添加到消息前，使服务器能够区分例如 DHCP 条目与防火墙条目。不支持 RFC 5424。
- `cef` - Common Event Format，适用于安全信息和事件管理（SIEM）系统：登录条目和防火墙条目的附加字段（用户、服务、地址、接口）将转换为 CEF 字段。

BSD 时间不包含年份和时区，因此服务器使用自身的时间。路由器和服务器位于不同时区时，设置 `syslog-time-format=iso8601`（`cef` 也使用该格式），并使用 [NTP](/docs/system-information-and-utilities/ntp) 保持路由器时钟准确。

通过 UDP 传输时，服务器不可达期间的条目将丢失。使用 `remote-protocol=tcp` 或 `tls` 时，连接中断期间，路由器会在内存中保留所有远程操作合计最多 1000 条条目，连接恢复后发送这些条目；缓冲区满时，将丢弃更新的条目，重启后缓冲区内容将丢失。在 TCP 和 TLS 上使用 `remote-log-format=cef`：CEF 条目以分隔符（`cef-event-delimiter`）结尾，而 `default` 和 `syslog` 条目在数据流中连续出现且没有分隔符，因此大多数服务器无法判断一条条目的结束位置。

使用 `src-address` 选择源地址，在服务器通过 [VRF](/docs/user-guides/routing-and-networking-protocols/vrf) 可达时使用 `vrf`。

以下指南介绍如何配置 Elasticsearch 以接收和分析 RouterOS 日志：

<DocCardList />

### 通过 TLS 发送日志 {#send-the-log-over-tls}

要加密日志，请使用 `remote-protocol=tls`。要验证服务器证书，请导入签发该证书的 CA 的证书，并设置 `check-certificate=yes`。未设置 `check-certificate=yes` 时，路由器会加密连接，但接受任何证书：

```ros
/certificate/import file-name=syslog-ca.pem name=syslog-ca \
    passphrase="" trusted=yes
/system/logging/action/add name=siem target=remote remote=192.0.2.10 \
    remote-port=6514 remote-protocol=tls remote-log-format=cef \
    check-certificate=yes
/system/logging/add topics=info action=siem
/system/logging/add topics=warning action=siem
/system/logging/add topics=error action=siem
/system/logging/add topics=critical action=siem
```

无法验证证书时，路由器不发送任何内容，重试，并记录一条 `ssld,error` 日志，内容以 `ssl: no trusted CA certificate found` 结尾。

`check-certificate=yes` 用于检查服务器证书是否由受信任证书签名。该设置不会将证书中的名称与服务器地址进行比较，因此来自受信任 CA 的任何证书均可通过：仅信任日志服务器的 CA，或导入服务器自身的证书。路由器不会提供客户端证书。

发送至同一服务器地址和端口的操作共用同一连接。为这些操作设置相同的 `remote-protocol` 和 `check-certificate`。

## 电子邮件日志消息 {#email-log-messages}

`email` 目标会为每条记录发送一封电子邮件，将主题和消息分别用作邮件主题和正文。该目标使用 `/tool/e-mail` 的服务器、端口、TLS 模式和发件人，因此先配置这些设置（请参阅 [电子邮件](/docs/system-information-and-utilities/e-mail)）。例如，如需为每条严重记录发送电子邮件（例如登录失败、Watchdog 重启或时钟校正）：

```ros
/system/logging/action/add name=mail target=email \
    email-to=admin@example.com
/system/logging/add topics=critical action=mail
```

如仅需为登录失败发送电子邮件，添加一个消息必须匹配的 `regex`；`^` 表示消息以该文本开头：

```ros
/system/logging/add topics=critical regex="^login failure" action=mail
```

`email-cc` 添加更多收件人。每封发送的电子邮件均记录为 `e-mail,info sent <topics message> to: <address>`。谨慎选择主题：每条记录都会发送一封电子邮件，因此密码猜测攻击可能发送数百封电子邮件。使用防火墙阻止此类攻击（请参阅 [SSH 暴力破解防护](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention)）。

## 根据日志消息运行脚本 {#run-a-script-on-a-log-message}

`script` 目标用于对规则匹配的条目运行 `/system/script` 中的脚本。该脚本通过两个变量获取条目：`$topics`（例如 `system,error,critical`）和 `$message`。脚本运行期间匹配的条目会被跳过，脚本自身记录的条目也不会再次触发运行。

例如，收集任意服务（SSH、WinBox、WebFig、API）登录失败的源地址并存入地址列表。地址在其最后一次登录失败后在列表中保留一天：

```ros
/system/script/add name=login-failure source={
    :local at [:find $message " from "]
    :while ([:typeof [:find $message " from " $at]] = "num") do={
        :set at [:find $message " from " $at]
    }
    :local ip [:pick $message ($at + 6) [:find $message " via " $at]]
    /ip/firewall/address-list/remove [find list=login-fail address=$ip]
    /ip/firewall/address-list/add list=login-fail address=$ip timeout=1d
}
/system/logging/action/add name=loginfailure target=script \
    script=login-failure
/system/logging/add topics=critical regex="^login failure" \
    action=loginfailure
```

规则的 `regex` 将脚本限定为仅处理如下条目：`login failure for user admin from 192.168.88.17 via ssh`。消息中的用户名来自客户端，可能包含空格和单词 `from`，因此脚本会取最后一个 ` from ` 之后的地址，该地址由路由器写入。该列表本身不起任何作用：将其用于防火墙规则（参阅 [地址列表](/docs/firewall-and-quality-of-service/firewall/address-lists)），并将自身的管理地址排除在外，以免输错密码导致无法登录。

## 规则如何匹配条目 {#how-rules-match-entries}

当以下条件全部成立时，规则将条目传递给其动作：

- 该条目包含 `topics` 中列出的每个主题，且不包含以 `!` 列出的任何主题。`topics=script,warning` 匹配 `script,warning` 条目，而不是每个 `script` 条目和每个 `warning` 条目。
- 消息与 `regex` 匹配（当规则设置了该项时）。正则表达式还可匹配消息之后的条目额外字段，因此 `$` 不匹配登录条目消息的末尾。
- 该规则已启用。

未设置 `topics` 的规则匹配每个条目，包括调试消息。

每条匹配规则都会传递各自的副本，因此同一条目可以同时进入内存、磁盘和 syslog 服务器。当两条规则将同一条目传递给同一动作时，该动作仅存储一次。

`prefix` 在该规则的操作对应的消息前添加文本：`prefix=core1` 存储并发送 `core1: <message>`。在共享 syslog 服务器上，可用它区分各路由器。

修改或禁用唯一使用内存操作的规则时，该操作的缓冲区将清空。修改操作本身，或修改使用该操作的多条规则中的一条时，条目将保留。

## 主题 {#topics}

每条条目包含一个或多个主题。通常，一个主题指明写入该条目的功能，另一个主题指明其重要性，部分功能还会添加其他主题。登录失败的主题是 `system,error,critical`；SSH 调试消息的主题是 `ssh,debug`，其数据包转储的主题是 `ssh,debug,packet`。

### 重要级别主题 {#importance-topics}

| 主题 | 条目 |
| :-- | :-- |
| `critical` | 需要关注的事件，例如登录失败、Watchdog 重启和时钟校正。默认规则将其输出到控制台。 |
| `error` | 错误。 |
| `warning` | 警告。 |
| `info` | 信息条目，例如登录、配置更改和链路状态更改。 |
| `debug` | 用于故障排查的详细信息，仅当规则要求时才记录。 |
| `packet` | 发送或接收的数据包的已解码内容。 |
| `raw` | 原始内容，例如十六进制形式的数据包或与 LTE 调制解调器交换的 AT 命令。 |

### 功能主题 {#feature-topics}

| 主题 | 条目 |
| :-- | :-- |
| `account` | 用户登录和退出。 |
| `acme-client` | 获取证书的 ACME 客户端。 |
| `async` | LTE 调制解调器的命令通道。 |
| `backup` | 备份创建。 |
| `bfd` | BFD。 |
| `bgp` | BGP。 |
| `bridge` | 网桥。 |
| `calc` | 路由计算。 |
| `caps` | CAPsMAN 和 CAPs。 |
| `certificate` | 证书。 |
| `clock` | 时钟更改，例如 NTP 或 IP Cloud 引起的更改。 |
| `container` | Container。 |
| `ddns` | 动态 DNS。 |
| `dhcp` | DHCP 客户端、服务器和中继。 |
| `discover` | 邻居发现。 |
| `disk` | 磁盘。 |
| `dns` | DNS。 |
| `dot1x` | 802.1X 身份验证。 |
| `dude` | Dude。 |
| `e-mail` | 电子邮件工具（`/tool/e-mail`）。 |
| `event` | 事件，例如在路由表中安装的路由或来自 LTE 调制解调器的消息。 |
| `evpn` | EVPN。 |
| `fetch` | Fetch 工具。 |
| `firewall` | 带有 `action=log` 或 `log=yes` 的防火墙规则及其 `log-prefix`。 |
| `gps` | GPS。 |
| `gsm` | GSM 调制解调器和 SMS 工具。 |
| `health` | 健康监控（电压、温度、风扇）。 |
| `hotspot` | HotSpot。 |
| `igmp-proxy` | IGMP Proxy。 |
| `interface` | 接口，例如链路建立和链路中断。 |
| `ipsec` | IPsec。 |
| `iscsi` | iSCSI。 |
| `isis` | IS-IS。 |
| `kvm` | 虚拟机（KVM）。 |
| `l2tp` | L2TP 客户端和服务器。 |
| `ldp` | LDP。 |
| `lora` | Lora。 |
| `lte` | LTE 和 5G 调制解调器。 |
| `manager` | User Manager。 |
| `mpls` | MPLS。 |
| `mqtt` | MQTT。 |
| `mvrp` | MVRP。 |
| `natpmp` | NAT-PMP。 |
| `netwatch` | Netwatch。 |
| `ntp` | NTP 客户端和服务器。 |
| `ospf` | OSPF。 |
| `ovpn` | OpenVPN。 |
| `pim` | PIM-SM。 |
| `poe-in` | PoE 输入。 |
| `poe-out` | PoE 输出。 |
| `pon` | PON SFP 模块。 |
| `ppp` | PPP。 |
| `pppoe` | PPPoE 客户端和服务器。 |
| `pptp` | PPTP 客户端和服务器。 |
| `ptp` | 精密时间协议。 |
| `queue` | 队列。 |
| `radius` | RADIUS 客户端。 |
| `radvd` | IPv6 路由器通告。 |
| `rip` | RIP。 |
| `route` | 路由。 |
| `rpki` | RPKI。 |
| `rproxy` | 反向代理。 |
| `rsvp` | RSVP。 |
| `script` | 脚本（`:log`）以及 `/log/info` 和相关命令。 |
| `sertcp` | 串行端口远程访问（`/port/remote-access`）。 |
| `smb` | SMB 服务器。 |
| `snmp` | SNMP。 |
| `socksify` | Socksify。 |
| `ssh` | SSH 服务器和客户端。 |
| `ssld` | RouterOS 功能的 TLS 连接，例如无法验证的服务器证书。 |
| `sstp` | SSTP 客户端和服务器。 |
| `stp` | 生成树。 |
| `system` | 系统消息，例如重启和配置更改。 |
| `tftp` | TFTP 服务器。 |
| `timer` | 定时器，例如 BGP 保活定时器。 |
| `tr069` | TR-069 客户端。 |
| `update` | 软件包更新。 |
| `upnp` | UPnP。 |
| `ups` | UPS 监控。 |
| `vpls` | VPLS。 |
| `vrrp` | VRRP。 |
| `watchdog` | Watchdog。 |
| `web-proxy` | Web 代理。 |
| `wiliot` | Wiliot。 |
| `wireguard` | WireGuard。 |
| `wireless` | 无线接口。 |
| `zerotier` | ZeroTier。 |

该路由器还列出 `amt`、`isdn`、`mme`、`read`、`simulator`、`state`、`store`、`telephony` 和 `write` 主题，以及附带 `option` 软件包的 `netinstall`。

## 故障排查 {#troubleshoot}

| 问题 | 原因和解决方法 |
| :-- | :-- |
| syslog 服务器未收到任何内容。 | 默认 `remote` 动作的 `remote=0.0.0.0`；请设置服务器地址。检查是否有规则将条目传递给该动作：包含多个主题的规则必须包含全部主题。检查路由器能否从 `src-address` 在 `vrf` 中到达服务器，且服务器是否允许该协议和端口。 |
| TLS 日志未发送任何内容。 | 查找 `ssld,error` 条目。`no trusted CA certificate found` 表示服务器的 CA 证书未导入或不受信任。 |
| 服务器将多个条目显示为一条。 | 通过 TCP 和 TLS 发送时，`default` 和 `syslog` 条目没有分隔符；请使用 `remote-log-format=cef`。 |
| 条目在 `/log/print` 中重复显示多次。 | 多个动作会存储这些条目；请使用 `where buffer=memory` 筛选。 |
| 重启后日志为空。 | 内存动作在重启后不会保留；请将日志记录到磁盘或 syslog 服务器。 |
| 某个内存缓冲区被清空。 | 使用该缓冲区的唯一规则已被更改或禁用。 |
| `bad disk file name` | `disk-file-name` 中的文件夹不存在。 |
| `action name can contain only letters and numbers` | 动作名称不能包含 `-`、`_` 或其他字符。 |

## 技术细节 {#technical-details}

### Message formats

The same login failure, as the server receives it in each `remote-log-format` (with `syslog-time-format=bsd-syslog` and the identity `MikroTik`):

```text
system,error,critical login failure for user guest from 192.168.88.17 via ssh
<27>Oct  2 17:36:35 MikroTik login failure for user guest from 192.168.88.17 via ssh
Oct  2 17:36:35 MikroTik CEF:0|MikroTik|hAP ax^2|7.25beta5|10|system,error,critical|High|dvchost=MikroTik dvc=192.168.88.36 msg=login failure for user guest from 192.168.88.17 via ssh app=ssh duser=guest outcome=failure src=192.168.88.17
```

- The `syslog` format carries no tag field; the message follows the identity.
- With `syslog-severity=auto`, the severity comes from the topics: `debug` 7, `info` 6, `warning` 4, `error` 3. An entry with both `error` and `critical`, as in the example, gets 3, so a server filter for severity `crit` misses login failures. The priority is the facility times 8 plus the severity: `daemon` (3) and `error` (3) give `<27>`.
- The CEF header holds the board name, the RouterOS version, an event class number, the topics and a severity (`Low` for `info` and `debug`, `Medium` for `warning`, `High` for `error`). `dvchost` is the identity, `dvc` an address of the router, `msg` the message, and the extra fields of the entry follow. Firewall entries carry the chain, the log prefix, the interfaces, the addresses and the protocol. `=` and `\` in values are escaped as `\=` and `\\`. Each CEF message ends with `cef-event-delimiter` (`\r\n` by default).

### TCP and TLS

- UDP sends one datagram per entry. TCP and TLS keep one connection per server address and port, shared by all actions that send there.
- While a TCP or TLS server is unreachable, the router keeps the entries in one buffer for all remote actions and retries the connection. The buffer is lost on reboot.
- While the server is unreachable, up to 1000 entries wait in memory; when the buffer is full, newer entries are dropped.
- CEF messages end with the delimiter; `default` and `syslog` messages follow each other in the stream without one.
- `check-certificate=yes` checks the server certificate against the trusted certificates in `/certificate`, not the name in it. The router offers TLS 1.2.

### Disk files

Each line in the files starts with the date in its own format, `Oct/02/2026 16:49:36`, followed by the topics and the message. `/system/logging/action/clear` empties memory actions only; on a disk action, it fails with `cleanup not supported on this target`.

For all parameters, see the [`/system/logging`](/docs/cli-reference/system/logging) and [`/system/logging/action`](/docs/cli-reference/system/logging/action) CLI reference, and [`/log`](/docs/cli-reference/log) for the entries.
