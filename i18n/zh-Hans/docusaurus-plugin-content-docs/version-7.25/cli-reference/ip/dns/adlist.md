---
title: "adlist"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/dns/adlist
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dns/adlist 
**类型：** Directory

广告拦截列表。路由器对这些列表中名称的 A 和 AAAA 查询以 `0.0.0.0` 和 `::`（TTL 2 s）进行应答，而不向上游服务器查询；其他查询类型（如 MX 或 HTTPS）则转发至上游服务器。仅拦截完全匹配的名称，不拦截其子域名。名称保存在 DNS 缓存内存中，并计入 [`/ip/dns`](/docs/cli-reference/ip) 中的 `cache-size`：每个名称约占 75 字节，因此 76 500 个名称约占 5.6 MiB。当缓存过小时，导入将停止，并记录日志消息 `adlist read: max cache size reached` 和 `could not add name, stopping import`，`name-count` 显示已导入的名称数量；此后调大 `cache-size` 不会补全列表，因此请删除该 adlist 并重新添加。路由器每 4 小时重新检查这些列表。最多可添加 64 个 adlist。静态 `FWD` 条目可使某个名称免于所有 adlist 的拦截；仅添加静态 A 条目不能免除拦截。示例请参阅 [DNS](/docs/network-management/dns)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">adlist 已禁用，不阻止任何内容。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">
路由器上的文件，包含要屏蔽的名称，格式与 `/file/print` 所示一致。每行一个名称，使用小写，并采用以下格式之一：
- `0.0.0.0 name`、`127.0.0.1 name` 或 `::1 name` - Hosts 文件格式。
- `name` - 仅名称。
以 `#` 开头的行以及名称后的注释会被忽略。不支持 `*.example.com` 等通配符，也不支持一行写多个名称。
</ArgTableRow>
<ArgTableRow arg="url" typ="string">与 `file` 格式相同的列表 URL，例如公共 hosts 文件。路由器会下载该列表，并在其存储空间中保留一份副本（不会显示在 `/file` 中）。</ArgTableRow>
<ArgTableRow arg="ssl-verify" typ="bool">路由器是否根据内置信任存储和 `/certificate` 中的证书来验证 `url` 服务器的证书。检查失败时，路由器不会导入该列表，并会在 `dns` 主题中记录 `http client error: SSL: ...`。对于使用自签名证书的服务器，请导入其 CA 证书，或设置 `ssl-verify=no`。默认：yes。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="match-count" typ="num">从该列表回答的查询数。</ArgTableRow>
<ArgTableRow arg="name-count" typ="num">从该列表导入的名称数。</ArgTableRow>
</ArgTable>
