---
sidebar_key: "management-tools/cmr"
title: "CMR"
description: 'CMR is the centralized monitoring platform for fleets of RouterOS devices. It allows for the fleet-wide updates, monitoring and alert management.'
tags:
  - 'cmr'
  - 'management'
source: https://manual.mikrotik.com/docs/management-tools/cmr
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info
CMR 正在积极开发中：菜单、参数和行为可能随 RouterOS 版本而变化。
:::

CMR 是面向 RouterOS 设备机群的集中式监控平台，可对整个机群进行更新、监控和告警管理。

:::info
`cmr` [软件包](/docs/getting-started/installation-and-upgrade/packages#extra-packages) 仅支持 **arm**、**arm64** 和 **x86** 架构的设备。CMR 客户端是 RouterOS 的一部分，因此除 **smips** 和 **powerpc** 架构的设备外，所有设备均可作为 CMR 客户端。
:::

## 概述 {#overview}

CMR 从其中一台设备管理一组 RouterOS 设备。一台设备运行 CMR 服务器，其他设备作为 CMR 客户端连接到该服务器。在服务器上，可以查看整个设备群的状态、对其进行升级、接收告警、同时在多台设备上运行命令、绘制网络图，并配置 WiFi 网络和 VLAN 端口。

### CMR 的功能 {#what-cmr-does}

- **设备清单** - 列出每台客户端及其标识、板卡、RouterOS 版本、已安装软件包、连接状态和标签。
- **设备群升级** - 按规则升级设备组：更新通道或固定版本、计划、设备组顺序和失败策略。软件包来自 MikroTik 更新服务器或服务器上的目录。
- **告警** - 监视资源使用情况、健康传感器、可用性、升级、接口和日志行，在满足条件时写入日志消息、运行脚本或调用 Webhook。
- **在多台设备上运行命令** - 在所选设备上运行脚本并显示每台设备的输出，还可以重启、升级或配对设备。
- **仪表板** - 实时显示所选设备的摘要：连接状态、资源使用情况、接口、流量和 WiFi 客户端。
- **网络拓扑** - 绘制网络图，根据邻居和端口数据构建设备之间的链路。该图显示在 GUI 中。
- **应用流量** - 收集流经所选路由器的应用的统计数据，通常为网关。
- **WiFi 配置** - 一次性定义 WiFi 网络和射频设置，并将其应用到所选接入点，也支持按频段应用。
- **VLAN 配置** - 将客户端的所选端口划入 VLAN，作为接入端口或干道端口。

### CMR 不提供的功能 {#what-cmr-does-not-do}

- CMR 不配置 IP 地址、DHCP、路由、防火墙、用户或其他设备设置。请使用 WinBox、WebFig 或 CLI 在设备上配置这些内容。如需在多台设备上执行一次性更改，请使用 `run-script`。
- CMR 不会编辑或沿用设备已有的配置。它会在原有配置旁创建自己的配置对象，并在重叠之处接管，例如 WiFi 射频或网桥端口。VLAN 配置会将端口和 VLAN 条目添加到设备现有的网桥中，网桥及其余配置保持不变。
- CMR WiFi 会将配置写入每个接入点。它不协调接入点之间的漫游，也不充当中心认证服务器。

### 工作原理 {#how-it-works}

- 服务器运行在安装了 `cmr` 软件包的设备上。客户端是 RouterOS 的一部分，因此除 **smips** 和 **powerpc** 架构的设备外，所有设备都可以作为客户端。
- 客户端通过邻居发现（MNDP）或 DNS 查找服务器，也可以连接到 `controller-addresses` 中设置的地址。使用 DNS 时，客户端会解析 `_cmr._tcp.lan` 和 `_cmr._tcp.<domain>`，其中 `<domain>` 是从 DHCP 接收到的域名（选项 15，`domain-name`）。服务器不必是网关，客户端可以跨路由网络连接，包括通过 NAT 或 VPN。
- 必须先由双方确认，客户端才会被管理。这称为配对。配对后，服务器从客户端收集状态数据，并向其发送配置，例如 WiFi 网络。
- CMR 发送的配置以托管对象的形式存储在客户端上，并带有 **Y** 标记。这些对象不能在客户端上修改，并且在服务器不可达时仍保持生效。禁用客户端会移除这些对象。
- 使用 WinBox 4 或 WebFig 访问 CMR 菜单。WinBox 3 不支持这些菜单。

对于运行默认配置或接近默认配置的设备（例如开箱即用的设备），CMR 的效果最佳。CMR 不会根据自定义的网桥、VLAN 或 WiFi 设置调整其对象，因此，配置中存在大量非标准设置的设备可能需要进行手动调整，CMR 配置才能按预期工作。

### 开始使用 {#getting-started}

1. 在将作为服务器的设备上安装 `cmr` 软件包，并使用 `/cmr set enabled=yes` 启用服务器。
2. 在每台要管理的设备上，使用 `/cmr/client set enabled=yes` 启用客户端。如果客户端无法自行发现服务器，请添加 `controller-addresses`。
3. 批准配对。在默认配置下，服务器会等待批准：新设备会列在 `/cmr/device` 中并带有 **P** 标记，直到对其运行 `pair`。“配对”一节介绍了相关选项。
4. 为设备分配标签，例如按站点和角色分配，以便规则可以选择设备组。
5. 为标签创建升级规则和告警规则。

[`CMR CLI Reference`](/docs/management-tools/cmr) 详细说明服务器上 [`/cmr`](/docs/management-tools/cmr) 菜单中的每个参数和命令。[`CMR-Client`](/docs/management-tools/cmr/client) 指南介绍客户端一侧，而 [`CMR-Client CLI Reference`](/docs/management-tools/cmr/client) 详细说明受管设备上 [`/cmr/client`](/docs/management-tools/cmr/client) 菜单中的每个参数和命令。

CMR 服务器在 [`/cmr`](/docs/management-tools/cmr) 菜单中配置。

## Enable the CMR server

CMR 客户端通过 TCP 端口 `54321` 连接到服务器。在服务器的防火墙（`input` 链）中允许来自客户端到此端口的入站连接，并允许该流量通过客户端与服务器之间的任何防火墙。

启用服务器：

```ros
[admin@MikroTik] > /cmr set enabled=yes
```

启用服务器后，路由器即为所连接 CMR 客户端的管理控制器。设备列表（包括服务器本身）显示在 [`/cmr/device`](/docs/cli-reference/cmr/device) 菜单中。

### 服务器设置 {#server-settings}

[`/cmr`](/docs/management-tools/cmr) 菜单还控制客户端如何查找服务器，以及服务器从客户端收集哪些内容：

- `controller-addresses` - 当设备无法通过邻居发现（MNDP）或 DNS 自动发现服务器时，发送给设备的服务器 IP 地址。
- `track-topology` - 从客户端获取路由、WiFi 注册表、ARP 表、邻居、DHCP 状态和接口状态。网络拓扑布局的自动链接依赖这些数据。默认：`yes`。
- `fetch-comments` - 从客户端获取接口、端口和 WiFi 注册表条目的注释。默认：`yes`。
- `auto-labels` - 选择服务器从客户端获取哪些自动标签：`version`、`architecture`、`model`、`board-name`、`identity`、`address` 和 `ssid` 中的任意项，或 `all` 或 `none`。默认：`all`。
- `apptraffic-devices` - 通过标签选择要收集应用流量统计信息的设备。默认：`gateway`，即带有 `gateway` 标签的设备。设置为 `all` 可选择所有设备。
- `upgrade-check-interval` - 服务器检查更新服务器以获取新版本的频率。最小值为 1 分钟。默认：`10h`。
- `packages-directory`、`packages-cache-type` 和 `packages-cache-limit` - 服务器获取和存储升级软件包的位置。“Upgrade sources” 一节对此进行了说明。

目前，对于未设置的设置项，`/cmr/get` 返回空值，而不是其默认值。要将某个设置项恢复为默认值，请在其名称前加上 `!`，例如 `/cmr set !upgrade-check-interval`。

目前，更改 `packages-directory`、`upgrade-check-interval` 或 `pairing-requirement` 会重启服务器上的 CMR：每个客户端都会重新连接，仍然匹配的状态警报会再次执行其操作。

## Pairing

仅当两台设备都同意配对时，配对才会建立。每台设备都有自己的 `pairing-requirement` 设置，用于定义在对端设备接受配对之前，远端设备必须执行的操作。由于每一侧都有自己的要求，因此只有在两台设备的要求都得到满足后，配对才会成功。

在本地运行 `pair` 命令始终会批准来自本设备的配对，无论其配置的要求如何。CMR 服务器和客户端均支持 `pairing-requirement=none`、`password` 和 `confirm`：

- **none** - 无需额外批准。本设备会自动接受配对。
- **password** - 远端设备可以通过 `pair` 命令的 `username` 和 `password` 参数提供本设备上 RouterOS 用户的用户名和密码，从而批准配对。CMR 没有单独的配对密码。也可以使用 `pair` 命令在本地批准配对。
- **confirm** - 必须使用本设备的 `pair` 命令在本地批准配对，服务器上为 `/cmr/device/pair`，客户端上为 `/cmr/client/pair`；无法从远端批准。

可将 `pairing-requirement` 理解为在本设备同意配对之前必须执行的操作。只有在两台设备都同意后，配对才会完成。

### 典型配对场景 {#typical-pairing-scenarios}

- **none** 适用于可信环境，其中的设备发现彼此后应立即自动配对。例如，同一受管局域网内的 CMR 服务器和客户端都可以使用 **none**，从而无需用户交互即可完成配对。
- **confirm** 强制在服务器上进行显式的本地批准：仅发现新客户端还不够；管理员必须先在该服务器上运行 `pair` 命令，服务器才会接受该客户端。
- **password** 适用于需要远程批准，但不方便对两台设备进行物理访问或管理访问的情况。例如，客户端可以使用 **password**，让 CMR 服务器使用该客户端上某个用户的凭据来远程满足客户端的要求。

两台设备上的要求相互独立。客户端会自动接受配对（`none`），在服务器提供客户端上某个用户的凭据时接受配对（`password`），或仅在客户端上运行 `/cmr/client/pair` 后才接受配对（`confirm`）。例如：

- CMR 服务器：**none**，客户端：**none**——两台设备均自动接受。
- CMR 服务器：**none**，客户端：**password**——服务器提供客户端上某个用户的凭据时，客户端接受配对。
- CMR 服务器：**password**，客户端：**none**——客户端提供服务器上某个用户的凭据时，服务器接受配对。
- CMR 服务器：**password**，客户端：**password**——每台设备都必须满足另一台设备的密码要求，除非使用 `pair` 命令在本地批准配对。
- CMR 服务器：**confirm**，客户端：**none**——客户端会自动接受，但必须在服务器上运行 `pair` 命令。
- CMR 服务器：**confirm**，客户端：**password**——服务器提供客户端上某个用户的凭据时，客户端接受配对，但还必须在服务器上运行 `pair` 命令。

每个 `pair` 命令都接收**另一台**设备的用户名和密码：在服务器上，[`/cmr/device/pair`](/docs/cli-reference/cmr/device/pair) 接收被配对设备的用户；在客户端上，[`/cmr/client/pair`](/docs/cli-reference/cmr/client/pair) 接收服务器的用户。不带凭据运行 `pair` 会批准本设备一侧，当远端一侧的要求为 `none` 时，即可满足双方要求。配对通常可以在一个控制台上完成：在服务器上，`/cmr/device/pair` 已批准服务器一侧，因此服务器自身的 `password` 只会在客户端控制台上输入，从不在服务器上输入。服务器的 `password` 要求仅在从客户端发起配对时才有意义。`confirm` 是唯一强制要求在设备自身控制台上操作的要求：在服务器上设置后，无法仅从客户端完成配对；在客户端上设置后，无法仅从服务器完成配对。

通过密码配对还会为你查找设备：服务器会向每台所选设备提交 `username` 和 `password`，因此无需知道哪台设备对应哪个密码。当某个站点的各台设备各自带有不同的出厂密码，且你手头有它们的包装盒时，请每盒运行一次 [`/cmr/device/pair`](/docs/cli-reference/cmr/device/pair) `username=admin password=<password from one box>`：每次运行会配对具有该密码的设备，其余设备保持待配对状态。使用 `labels` 代替 `all`，可将一次配对运行限定在部分设备上。

要开始配对，请在某一台设备上运行 `pair` 命令：在 CMR 服务器上运行 [`/cmr/device/pair`](/docs/cli-reference/cmr/device/pair)，或在客户端上运行 [`/cmr/client/pair`](/docs/cli-reference/cmr/client/pair)。也可以使用物理复位按钮执行配对：在服务器上使用 [`/cmr/push-button`](/docs/management-tools/docs/cli-reference/cmr/push-button)，或在客户端上使用 [`/cmr/client/push-button`](/docs/cli-reference/cmr/client/push-button)。

### 配对之后 {#after-pairing}

TCP 端口 `54321` 上的连接从开始就使用 TLS 加密，因此配对时提供的用户名和密码在该连接内发送。两台设备都会出示 TLS 证书。配对后，服务器和客户端通过各自的 CMR 身份相互识别，即服务器的 `local-id` 和客户端在 `/cmr/device` 中的 `ids`，用户名和密码不再使用。更改批准配对所用用户的密码、禁用该用户或将其删除后，设备仍保持配对状态，并可在无凭据的情况下重新连接。

要撤销某台设备，请在服务器上将其从 `/cmr/device` 中删除。已连接的客户端会变为 `waiting-for-pairing,connected`，并移除 CMR 在其上预配的配置，例如带密码短语的 CMR WiFi 网络，或 `cmr-bridge` 及其端口。当时无法连接服务器的客户端会保留此配置，重启后也是如此；当它再次连接到服务器时才会移除该配置。随后，该设备会再次列出，带有 **P** 标志且没有标签，只有在重新配对后才会被管理。当服务器和客户端都使用 `pairing-requirement=none` 时，设备会立即重新配对，因此删除设备并不能阻止它。

无法再次连接的设备（例如被盗的接入点）会保留其原有 CMR WiFi 网络的密码短语。在删除此类设备之前，请记下它的标签以及选择这些标签的 `/cmr/wifi` 网络，因为删除设备也会移除其标签。删除设备后，请更改这些网络的 `security.passphrase`。

在客户端上运行 `/cmr/client/forget` 不会撤销服务器上的设备：服务器会保留其批准，新的配对只需满足客户端的 `pairing-requirement`。

## 管理设备 {#managing-devices}

[`/cmr/device`](/docs/cli-reference/cmr/device) 菜单列出由服务器管理的设备。设备连接到服务器后会立即出现在列表中；在配对获得批准之前，该设备会带有 **P**（待处理）标志。服务器本身显示为带有 **L** 标志的设备。每条记录显示设备标识、板卡、RouterOS 版本、标签和运行时间。对于已连接的设备，列表还会显示连接地址。较窄的控制台会省略无法容纳的列，因此其中可能不会显示地址；而 `print detail` 会显示每个值：

```ros
[admin@MikroTik] > /cmr/device/print where labels~"Group2"
Flags: C - CONNECTED; U - UPGRADE-AVAILABLE
Columns: IDENTITY, BOARD, VERSION, LABELS, UPTIME, ADDRESS
 #    IDENTITY  BOARD       VERSION  LABELS  UPTIME   ADDRESS
 2 CU MikroTik  RB4011iGS+  7.x      Group2  1h5m53s  192.168.1.98
 3 CU MikroTik  RB4011iGS+  7.x      Group2  1h3m8s   192.168.1.99
 9 CU MikroTik  RB4011iGS+  7.x      Group2  1h9m37s  192.168.1.100
```

设备的 `address` 是其连接到服务器的源地址。对于 NAT 后面的客户端，该地址是转换后的地址，因此多个客户端可能显示相同的地址。

这些标志表示设备状态：`L` 表示服务器本身，`P` 表示配对待处理，`C` 表示已连接，`S` 表示失效（无连接），`U` 表示设备的升级通道中有其他版本可用。`U` 版本也可能早于已安装版本，例如设备运行测试版本且其升级规则使用 `stable` 通道时。 [`/cmr/device`](/docs/cli-reference/cmr/device) CLI 参考列出了所有标志和所有只读值，例如板卡、序列号、已安装软件包、告警数量以及适用于该设备的升级规则。

### 设置设备属性 {#set-device-properties}

可以在服务器上更改受管设备的以下属性：

- `identity` - 重命名设备。新 identity 将应用到设备本身。
- `labels` - 分配标签以对设备进行分组。标签是 CMR 中的通用选择机制：升级规则、告警规则、`run-script` 和其他设备命令都按标签选择设备。
- `port-labels` - 为每个端口分配标签。将每个端口写为 `port:label`，同一端口的多个标签用 `/` 分隔，端口之间用 `,` 分隔，例如 `port-labels=ether1:uplink/trunk,ether5:office`。打印输出使用 `;` 分隔端口。`/cmr/vlan` 规则的 `port-labels` 按这些标签或接口名称选择端口。
- `pairing-requirement` - 为单个设备覆盖服务器的配对要求。

使用 `where` 按上述任意属性筛选列表，例如 `/cmr/device/print where connected` 或 `/cmr/device/print where labels~"office"`。对标签使用 `~`，因为一个设备可以有多个标签：`labels=office` 仅匹配整个标签列表为 `office` 的设备。要移除设备的所有标签，请将 `labels` 设置为空值。

`/cmr/device/export` 将设备列表以 `add` 命令的形式输出，每个设备对应一条命令，包含其 `identity`、`ids`、`labels` 和 `pairing-requirement`；`/cmr/device/add` 根据这些值创建设备条目。

### 标签和设备选择 {#labels-and-device-selection}

标签用于对设备分组。升级规则、告警规则、WiFi 和 VLAN 配置、布局、`apptraffic-devices` 设置以及设备命令均按标签选择设备。

除自行分配的标签外，每个设备还有自动标签，显示在只读的 `auto-labels` 值中：例如其地址、架构、型号、板卡名称和 identity。自动标签选择设备的方式与自定义标签相同，因此 `labels=arm` 会选择所有采用 `arm` 架构的设备，而 `labels=Office-AP1` 会选择 identity 为该值的设备。

`labels` 值是以逗号分隔的列表。普通标签之间为 OR 关系。以 `+` 开头的标签必须同时匹配（AND），以 `-` 开头的标签用于排除设备（AND NOT）。`all` 选择所有设备，包括 CMR 服务器。

| 选择器 | 选中的设备 |
| --- | --- |
| `labels=office,lab` | 带有 `office` 标签或 `lab` 标签的设备。 |
| `labels=office,+ap` | 同时带有 `office` 和 `ap` 标签的设备。 |
| `labels=office,-ap` | 带有 `office` 标签的设备，但不包括带有 `ap` 标签的设备。 |
| `labels=office,lab,-ap` | 带有 `office` 或 `lab` 标签的设备，但不包括带有 `ap` 标签的设备。 |
| `labels=all,-core` 或 `labels=-core` | 除带有 `core` 标签的设备之外的所有设备。 |

:::note
`+` 和 `-` 符号必须位于列表元素的开头。没有逗号时，`labels=office+ap` 是一个单独的标签名称。没有任何设备具有的标签会被接受且不会产生警告，因此在依赖某个选择结果之前请先检查，例如使用升级规则的 `show-devices` 或告警规则的 `devices` 计数。
:::

WiFi 项目还可以通过频段标签选择某个频段的射频，VLAN 规则可以通过端口标签选择端口。WiFi 配置和 VLAN 预配置章节对此进行了说明。

### 在设备上运行命令 {#run-commands-on-devices}

设备菜单提供对所选设备执行操作的命令，以及这些命令报告的只读值：

- [`run-script`](/docs/cli-reference/cmr/device/run-script) - 在每台所选设备上运行单行 RouterOS 脚本并显示其输出。脚本使用一组固定的策略运行，其中包括 `policy` 和 `sensitive`，因此它可以添加用户并读取密码。run-script 权限部分列出了这些策略。
- [`upgrade`](/docs/cli-reference/cmr/device/upgrade) - 为所选设备启动升级任务，不受其升级规则计划的限制。
- [`reboot`](/docs/cli-reference/cmr/device/reboot) - 重启所选设备。该命令会立即返回。设备重启完成后，`rebooted` 示例警报规则会记录 `<device> rebooted`，其中 `<device>` 为 `identity@address`。
- [`pair`](/docs/cli-reference/cmr/device/pair) - 与所选设备开始配对。
- [`wifi-logs`](/docs/cli-reference/cmr/device/wifi-logs) - 监控所选设备的 WiFi 日志。可按 `event`（`connected`、`disconnected` 或 `failed`）、客户端 MAC 地址（`address`）、`bssid` 或时间范围（`time-start` 和 `time-end`）筛选条目。由 CAPsMAN 管理的接入点事件由 CAPsMAN 设备记录，并显示在该设备下。未选择设备时，显示所有记录 WiFi 事件的设备的条目。使用 `labels` 选择设备，以仅显示其条目。按 `c` 切换到客户端视图，该视图列出每个客户端及其最后连接的接入点、连接、断开和失败次数、IP 地址、SSID 和信号；按 `l` 返回日志条目。
- [`apptraffic`](/docs/cli-reference/cmr/device/apptraffic) - 所选设备的应用流量监视器。
- [`dashboard`](/docs/cli-reference/cmr/device/dashboard) - 所选设备的实时视图。

每条命令通过 `labels`（或 `numbers`）选择设备，并按设备报告结果。例如，在带有 `Group2` 标签的所有设备上运行命令：

```ros
[admin@MikroTik] > /cmr/device/run-script labels=Group2 script="/system/identity/print"
Columns: DEVICE, STATUS
DEVICE                  STATUS
MikroTik@192.168.1.98   running
MikroTik@192.168.1.99   running
MikroTik@192.168.1.100  running

Columns: DEVICE, STATUS, OUTPUT
DEVICE                  STATUS   OUTPUT
MikroTik@192.168.1.98   success   name: MikroTik
MikroTik@192.168.1.99   success   name: MikroTik
MikroTik@192.168.1.100  success   name: MikroTik
```

该命令先将选中的设备列为 `running`，然后在脚本执行完毕时显示每台设备的 `STATUS` 和 `OUTPUT`。`run-script` 不接受空选择：未指定 `numbers` 或 `labels` 时会失败并提示 "numbers and/or labels required"，而指定的标签未匹配任何设备时会失败并提示 "no devices selected"。此处 `labels` 遵循与 CMR 中各处相同的标签语法：以逗号分隔的列表，其中普通标签之间为 OR 关系，以 `+` 开头的标签表示还必须同时匹配（AND），以 `-` 开头的标签用于排除设备（AND NOT）。例如，`labels=office,+ap` 选择同时具有这两个标签的设备，`labels=all,-core` 选择除带有 `core` 标签之外的所有设备。若不加逗号，`office+ap` 会被当作单个标签名读取。目前，在脚本中 `as-value` 与 `labels` 组合使用会失败并提示 `no such item`。此时请使用 `numbers` 选择设备，例如 `numbers=[find where identity="Office-AP1"]`。

#### run-script permissions

通过 [`/cmr/device/run-script`](/docs/cli-reference/cmr/device/run-script) 发送的脚本在每台客户端上以 `reboot`、`read`、`write`、`policy`、`test`、`sniff` 和 `sensitive` 权限运行，没有用户会话。需要其他权限的命令会失败并提示 "not enough permissions (9)"，例如 `/export file=` 需要 `ftp` 权限。`/file copy` 也会以相同错误失败。`/export` 会在输出中返回客户端的配置，因此 `run-script` 可以从整个设备群收集配置导出。`/export` 会省略敏感值，而 `/export show-sensitive` 会包含它们，例如密码和 CMR 客户端的 `local-id`。`/file add` 和 `/system backup save` 会在客户端上创建文件。

:::warning
脚本可以添加用户、读取密码、捕获数据包，并重置所选设备的配置。`/system reset-configuration` 还会重置设备的 CMR 客户端设置。CMR 客户端被禁用，设备仍保留在 `/cmr/device` 中，但不带 **C** 标志。要再次管理该设备，请登录设备并使用 `/cmr/client set enabled=yes` 启用客户端。设备连接到同一条目并保留其标签。服务器保留其批准状态，新的配对只需满足客户端的 `pairing-requirement`。
:::

由 `run-script` 创建的脚本和调度器条目会保存相同的七项权限，显示为 `policy=reboot,read,write,policy,test,sniff,sensitive`。`owner` 是系统用户（`*sys`），而非在 CMR 服务器上执行该命令的用户。脚本无法授予更宽的权限：在 `policy` 中添加了 `ftp`、`password` 和 `romon` 的条目在保存时会被去掉这些权限，只保留这七项权限。下表显示在 `run-script` 中每项权限可以执行的操作：

| 策略 | 示例命令 | 结果 |
| --- | --- | --- |
| `read` | `:put [/system identity get name]` | 成功，返回该值。 |
| `read` | `/export` | 成功，返回的配置不包含敏感值。 |
| `write` | `/file add contents=x`, `/ip service set telnet port=2323`, `/tool romon set enabled=no` | 成功，创建文件并更改设置。 |
| `write` | `/system script add`, `/system scheduler add` | 成功，条目以 `policy=reboot,read,write,policy,test,sniff,sensitive` 保存。 |
| `test` | `/ping`, `/tool traceroute` | 成功 |
| `reboot` | `/system reboot` | 成功，客户端重新启动并重新连接到服务器。 |
| `policy` | `/user add`, `/user group add` | 成功，添加用户和组。 |
| `policy` | `/system reset-configuration` | 成功，客户端重置为默认配置，其 CMR 客户端被禁用。 |
| `sniff` | `/tool sniffer quick duration=1` | 成功，捕获运行。 |
| `sensitive` | `:put [/ppp secret get ... password]` | 成功，返回密码。 |
| `sensitive` | `/export show-sensitive` | 成功，返回的配置包含敏感值。 |
| `ftp`（未授予） | `/export file=...` | 失败，返回“not enough permissions (9)”。 |

#### CMR 所做更改的日志记录 {#logging-of-changes-made-by-cmr}

CMR 在客户端上所做的更改记录在客户端日志中。消息的 `by` 字段表明更改来自 CMR，并包含用户和服务器地址：`cmr:<user>@<address>`，其中 `<user>` 是在 CMR 服务器上运行命令的用户，`<address>` 是客户端看到的服务器地址。当 CMR 未提供用户时，该字段为 `cmr@<address>`。如果服务器地址不可用，则仅显示已知部分，例如 `cmr:<user>`；如果也没有用户，则仅显示 `cmr`。例如：

```ros
system,info device added by cmr:admin@192.168.1.2 (*E = /interface bridge add comment=cmr-perm name=cmrperm-br)
```

## Dashboard

[`/cmr/device/dashboard`](/docs/cli-reference/cmr/device/dashboard) 命令可打开所选设备的实时视图：已连接数量、CPU、内存和磁盘使用情况、接口状态、流量吞吐量以及接入点和其站点。该视图每隔几秒刷新一次，直到停止该视图。按 `m`、`l`、`a`、`p`、`w` 或 `s` 可在主视图、警报、设备、端口、WiFi 和资源视图之间切换；按 `D` 将当前视图写入 `console-dump.txt` 文件；按 <kbd>Control</kbd>+<kbd>Z</kbd> 暂停；按 `Q` 退出。在设备视图中，按 `m` 返回主视图：

```ros
[admin@MikroTik] > /cmr/device/dashboard labels=Group2
DEVICES          TOTAL  PAIRED  ONLINE  RESOURCES                MIN  AVG  MAX
                 3      3       3       CPU        ------------  0    0    1
                                        Memory     =====-------  21   46   85
                                        HDD        ==----------  15   23   29

NETWORK INTERFACES -------------------  BANDWIDTH ----------------------------
16     Ethernet                                             TX        RX
16     Enabled   =====================  Total               336.9KiB  194.1KiB
8      Running   =============--------  Uplink              37.9KiB   78.0KiB
7      Wifi                             Ethernet            169.3KiB  173.0KiB
7      Enabled   =====================  Wifi                167.5KiB  21.1KiB

ACCESS POINTS ------------------------  STATIONS -----------------------------
7      Total                            18     Total
3      Slave                            16     2.4GHz  =====================--
7      Running  ======================  2      5GHz    ==---------------------
3      2.4GHz   ============----------  17     N       ======================-
3      5GHz     ============----------  1      OFDM    -----------------------
1      6GHz     ====------------------  18     WPA2    =======================
2      BE       ========--------------
2      AX       ========--------------
3      N        ============----------
```

`labels` 参数接受与 CMR 其余部分相同的标签语法，因此 `labels=Group2` 显示带有 `Group2` 标签的设备，`labels=house,-ap` 显示带有 `house` 标签但不带 `ap` 标签的设备。[`/cmr/device/dashboard`](/docs/cli-reference/cmr/device/dashboard) CLI 参考列出了其所有参数。

WebFig GUI 中显示相同的实时视图：

<center>![CMR dashboard: devices online and paired, CPU, memory and disk use of each device, bandwidth graph, active alerts, available updates and traffic by protocol](/img/f12fb49e877bbc42.webp)</center>

<center>**The image shows the CMR dashboard in the WebFig GUI.**</center>

### 仪表板分区 {#dashboard-sections}

仪表板分为八个分区：

- **设备**：已配对设备和在线设备的数量。只有当前已连接的已配对设备才计为在线，因此离线的已配对设备或尚未配对的设备不计入在线。
- **资源**：每台设备当前的 CPU、内存和磁盘使用情况。
- **带宽**：设备流量吞吐量的实时图表。绿色区域表示上传带宽，红色/棕色区域表示下载带宽，按最近几分钟绘制。摘要显示当前、平均和最大下载与上传速率。
- **活动告警**：当前已触发的告警规则，以及每条告警处于活动状态的设备数量。
- **可用更新**：在其升级通道上有不同 RouterOS 版本可用的设备，具体由各自的升级规则提供。
- **流量**：来自应用流量分类器的设备应用流量表，覆盖最近一小时。每行是一个应用，包含其名称、下载量及占总量的份额（以进度条显示），以及上传量及其份额。
- **接入点**：设备上运行的接入点数量。WiFi 频段选择器（2.4、5 或 6 GHz）可过滤视图，条形图显示每个信道上运行的接入点数量。
- **站点**：连接到这些接入点的客户端站点数量。与接入点相同，使用 WiFi 频段选择器过滤视图，条形图显示每个信道上连接的站点数量。

## 群组升级 {#fleet-upgrades}

CMR 通过 [`/cmr/upgrade`](/docs/management-tools/docs/cli-reference/cmr/upgrade) 菜单中的升级规则管理整个群组的软件升级。升级规则通过 `labels` 选择其覆盖的设备，安排升级运行的时间，并定义要安装的通道或版本。

### 升级规则 {#upgrade-rules}

规则通过 `labels` 选择其覆盖的设备，这些标签与 CMR 中使用的标签相同。如果省略 `labels`，规则将覆盖所有已连接设备（`labels=all`）。普通列表使用 OR 组合标签，而以 `+` 或 `-` 开头的列表元素分别使用 AND 和 AND NOT 组合标签，例如 `labels=all,-core`。

例如，以下规则会每晚将所有已连接设备升级到最新的 `stable` 版本：

```ros
[admin@MikroTik] > /cmr/upgrade/add name=nightly labels=all channel=stable schedule-time="00:00:00" strategy=sequential fail-policy=continue
```

每个参数设置规则的一项属性：

- `name=nightly` 为规则命名。名称会显示在规则列表中，并用于选择规则立即运行。
- `labels=all` 选择所有已连接设备。显式给出 `all` 与省略 `labels` 相同。
- `channel=stable` 选择升级通道：`long-term`、`stable`、`testing` 或 `development`。如需固定到特定版本，可将版本直接设置为通道值，例如 `channel=7.24.4`。
- `strategy=sequential` 依次升级设备，并等待每台设备完成。替代方案是 `parallel`，它会同时升级所有覆盖的设备。
- `fail-policy=continue` 跳过失败的设备并继续处理其余设备。未设置 `fail-policy` 时，规则使用 `stop`。第三种失败策略是 `continue-order`。
- `schedule-time="00:00:00"` 每天午夜触发此规则。`schedule-time` 是带可选星期几的时间，例如 `14:00:00`（每天 14:00）或 `00:00:00@sat`（每周六午夜）。多个时间用逗号分隔，例如 `00:00:00@sat,00:00:00@sun`。使用 `@` 分隔星期几：若使用空格（例如 `"14:00 sat"`），星期几会被丢弃，规则每天运行。

<center>![The nightly upgrade rule: labels all, channel stable, Auto Install Time 00:00:00, strategy sequential, fail policy continue](/img/0d8b9ffebfe5c1f9.webp)</center>

<center>**The image shows the nightly rule as configured in the WinBox GUI. The GUI calls `schedule-time` Auto Install Time.**</center>

每周规则也以相同方式创建。例如，以下规则每周六 14:00 升级两个标签组，并在首次失败时停止：

```ros
[admin@MikroTik] > /cmr/upgrade/add name=weekly labels=Group1,Group2 channel=stable schedule-time="14:00:00@sat" strategy=parallel fail-policy=stop order=Group1,Group2
```

- `schedule-time="14:00:00@sat"` 每周六 14:00 启动升级。星期写在 `@` 之后，可为 `sun`、`mon`、`tue`、`wed`、`thu`、`fri` 或 `sat`。
- `order=Group1,Group2` 设置标签组及其处理顺序。
- `fail-policy=stop` 在设备失败时停止整个升级。在本例中，`Group1` 中的设备失败会停止升级，`Group2` 不会被升级。

<center>![The weekly upgrade rule: labels and order Group1 and Group2, channel stable, Auto Install Time 14:00:00 on Saturday, strategy parallel, fail policy stop](/img/8bea2f1401468823.webp)</center>

<center>**The image shows the weekly rule as configured in the WinBox GUI.**</center>

:::info
规则的顺序决定优先级。当多条规则选择重叠的设备时（例如一条 `labels=all` 规则和若干指定标签的规则），列表中第一条匹配设备的规则会认领该设备。因此，放在最前面的 `labels=all` 规则会覆盖所有设备，后续规则在 [`/cmr/upgrade/show-devices`](/docs/management-tools/docs/cli-reference/cmr/upgrade/show-devices) 中不会显示任何设备。若每个标签组都需要各自的规则，请将指定标签的规则列在 `labels=all` 规则之前，并使用 `show-devices` 核对每台设备的归属。
:::

启用服务器后，规则列表会包含一条名为 `default` 的动态规则（标记 `D`，`labels=all`，`channel=stable`）。该规则列在自定义规则之后，覆盖未被其他规则认领的设备。该规则没有计划：它设置用于检查这些设备 `U` 标记和 `available-version` 的通道。如果设备运行的是 testing 或 development 版本，请创建覆盖这些设备的规则，以免向它们提供 `stable` 作为升级版本。

要更改规则的顺序，请使用 [`move`](/docs/management-tools/docs/cli-reference/cmr/upgrade)，例如 `/cmr/upgrade/move [find name=weekly] 0`。目前，`add` 的 `place-before` 参数会将新规则添加到列表末尾。

### 运行升级 {#running-an-upgrade}

创建规则后，系统会根据其 `schedule-time` 调度作业。无需等待计划时间即可启动升级：

- [`/cmr/upgrade/trigger`](/docs/cli-reference/cmr/upgrade/trigger) - 立即启动作业。无需等待计划时间，即可立即启动所选规则的作业，并提前升级其涵盖的设备。
- [`/cmr/upgrade/job/run-next`](/docs/cli-reference/cmr/upgrade/job/run-next) - 立即运行已调度的作业。对于升级规则的作业，已调度的作业仍保持调度状态，而本次运行会作为新作业添加。通过 `/cmr/device/upgrade` 调度的作业没有需要保留的计划，因此 `run-next` 会直接启动该作业本身。
- [`/cmr/device/upgrade`](/docs/cli-reference/cmr/device/upgrade) - 无论其规则的计划如何，都会升级所选设备：可以立即升级，也可以在 `schedule-time` 的下一次触发时升级。如果未指定 `channel`，每台设备将使用自己的升级通道，即 `/cmr/device` 中显示的 `channel` 值。

在控制台上，`/cmr/device/upgrade` 会显示该命令启动的任务所涉及的设备及其状态，直到按下 <kbd>Control</kbd>+<kbd>C</kbd> 或达到 `duration` 指定的时间。停止输出不会停止任务，任务会继续在服务器上运行。之后可使用 [`/cmr/upgrade/job/show-devices`](/docs/cli-reference/cmr/upgrade/job/show-devices) 查看。

同一时间只能运行一个升级任务。在另一个任务进行期间触发第二个任务时，新任务会处于 `queued` 状态，直到正在运行的任务结束。使用 [`/cmr/upgrade/version-check`](/docs/cli-reference/cmr/upgrade/version-check) 可查看升级规则中所配置渠道的最新可用版本。

### 升级来源 {#upgrade-sources}

服务器会检查 MikroTik 更新服务器，以获取升级规则所用各渠道的最新版本。[`/cmr/upgrade/version-check`](/docs/cli-reference/cmr/upgrade/version-check) 显示检查结果，已连接的设备会在 [`/cmr/device`](/docs/cli-reference/cmr/device) 菜单的只读参数 `available-version` 中显示最新可用版本。[`/cmr`](/docs/management-tools/cmr) 菜单中的 `upgrade-check-interval` 设置控制检查的运行频率。

当执行升级且所需版本在本地尚不可用时，服务器会下载软件包文件、存储这些文件，然后将其发送到设备；定期版本检查仅查询哪些版本可用。[`/cmr`](/docs/management-tools/cmr) 菜单中提供缓存设置：`packages-cache-type` 决定下载的软件包是存储在服务器存储中（`directory`，即 `packages-directory` 下的 `cmrcache` 子目录），还是存储在内存中（`memory`）；`packages-cache-limit` 用于设置缓存的最大大小（单位为 MB）。缓存已满时，服务器会移除较旧的条目，以便为新下载的软件包腾出空间。

要让服务器提供自己准备的软件包，可将 `.npk` 文件放在服务器文件系统上的某个目录中，并将 `packages-directory` 设置为该目录。软件包是逐个解析的：所需版本若已存在于该目录中，则直接从该目录提供，无需重新下载；只有缺失的软件包才会被下载到缓存中。

使用软件包目录可安装更新服务器不提供的版本。将该目录选为 `packages-directory`，并把所覆盖设备的每种架构的软件包以及每个已安装的软件包都放入该目录，然后将版本设置为对应的通道。例如，对于使用 `arm` 架构和 `wifi-qcom` 软件包的设备：

```ros
[admin@MikroTik] > /file add name=cmr-packages type=directory
```

将 `routeros-<version>-arm.npk` 和 `wifi-qcom-<version>-arm.npk` 上传到 `cmr-packages`（例如使用 SFTP），然后选择该目录并升级设备：

```ros
[admin@MikroTik] > /cmr set packages-directory=cmr-packages/
[admin@MikroTik] > /cmr/device/upgrade labels=testgroup channel=7.24.4
```

`packages-directory` 的值从现有目录中选择，并以 `/` 结尾。目前，更改 `packages-directory` 会重启服务器上的 CMR，所有客户端都会重新连接，因此请在 `/cmr/device` 中显示客户端已重新连接后再启动升级任务。

如果所选目录之后被删除，`/cmr print` 仍会显示该目录而不给出警告，并且服务器会将下载的软件包保留在内存中。使用相同名称重新创建该目录，例如 `/file add name=cmr-packages type=directory`，然后将软件包放入其中。该设置不会改变，因此 CMR 不会重启。

在将一组设备升级到固定版本之前，先升级该组中的一台设备。如果目录中缺少某个软件包，任务会使设备停留在 `pending` 状态并显示错误 **no upgrade available**，且不会重启设备。

:::warning
设置为通道的版本即使早于已安装版本也会被安装，因此固定通道可能会降级设备。
:::

### 任务状态与结果 {#job-states-and-results}

任务列于 [`/cmr/upgrade/job`](/docs/cli-reference/cmr/upgrade/job) 菜单中，代表一次升级运行。任务会依次经历 `scheduled`、`queued`、`waiting devices`、`version check`、`processing` 这些状态，最终变为 `done` 或 `cancelled`。`success` 计数器的格式为 `upgraded/total`，例如 `6/7`。由升级规则启动的任务会带有 `R` 标志。

由 `/cmr/device/upgrade` 为按编号选定的设备启动的任务没有 `labels`，且仅在指定了版本时才会显示 `channel`。其设备可通过 [`/cmr/upgrade/job/show-devices`](/docs/cli-reference/cmr/upgrade/job/show-devices) 列出。

:::note
`success` 计数器只统计任务实际完成升级的设备。任务无法升级的覆盖设备会保持 `pending` 状态并附带错误：当设备已处于目标版本或已被禁用，或者固定版本的软件包既不在 `packages-directory` 中也不在更新服务器上时，错误为 **no upgrade available**；当设备未连接到服务器时，错误为 **disconnected**。

此类设备计为失败。使用 `fail-policy=stop` 时，任务会在升级任何设备之前停止，其余设备保持 `pending` 状态并显示 **skipped by fail-policy**。请使用 `fail-policy=continue`，或仅选择已连接且有可用升级的设备，例如通过 `/cmr/device/upgrade` 选择。
:::

当服务器升级自身时，其任务会以 `done` 状态结束并显示 `0/1`，并且即使升级成功，`show-devices` 仍会将服务器保持在 `rebooting` 状态：服务器在记录结果之前就重启了。请在 `/system/resource` 中检查已安装的版本，或检查 `/cmr/device` 中服务器自身条目的 `version`。目前，此类任务的 `start-time` 以 UTC 显示。

可通过移除任务来取消任务。使用 [`/cmr/upgrade/job/remove`](/docs/cli-reference/cmr/upgrade/job) 移除任务。移除已计划或已排队的任务会将其标记为 `cancelled`，且该任务仍保留在列表中。移除正在处理的任务会停止该次运行，并将剩余设备标记为 `cancelled`。被中断的安装仍可在设备重启后完成。移除 `cancelled` 任务会将其从列表中删除。

### 策略和故障处理 {#strategy-and-failure-handling}

`strategy` 控制涵盖设备的升级方式。可选的 `order` 将涵盖设备拆分为标签组，并定义各组的处理顺序。

- **Parallel** - 同时升级所有涉及的设备。与 `order` 结合使用时，同一标签组内的设备一起升级，各组按 `order` 给出的顺序依次处理。
- **Sequential** - 依次升级设备，并等待每台设备完成升级。与 `order` 结合使用时，`order` 中的各组依次处理，组内设备逐台升级。

`fail-policy` 控制设备失败时的行为：

- `continue` - 跳过失败的设备，继续处理其余设备。
- `stop` - 首次失败时停止整个升级。任务不会继续处理剩余设备，也不会继续处理 `order` 中的下一个标签组。此为默认值。
- `continue-order` - 跳过失败的设备，继续处理 `order` 中的下一个标签组。需要配合 `order` 使用，`order` 列出要逐组处理的标签。未提供 `order` 时，不接受 `continue-order`。失败设备所在组的处理方式取决于 `strategy`：
  - **sequential** - 跳过该组的其余设备（尚未开始的设备保持 `pending`），任务继续处理 `order` 中的下一个组。
  - **parallel** - 仅放弃失败的设备。同组中已在进行中的设备会完成升级，任务继续处理 `order` 中的下一个组。

#### 按网络顺序升级 {#upgrade-in-network-order}

设备在升级过程中会重启。在重启期间，通过该设备访问服务器的设备也会失去与服务器的连接。如果交换机或网关先于其后方设备升级，这些设备会在任务执行中途断开连接。服务器不会根据网络拓扑推导顺序：顺序由 `order` 定义。

按设备在网络中的位置为其添加标签，并在 `order` 中按从网络边缘到服务器的方向列出这些标签。例如，接入点标记为 `ap`，其连接所经由的交换机标记为 `switch`，网关标记为 `gw`：

```ros
[admin@MikroTik] > /cmr/upgrade/add name=fleet labels=ap,switch,gw order=ap,switch,gw channel=stable strategy=sequential fail-policy=stop
```

- `order=ap,switch,gw` 先升级接入点，然后升级交换机，最后升级网关。
- `strategy=sequential` 一次只升级一台设备，因此网络中一次只有一个部分重启。
- `fail-policy=stop` 在设备失败时停止任务，此时其连接所经由的设备尚未升级。已是最新或未连接的受覆盖设备也视为失败，具体如“任务状态和结果”一节中的说明所述。

在设备群的任务完成后，再升级 CMR 服务器本身，可使用单独的规则或 `/cmr/device/upgrade`。

### 备注 {#notes}

- 移除升级规则不会取消已启动或已排队的作业。使用 `/cmr/upgrade/job/remove` 显式取消作业。
- [`/cmr/upgrade/show-devices`](/docs/management-tools/docs/cli-reference/cmr/upgrade/show-devices) 和 [`/cmr/upgrade/job/show-devices`](/docs/cli-reference/cmr/upgrade/job/show-devices) 都会列出规则或作业的逐设备覆盖情况与状态。它们显示逐设备备注，例如上一节所述的“有可用升级”和“无可用升级”状态。
- 示例警报规则将每台设备升级的结果写入日志，主题为 `cmr`，例如 `<device> has successfully upgraded to version <version>` 或 `<device> failed to upgrade from <version> to <version>, error: <reason>`；当设备的升级通道为其提供新版本时，还会记录 `<device> has new version available`。警报规则的“示例规则”一节对此作了说明。

## 警报规则 {#alert-rules}

警报规则定义条件（何时触发）和动作（执行什么）：写入日志消息、运行 RouterOS 脚本、发送 HTTP 请求，或组合这些动作。规则通过 `labels` 选择设备，并在 CMR 服务器上运行动作。请在 [`/cmr/alert`](/docs/cli-reference/cmr/alert) 菜单中管理规则。

配置的条件决定规则是**状态警报**还是**事件警报**。状态警报在条件满足期间保持活动状态。事件警报对每次匹配的发生执行其动作，且从不保持活动状态。

| 行为 | 状态告警 | 事件告警 |
| --- | --- | --- |
| 表示 | 持续存在的状况，例如 CPU 使用率过高。 | 已发生的事情，例如匹配的日志消息。 |
| 评估 | 新设备数据到达或计时器运行时。 | 事件发生时。 |
| 操作执行 | 告警变为活动状态时运行一次；仅在解除后再次变为活动状态时重新运行。 | 每次发生匹配事件时立即运行。 |
| 活动告警和仪表板计数器 | 处于活动状态时保持可见并计入计数。 | 不会显示为活动告警，也不会增加活动告警计数器。 |
| 每条规则的条件 | 多个状态条件，使用逻辑 AND 组合。 | 最多一个事件条件。 |

### 示例规则 {#example-rules}

服务器附带示例规则，以注释 `example` 标记。其中包括 CPU 使用率超过 95%、内存使用率超过 90%、升级失败和成功、有可用升级、未配对设备连接以及重启的规则。每条规则都会写入一条日志消息，例如 `[device] has successfully upgraded to version [version]` 或 `[device] rebooted`，因此无需进一步配置，日志即可记录这些事件。可像处理自己的规则一样更改、禁用或删除这些规则。

`upgrade available` 示例规则使用 `[upgrade-version]` 写入消息，只有 upgrade-finished 事件会填充该占位符，因此记录的日志消息以 `unknown` 结尾。在自定义规则中，使用 `[available-version]` 表示提供的版本。

### 创建告警规则 {#create-an-alert-rule}

一条规则至少需要一个条件和一个动作。例如，创建一个状态告警，在任意设备的 CPU 负载升至 95% 以上时记录一条警告：

```ros
[admin@MikroTik] > /cmr/alert/add name=cpu-load labels=all cpu-above=95 action.log="[device] CPU usage is above 95% ([cpu-usage]%)" action.log-topics=cmr,warning severity=high category=performance
[admin@MikroTik] > /cmr/alert/print where name=cpu-load
11  name="cpu-load" labels=all cpu-above=95
    action.log="[device] CPU usage is above 95% ([cpu-usage]%)"
    .log-topics=cmr,warning severity=high category=performance devices=9
    devices-on=0 fired=0 action-failures=0
```

`devices` 值统计该规则通过标签选中的设备数量。`devices-on` 值统计处于活动状态告警的设备数量，`fired` 统计该规则触发的次数。本示例在设备开始满足 CPU 条件时记录一次日志。只要条件持续成立，该设备就会一直计入 `devices-on`，而不会重复产生日志消息。

### Conditions

规则使用 `labels` 选择其适用的设备，这与 CMR 中各处使用的标签相同。[`/cmr/alert`](/docs/cli-reference/cmr/alert) CLI 参考列出了所有条件和参数。

#### 状态警报 {#state-alerts}

状态条件描述某种持续为真或为假的情况。CMR 会在收到新的设备数据（如仪表板统计信息或健康读数）时或定时器触发时重新评估这些条件。可以在一条规则中组合多个状态条件：仅当所有条件都匹配时警报才会激活（逻辑与）。例如，`hdd-above=80 hdd-below=95` 匹配磁盘使用率从 80% 到 95%（不含 95%）的范围。对于“二选一”的情况，请创建两条规则。

警报激活时，操作会运行一次。之后警报会保持可见并计入仪表板，直到其条件不再匹配。只有在警报清除并再次激活后，操作才会再次运行。例如，CPU 规则的活动警报计数为五，表示有五台设备满足该 CPU 条件，而不是发生了五次 CPU 事件。

状态条件包括：

- **使用率阈值** - `cpu-above` 和 `cpu-below`、`mem-above` 和 `mem-below`、以及 `hdd-above` 和 `hdd-below` 按百分比比较 CPU、RAM 或磁盘使用率。
- **健康传感器** - `health-above` 和 `health-below` 将健康传感器数值与给定值进行比较。`health-value` 指定传感器名称，并与 `/system/health/print` 中的名称匹配（例如 `cpu-temperature`）。规则仅对报告该传感器的设备进行比较；未报告该传感器的设备会被忽略。等于 `above` 条件阈值的数值也会触发规则；`below` 条件仅在数值严格低于阈值时触发。
- **可用性** - `connected` 匹配设备是已连接还是已断开。`disconnected-more-than` 匹配断开时间超过给定时间的设备。
- **可用升级** - `upgrade-available` 在设备有更新的 RouterOS 版本可用时匹配。

#### 事件告警 {#event-alerts}

事件条件描述单次发生的事件。规则会针对每个匹配事件立即执行其操作。事件告警从不保持活动状态，因此不会在仪表板中显示为活动告警，也不会计入 `devices-on`。一条规则最多包含一个事件条件。

例如，匹配的日志消息可促使 CMR 写入日志条目、运行脚本或发送 HTTP 请求。该消息不会创建之后必须清除的持久告警状态。另一条匹配消息会再次执行这些操作。

事件条件包括：

- **接口** - 当接口变为 `running` 或 `not-running`，或被 `added` 或 `removed` 时，`interface-change` 会触发。可选择按 `interface-type`（`ethernet`、`wifi` 或 `bridge`）进行筛选。目前，在接入点上禁用或启用由 CAPsMAN 管理的 WiFi 接口不会触发 `interface-type=wifi` 规则，因为该接口会保持运行状态。该接口的 `running` 和 `not-running` 变化（例如接入点重启期间）会触发该规则。
- **设备升级** - 当设备升级完成时，`upgrade-done` 会触发。可选择成功升级、失败升级或两者。
- **升级作业** - 当多设备升级作业整体完成时，`upgrade-job-done` 会触发。可选择成功作业、失败作业或两者。
- **重启** - 当设备重启时，`rebooted` 会触发，包括重启是升级的一部分或来自 `reboot` 命令的情况。
- **未配对连接** - 当未配对设备连接时，`unpaired-device-connected` 会触发。
- **日志行** - `log-topics` 和 `log-regex` 定义一个日志消息事件条件，匹配所配置的主题和消息正则表达式。CMR 会自动指示设备转发匹配的日志消息。转发的消息也会显示在服务器的日志中，并在其自身主题中添加 `cmrclnt` 主题，例如 `cmrclnt,script,info`。匹配到的值可通过 `[message]` 和 `[message-topics]` 获取。

### 设备和系统范围 {#device-and-system-scope}

告警范围与状态/事件的区分相互独立：

- **设备告警**按受管设备分别应用。大多数告警具有设备范围。每台设备独立跟踪状态告警，统计信息会区分规则选中了多少台设备与多少台设备存在活动告警。设备事件（例如 `upgrade-done`）会针对触发该事件的单台设备运行操作。
- **系统告警**与 CMR 服务器相关，而不是与单台受管设备相关。例如，`upgrade-job-done` 是系统事件告警：它报告整个多设备升级作业的结果，不含单台设备上下文。

### Actions

规则触发后，会运行所有已设置的操作：

- `action.log` 配合可选的 `action.log-prefix` 和 `action.log-topics` 向 CMR 日志写入一条消息。默认 topics 为 `cmr,info`，对于日志行条件则为 `cmr,warning`。对于日志行条件，消息以发送该日志行的设备开头，格式为 `identity|board|address:`，因此消息文本只需 `[message]`，例如 `action.log="[message]"`。
- `action.script` 运行指定的系统脚本，`action.script-vars` 为其提供触发设备的值。脚本必须允许自身以降低的权限运行（`dont-require-permissions=yes`），否则该操作会记录“not enough permissions”。
- `action.http-url`、`action.http-method`、`action.http-body` 和 `action.http-headers` 用于调用 HTTP 或 HTTPS webhook。请求正文中的占位符会按设备分别替换。该调用本身不会设置 `Content-Type` 标头，因此当接收方需要时，请通过 `action.http-headers` 添加（例如 JSON 正文使用 `Content-Type: application/json`）。调用失败会以 `warning` 级别写入 `cmr` topic，并计入 `action-failures`，例如 `alert "name" HTTP action failed: request failed: Connection refused`。当服务器的设备模式不允许 `fetch` 时，webhook 仍可工作。

### 操作文本中的变量 {#variables-in-action-text}

操作文本支持 `[variable]` 扩展，例如 `[identity]`、`[severity]` 和 `[alert-name]`。占位符会替换为来自警报及其设备或事件上下文的值。当名称列在 `action.script-vars` 中时，由 `action.script` 触发的脚本也可使用相同的值（例如 `action.script-vars="device,version"` 会在脚本中设置 `$device` 和 `$version`）。可用变量取决于触发警报的内容。

**设备变量**适用于每个设备警报，来自触发警报的设备：

| 占位符 | 值 |
| --- | --- |
| `[device]` | 设备标识和地址（`identity@address`）。当地址未知时，仅使用标识，例如控制器本身。 |
| `[identity]`、`[address]`、`[board]`、`[version]` | 设备标识、地址、板卡和 RouterOS 版本。 |
| `[arch]`、`[serial]` | 设备架构和序列号。 |
| `[packages]` | 已安装软件包的逗号分隔列表。 |
| `[labels]` | 用户标签和自动标签的逗号分隔列表。 |
| `[state]` | 设备状态，例如配对状态或升级状态。对于已配对且没有正在进行的操作的设备，此值为空。 |
| `[available-version]` | 可用于该设备的较新 RouterOS 版本，或 `unknown`。 |
| `[upgrade-state]` | 当前升级进度或结果，或 `unknown`。 |
| `[cpu-usage]`、`[mem-usage]`、`[hdd-usage]` | CPU、RAM 和磁盘使用率（百分比），或在设备连接后上报这些值之前为 `unknown`。 |
| `[<sensor>]` | 规则指定的健康传感器的当前读数，例如 `[cpu-temperature]`。 |

**事件变量**在规则的事件条件匹配时可用：

| Placeholder | Value |
| --- | --- |
| `[iface-name]`, `[iface-type]`, `[iface-change]` | Interface name, type, and change (`running`, `not-running`, `added`, or `removed`) of an interface-change condition. |
| `[upgrade-version]`, `[upgrade-error]`, `[upgrade-state]` | Version, error, and final state of the upgrade reported by an upgrade-finished condition. `[upgrade-error]` is the reason a device was not upgraded, for example `no upgrade available`, and is empty after a successful upgrade. `[upgrade-state]` is the final state of the device in the job, for example `done`, or `pending` for a device the job did not upgrade. |
| `[message]`, `[message-topics]` | Message and topics of a matching log line for a log-line condition. |
| `[job-device-count]`, `[job-success-count]` | Total devices and successfully upgraded devices of an upgrade-job-finished event. |
| `[job-start-time]`, `[job-end-time]`, `[job-run-time]` | Start time and end time of the finished job, for example `2026.10.06-14:20:36`, and its duration in seconds. |

:::note
upgrade-job-finished 事件是没有设备上下文的系统事件，因此上表中的设备变量对该事件不可用。其他事件条件针对设备触发，设备变量与事件变量一并可用。
:::

**告警变量**适用于所有告警，无论由何种事件触发：

| 占位符 | 值 |
| --- | --- |
| `[alert-name]` | 已配置的规则名称，或根据条件生成的名称。 |
| `[severity]`、`[category]` | 规则严重级别和以逗号分隔的类别。 |
| `[alert-users]` | 该告警适用的设备数量。 |
| `[alert-fired-count]` | 该告警已触发的次数。 |
| `[action-fail-count]` | 操作执行失败的次数。 |

不适用于某条规则的占位符会显示为 `unknown`。值不可用的占位符会显示为 `(empty)`，例如控制器自身的 `[address]`。

### 规则的触发方式 {#how-a-rule-fires}

新建的状态告警会立即对每个已配对且已满足其条件的设备触发。设备断开连接时，状态告警默认会为该设备保留状态；设置 `reset-on-disconnect=yes` 可在断开连接时清除状态，这样设备重新连接后若仍满足条件，就会再次触发该规则。状态告警仅针对已配对设备进行评估。事件告警没有需要重置的持久状态，每次匹配发生时都会触发，包括针对 `unpaired-device-connected` 的未配对连接。

当 CMR 在服务器上重启时（例如在重启或更改 `packages-directory` 后），它会再次评估状态告警：仍然匹配的告警会重新变为活动状态并执行其操作。更改已启用的规则（即使只更改其注释）对该规则也有相同效果：其状态告警会在匹配的设备上重新变为活动状态并执行其操作。其 `fired` 计数器会从零重新开始。

每条规则都有一个 `severity`（`critical`、`high`、`medium` 或 `low`，默认 `medium`）和一个 `category`，后者由控制器根据规则的条件分配（例如 `performance`、`availability` 或 `version`）；可以更改该类别。只读值描述规则的状态：

- `devices` - 规则标签所选中的设备数量。
- `devices-on` - 带有活动状态告警的设备数量。事件发生不会计入此数量。
- `fired` - 规则触发的总次数，包括事件发生次数。
- `action-failures` - 操作失败的次数。

### 测试并检查规则 {#test-and-inspect-a-rule}

- [`test`](/docs/cli-reference/cmr/alert/test) 立即运行规则的操作，并将占位符替换为 `[placeholder]` 值，以验证操作是否正常工作。目前，每次测试运行也会计入规则的 `fired` 值。
- [`show-devices`](/docs/cli-reference/cmr/alert/show-devices) 列出规则的状态告警处于活动状态的设备。事件告警从不保持活动状态，因此 `show-devices` 不会为其列出任何设备，其 `fired` 值改为统计发生次数。
- 由 `action.log` 写入的消息会显示在路由器日志中，位于规则所设置的主题下，因此使用 `/log/print where topics~"cmr"` 读取。

[`/cmr/alert`](/docs/cli-reference/cmr/alert) CLI 参考详细说明了每个参数和只读值。

## 网络拓扑 {#network-topology}

[`/cmr/layout`](/docs/cli-reference/cmr/layout) 菜单用于存储网络拓扑。拓扑由节点和链路组成：[`node`](/docs/cli-reference/cmr/layout/node) 将设备或其他布局映射到某个位置，[`link`](/docs/cli-reference/cmr/layout/link) 则连接两个节点。链路可以通过 [`rebuild-links`](/docs/cli-reference/cmr/layout/rebuild-links) 根据端口数据自动生成，设备可以通过 [`add-devices`](/docs/cli-reference/cmr/layout/add-devices) 批量添加。拓扑本身仅在 GUI 中显示。

自动链路基于 `track-topology` 从客户端获取的数据构建，因此在使用 `rebuild-links` 时请保持 `track-topology=yes`。`rebuild-links` 仅在直接相连的设备之间创建链路。其他连接（例如通过 VPN 或非 CMR 客户端的交换机建立的连接）请自行添加为链路。自动链路会显示两台设备上已连接的端口及其流量计数器和 PoE 状态。一个节点可以表示另一个布局（`target-layout`），因此总览布局可以显示并链接各自包含设备的站点或楼宇布局。节点名称在所有布局中必须唯一。

例如，为一个站点创建布局，添加带有 `office` 标签的设备，并生成它们之间的链路：

```ros
[admin@MikroTik] > /cmr/layout/add name=Office
[admin@MikroTik] > /cmr/layout/add-devices [find name=Office] labels=office
[admin@MikroTik] > /cmr/layout/rebuild-links [find name=Office]
```

下方的截图中的拓扑保存为一个布局，每台设备对应一个节点，相连的设备之间有一条链路：

<center>![A layout with a floor plan as the background: a CRS354, an RB5009, two hAP devices and a cAP ac with links between them, and a link to another layout](/img/9a4de15fab0a98f1.webp)</center>
<center>**The image shows an example network topology in the WebFig GUI.**</center>

```ros
[admin@MikroTik] > /cmr/layout/print detail
 0  name="Example" scale=110 file="Floor_0.png"
 1  name="1_floor" file=""

[admin@MikroTik] > /cmr/layout/node/print detail
 0  name="RB5009UPr" layout=Example device=RB5009UPr x=300 y=25
 1  name="CRS354" layout=Example device=CRS354@192.168.255.2 x=308 y=99
 2  name="hAP" layout=Example device=hAP@192.168.1.96 x=285 y=-113
 3  name="hAP-1" layout=Example device=hAP@192.168.2.92 x=636 y=-104
 4  name="cAP ac 1" layout=Example device=cAP ac 1@192.168.2.91 x=628 y=227
 5  name="To_Floor_1" layout=Example target-layout=1_floor x=295 y=159

[admin@MikroTik] > /cmr/layout/link/print
 #   LAYOUT   NODE1      NODE2
 0   Example  CRS354     RB5009UPr
 1   Example  RB5009UPr  hAP
 2   Example  CRS354     hAP-1
 3   Example  CRS354     cAP ac 1
 4   Example  CRS354     To_Floor_1
```

布局会保存其名称、背景图片的 `scale`，以及 `file` 中的图片本身。节点在布局中放置的内容有两种：一种是设备，通过 `device` 指定（例如 `RB5009UPr` 或 `cAP ac 1@192.168.2.91`）；另一种是另一个布局，通过 `target-layout` 指定；`device` 和 `target-layout` 互斥。上方的 `To_Floor_1` 节点会打开示例中的 `1_floor` 布局，因此概览布局可以展示并链接整个站点或建筑物的布局。

:::info
在 GUI 中，右键单击拓扑图中的空白位置可创建节点：

- 选择一台设备，创建节点；
- 选择另一个布局，创建布局节点。

右键单击现有节点，可创建指向另一个节点的链路。在 CLI 中也可以使用 `add`、`node` 和 `link` 命令完成上述操作。
:::

链路连接布局中的两个节点。由 [`rebuild-links`](/docs/cli-reference/cmr/layout/rebuild-links) 创建的链路还会显示两台设备上已连接的端口、其流量计数器以及 PoE 状态：

```ros
[admin@MikroTik] > /cmr/layout/link/print detail where layout=Example
 0  layout=Example node1=CRS354 node2=RB5009UPr
     links=*ether47(poe=waiting-for-load,tx=520,rx=0)--
        *ether2(poe=waiting-for-load,tx=132.0KiB,rx=160.9KiB),
        ether49(,tx=913.0KiB,rx=30.8KiB)--
        ether1(poe=waiting-for-load,tx=350.7KiB,rx=67.5KiB)
 1  layout=Example node1=RB5009UPr node2=hAP
     links=*ether6(poe=powered-on,tx=0,rx=0)--*ether1(,tx=0,rx=0)
```

`CRS354` 上的 `ether2` 连接到 `RB5009UPr` 上的 `ether1`，`ether6` 向 `hAP` 上的 `ether1` 提供 PoE 供电。端口名称前的 `*` 表示两个端口之间的直接物理链路；`poe=powered-on` 和 `poe=waiting-for-load` 显示双方的 PoE 状态，`tx`/`rx` 显示流量计数器。仅连接两个布局的链路（例如 `CRS354` 与 `To_Floor_1` 之间的链路）不包含端口。

节点坐标相对于布局中心，因此 `x=0, y=0` 表示中心，允许使用负值。`x` 向右增大，`y` 向下增大，因此较小的 `y` 使节点在地图上的位置更高：在上方截图中，`y=-113` 的节点靠近顶部，`y=227` 的节点位于底部。`print` 输出将坐标显示为带符号的数字，例如 `y=-113`。

### WiFi links

接入点与通过 WiFi 连接到它的设备（例如处于 station 模式的 CMR 客户端）之间的链路，通过两台设备之间的[邻居发现](/docs/system-information-and-utilities/neighbor-discovery)建立。在接入点上，发现必须运行在设备流量到达的接口上。该接口取决于 CMR WiFi 网络的 `vlan-id`，服务器上的 `/cmr/wifi/print` 会显示该值。在接入点上，`/ip/neighbor/discovery-settings/print` 在 `discover-interface-list` 中显示发现所使用的接口列表。

不带 `vlan-id` 的 CMR WiFi 网络会使接入点的 WiFi 接口变为动态接口。仅包含静态接口的发现列表（例如默认配置的 `LAN` 或内置的 `static` 列表）不会包含这些动态接口。此类网络的客户端没有网络访问权限（请参阅 WiFi 配置中的 Bridge 和 VLAN 一节），但当列表包含正确的接口时，接入点和处于 station 模式的 CMR 客户端仍能相互发现：

- 在 WiFi 7 接入点上，WiFi 链路通过 CMR 创建的 MLD 接口运行，而不是通过 `wifi` 接口。例如，禁用并启用 CMR WiFi 网络时，CMR 会重新创建该接口，此时旧接口的列表条目不再匹配。请使用包含内置 `dynamic` 列表的发现列表，该列表保存设备的动态接口。
- 在其他接入点上，将 `wifi` 接口添加到发现列表，或添加到单独用于发现的列表。

例如，在采用默认配置的 WiFi 7 接入点上，对 `LAN` 接口和动态接口运行发现：

```ros
[admin@MikroTik] > /interface/list/add name=discovery include=LAN,dynamic
[admin@MikroTik] > /ip/neighbor/discovery-settings/set discover-interface-list=discovery
```

静态 WAN 端口 `ether1` 不参与发现。使用 `/interface/print where dynamic` 查看设备还有哪些动态接口，因为发现现在也会在这些接口上运行。

带有 `vlan-id` 的 CMR WiFi 网络会将 WiFi 接口添加到网桥，并将 `vlan-id` 作为其 PVID，因此设备流量位于该 VLAN 中。在网桥和 WiFi 接口上运行发现无法看到该设备，因为网桥接口不在该 VLAN 中。在网桥未启用 VLAN 过滤的接入点上（例如默认配置中的 `bridge`），为该网桥上的 VLAN 创建 VLAN 接口，并将其添加到发现列表。接入点上的 `/interface/bridge/port/print` 会显示网桥以及 WiFi 接口的 PVID。例如，对于 `vlan-id=10` 的网络：

```ros
[admin@MikroTik] > /interface/vlan/add name=vlan10 vlan-id=10 interface=bridge
[admin@MikroTik] > /interface/list/member/add list=LAN interface=vlan10
```

经过一个发现间隔（默认 30 秒），接入点上的 `/ip/neighbor/print` 会列出已连接的设备，服务器上的 `rebuild-links` 会创建 WiFi 链路。

## 应用流量 {#application-traffic}

CMR 可以从选定的设备收集应用流量统计信息。在 [`/cmr`](/docs/management-tools/cmr) 菜单中通过 `apptraffic-devices` 设置按标签选择设备，该设置默认选择带有 `gateway` 标签的设备；随后服务器会在所选设备上启用应用流量分类器（`/tool/apptraffic`）：

```ros
[admin@MikroTik] > /cmr set apptraffic-devices=gateway
```

分类器只能看到该设备路由的流量。如果接入点通过网桥快速路径转发其客户端的流量，则它只能看到自身的流量，例如自身的 DNS 查询和管理会话。若要查看客户端的应用程序，请选择路由网络流量的路由器，例如网关。

统计数据在 GUI 的 **CMR > Traffic** 下按应用或按类别显示，包含最近一分钟、一小时、一天和一周的进、出流量。CLI 视图（[`/cmr/device/apptraffic`](/docs/cli-reference/cmr/device/apptraffic)）列出每个检测到的应用及其最近一分钟、一小时、一天和一周的流量。较窄的控制台会省略放不下的列。

分类器在采用 **mmips**、**smips** 和 **powerpc** 架构的设备上不可用。

## WiFi configuration

[`/cmr/wifi`](/docs/cli-reference/cmr/wifi) 菜单定义设备群的 WiFi 网络，[`/cmr/wifi/radio`](/docs/cli-reference/cmr/wifi/radio) 菜单定义射频配置。条目会应用到与其 `labels` 匹配的设备，这一标签选择方式与升级和告警规则相同。参数延续 [`/interface/wifi`](/docs/wireless/wifi) 配置：网络条目包含连接性和 `security` 设置，射频条目包含 `configuration` 和 `channel` 设置。条目没有名称；`labels` 选择目标设备，`numbers` 选择要编辑的条目。

### 定义 WiFi 网络 {#define-a-wifi-network}

为带有 `Group2` 标签的设备创建一个网络：广播 SSID `Office`，使用 WPA2 和 `ccmp` 加密算法进行认证，并为客户端流量添加 VLAN 10 标签：

```ros
[admin@MikroTik] > /cmr/wifi/add labels=Group2 ssid=Office vlan-id=10 security.authentication-types=wpa2-psk security.encryption=ccmp security.passphrase="office-passphrase" comment=office-wifi
```

该网络会出现在列表中。组的设置采用带点号的名称。在 `print` 输出中，组名称只写出一次，该组的其余值则带前导点写出：

```ros
[admin@MikroTik] > /cmr/wifi/print
0  ;;; office-wifi
   labels=Group2 ssid="Office" security.encryption=ccmp
   .authentication-types=wpa2-psk vlan-id=10
```

网络的参数与 [`/interface/wifi`](/docs/wireless/wifi) 网络的参数一致：

- `labels` - 该网络应用到的设备。
- `ssid` - 向客户端广播的网络名称。
- `mode` - 工作模式：`ap`、`station`、`station-bridge` 或 `station-pseudobridge`。
- `vlan-id` - 用于为客户端流量添加标签的 VLAN。
- `security.authentication-types` - 认证方法，例如 `wpa2-psk`、`wpa3-psk` 或 `owe`。
- `security.encryption` - 允许的加密算法，例如 `ccmp` 或 `gcmp`。
- `security.passphrase` - 个人认证类型的网络密码。口令是敏感值，不会出现在 print 输出中。REST API 会将其返回给具有 `sensitive` 策略的用户。

禁用一个网络即可停止应用它而不删除它。被禁用的网络带有 `X` 标记：

```ros
[admin@MikroTik] > /cmr/wifi/set 0 disabled=yes
[admin@MikroTik] > /cmr/wifi/print
Flags: X - DISABLED
 0  X ;;; office-wifi
      labels=Group2 ssid="Office" security.encryption=ccmp
      .authentication-types=wpa2-psk vlan-id=10
```

### 配置射频 {#configure-the-radio}

[`/cmr/wifi/radio`](/docs/cli-reference/cmr/wifi/radio) 菜单用于设置所选设备的射频参数。一个 radio 条目会应用到它所选设备的每一个射频，因此需通过频段标签将信道设置限定到单一频段，例如 `+5ghz`。如果不加频段标签，5 GHz 频率也会应用到 2.4 GHz 射频，该射频随后会因“no available channels”而保持未激活状态。为带有 `Group2` 标签的设备的 5 GHz 射频设置监管域、射频链路和信道：

```ros
[admin@MikroTik] > /cmr/wifi/radio/add labels=Group2,+5ghz configuration.country=Latvia configuration.chains=0,1 channel.band=5ghz-ax channel.frequency=5180 channel.width=20mhz comment=office-radio
```

```ros
[admin@MikroTik] > /cmr/wifi/radio/print
0  ;;; office-radio
   labels=Group2,+5ghz configuration.country=Latvia .chains=0,1
   channel.frequency=5180 .band=5ghz-ax .width=20mhz
```

`configuration` 和 `channel` 组与 [`/interface/wifi`](/docs/wireless/wifi) 的射频参数一一对应：`configuration.country` 设置监管域，`configuration.chains` 设置射频链路，`channel.band`、`channel.frequency` 和 `channel.width` 设置信道选择。

[`/cmr/wifi`](/docs/cli-reference/cmr/wifi) 和 [`/cmr/wifi/radio`](/docs/cli-reference/cmr/wifi/radio) CLI 参考文档列出了这两个菜单的全部参数。

### 配置的应用方式 {#how-the-configuration-is-applied}

在每个选中的设备上，WiFi 网络会以托管条目（标记为 **Y**）的形式写入设备的 `/interface/wifi/network` 菜单，无线条目则写入 `/interface/wifi/network/radio`。托管条目应用于该条目所选中的无线：

- 不添加频段标签时，网络或无线条目应用于所选设备的全部无线。添加频段标签可只选择某个频段的无线：`+2ghz`、`+5ghz` 或 `+6ghz`。例如，`labels=Group2,+5ghz` 仅选择带有 `Group2` 标签的设备的 5 GHz 无线。
- CMR 网络会接管其选中的无线，并替换这些无线的现有配置，包括由 CAPsMAN 管理的无线和具有本地配置的无线。未被任何 CMR 网络选中的无线会保留其配置，因此接入点的 2.4 GHz 无线可以继续由 CAPsMAN 管理，而 5 GHz 无线则由 CMR 配置。
- 无线条目仅应用于同时也被某个 CMR 网络选中的无线。
- 在配备 WiFi 7 无线的设备上，设备会为该 CMR 网络创建一个 MLD 接口。
- 托管条目无法在设备上更改。请在 CMR 服务器上更改。

:::warning
目前，移除或禁用 CMR WiFi 网络，或者在设备上禁用 CMR 客户端，都不会恢复射频的先前配置。射频会回退到与之匹配的本地 `/interface/wifi/network` 条目；如果没有任何匹配条目，则保持禁用状态。必须在设备上重新设置其先前的 CAPsMAN 或按接口配置，因此在将 CMR 网络应用到接入点之前，请先导出该接入点的 WiFi 配置。
:::

### 网桥和 VLAN {#bridge-and-vlan}

目前，CMR WiFi 网络无法选择网桥，因为 `/cmr/wifi` 没有 `datapath` 设置。网桥取决于网络的 `vlan-id`：

- 使用 `vlan-id` 时，WiFi 接口会添加到受管理的 `cmr-bridge`（与 VLAN 预配置创建的网桥相同），并启用 VLAN 过滤，且该 `vlan-id` 作为其 PVID。
- 不使用 `vlan-id` 时，WiFi 接口不会添加到任何网桥，客户端也无法访问网络。目前，请为每个 CMR WiFi 网络设置 `vlan-id`。

`cmr-bridge` 要等到设备的某个端口加入其中，才会与网络的其余部分连通。使用 VLAN 配置规则将接入点的上联端口加入 `cmr-bridge`，使上联链路承载该网络的 VLAN。例如，对于带有 `office-ap` 标签的接入点上的 VLAN 10 办公网络，且 `ether1` 为上联端口：

```ros
[admin@MikroTik] > /cmr/wifi/add labels=office-ap ssid=Office vlan-id=10 security.authentication-types=wpa2-psk,wpa3-psk security.passphrase="office-passphrase"
[admin@MikroTik] > /cmr/vlan/add labels=office-ap port-labels=ether1 vlan-ids=10 role=trunk comment=ap-uplink
```

上联链路另一端的交换机端口和路由器必须承载带 VLAN 10 标记的数据。路由器为网络提供 IP 地址分配、DHCP 和防火墙规则；CMR 不会配置这些内容。

:::warning
当接入点的上联端口加入 `cmr-bridge` 时，它会离开接入点先前的网桥，通过该网桥的管理访问将中断。`trunk` 端口还只接受带 VLAN 标记的帧，因此上联链路上的无标记流量会被丢弃。在将上联端口加入 `cmr-bridge` 之前，请先规划好接入点的管理访问方式。
:::

## VLAN provisioning

[`/cmr/vlan`](/docs/cli-reference/cmr/vlan) 菜单在选定的 CMR 客户端上创建网桥和 VLAN 配置。规则通过 `labels` 选择设备，通过 `port-labels` 选择端口（设备的接口名称，例如 `ether1`，或在 `/cmr/device` 中为端口分配的端口标签，例如 `uplink`），定义 `vlan-ids`（逗号分隔的列表或范围，例如 `10,20` 或 `10-20`），并为每个端口指定 `role`：`access`（默认）或 `trunk`。`port-labels` 参数为必填项，因此规则始终明确指定其配置的端口，不会意外地应用于设备的所有端口。

在所选设备上，该规则会将所选端口添加到网桥中。网桥取决于设备的配置：

- 如果设备有一个已启用的网桥，CMR 会使用该网桥。你在网桥上的配置保持不变：其端口、VLAN 接口和 IP 地址。
- 如果设备没有已启用的网桥，CMR 会创建名为 `cmr-bridge` 的托管网桥，并启用 VLAN filtering。

请确保设备上只有一个已启用的网桥，并且不要在 `/interface/bridge/vlan` 中手动添加 CMR 规则的 VLAN。

在设备上，CMR 添加的端口和 VLAN 条目带有 **Y** 标志。每个所选端口会获得以下两种角色之一：

- `access` 端口只属于单个 VLAN，即 `vlan-ids` 中的第一个 VLAN，该 VLAN 被设置为端口的 PVID。它传输未标记帧。在客户端上，当端口具有链路时，该 VLAN 会在网桥的 VLAN 表中显示为一条动态的未标记条目。
- `trunk` 端口传输 `vlan-ids` 中的每个 VLAN，使用 802.1Q 头进行标记，并且只接受带 VLAN 标记的帧。

一条规则可以选择多个端口；每个被选中的端口都按相同方式配置。`trunk` 端口只接受带 VLAN 标记的帧，即使 VLAN 1 位于 `vlan-ids` 中也是如此，因此一个端口不能同时承载未标记 VLAN 和带标记 VLAN。目前，当多条规则选择同一个端口时，第一条规则生效，其他规则会被忽略，且不发出警告。

例如，为带有 `office` 标签的设备配置一个位于 VLAN 10 的 access 端口和一个承载 VLAN 10 和 20 的上联端口：

```ros
[admin@MikroTik] > /cmr/vlan/add labels=office port-labels=ether5 vlan-ids=10 role=access comment=office-access
[admin@MikroTik] > /cmr/vlan/add labels=office port-labels=ether6 vlan-ids=10,20 role=trunk comment=office-uplink
```

```ros
[admin@MikroTik] > /cmr/vlan/print
0  ;;; office-access
   labels=office port-labels=ether5 vlan-ids=10 role=access

1  ;;; office-uplink
   labels=office port-labels=ether6 vlan-ids=10,20 role=trunk
```

移除或禁用规则会移除 CMR 管理的端口和 VLAN 条目。在规则之前已是网桥端口的端口，会恢复为其之前的端口配置。网桥及其余配置保持不变；当使用 `cmr-bridge` 的最后一条规则被移除时，`cmr-bridge` 也会被移除。

:::warning
Provisioning replaces the bridge port configuration of the selected ports with the VLAN settings of the rule, and on a device without an enabled bridge it moves them into the managed `cmr-bridge`. This can disconnect the port's current traffic and cut the device's management access if a management or uplink port is selected. The `port-labels` argument is required, so a rule always names the ports it changes, but a rule with no `labels` still applies those ports to all connected devices, including the CMR controller itself; applying such a rule can disconnect the whole fleet and the controller's own management access. Keep the device selection explicit too. Disabling or removing a rule restores the previous configuration, provided the device is still reachable from the controller; a rule that also configures the device's own uplink can cut that link, and the managed configuration is then kept until the CMR connection to the device is re-established, for example by re-enabling the CMR client.
:::

## Back up and replace the server

Clients are paired with the CMR identity of the server, not with its address or hardware. This identity is the server's `local-id`. The server creates it when CMR is enabled and keeps it in its configuration. The `ids` value of a paired device ends with the first half of the server's `local-id`. A replacement server with the same `local-id` and the same device list takes over the paired clients, and no client needs to be paired again.

A binary backup made with [`/system/backup`](/docs/getting-started/configuration-management/backup) does not keep `local-id` when it is restored on another device: the replacement server creates a new one, and its clients stay `paired,disconnected`. Save the CMR configuration with `export show-sensitive` instead. A plain `export` leaves out `local-id`. Keep the file as safely as other files that contain passwords.

### Prepare for a replacement

A client tries the server addresses in its own `controller-addresses` and connects to an address that answers. To let the clients reach a replacement server at another address, add that address on every client in advance. The following command sets it from the server on all paired clients, here for a server at `192.168.88.1` and a spare server at another site with the address `10.0.0.2`:

```ros
[admin@MikroTik] > /cmr/device/run-script [find where !controller] \
    script="/cmr/client/set controller-addresses=192.168.88.1,10.0.0.2"
Columns: DEVICE, STATUS
DEVICE                    STATUS 
Office-AP1@192.168.88.10  running

Columns: DEVICE, STATUS
DEVICE                    STATUS 
Office-AP1@192.168.88.10  success
```

Then save the CMR configuration to a file and copy the file off the server:

```ros
[admin@MikroTik] > /cmr/export show-sensitive file=cmr-server
```

The file contains the `/cmr` settings with `local-id`, the device list with the labels, and the other `/cmr` configuration, for example the alert rules. It holds the devices that were paired when it was made, so export it again after you pair new devices or change the CMR configuration.

### Replace the server

1. On the replacement device, install the `cmr` package and configure the address that the clients know, for example `10.0.0.2`.
2. Copy `cmr-server.rsc` to the replacement device and import it:

   ```ros
   [admin@MikroTik] > /import file-name=cmr-server.rsc
   Script file loaded and executed successfully
   ```

3. Check that the clients connect. They show the **C** flag, with their labels:

   ```ros
   [admin@MikroTik] > /cmr/device/print
   Flags: L - CONTROLLER, C - CONNECTED
   Columns: IDENTITY, BOARD, VERSION, LABELS, UPTIME, ADDRESS, CHANNEL, UPGRADE-RULE
   #   IDENTITY    BOARD  VERSION  LABELS  UPTIME  ADDRESS    CHANNEL  UPGRADE-RULE
   0 L CMR-2       CHR    7.x              2m41s              stable   default
   1 C Office-AP1  CHR    7.x      office  4m18s   10.0.0.10  stable   default
   ```

   On a client, `/cmr/client/print` shows the replacement server:

   ```ros
   [admin@Office-AP1] > /cmr/client/print
                  enabled: yes
     controller-addresses: 192.168.88.1
                           10.0.0.2
                   status: paired,connected
      controller-identity: CMR-2
       controller-address: 10.0.0.2
   ```

### Replace the server without the saved local-id

A server without the saved `local-id`, for example one restored from a binary backup on another device, has a new identity. Its clients stay `paired,disconnected`, and their old entries in `/cmr/device` are marked **I** (inactive). Each client must be paired again as a new device:

1. On each client, remove the old pairing:

   ```ros
   [admin@Office-AP1] > /cmr/client/forget
   ```

2. On the server, pair the clients as described in the Pairing section, and set their labels again.
3. Remove the old entries on the server:

   ```ros
   [admin@MikroTik] > /cmr/device/remove [find where inactive]
   ```
