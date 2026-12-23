---
sidebar_key: "cli-reference/ip/smb"
title: "smb"
source: https://manual.mikrotik.com/docs/cli-reference/ip/smb
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/smb 
**Conditions:** !smips
**类型：** Settings Directory

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="enum (no | auto | yes)">
内置 SMB 服务器是否运行：
- `no` - 服务器已禁用。
- `auto`（默认）- 在 [`shares`](/docs/cli-reference/ip/smb/shares) 中配置第一个未禁用的共享后，服务器自动启动。
- `yes` - 服务器已启用。
</ArgTableRow>
<ArgTableRow arg="domain" typ="string">SMB 服务器所属的 Windows 工作组名称。默认值：MSHOME。</ArgTableRow>
<ArgTableRow arg="comment" typ="string">SMB 服务器的注释。默认值：MikrotikSMB。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="multi { array-id, interface: iface_enum { all:0 }
 }">SMB 服务监听的接口。默认值：全部。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">SMB 服务器的实际状态，例如 `enabled`。</ArgTableRow>
</ArgTable>
