---
sidebar_key: "cli-reference/caps-man/manager"
title: "manager"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/manager
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## caps-man/manager 
**软件包：** wireless-rep
**类型：** Settings Directory

`wireless` 软件包的 CAPsMAN 设置。参见 [CAPsMAN 的工作原理](/docs/wireless/abgn/capsman/ap-controller-capsman)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">是否在此路由器上运行 CAPsMAN。默认：否。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none | auto) { auto:0 }">
CAPsMAN 用于与 CAP 建立 DTLS 连接的证书。
- `none`（默认）- 无证书；需要证书的功能将无法工作。
- `auto` - CAPsMAN 使用其证书颁发机构自行签发 `CAPsMAN-<MAC>`，该证书显示在 `generated-certificate` 中。
- 证书名称 - 带有私钥的证书。
</ArgTableRow>
<ArgTableRow arg="ca-certificate" typ="enum (none | auto) { auto:0 }">
颁发 CAPsMAN 证书（当 `certificate=auto` 时）以及 CAP 请求的证书的证书颁发机构。
- `none`（默认）- 无证书颁发机构。
- `auto` - CAPsMAN 创建 `CAPsMAN-CA-<MAC>`，显示在 `generated-ca-certificate` 中。
- 证书名称 - 现有的证书颁发机构。
</ArgTableRow>
<ArgTableRow arg="package-path" typ="string">路由器文件系统中存放用于升级 CAP 的 RouterOS 软件包的文件夹，例如 `/upgrade`。为空时，CAPsMAN 使用其自身的软件包，且只能升级与其架构相同的 CAP。</ArgTableRow>
<ArgTableRow arg="upgrade-policy" typ="enum (none | suggest-same-version | require-same-version)">
CAPsMAN 何时将 CAP 升级到与自身相同的 RouterOS 版本。
- `none`（默认）：不升级。
- `suggest-same-version`：CAPsMAN 会提供升级；如果升级失败，CAP 仍会完成配置。
- `require-same-version`：CAPsMAN 会提供升级；如果升级失败，CAP 不会完成配置（手动配置仍可正常工作）。
</ArgTableRow>
<ArgTableRow arg="require-peer-certificate" typ="bool">CAPsMAN 是否拒绝没有其证书颁发机构所签发证书的 CAP。启用后，CAP 无法获取其第一个证书；更改该设置会重新连接所有 CAP。默认：否。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="generated-certificate" typ="enum (none)">CAPsMAN 为 `certificate=auto` 创建的证书。</ArgTableRow>
<ArgTableRow arg="generated-ca-certificate" typ="enum (none)">CAPsMAN 为 `ca-certificate=auto` 创建的证书颁发机构。</ArgTableRow>
</ArgTable>
