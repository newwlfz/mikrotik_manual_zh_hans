---
title: "TFTP"
description: 'The RouterOS TFTP server: serve boot, firmware and configuration files to devices, accept uploads, match requested file names with access rules and regular expressions, and troubleshoot block sizes, large files and errors.'
tags:
  - 'tftp'
  - 'ip-addresses'
  - 'settings'
source: https://manual.mikrotik.com/docs/7.25/system-information-and-utilities/tftp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:14:55.594Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 包含一个 TFTP 服务器。简单文件传输协议（TFTP）是一种基于 UDP 的简单文件传输协议，无需认证，网络设备在启动时使用它：IP 电话和接入点通过它获取配置或固件，网络启动的计算机加载引导程序，交换机上传配置备份。该服务器从路由器的存储中提供文件，并在规则允许时接受上传。

只要 `/ip/tftp` 中至少有一条已启用的访问规则，服务器就会运行。每个请求都会按顺序对照规则进行检查：第一条同时匹配客户端地址和所请求文件名的规则决定结果，没有任何规则匹配的请求则被拒绝。要从另一台 TFTP 服务器下载文件，请使用 [`/tool/fetch`](/docs/system-information-and-utilities/fetch) 并指定 `mode=tftp`。

设备通常通过 DHCP 获知 TFTP 服务器和文件名。在 RouterOS DHCP 服务器上，请在 [`/ip/dhcp-server/network`](/docs/cli-reference/ip/dhcp-server/network) 中设置 `next-server`（TFTP 服务器地址）和 `boot-file-name`；需要 DHCP 选项 66 或 150 的设备可从 [DHCP 选项](/docs/network-management/dhcp/server) 获取。

:::warning
TFTP 没有密码：规则 `ip-addresses` 中的每个客户端都能读取该规则 `req-filename` 所匹配的每个文件名，当 `read-only=no` 时还能写入。请将 `ip-addresses` 限制为确实需要该规则的设备，并让 `req-filename` 只匹配你提供的文件名：在提供文件夹或所请求名称的规则中，诸如 `.*` 的模式或空的 `req-filename` 也会匹配指向所提供文件夹之外的文件名。本页示例使用 `[^/.][^/]*`，即不含斜杠且不以点开头的名称。
:::

## 向设备提供文件 {#serve-files-to-devices}

创建一个文件夹（此处为 `tftp`），将文件复制到其中（请参阅 [Files](/docs/system-information-and-utilities/files)），然后将其提供给 LAN。将文件夹用作 `real-filename` 时会置于请求名称之前，因此请求 `phone.cfg` 将返回 `tftp/phone.cfg`；该模式接受带可选前导斜杠的名称（某些客户端会这样发送），且不接受子文件夹：

```ros
/file/add name=tftp type=directory
/ip/tftp/add ip-addresses=192.168.88.0/24 \
    req-filename="/\?[^/.][^/]*" real-filename=tftp
```

要在 WinBox 中配置规则，请打开 **IP > TFTP** 并选择 **New**：

1. 使用 **IP Addresses** 旁边的 **+** 控件输入允许的客户端地址或子网，例如示例中的 `192.168.88.0/24`。
2. 将 **Req. Filename** 设置为请求名称模式，将 **Real Filename** 设置为路由器上的文件或文件夹。对于文件夹示例，将 **Real Filename** 设置为 `tftp`，并使用命令中的模式。
3. 保持选中 **Allow** 和 **Read Only**，以便在提供文件时不接受上传。选择 **OK** 前请检查地址限制和模式；选择 **OK** 后将创建已启用的规则。

![WinBox new TFTP rule with address, filename, and access settings](/img/d950bb0f6f1145a0.webp)

截图显示的是空白的 new-rule 对话框。保存前填写限制条件；未设置限制的规则可能暴露路由器文件。使用 **Files** 上传要对外提供的文件。

