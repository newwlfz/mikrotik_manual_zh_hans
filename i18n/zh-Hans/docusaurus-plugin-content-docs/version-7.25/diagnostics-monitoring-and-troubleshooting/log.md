---
title: "Log"
description: 'RouterOS logs system events in topics; rules in /system/logging send them to memory, a disk, the console, a syslog server (UDP, TCP or TLS; syslog or CEF format), email or a script. Read the log with /log/print.'
tags:
  - 'logging'
  - 'syslog'
  - 'system-management'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/log
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T03:36:19.340Z"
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

Use `src-address` to choose the source address, and `vrf` when the server is reachable through a [VRF](/docs/user-guides/routing-and-networking-protocols/vrf).

The following guides set up Elasticsearch to receive and analyze RouterOS logs:

<DocCardList />

### Send the log over TLS

To encrypt the log, use `remote-protocol=tls`. To check the server certificate, import the certificate of the CA that signed it and set `check-certificate=yes`. Without `check-certificate=yes`, the router encrypts the connection but accepts any certificate:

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

When the certificate cannot be verified, the router sends nothing, retries, and logs an `ssld,error` entry that ends with `ssl: no trusted CA certificate found`.

`check-certificate=yes` checks that a trusted certificate signed the server certificate. It does not compare the name in the certificate with the server address, so any certificate from a trusted CA passes: trust only the CA of your log servers, or import the server's own certificate. The router does not present a client certificate.

Actions that send to the same server address and port share one connection. Give them the same `remote-protocol` and `check-certificate`.

## Email log messages

The `email` target sends one email for each entry, with the topics and the message as the subject and the text. It uses the server, port, TLS mode and sender of `/tool/e-mail`, so configure that first (see [Email](/docs/system-information-and-utilities/e-mail)). For example, to get an email for every critical entry, such as a login failure, a reboot by the watchdog or a clock correction:

```ros
/system/logging/action/add name=mail target=email \
    email-to=admin@example.com
/system/logging/add topics=critical action=mail
```

To get an email for failed logins only, add a `regex` that the message must match; `^` means that the message starts with the text:

```ros
/system/logging/add topics=critical regex="^login failure" action=mail
```

`email-cc` adds more recipients. Each email sent is logged as `e-mail,info sent <topics message> to: <address>`. Choose the topics carefully: every entry sends an email, so a password-guessing attack sends hundreds. Stop such attacks with the firewall instead (see [SSH brute-force protection](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention)).

## Run a script on a log message

The `script` target runs a script from `/system/script` for the entries its rule matches. The script gets the entry in two variables: `$topics` (for example `system,error,critical`) and `$message`. Entries that match while the script is still running are skipped, and entries that the script logs itself do not start it again.

For example, to collect the source addresses of failed logins in an address list, for any service (SSH, WinBox, WebFig, API). An address stays in the list for a day after its last failed login:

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

The rule's `regex` limits the script to entries such as `login failure for user admin from 192.168.88.17 via ssh`. The user name in the message comes from the client and can contain spaces and the word `from`, so the script takes the address after the last ` from `, which the router writes itself. The list does nothing by itself: use it in a firewall rule (see [Address lists](/docs/firewall-and-quality-of-service/firewall/address-lists)), and exempt your own management addresses, so that a mistyped password cannot lock you out.

## How rules match entries

A rule passes an entry to its action when all of these are true:

- The entry has every topic listed in `topics`, and none of the topics listed with `!`. `topics=script,warning` matches `script,warning` entries, not every `script` entry and every `warning` entry.
- The message matches `regex`, when the rule has one. The regular expression also sees the entry's extra fields after the message, so `$` does not match the end of a login entry's message.
- The rule is enabled.

A rule without `topics` matches every entry, debug messages included.

Every matching rule passes its own copy, so one entry can go to memory, a disk and a syslog server at the same time. When two rules pass the same entry to the same action, the action stores it once.

`prefix` adds text in front of the message for that rule's action: `prefix=core1` stores and sends `core1: <message>`. Use it to tell routers apart on a shared syslog server.

When you change or disable the only rule that uses a memory action, the action's buffer is emptied. Changing the action itself, or one of several rules that use it, keeps the entries.

## Topics

Each entry has one or more topics. Usually one names the feature that wrote the entry and one gives its importance, and some features add more. A login failure has the topics `system,error,critical`; SSH debug messages have `ssh,debug`, and their packet dumps `ssh,debug,packet`.

### Importance topics

| Topic | Entries |
| :-- | :-- |
| `critical` | Events that need attention, such as login failures, reboots by the watchdog and clock corrections. The default rule prints them on the console. |
| `error` | Errors. |
| `warning` | Warnings. |
| `info` | Informational entries, such as logins, configuration changes and link state changes. |
| `debug` | Detailed messages for troubleshooting, logged only when a rule asks for them. |
| `packet` | Contents of a sent or received packet, decoded. |
| `raw` | Raw contents, for example a packet as hex or the AT commands exchanged with an LTE modem. |

### Feature topics

