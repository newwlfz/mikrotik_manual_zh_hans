---
sidebar_key: "system-information-and-utilities/tftp"
sidebar_position: 15
title: "TFTP"
description: "RouterOS TFTP 服务器：向设备提供启动文件、固件和配置文件，接受上传，使用访问规则和正则表达式匹配请求的文件名，并排查块大小、大文件及错误问题。"
tags:
  - 'tftp'
  - 'ip-addresses'
  - 'settings'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/tftp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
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

![WinBox TFTP rule for 192.168.88.0/24 with the Req. Filename pattern, Real Filename tftp, Allow and Read Only](/img/0747a01d0407241d.webp)

保存规则前先填写限制条件。无限制的规则可能会暴露路由器文件。使用 **Files** 上传要提供访问的文件。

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
如果路由器收到了请求，但客户端在传输过程中超时，请检查块大小：某些嵌入式客户端会请求较大的块大小，之后却无法处理分片的数据包。将客户端的块大小设置为路径上最小 MTU 减去 32 字节（20 字节用于 IP 头部、8 字节用于 UDP、4 字节用于 TFTP），如果网络使用 IP 选项则需更小：对于 1500 字节的 MTU，该值为 1468 字节。在路由器上，将 `max-block-size` 设置为其提供的下一个较低值，例如 `/ip/tftp/settings/set max-block-size=1454`，或 `512`（也适用于 IPv6 和隧道）。较小的块大小会降低单次传输可承载的最大文件；详情请参阅[大文件](/docs/system-information-and-utilities/tftp#large-files)。
:::

## 规则如何匹配 {#how-rules-match}

- `ip-addresses` 列出客户端：IPv4 地址、范围（`192.168.88.2-192.168.88.9`）或前缀，或 IPv6 前缀。为空表示任意客户端。
- `req-filename` 是以正则表达式表示的请求文件名，区分大小写。为空匹配任意名称。
- `real-filename` 决定实际提供的内容。为空时提供请求的名称本身，指定文件时提供该文件，指定文件夹时将其放在请求的名称之前。该值按原样使用：不支持诸如 `\1` 之类引用 `req-filename` 各部分的写法。

`req-filename` 必须匹配完整的请求名称：`phone\.cfg` 只匹配 `phone.cfg`，而 `.*\.cfg` 匹配所有以 `.cfg` 结尾的名称。RouterOS 会在整个值的前后添加锚点，因此请将备选项放入分组：`(aaa|bbb)\.bin` 匹配 `aaa.bin` 和 `bbb.bin`，但 `(aaa.bin)|(bbb.bin)` 会匹配以 `aaa.bin` 开头或以 `bbb.bin` 结尾的所有名称。以 `^` 开头的值会按原样使用，因此 `^boot` 会匹配所有以 `boot` 开头的名称，除非在末尾加上 `$`。

正则表达式元素：

| 元素 | 含义 | 示例 |
| :-- | :-- | :-- |
| `.` | 任意一个字符 | `boo.` 匹配 `boot` 和 `boox` |
| `*` | 前一个元素零次或多次 | `.*\.bin` 匹配所有 `.bin` 名称 |
| `+` | 前一个元素一次或多次 | `bo+t` 匹配 `bot` 和 `boot` |
| `?` | 前一个元素出现一次或不出现 | `x?boot` 匹配 `boot` 和 `xboot` |
| `[ ]` | 列出的字符之一 | `boo[tx]` 匹配 `boot` 和 `boox` |
| `( \| )` | 一个分组和备选分支 | `(aaa\|bbb)\.bin` 匹配 `aaa.bin` 和 `bbb.bin` |
| `\` | 将下一个字符按字面处理 | `\.` 匹配点号 |
| `^`, `$` | 名称的开头和结尾 | `^boot` 匹配以 `boot` 开头的名称 |

在终端中，双引号内的值需要用两个反斜杠表示一个反斜杠（`"(aaa|bbb)\\.bin"`），美元符号用 `\$`，问号用 `\?`，因为控制台本身会处理 `\`、`$` 和 `?`（`?` 显示帮助）。

## 技术细节 {#technical-details}

### Transfers

- 默认情况下，客户端和服务器一次交换一个数据块，每个数据块在发送下一个数据块之前都会得到确认。
- 客户端可以请求更大的块大小（`blksize`）；路由器会接受不超过 `/ip/tftp/settings` 中 `max-block-size` 的块大小：`512`、`1454`、`4096`（默认值）或 `8192`。路由器还会响应传输大小选项（`tsize`）。它不会协商窗口大小（`windowsize`）。
- 在规则上设置 `reading-window-size=pipelining` 后，路由器会先发送下载的多个数据块，再等待确认，从而加快下载速度。默认值为 `none`。
- 服务器在通过 `/ip/tftp/settings` 中的 `vrf` 设置的 VRF 中监听（默认 `main`）。

### 大型文件 {#large-files}

TFTP 使用 16 位对传输的数据块进行编号，因此一次传输会在 65535 个数据块时结束：使用 512 字节块时约为 32 MiB，使用 1454 字节块时为 90 MiB，使用 4096 字节块时为 256 MiB。设置 `allow-rollover=yes` 后，路由器会在数据块 65535 之后从数据块 0 继续，并完成更大的文件；客户端必须支持这种回绕。否则，传输会在达到限制时失败，并出现 `illegal operation`。要在文件夹规则上允许此行为：

```ros
/ip/tftp/set [find real-filename=tftp] allow-rollover=yes
```

有关所有属性，请参阅 CLI 参考中的 [`/ip/tftp`](/docs/system-information-and-utilities/tftp) 和 [`/ip/tftp/settings`](/docs/cli-reference/ip/tftp/settings)。
