---
sidebar_key: "cli-reference/system/package/local-update/mirror"
title: "mirror"
source: https://manual.mikrotik.com/docs/cli-reference/system/package/local-update/mirror
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/package/local-update/mirror 
**类型：** 设置目录

通过此菜单，可以从本地主软件包服务器镜像软件包（适用于所有架构）。下载的软件包保存在根目录下的 `packs` 文件夹中。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">是否启用从本地软件包服务器定期检查和下载软件包。</ArgTableRow>
<ArgTableRow arg="primary-server" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">主本地软件包服务器的 IP 地址。</ArgTableRow>
<ArgTableRow arg="secondary-server" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">备用本地软件包服务器的 IP 地址。</ArgTableRow>
<ArgTableRow arg="check-interval" typ="time">设备检查本地软件包服务器是否有可用新软件包的时间间隔。如果找到新软件包，则开始下载该软件包。仅下载设备上尚不存在的软件包。最小值为 5 分钟。默认值：`1d`。</ArgTableRow>
<ArgTableRow arg="user" typ="string">用于访问本地软件包服务器的用户名。在服务器上，该用户所属的用户组需要具备 `read`、`winbox` 和 `ftp` 策略。</ArgTableRow>
<ArgTableRow arg="password" typ="string">访问本地软件包服务器的密码。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="software-id" typ="string">设备的软件 ID。</ArgTableRow>
</ArgTable>