| Topic | Entries |
| :-- | :-- |
| `account` | Logins and logouts of users. |
| `acme-client` | The ACME client that gets certificates. |
| `async` | The command channel of LTE modems. |
| `backup` | Backup creation. |
| `bfd` | BFD. |
| `bgp` | BGP. |
| `bridge` | Bridges. |
| `calc` | Route calculation. |
| `caps` | CAPsMAN and CAPs. |
| `certificate` | Certificates. |
| `clock` | Clock changes, for example by NTP or IP Cloud. |
| `container` | Containers. |
| `ddns` | Dynamic DNS. |
| `dhcp` | DHCP clients, servers and relays. |
| `discover` | Neighbor discovery. |
| `disk` | Disks. |
| `dns` | DNS. |
| `dot1x` | 802.1X authentication. |
| `dude` | The Dude. |
| `e-mail` | The email tool (`/tool/e-mail`). |
| `event` | Events, for example a route installed in the routing table or a message from an LTE modem. |
| `evpn` | EVPN. |
| `fetch` | The fetch tool. |
| `firewall` | Firewall rules with `action=log` or `log=yes`, with their `log-prefix`. |
| `gps` | GPS. |
| `gsm` | GSM modems and the SMS tool. |
| `health` | Health monitoring (voltage, temperature, fans). |
| `hotspot` | HotSpot. |
| `igmp-proxy` | IGMP proxy. |
| `interface` | Interfaces, for example link up and link down. |
| `ipsec` | IPsec. |
| `iscsi` | iSCSI. |
| `isis` | IS-IS. |
| `kvm` | Virtual machines (KVM). |
| `l2tp` | L2TP clients and servers. |
| `ldp` | LDP. |
| `lora` | LoRa. |
| `lte` | LTE and 5G modems. |
| `manager` | User Manager. |
| `mpls` | MPLS. |
| `mqtt` | MQTT. |
| `mvrp` | MVRP. |
| `natpmp` | NAT-PMP. |
| `netwatch` | Netwatch. |
| `ntp` | The NTP client and server. |
| `ospf` | OSPF. |
| `ovpn` | OpenVPN. |
| `pim` | PIM-SM. |
| `poe-in` | PoE input. |
| `poe-out` | PoE output. |
| `pon` | PON SFP modules. |
| `ppp` | PPP. |
| `pppoe` | PPPoE clients and servers. |
| `pptp` | PPTP clients and servers. |
| `ptp` | Precision Time Protocol. |
| `queue` | Queues. |
| `radius` | The RADIUS client. |
| `radvd` | IPv6 router advertisements. |
| `rip` | RIP. |
| `route` | Routing. |
| `rpki` | RPKI. |
| `rproxy` | The reverse proxy. |
| `rsvp` | RSVP. |
| `script` | Scripts (`:log`) and the `/log/info` and related commands. |
| `sertcp` | Serial port remote access (`/port/remote-access`). |
| `smb` | The SMB server. |
| `snmp` | SNMP. |
| `socksify` | Socksify. |
| `ssh` | The SSH server and client. |
| `ssld` | TLS connections of RouterOS features, for example a server certificate that cannot be verified. |
| `sstp` | SSTP clients and servers. |
| `stp` | Spanning tree. |
| `system` | System messages, for example reboots and configuration changes. |
| `tftp` | The TFTP server. |
| `timer` | Timers, for example BGP keepalive timers. |
| `tr069` | The TR-069 client. |
| `update` | Package updates. |
| `upnp` | UPnP. |
| `ups` | UPS monitoring. |
| `vpls` | VPLS. |
| `vrrp` | VRRP. |
| `watchdog` | The watchdog. |
| `web-proxy` | The web proxy. |
| `wiliot` | Wiliot. |
| `wireguard` | WireGuard. |
| `wireless` | Wireless interfaces. |
| `zerotier` | ZeroTier. |

The router also lists the topics `amt`, `isdn`, `mme`, `read`, `simulator`, `state`, `store`, `telephony` and `write`, and `netinstall` with the `option` package.

## Troubleshoot

| Problem | Cause and fix |
| :-- | :-- |
| The syslog server receives nothing. | The default `remote` action has `remote=0.0.0.0`; set the server address. Check that a rule passes entries to the action: a rule with several topics needs all of them. Check that the router reaches the server from `src-address` and in `vrf`, and that the server accepts the protocol and port. |
| TLS logging sends nothing. | Look for `ssld,error` entries. `no trusted CA certificate found` means that the CA certificate of the server is not imported or not trusted. |
| The server shows several entries as one. | Over TCP and TLS, `default` and `syslog` entries have no delimiter; use `remote-log-format=cef`. |
| Entries show several times in `/log/print`. | Several actions store them; filter with `where buffer=memory`. |
| The log is empty after a reboot. | Memory actions do not survive a reboot; log to a disk or a syslog server. |
| A memory buffer emptied itself. | The only rule that uses it was changed or disabled. |
| `bad disk file name` | The folder in `disk-file-name` does not exist. |
| `action name can contain only letters and numbers` | Action names cannot contain `-`, `_` or other characters. |

## Technical details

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
