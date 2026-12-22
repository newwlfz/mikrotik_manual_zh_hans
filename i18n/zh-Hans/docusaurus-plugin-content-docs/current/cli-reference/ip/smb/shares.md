---
sidebar_key: "cli-reference/ip/smb/shares"
sidebar_position: 1
title: "shares"
source: https://manual.mikrotik.com/docs/cli-reference/ip/smb/shares
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/smb/shares
**条件：** !smips
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">该条目会自动创建。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该共享已禁用，客户端无法访问。</ArgTableRow>
<ArgTableRow arg="*" typ="default">该条目是由系统创建的默认条目。</ArgTableRow>
<ArgTableRow arg="r" typ="read-only">该共享仅允许客户端读取，写入访问被拒绝。</ArgTableRow>
<ArgTableRow arg="c" typ="require-encryption">该共享仅接受加密连接。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">客户端连接所使用的 SMB 共享名称。</ArgTableRow>
<ArgTableRow arg="directory" typ="file">路由器上该共享指向的目录。未设置时，使用根目录中 `name` 的值。如果该目录不存在，则会自动创建。</ArgTableRow>
<ArgTableRow arg="read-only" typ="bool">客户端是否只能读取该共享。也可以通过 [`users`](./users.md) 中的 `read-only` 按用户限制访问权限。默认：否。</ArgTableRow>
<ArgTableRow arg="require-encryption" typ="bool">是否仅允许加密连接访问该共享；建议用于 macOS 客户端。默认：否。</ArgTableRow>
<ArgTableRow arg="valid-users" typ="multi { array-id, user: enum
 }">允许访问该共享的 SMB 用户列表。列表为空时，所有用户均可访问。</ArgTableRow>
<ArgTableRow arg="invalid-users" typ="multi { array-id, user: enum
 }">被明确拒绝访问该共享的 SMB 用户列表。</ArgTableRow>
</ArgTable>
