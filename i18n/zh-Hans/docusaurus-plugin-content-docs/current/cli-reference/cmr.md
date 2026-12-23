---
sidebar_key: "cli-reference/cmr"
title: "cmr"
source: https://manual.mikrotik.com/docs/cli-reference/cmr
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## cmr 
**软件包：** cmr
**类型：** Settings Directory

CMR 服务器（控制一批 CMR 客户端的路由器）的设置。使用 `enabled=yes` 启用服务器；启用后，服务器会分发软件包、发现并跟踪设备，并评估用于监控这些设备的告警规则。有关该软件包的概述，请参阅 [CMR](/docs/cli-reference/cmr)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="enum (yes | no)">CMR 服务器是否启用。默认：no。</ArgTableRow>
<ArgTableRow arg="local-id" typ="string" unset="1">唯一的 CMR 专用设备标识符。</ArgTableRow>
<ArgTableRow arg="pairing-requirement" typ="enum (none | password | confirm)" unset="1">
定义远程设备在本设备接受配对前必须执行的操作：
- **none** - 本设备自动接受配对，无需额外检查
- **password** - 远程设备可以通过提供本设备上 RouterOS 用户的用户名和密码来批准配对；CMR 没有单独的配对密码
- **confirm** - 必须在本地通过在本设备上运行 `pair` 命令来批准配对；无法从远程侧批准
</ArgTableRow>
<ArgTableRow arg="packages-directory" typ="file" unset="1">服务器文件系统上包含 RouterOS 软件包的目录，服务器将这些软件包分发给受管设备，并在其与升级所需版本匹配时从该目录提供软件包。该值从路由器的文件列表中选择：目录条目以末尾斜杠输入（例如 `cmrpkgs/`），普通文件则不带末尾斜杠。软件包按单个解析：此处已存在所需版本的软件包将直接发送，无需再次下载；仅缺失的软件包会被下载并缓存。指向不存在的目录的值会被保留但无法使用；随后 `/cmr` 菜单会显示 `directory does not exist, using memory`，软件包将改为从内存提供。</ArgTableRow>
<ArgTableRow arg="packages-cache-type" typ="enum (directory | memory)" unset="1">服务器存储其下载的软件包文件的位置：`directory` 将其保存在服务器的存储中，`memory` 将其保存在 RAM 中。使用 `directory` 时，服务器会将这些文件存储在 `packages-directory` 下的 `cmrcache` 子目录中，该子目录由服务器在路由器的文件列表中创建；`packages-directory` 中已存在的软件包直接从该位置提供，无需下载。当目录不存在或不可用时，服务器会在 `/cmr` 菜单中报告 `directory does not exist, using memory`，改为将软件包存储在 RAM 中，并在目录重新可用后切回该目录。</ArgTableRow>
<ArgTableRow arg="packages-cache-limit" typ="num" unset="1">缓存中保留的软件包数据量上限，单位为 MB。可以接受大于可用 RAM 或存储空间的值，此时服务器会显示一条提示信息；随后缓存会使用所有可用空间，并在需要存储大于剩余空间的文件时淘汰较旧的条目。</ArgTableRow>
<ArgTableRow arg="upgrade-check-interval" typ="time" unset="1">CMR 服务器检查 MikroTik 更新服务器以获取可用版本的频率。最小值为 1 分钟。默认：`10h`。</ArgTableRow>
<ArgTableRow arg="track-topology" typ="bool" unset="1">启用网络拓扑发现。从 CMR 客户端获取以下信息：路由、WiFi 注册表、ARP 表、邻居、DHCP 状态和接口状态。完整 CMR 功能需要这些信息，例如 `/cmr/layout` 菜单中的自动链路发现。默认：yes。</ArgTableRow>
<ArgTableRow arg="fetch-comments" typ="bool" unset="1">启用后，将获取接口/端口和 WiFi 注册表的注释。默认：yes。</ArgTableRow>
<ArgTableRow arg="controller-addresses" typ="multi { array-id, address: address (flags=46D)
 }" unset="1">当无法自动发现控制器地址时（通过 MNDP，或 DNS：客户端解析 `_cmr._tcp.lan` 以及后接 DHCP 所提供域名的 `_cmr._tcp.`），发送给设备的 CMR 服务器 IP 地址。</ArgTableRow>
<ArgTableRow arg="apptraffic-devices" typ="object" unset="1">选择使用标签的设备，以便收集其应用流量数据。支持将 + 和 - 符号分别用作 AND 和 AND NOT 运算符；如果未提供符号，则使用 OR 运算符。默认：`gateway`；`all` 选择所有设备。</ArgTableRow>
<ArgTableRow arg="auto-labels" typ="alt { auto-labels: enum (none | all) { none:0, all:0xffff }
, auto-labels: ubit (version, architecture, model, board-name, identity, address, ssid)
 }" unset="1">是否从已连接的 cmr-client 设备获取标签信息。可配置为仅获取特定标签。默认：all。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="self-client-id" typ="string" unset="1">CMR 服务器用于连接自身的 ID，以便在设备列表中显示。</ArgTableRow>
</ArgTable>
