---
sidebar_key: "cli-reference/system/package/update"
title: "update"
source: https://manual.mikrotik.com/docs/cli-reference/system/package/update
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/package/update 
**类型：** 设置目录

管理 `check-for-updates` 通道并执行 RouterOS 升级。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="channel" typ="enum (long-term | stable | testing | development)">检查新版本时使用的升级 [channel](/docs/cli-reference/system/package/docs/getting-started/installation-and-upgrade/upgrade#version-numbering)。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (https | http)">连接 MikroTik 下载服务器所用的协议。仅当网络阻止 HTTPS 时才使用 `http`。推荐使用 HTTPS。</ArgTableRow>
<ArgTableRow arg="check-certificate" typ="enum (no | yes | yes-without-crl)">是否以及如何验证服务器的 SSL 证书。始终使用 `yes` 以确保安全连接。可使用 `yes-without-crl` 跳过 CRL 验证。</ArgTableRow>
<ArgTableRow arg="ip-version" typ="enum (auto | ipv4 | ipv6)">连接 MikroTik 下载服务器时的 IP 版本偏好。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="installed-version" typ="string">当前已安装的 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="latest-version" typ="string">所选 [channel](/docs/cli-reference/system/package/docs/getting-started/installation-and-upgrade/upgrade#version-numbering) 中最新的可用 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="status" typ="string">更新过程的当前状态（例如 `New version is available`）。</ArgTableRow>
</ArgTable>