要让每个客户端无论请求什么都获得同一个文件，请设置 `req-filename=".*"`，并将某个文件设置为 `real-filename`。仅对只获取单个文件的客户端使用此设置；如果引导加载程序在获取第一个文件后还要获取更多文件，它会再次获得同一个文件：

```ros
/ip/tftp/add ip-addresses=192.168.88.0/24 req-filename=".*" \
    real-filename=tftp/boot.img
```

要用一个文件响应两个名称：

```ros
/ip/tftp/add ip-addresses=192.168.88.0/24 \
    req-filename="(aaa|bbb)\\.bin" real-filename=tftp/ccc.bin
```

位于其他磁盘上的文件按其路径提供，例如 `real-filename=usb1/tftp/boot.img`。

## 接受上传 {#accept-uploads}

规则默认只读：上传会收到错误 `illegal operation`。若要允许交换机将配置备份上传到 `backups` 文件夹，请允许写入，并允许覆盖以相同名称重复出现的备份。交换机上传到 `backups/<name>`，何时上传由交换机自身的设置决定：

```ros
/file/add name=backups type=directory
/ip/tftp/add ip-addresses=192.168.88.2-192.168.88.9 \
    req-filename="backups/[^/.][^/]*" read-only=no allow-overwrite=yes
```

- 未设置 `allow-overwrite=yes` 时，上传到已存在的名称会失败，并报错 `file exists`。
- 同一规则还允许其客户端下载已上传的文件，这些文件通常包含密码，因此请将 `ip-addresses` 限制为交换机的地址。
- 请将上传规则放在任何同样匹配 `backups/` 名称的只读规则之前，例如 `req-filename` 为空或为 `.*` 的规则；否则只读规则会先响应。
- 上传会占用路由器的存储空间；请定期删除旧备份。

## 拒绝某些请求 {#refuse-some-requests}

`allow=no` 的规则会拒绝其匹配的请求。请将其放在会允许这些请求的规则之前，因为第一条匹配的规则起决定作用。`req-filename` 匹配客户端请求的名称，而不是路由器上的路径。例如，要拒绝更宽泛的规则会提供的文件夹中的某个文件：

```ros
/ip/tftp/add ip-addresses=192.168.88.0/24 \
    req-filename="/\?secret\\.cfg" allow=no \
    place-before=[find real-filename=tftp]
```

将任何客户端都不应读取的文件放在服务文件夹之外。

## 检查与故障排除 {#check-and-troubleshoot}

只要至少存在一条规则，服务器就会在 UDP 端口 69 上侦听，并且 `hits` 统计每条规则应答的请求数：

```ros
/ip/service/print where name=tftpd
/ip/tftp/print
```

路由器在 `tftp` 主题中记录被拒绝和失败的传输，例如 `ERROR code:0 string:permission denied!`。若要查看每个请求及其客户端、文件名和结果，以及超时的传输，还应记录 `tftp,debug` 主题：

```ros
/system/logging/add topics=tftp,debug
/log/print where topics~"tftp"
```

调试信息行会显示，例如 `requested (binary) file: phone.cfg access: allowed` 和 `connection timeout`。

客户端会收到相同的 TFTP 错误：

| Error | Cause |
| :-- | :-- |
| `permission denied!` (code 0) | No rule matches the client address and file name, or the first matching rule has `allow=no`. |
| `file not found` (code 1) | A rule matches, but the file it points to does not exist. Check `real-filename` and the path of the file. |
| `illegal operation` (code 4) | An upload to a read-only rule, or a transfer of more than 65535 blocks without `allow-rollover=yes`. |
| `file exists` (code 6) | An upload to an existing file without `allow-overwrite=yes`. |
| No answer | The router has no enabled TFTP rule, or the firewall drops UDP port 69: the default firewall accepts it only from interfaces in the `LAN` interface list. |

