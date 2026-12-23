---
sidebar_key: "cli-reference/interface/wifi/capsman"
title: "capsman"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/capsman
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/capsman 
**类型：** Settings Directory

管理接入点（CAP）的路由器的 CAPsMAN 设置。请参阅 [WiFi CAPsMAN](/docs/cli-reference/interface/wifi/capsman) 和 [Wi-Fi for an office with CAPsMAN](/docs/wireless/wifi/capsman/office-network)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="enum (yes | no)">是否在此路由器上运行 CAPsMAN。默认：否。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="multi { array-id, interface: iface_enum
 }" unset="1">CAPsMAN 响应 CAPs 二层发现的接口。默认：all。</ArgTableRow>
<ArgTableRow arg="ca-certificate" typ="enum (auto | none) { auto:0 }" unset="1">
为 CAPs 的证书签名的证书颁发机构。
- `auto`（默认）：CAPsMAN 创建自己的证书颁发机构 `WiFi-CAPsMAN-CA-<MAC>`，并在 `generated-ca-certificate` 中显示。
- `none`：无证书颁发机构。
- 证书名称：使用现有证书颁发机构。
</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (auto) { auto:0 }" unset="1">CAPsMAN 用于与 CAPs 建立连接的证书。`auto` 使 CAPsMAN 创建 `WiFi-CAPsMAN-<MAC>`，该证书由其证书颁发机构签名，并显示在 `generated-certificate` 中。指定证书名称时使用现有证书。默认：none。</ArgTableRow>
<ArgTableRow arg="require-peer-certificate" typ="bool" unset="1">CAPsMAN 是否拒绝未持有其证书颁发机构所签发证书的 CAPs（日志：`ssl: empty certificate chain received`）。启用时，CAP 无法请求其首个证书。更改该选项会重新连接所有 CAPs。默认：no。</ArgTableRow>
<ArgTableRow arg="package-path" typ="string" unset="1">路由器文件中存放用于升级 CAP 的 RouterOS 软件包的文件夹，例如 `/upgrade`。该文件夹为空时，CAPsMAN 使用其自身的软件包，并且只能升级架构相同的 CAP。</ArgTableRow>
<ArgTableRow arg="upgrade-policy" typ="enum (none | suggest-same-version | require-same-version)" unset="1">
CAPsMAN 何时将 CAP 升级到与自身相同的 RouterOS 版本。
- `none`（默认）：不升级。
- `suggest-same-version`：CAPsMAN 会提供升级；如果升级失败，CAP 仍会完成配置。
- `require-same-version`：CAPsMAN 会提供升级；如果升级失败，CAP 不会完成配置（手动配置仍可正常工作）。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="generated-ca-certificate" typ="enum (none)">CAPsMAN 为 `ca-certificate=auto` 创建的证书颁发机构。</ArgTableRow>
<ArgTableRow arg="generated-certificate" typ="enum (none)">CAPsMAN 为 `certificate=auto` 创建的证书。</ArgTableRow>
</ArgTable>
