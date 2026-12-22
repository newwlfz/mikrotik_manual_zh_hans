---
title: "mirror"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/package/local-update/mirror
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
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
<ArgTableRow arg="check-interval" typ="time">设备检查本地软件包服务器以获取新软件包的时间间隔。如果发现新软件包，则开始下载该软件包。仅下载设备上尚不存在的软件包。</ArgTableRow>
<ArgTableRow arg="user" typ="string">访问本地软件包服务器的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">访问本地软件包服务器的密码。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="software-id" typ="string">设备的软件 ID。</ArgTableRow>
</ArgTable>
