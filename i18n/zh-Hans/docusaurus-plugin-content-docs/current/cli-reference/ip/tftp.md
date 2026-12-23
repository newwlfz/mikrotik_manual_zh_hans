---
sidebar_key: "cli-reference/ip/tftp"
title: "tftp"
source: https://manual.mikrotik.com/docs/cli-reference/ip/tftp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/tftp 
**类型：** Directory

TFTP 服务器的访问规则。只要存在至少一条规则，服务器即运行（`/ip/service` 中 UDP 端口 69 上的动态 `tftpd` 条目）。系统按顺序检查每项请求与规则的匹配情况，第一条与客户端地址和请求文件名匹配的规则决定处理结果；未匹配任何规则的请求将被拒绝，并返回 `permission denied!`。参阅 [TFTP](/docs/cli-reference/ip/tftp)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该规则已禁用，不会使用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ip-addresses" typ="object { ip-addresses: alt { ip6: ip6Prefix
, ip: ipRange
 }
 }">规则适用的客户端地址：IPv4 地址、范围或前缀，或 IPv6 前缀。留空（默认）表示任意客户端。</ArgTableRow>
<ArgTableRow arg="req-filename" typ="string">请求的文件名，以正则表达式表示；留空（默认）匹配任意名称。区分大小写。不以 `^` 开头的值必须匹配完整名称（`phone\.cfg` 仅匹配 `phone.cfg`，`.*\.cfg` 匹配所有 `.cfg` 名称）；锚点会添加在整个值两侧，因此请将备选项写在分组中，如 `(aaa|bbb)\.bin`。以 `^` 开头的值按原样使用。名称是客户端请求的名称，而不是路由器上的路径。在提供文件夹或按请求名称提供文件的规则中，`.*` 这类模式或空值也会匹配指向文件夹之外的名称：请使用不允许斜杠和前导点的模式，如 `[^/.][^/]*`。</ArgTableRow>
<ArgTableRow arg="real-filename" typ="string">规则所提供的内容。留空（默认）提供所请求的名称本身；文件会为每个匹配的请求提供该文件；文件夹会置于所请求名称之前（`real-filename=tftp` 对 `phone.cfg` 或 `/phone.cfg` 的请求以 `tftp/phone.cfg` 响应）。上传内容会写入同一位置。该值按字面使用：不支持使用 `\1` 等引用 `req-filename` 各部分。</ArgTableRow>
<ArgTableRow arg="allow" typ="bool">设为 `yes` 时响应匹配的请求；设为 `no` 时以 `permission denied!` 拒绝这些请求。默认：yes。</ArgTableRow>
<ArgTableRow arg="read-only" typ="bool">设为 `yes` 时，上传会失败并报错 `illegal operation`。若要接受上传，请设为 `no`。默认：yes。</ArgTableRow>
<ArgTableRow arg="allow-rollover" typ="bool">允许传输超过 65535 个块：传输完第 65535 个块后，路由器会从块 0 继续，客户端必须支持此行为。未启用时，此类传输会在达到上限时失败并报错 `illegal operation`。默认：no。</ArgTableRow>
<ArgTableRow arg="allow-overwrite" typ="bool">设为 `read-only=no` 时，允许上传替换现有文件。否则，上传会失败并报错 `file exists`。默认：no。</ArgTableRow>
<ArgTableRow arg="reading-window-size" typ="alt { window-size: enum (none | pipelining) { none:0 }
 }">
- `none`（默认）- 在收到前一个数据块的确认后，再发送下载的每个数据块。
- `pipelining` - 在等待确认之前发送多个下载数据块，从而加快下载速度。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hits" typ="num">该规则响应的请求数量。</ArgTableRow>
</ArgTable>
