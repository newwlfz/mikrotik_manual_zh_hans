---
title: "update"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/package/update
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/package/update 
**类型：** 设置目录

管理 `check-for-updates` 通道并执行 RouterOS 升级。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="channel" typ="enum (long-term | stable | testing | development)">升级时用于检查新版本的 [channel](#channel)。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (https | http)">连接 MikroTik 下载服务器所用的协议。仅当网络阻止 HTTPS 时才使用 `http`。推荐使用 HTTPS。</ArgTableRow>
<ArgTableRow arg="check-certificate" typ="enum (no | yes | yes-without-crl)">是否以及如何验证服务器 SSL 证书。务必使用 `yes` 以确保连接安全。</ArgTableRow>
<ArgTableRow arg="ip-version" typ="enum (auto | ipv4 | ipv6)">连接 MikroTik 下载服务器时的 IP 版本偏好。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="installed-version" typ="string">当前已安装的 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="latest-version" typ="string">所选 [channel](#channel) 中可用的最新 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="status" typ="string">更新过程的当前状态（例如 `New version is available`）。</ArgTableRow>
</ArgTable>