:::tip
If the router receives the requests but the client runs into a timeout during the transfer, check the block size: some embedded clients request a large block size and then fail to handle fragmented packets. Set the client's block size to the smallest MTU on the path minus 32 bytes (20 bytes for the IP header, 8 for UDP and 4 for TFTP), less if the network uses IP options: 1468 bytes for a 1500-byte MTU. On the router, set `max-block-size` to the next lower value it offers, for example `/ip/tftp/settings/set max-block-size=1454`, or `512`, which also fits IPv6 and tunnels. A smaller block size lowers the largest file a transfer can carry; see [Large files](#large-files).
:::

## How rules match

- `ip-addresses` lists the clients: IPv4 addresses, ranges (`192.168.88.2-192.168.88.9`) or prefixes, or IPv6 prefixes. Empty means any client.
- `req-filename` is the requested file name as a regular expression, case-sensitive. Empty matches any name.
- `real-filename` decides what is served. Empty serves the requested name itself, a file serves that file, and a folder is put in front of the requested name. The value is used as it is written: references such as `\1` to parts of `req-filename` are not supported.

A `req-filename` must match the whole requested name: `phone\.cfg` matches only `phone.cfg`, and `.*\.cfg` matches every name that ends in `.cfg`. RouterOS adds the anchors around the whole value, so put alternatives in a group: `(aaa|bbb)\.bin` matches `aaa.bin` and `bbb.bin`, but `(aaa.bin)|(bbb.bin)` matches every name that starts with `aaa.bin` or ends with `bbb.bin`. A value that starts with `^` is used as it is written, so `^boot` matches every name that starts with `boot` unless you end it with `$`.

The regular expression elements:

| Element | Meaning | Example |
| :-- | :-- | :-- |
| `.` | Any one character | `boo.` matches `boot` and `boox` |
| `*` | The previous element zero or more times | `.*\.bin` matches every `.bin` name |
| `+` | The previous element one or more times | `bo+t` matches `bot` and `boot` |
| `?` | The previous element once or not at all | `x?boot` matches `boot` and `xboot` |
| `[ ]` | One of the listed characters | `boo[tx]` matches `boot` and `boox` |
| `( \| )` | A group and alternatives | `(aaa\|bbb)\.bin` matches `aaa.bin` and `bbb.bin` |
| `\` | Takes the next character literally | `\.` matches a dot |
| `^`, `$` | The start and the end of the name | `^boot` matches names that start with `boot` |

In the terminal, a value in double quotes needs two backslashes for one (`"(aaa|bbb)\\.bin"`), `\$` for a dollar sign and `\?` for a question mark, because the console treats `\`, `$` and `?` itself (`?` shows help).

## Technical details

### Transfers

- By default, the client and the server exchange one data block at a time, and each block is acknowledged before the next one is sent.
- Clients can ask for a larger block size (`blksize`); the router agrees up to `max-block-size` in `/ip/tftp/settings`: `512`, `1454`, `4096` (the default) or `8192`. The router also answers the transfer size option (`tsize`). It does not negotiate a window size (`windowsize`).
- With `reading-window-size=pipelining` on a rule, the router sends several blocks of a download before it waits for acknowledgements, which speeds up downloads. The default is `none`.
- The server listens in the VRF set with `vrf` in `/ip/tftp/settings` (default `main`).

### Large files

TFTP numbers the blocks of a transfer with 16 bits, so a transfer ends at 65535 blocks: about 32 MiB with 512-byte blocks, 90 MiB with 1454-byte blocks and 256 MiB with 4096-byte blocks. With `allow-rollover=yes`, the router continues after block 65535 with block 0 and completes larger files; the client must support such a rollover. Without it, the transfer fails at the limit with `illegal operation`. To allow it on the folder rule:

```ros
/ip/tftp/set [find real-filename=tftp] allow-rollover=yes
```

For all properties, see [`/ip/tftp`](/docs/cli-reference/ip/tftp) and [`/ip/tftp/settings`](/docs/cli-reference/ip/tftp/settings) in the CLI reference.
