---
sidebar_key: "cli-reference/ip/cloud/back-to-home-user"
title: "back-to-home-user"
source: https://manual.mikrotik.com/docs/cli-reference/ip/cloud/back-to-home-user
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/cloud/back-to-home-user 
**系统能力：** cloud-vpn
**类型：** Directory

Back To Home（远程回家） 用户。每个用户都是 `back-to-home-vpn` 接口的 WireGuard 客户端，拥有各自独立的密钥和地址，路由器会为其添加一个动态 peer。Back To Home 应用会为其建立的每个隧道创建一个用户：`name` 是手机的型号标识符，例如 `iPhone18,1`，comment 是应用中显示的隧道名称。多个用户可以同名。[`show-client-config`](/docs/cli-reference/ip/cloud/back-to-home-user/show-client-config) 会输出用户的客户端配置。仅在 Back To Home 运行时（`vpn-status: running`）才能添加用户；否则，`add` 将失败并显示 `back-to-home vpn not enabled`。在 [`/ip/cloud`](/docs/cli-reference/ip/cloud/docs/cli-reference/ip/cloud) 中撤销 Back To Home（`back-to-home-vpn=revoked-and-disabled`）将删除所有用户。概览请参阅 [Back To Home](/docs/network-management/cloud/back-to-home)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该用户已禁用。</ArgTableRow>
<ArgTableRow arg="A" typ="active">该用户处于活动状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">用户名。名称不必唯一；Back To Home 应用使用手机的型号标识符。客户端配置在 `# Name` 注释行中携带用户的备注，如果没有备注则携带名称，Back To Home 应用将该行用作隧道名称。</ArgTableRow>
<ArgTableRow arg="expires" typ="alt { expires: enum (never) { never:0xFFFFFFFF }
, interval: time
, date-time: date
 }">用户停止工作的时间：`never`（默认）、日期和时间（如 `"2026-10-01 00:00:00"`）或时间间隔（如 `1d`）。路由器会将时间间隔转换为日期。创建用户后无法更改该值：`set` 会接受该值，但保留旧日期。如需更改，请重新创建用户。</ArgTableRow>
<ArgTableRow arg="client-dns" typ="address (flags=46/)">写入用户客户端配置的 DNS 服务器（`DNS =`）。若不设置，配置中不会有 DNS 行，客户端将保留其自身的 DNS 服务器。</ArgTableRow>
<ArgTableRow arg="client-allowed-address" typ="multi { client-allowed-address: address (flags=46/)
 }">客户端通过隧道发送的地址，作为路由器对端的 `AllowedIPs` 写入客户端配置，例如 `192.168.88.0/24` 表示仅访问本地网络。默认：空（`0.0.0.0/0, ::/0`，全部流量）。</ArgTableRow>
<ArgTableRow arg="allow-lan" typ="bool">用户是否可以访问本地网络。设为 `no` 时，路由器会将用户地址加入动态地址列表 `back-to-home-lan-restricted-peers`，并通过动态转发规则丢弃其发往 `LAN` 接口列表的流量，因此用户只能通过路由器访问互联网。默认：no。</ArgTableRow>
<ArgTableRow arg="private-key" typ="string">用户客户端配置的私钥。未设置时，路由器会自动生成。</ArgTableRow>
<ArgTableRow arg="public-key" typ="string">用户的公钥。未设置时，路由器根据生成的密钥派生该公钥。</ArgTableRow>
<ArgTableRow arg="file-access" typ="enum (disabled | read-only | full)">
用户通过 File Share 服务对 `file-access-path` 中文件的访问权限。添加具有文件访问权限的用户时，路由器会请求 File Share 证书。
- `disabled`（默认）- 无文件访问权限。
- `read-only` - 读取文件。
- `full` - 读取和更改文件。
</ArgTableRow>
<ArgTableRow arg="file-access-path" typ="string">用户可通过 `file-access` 访问的目录，与 `/file/print` 显示的一致。当 `file-access` 不为 `disabled` 时必填；否则添加用户会失败并提示 `invalid files path`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="client-address" typ="multi { address: address (flags=46/)
 }">用户在隧道中的 IPv4 和 IPv6 地址，分别为 192.168.216.0/24 和 fc00:0:0:216::/64 中下一个可用地址。这些地址由路由器分配，无法设置。</ArgTableRow>
<ArgTableRow arg="file-access-token" typ="string">Router 为用户文件访问生成的令牌。当 `file-access` 不为 `disabled` 时，客户端配置会在 `# FilesToken` 行中包含该令牌。</ArgTableRow>
</ArgTable>
