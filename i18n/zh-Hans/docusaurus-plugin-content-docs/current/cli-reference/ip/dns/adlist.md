---
sidebar_key: "cli-reference/ip/dns/adlist"
title: "adlist"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dns/adlist
captured_at: '2026-12-18T07:19:11.582Z'
translated_at: "2026-12-18T08:18:56.947Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/dns/adlist 
**类型：** 目录

广告拦截列表。对于这些列表中的名称，路由器对 A 和 AAAA 查询直接以 `0.0.0.0` 和 `::`（TTL 2 s）应答，而不向上游查询；其他查询类型（例如 MX 或 HTTPS）则转发至上游。仅拦截精确名称，不拦截其子域。这些名称保存在 DNS 缓存内存中，并计入 [`/ip/dns`](/docs/cli-reference/ip/dns/docs/cli-reference/ip/dns) 的 `cache-size`：每个名称约占 75 字节，因此 76 500 个名称约占用 5.6 MiB。当缓存过小时，导入会停止，并输出日志消息 `adlist read: max cache size reached` 和 `could not add name, stopping import`，`name-count` 显示已导入的名称数量；事后调大 `cache-size` 并不会补全该列表，因此请删除该 adlist 并重新添加。禁用 adlist 并不会释放其名称占用的缓存内存：在删除该列表之前，它们仍会计入 `cache-size`。路由器每 4 小时重新检查一次这些列表。最多可添加 64 个 adlist。静态 `FWD` 条目可使某个名称免于所有 adlist 的拦截；仅添加静态 A 条目则不行。示例请参阅 [DNS](/docs/network-management)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The adlist is disabled and blocks nothing.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">
File on the router with the names to block, as `/file/print` shows it. One name per line, in lower case, in one of these formats:
- `0.0.0.0 name`, `127.0.0.1 name` or `::1 name` - Hosts file format.
- `name` - Just the name.

Lines starting with `#` and comments after a name are ignored. Wildcards such as `*.example.com` and several names on one line are not supported.
</ArgTableRow>
<ArgTableRow arg="url" typ="string">URL of a list in the same format as `file`, for example a public hosts file. The router downloads it and keeps a copy on its storage (not shown in `/file`).</ArgTableRow>
<ArgTableRow arg="ssl-verify" typ="bool">Whether the router verifies the certificate of the `url` server against the built-in trust store and the certificates in `/certificate`. When the check fails, the router does not import the list and logs `http client error: SSL: ...` in the `dns` topic. For a server with a self-signed certificate, import its CA certificate or set `ssl-verify=no`. Default: yes.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="match-count" typ="num">Number of queries answered from this list.</ArgTableRow>
<ArgTableRow arg="name-count" typ="num">Number of names imported from this list.</ArgTableRow>
</ArgTable>
