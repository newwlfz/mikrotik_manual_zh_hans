---
sidebar_key: "cli-reference/interface/wifi/cap"
sidebar_position: 3
title: "cap"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/cap
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/cap 
**类型：** Settings Directory

由 CAPsMAN 管理的接入点的 CAP 设置。请参阅 [WiFi CAPsMAN](/docs/cli-reference/interface/wifi/capsman)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="enum (yes | no)">该接入点是否作为 CAP 工作。CAP 模式（`/system/reset-configuration caps-mode=yes`）可启用该功能。默认值：no。</ArgTableRow>
<ArgTableRow arg="discovery-interfaces" typ="multi { array-id, interface: iface_enum
 }" unset="1">CAP 通过二层发现查找 CAPsMAN 所使用的接口。CAP 会连接到在其中找到的任意 CAPsMAN。CAP 模式会设置 `bridgeLocal`。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (request | none) { request:0 }" unset="1">
CAP 的证书。
- `request` - 向 CAPsMAN 的证书颁发机构请求证书；`requested-certificate` 显示该证书。
- `none` - 不使用证书。
- 证书名称。
</ArgTableRow>
<ArgTableRow arg="caps-man-addresses" typ="multi { array-id, address: address (flags=46iD)
 }" unset="1">CAP 连接到的 CAPsMAN 的 IP 地址或主机名。当 `discovery-interfaces` 为空时，CAP 仅连接到这些地址或主机名。</ArgTableRow>
<ArgTableRow arg="caps-man-names" typ="multi { array-id, name: string
 }" unset="1">CAP 按顺序接受的 CAPsMAN 身份标识。为空：接受任意。</ArgTableRow>
<ArgTableRow arg="caps-man-certificate-common-names" typ="multi { array-id, common-name: string
 }" unset="1">CAP 接受的 CAPsMAN 证书通用名称。为空：接受任意。</ArgTableRow>
<ArgTableRow arg="lock-to-caps-man" typ="bool" unset="1">CAP 是否仅连接到其首次通过证书连接的 CAPsMAN（`locked-caps-man-common-name`）。默认：否。</ArgTableRow>
<ArgTableRow arg="slaves-static" typ="bool" unset="1">CAPsMAN 在 CAP 上创建的从接口是否为静态。静态从接口会保留其名称，因此可作为带 PVID 的网桥端口或配置 IP 地址。CAP 通过 MAC 地址记住每个静态接口。默认：否。</ArgTableRow>
<ArgTableRow arg="mld-static" typ="bool" unset="1">CAPsMAN 在 CAP 上创建的 MLD 接口是否为静态；静态接口可以作为网桥端口，也可以在其他菜单中引用。动态 MLD 接口在重启后不会保留。默认：no。</ArgTableRow>
<ArgTableRow arg="slaves-datapath" typ="enum" unset="1">CAPsMAN 在 CAP 上创建的从属接口的数据路径，通常用于将其添加到网桥。当从属接口为静态（`slaves-static=yes`）并手动添加到网桥时，无需设置此项。CAP 模式会设置 `capdp`。</ArgTableRow>
<ArgTableRow arg="mld-datapath" typ="enum" unset="1">CAPsMAN 在 CAP 上创建的 MLD 接口的数据路径。CAP 模式会设置 `capdp`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="requested-certificate" typ="enum (none)">CAP 在执行 `certificate=request` 后收到的证书，例如 `CAP-48A98AE02BFE`。</ArgTableRow>
<ArgTableRow arg="locked-caps-man-common-name" typ="string">CAP 所锁定到的 CAPsMAN 的证书通用名称（`lock-to-caps-man=yes`）。</ArgTableRow>
<ArgTableRow arg="current-caps-man-address" typ="address (flags=46mi)">CAP 所连接的 CAPsMAN 的地址。</ArgTableRow>
<ArgTableRow arg="current-caps-man-identity" typ="string">CAP 所连接的 CAPsMAN 的身份标识。</ArgTableRow>
</ArgTable>
