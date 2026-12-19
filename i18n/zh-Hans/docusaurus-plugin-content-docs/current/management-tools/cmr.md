---
sidebar_key: "management-tools/cmr"
title: "CMR"
description: 'CMR is the centralized monitoring platform for fleets of RouterOS devices. It allows for the fleet-wide updates, monitoring and alert management.'
tags:
  - 'cmr'
  - 'management'
source: https://manual.mikrotik.com/docs/management-tools/cmr
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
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

- **Device alerts** apply per managed device. Most alerts have device scope. Each device tracks a state alert independently, and statistics distinguish how many devices the rule selects from how many have the alert active. Device events, such as `upgrade-done`, run actions for the individual device that triggered them.
- **System alerts** relate to the CMR server rather than an individual managed device. For example, `upgrade-job-done` is a system event alert: it reports the result of the whole multi-device upgrade job and has no individual device context.

### Actions

When a rule fires, it runs every action that is set:

- `action.log` with the optional `action.log-prefix` and `action.log-topics` writes a message to the CMR log. The default topics are `cmr,info`, and `cmr,warning` for a log-line condition. For a log-line condition, the message starts with the device that sent the log line, as `identity|board|address:`, so `[message]` alone is enough as the message text, for example `action.log="[message]"`.
- `action.script` runs a named system script and `action.script-vars` gives it the values for the device that fired. The script must allow itself to run with reduced rights (`dont-require-permissions=yes`) or the action logs "not enough permissions".
- `action.http-url`, `action.http-method`, `action.http-body`, and `action.http-headers` call an HTTP or HTTPS webhook. Placeholders in the request body are substituted per device. The call does not set a `Content-Type` header by itself, so add one with `action.http-headers` when the receiver expects it (for example `Content-Type: application/json` for a JSON body). A failed call is written to the `cmr` topic with `warning` and counts in `action-failures`, for example `alert "name" HTTP action failed: request failed: Connection refused`. The webhook works also when the device mode of the server does not allow `fetch`.

### Variables in action text

Action text supports `[variable]` expansion, for example `[identity]`, `[severity]`, and `[alert-name]`. Placeholders are replaced with values from the alert and its device or event context. The same values are available to a script triggered by `action.script` when their names are listed in `action.script-vars` (for example `action.script-vars="device,version"` sets `$device` and `$version` in the script). Which variables are available depends on what fired the alert.

**Device variables** are available for every device alert, from the device that fired:

| Placeholder | Value |
| --- | --- |
| `[device]` | Device identity and address (`identity@address`). When the address is not known, the identity is used alone, for example for the controller itself. |
| `[identity]`, `[address]`, `[board]`, `[version]` | Device identity, address, board, and RouterOS version. |
| `[arch]`, `[serial]` | Device architecture and serial number. |
| `[packages]` | Comma-separated list of the installed packages. |
| `[labels]` | Comma-separated list of the user and automatic labels. |
| `[state]` | The device state, for example the pairing or upgrade state. Empty for a paired device with nothing in progress. |
| `[available-version]` | The newer RouterOS version available for the device, or `unknown`. |
| `[upgrade-state]` | The current upgrade progress or result, or `unknown`. |
| `[cpu-usage]`, `[mem-usage]`, `[hdd-usage]` | CPU, RAM, and disk usage in percent, or `unknown` until the device reports them after it connects. |
| `[<sensor>]` | Current reading of the health sensor named by the rule, for example `[cpu-temperature]`. |

**Event variables** are available when the event condition of the rule matches:

| Placeholder | Value |
| --- | --- |
| `[iface-name]`, `[iface-type]`, `[iface-change]` | Interface name, type, and change (`running`, `not-running`, `added`, or `removed`) of an interface-change condition. |
| `[upgrade-version]`, `[upgrade-error]`, `[upgrade-state]` | Version, error, and final state of the upgrade reported by an upgrade-finished condition. `[upgrade-error]` is the reason a device was not upgraded, for example `no upgrade available`, and is empty after a successful upgrade. `[upgrade-state]` is the final state of the device in the job, for example `done`, or `pending` for a device the job did not upgrade. |
| `[message]`, `[message-topics]` | Message and topics of a matching log line for a log-line condition. |
| `[job-device-count]`, `[job-success-count]` | Total devices and successfully upgraded devices of an upgrade-job-finished event. |
| `[job-start-time]`, `[job-end-time]`, `[job-run-time]` | Start time and end time of the finished job, for example `2026.10.06-14:20:36`, and its duration in seconds. |

:::note
An upgrade-job-finished event is a system event with no device context, so the device variables in the table above are not available for it. The other event conditions fire for a device, and the device variables are available alongside the event variables.
:::

**Alert variables** are available for every alert, whatever fired it:

| Placeholder | Value |
| --- | --- |
| `[alert-name]` | The configured rule name, or one generated from the conditions. |
| `[severity]`, `[category]` | Rule severity and comma-separated categories. |
| `[alert-users]` | Number of devices the alert applies to. |
| `[alert-fired-count]` | Number of times the alert has fired. |
| `[action-fail-count]` | Number of failed action executions. |

A placeholder that does not apply to a rule is rendered as `unknown`. A placeholder whose value is not available is rendered as `(empty)`, for example `[address]` for the controller itself.

### How a rule fires

A newly created state alert fires immediately for every paired device that already matches its conditions. When a device disconnects, a state alert keeps its state for that device by default; set `reset-on-disconnect=yes` to clear the state on disconnect, so that the device fires the rule again after it reconnects and still matches. State alerts are evaluated only for paired devices. Event alerts have no persistent state to reset and fire on each matching occurrence, including an unpaired connection for `unpaired-device-connected`.

When CMR restarts on the server, for example after a reboot or a change of `packages-directory`, it evaluates the state alerts again: the alerts that still match become active again and run their actions. Changing an enabled rule, even only its comment, has the same effect for that rule: its state alert becomes active again on the devices that match and runs its actions. Its `fired` counter starts again from zero.

Every rule has a `severity` (`critical`, `high`, `medium`, or `low`, default `medium`) and a `category` that the controller assigns according to the rule's conditions (for example `performance`, `availability`, or `version`); the category can be changed. The read-only values describe the state of a rule:

- `devices` - Number of devices selected by the rule's labels.
- `devices-on` - Number of devices with an active state alert. Event occurrences do not add to this count.
- `fired` - Total number of times the rule fired, including event occurrences.
- `action-failures` - Number of times an action failed.

### Test and inspect a rule

- [`test`](/docs/cli-reference/cmr/alert/test) runs the actions of a rule immediately and replaces the placeholders with `[placeholder]` values, which verifies that the actions work. For now, each test run also counts in the rule's `fired` value.
- [`show-devices`](/docs/cli-reference/cmr/alert/show-devices) lists the devices on which the rule's state alert is active. An event alert never stays active, so `show-devices` lists no devices for it, and its `fired` value counts the occurrences instead.
- Messages written by `action.log` appear in the router log under the topics set in the rule, so read them with `/log/print where topics~"cmr"`.

The [`/cmr/alert`](/docs/cli-reference/cmr/alert) CLI reference describes every parameter and read-only value in detail.

## Network topology

The [`/cmr/layout`](/docs/cli-reference/cmr/layout) menu stores network topologies. A topology is composed of nodes and links: [`node`](/docs/cli-reference/cmr/layout/node) maps a device or another layout to a position, and [`link`](/docs/cli-reference/cmr/layout/link) connects two nodes. Links can be generated automatically from port data with [`rebuild-links`](/docs/cli-reference/cmr/layout/rebuild-links), and devices can be added in bulk with [`add-devices`](/docs/cli-reference/cmr/layout/add-devices). The topology itself is displayed only in the GUI.

Automatic links are built from the data that `track-topology` fetches from the clients, so keep `track-topology=yes` when you use `rebuild-links`. `rebuild-links` creates links only between devices that are directly connected. Add other connections, for example through a VPN or a switch that is not a CMR client, as links of your own. An automatic link shows the connected ports on both devices with their traffic counters and PoE state. A node can represent another layout (`target-layout`), so an overview layout can show and link site or building layouts that each contain their own devices. Node names must be unique across all layouts.

For example, create a layout for one site, add the devices with the `office` label, and generate the links between them:

```ros
[admin@MikroTik] > /cmr/layout/add name=Office
[admin@MikroTik] > /cmr/layout/add-devices [find name=Office] labels=office
[admin@MikroTik] > /cmr/layout/rebuild-links [find name=Office]
```

The topology in the screenshot below is stored as one layout, with a node for each device and a link between the connected ones:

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

A layout stores its name, the `scale` of the background picture, and the picture itself in `file`. A node places, in a layout, either a device with `device` (for example `RB5009UPr` or `cAP ac 1@192.168.2.91`) or another layout with `target-layout`; `device` and `target-layout` are mutually exclusive. The `To_Floor_1` node above opens the `1_floor` layout from the example, so an overview layout can show and link whole site or building layouts.

:::info
In the GUI, right-click a free spot in the topology map to create a node:

- a device node, by picking a device, and
- a layout node, by picking another layout.

Right-click an existing node to create a link to another node. The same can be done from the CLI with the `add`, `node`, and `link` commands.
:::

A link connects two nodes of a layout. Links created by [`rebuild-links`](/docs/cli-reference/cmr/layout/rebuild-links) also show the connected ports on both devices with their traffic counters and PoE state:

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

Here `ether2` on `CRS354` is linked to `ether1` on `RB5009UPr`, and `ether6` hands PoE power to `ether1` on `hAP`. A `*` before a port name marks a direct, physical link between the two ports; `poe=powered-on` and `poe=waiting-for-load` show the PoE state of each side, and `tx`/`rx` show the traffic counters. A link that only connects two layouts, such as the link between `CRS354` and `To_Floor_1`, carries no ports.

Node coordinates are relative to the layout center, so `x=0, y=0` marks the center and negative values are allowed. `x` increases to the right and `y` increases downward, so a smaller `y` places a node higher on the map: in the screenshot above, the node with `y=-113` is near the top and the node with `y=227` is at the bottom. The `print` output shows the coordinates as signed numbers, for example `y=-113`.

### WiFi links

A link between an access point and a device connected to it over WiFi, for example a CMR client in station mode, is built from [neighbor discovery](/docs/system-information-and-utilities/neighbor-discovery) between the two devices. On the access point, discovery must run on the interface where the traffic of the device arrives. This interface depends on the `vlan-id` of the CMR WiFi network, which `/cmr/wifi/print` on the server shows. On the access point, `/ip/neighbor/discovery-settings/print` shows the interface list that discovery uses in `discover-interface-list`.

A CMR WiFi network without `vlan-id` makes the WiFi interfaces of the access point dynamic. A discovery list with only static interfaces, such as `LAN` of the default configuration or the built-in `static` list, does not contain them. The clients of such a network have no network access (see the Bridge and VLAN section of WiFi configuration), but the access point and a CMR client in station mode still discover each other when the list contains the right interfaces:

- On a WiFi 7 access point, the WiFi link runs over the MLD interface that CMR creates, not over the `wifi` interfaces. CMR creates this interface again, for example when the CMR WiFi network is disabled and enabled, and a list entry for the old interface then no longer matches. Use a discovery list that includes the built-in `dynamic` list, which holds the dynamic interfaces of the device.
- On other access points, add the `wifi` interfaces to the discovery list or to a separate list for discovery.

For example, on a WiFi 7 access point with the default configuration, run discovery on the `LAN` interfaces and on the dynamic interfaces:

```ros
[admin@MikroTik] > /interface/list/add name=discovery include=LAN,dynamic
[admin@MikroTik] > /ip/neighbor/discovery-settings/set discover-interface-list=discovery
```

The static WAN port `ether1` stays out of discovery. Check which other dynamic interfaces the device has with `/interface/print where dynamic`, because discovery now runs on them too.

A CMR WiFi network with `vlan-id` adds the WiFi interfaces to a bridge with the `vlan-id` as their PVID, so the traffic of the device is in that VLAN. Discovery on the bridge and on the WiFi interfaces does not see the device, because the bridge interface is not in that VLAN. On an access point whose bridge has no VLAN filtering, for example the `bridge` of the default configuration, create a VLAN interface for the VLAN on that bridge and add it to the discovery list. `/interface/bridge/port/print` on the access point shows the bridge and the PVID of the WiFi interfaces. For example, for a network with `vlan-id=10`:

```ros
[admin@MikroTik] > /interface/vlan/add name=vlan10 vlan-id=10 interface=bridge
[admin@MikroTik] > /interface/list/member/add list=LAN interface=vlan10
```

After a discovery interval, 30 seconds by default, `/ip/neighbor/print` on the access point lists the connected device, and `rebuild-links` on the server creates the WiFi link.

## Application traffic

CMR can collect application traffic statistics from selected devices. Select the devices by labels with the `apptraffic-devices` setting in the [`/cmr`](/docs/management-tools/cmr) menu, which by default selects the devices with the `gateway` label; the server then enables the application traffic classifier (`/tool/apptraffic`) on the selected devices:

```ros
[admin@MikroTik] > /cmr set apptraffic-devices=gateway
```

The classifier sees the traffic that the device routes. An access point that bridges its clients' traffic in the bridge fast path sees only its own traffic, such as its DNS queries and management sessions. Select the routers that route the network's traffic, for example the gateway, to see the applications of the clients.

The statistics are shown in the GUI under **CMR > Traffic**, per application or per category, with the traffic in and out for the last minute, hour, day, and week. The CLI view ([`/cmr/device/apptraffic`](/docs/cli-reference/cmr/device/apptraffic)) lists each detected application with its traffic for the last minute, hour, day, and week. A narrow console leaves out the columns that do not fit.

The classifier is not available on devices with the **mmips**, **smips**, and **powerpc** architectures.

## WiFi configuration

The [`/cmr/wifi`](/docs/cli-reference/cmr/wifi) menu defines the WiFi networks of the fleet, and the [`/cmr/wifi/radio`](/docs/cli-reference/cmr/wifi/radio) menu defines the radio configuration. An item is applied to the devices that match its `labels`, the same label selection used by the upgrade and alert rules. The arguments continue the [`/interface/wifi`](/docs/wireless/wifi) configuration: a network item holds the connectivity and `security` settings, and a radio item holds the `configuration` and `channel` settings. Items have no name; the `labels` select the target devices and the `numbers` select an item for editing.

### Define a WiFi network

Create a network for the devices with the `Group2` label that broadcasts the SSID `Office`, authenticates with WPA2 and the `ccmp` cipher, and tags the client traffic with VLAN 10:

```ros
[admin@MikroTik] > /cmr/wifi/add labels=Group2 ssid=Office vlan-id=10 security.authentication-types=wpa2-psk security.encryption=ccmp security.passphrase="office-passphrase" comment=office-wifi
```

The network appears in the list. The settings of a group have dotted names. In the `print` output the group name is written once and the remaining values of that group are written with a leading dot:

```ros
[admin@MikroTik] > /cmr/wifi/print
0  ;;; office-wifi
   labels=Group2 ssid="Office" security.encryption=ccmp
   .authentication-types=wpa2-psk vlan-id=10
```

The arguments of a network mirror the [`/interface/wifi`](/docs/wireless/wifi) network:

- `labels` - the devices the network is applied to.
- `ssid` - the network name broadcast to clients.
- `mode` - the operating mode: `ap`, `station`, `station-bridge`, or `station-pseudobridge`.
- `vlan-id` - the VLAN that the client traffic is tagged with.
- `security.authentication-types` - the authentication methods, for example `wpa2-psk`, `wpa3-psk`, or `owe`.
- `security.encryption` - the allowed ciphers, for example `ccmp` or `gcmp`.
- `security.passphrase` - the network password for the personal authentication types. The passphrase is a sensitive value and does not appear in the print output. The REST API returns it to users with the `sensitive` policy.

Disable a network to stop applying it without deleting it. A disabled network is marked with the `X` flag:

```ros
[admin@MikroTik] > /cmr/wifi/set 0 disabled=yes
[admin@MikroTik] > /cmr/wifi/print
Flags: X - DISABLED
 0  X ;;; office-wifi
      labels=Group2 ssid="Office" security.encryption=ccmp
      .authentication-types=wpa2-psk vlan-id=10
```

### Configure the radio

The [`/cmr/wifi/radio`](/docs/cli-reference/cmr/wifi/radio) menu sets the radio parameters of the selected devices. A radio item applies to every radio of the devices it selects, so limit channel settings to one band with a band label, for example `+5ghz`. Without the band label, a 5 GHz frequency is also applied to the 2.4 GHz radio, which then stays inactive with "no available channels". Set the regulatory domain, radio chains, and channel of the 5 GHz radios of the devices with the `Group2` label:

```ros
[admin@MikroTik] > /cmr/wifi/radio/add labels=Group2,+5ghz configuration.country=Latvia configuration.chains=0,1 channel.band=5ghz-ax channel.frequency=5180 channel.width=20mhz comment=office-radio
```

```ros
[admin@MikroTik] > /cmr/wifi/radio/print
0  ;;; office-radio
   labels=Group2,+5ghz configuration.country=Latvia .chains=0,1
   channel.frequency=5180 .band=5ghz-ax .width=20mhz
```

The `configuration` and `channel` groups mirror the radio parameters of [`/interface/wifi`](/docs/wireless/wifi): `configuration.country` sets the regulatory domain, `configuration.chains` the radio chains, and `channel.band`, `channel.frequency`, and `channel.width` the channel selection.

The [`/cmr/wifi`](/docs/cli-reference/cmr/wifi) and [`/cmr/wifi/radio`](/docs/cli-reference/cmr/wifi/radio) CLI reference lists every argument of both menus.

### How the configuration is applied

On each selected device, a WiFi network is written as a managed entry (flag **Y**) in the device's `/interface/wifi/network` menu, and a radio item as a managed entry in `/interface/wifi/network/radio`. The managed entries apply to the radios that the item selects:

- Without a band label, a network or radio item applies to every radio of the selected devices. Add a band label to select the radios of one band: `+2ghz`, `+5ghz`, or `+6ghz`. For example, `labels=Group2,+5ghz` selects only the 5 GHz radios of the devices with the `Group2` label.
- A CMR network takes over the radios it selects and replaces their existing configuration, including radios managed by CAPsMAN and radios with a local configuration. Radios that no CMR network selects keep their configuration, so the 2.4 GHz radio of an access point can stay under CAPsMAN while its 5 GHz radio is configured by CMR.
- A radio item applies only to radios that a CMR network also selects.
- On devices with WiFi 7 radios, the device creates an MLD interface for the CMR network.
- The managed entries cannot be changed on the device. Change them on the CMR server.

:::warning
For now, removing or disabling a CMR WiFi network, or disabling the CMR client on the device, does not restore the previous configuration of the radios. A radio falls back to the local `/interface/wifi/network` entries that match it, and stays disabled when there are none. Its previous CAPsMAN or per-interface configuration must be set again on the device, so export the WiFi configuration of an access point before you apply a CMR network to it.
:::

### Bridge and VLAN

For now, a CMR WiFi network cannot select a bridge, because `/cmr/wifi` has no `datapath` settings. The bridge depends on the `vlan-id` of the network:

- With `vlan-id`, the WiFi interfaces are added to the managed `cmr-bridge` (the same bridge that VLAN provisioning creates), with VLAN filtering enabled and the `vlan-id` as their PVID.
- Without `vlan-id`, the WiFi interfaces are not added to any bridge, and the clients have no network access. For now, set a `vlan-id` for every CMR WiFi network.

`cmr-bridge` is not connected to the rest of the network until a port of the device joins it. Add the access point's uplink port to `cmr-bridge` with a VLAN provisioning rule, so that the uplink carries the network's VLAN. For example, for an office network on VLAN 10 on the access points with the `office-ap` label, with `ether1` as the uplink:

```ros
[admin@MikroTik] > /cmr/wifi/add labels=office-ap ssid=Office vlan-id=10 security.authentication-types=wpa2-psk,wpa3-psk security.passphrase="office-passphrase"
[admin@MikroTik] > /cmr/vlan/add labels=office-ap port-labels=ether1 vlan-ids=10 role=trunk comment=ap-uplink
```

The switch port and the router on the other end of the uplink must carry VLAN 10 tagged. The router provides the IP addressing, DHCP, and firewall rules for the network; CMR does not configure them.

:::warning
When the uplink of an access point joins `cmr-bridge`, it leaves the access point's previous bridge, and management access through that bridge stops. A `trunk` port also accepts only VLAN-tagged frames, so untagged traffic on the uplink is dropped. Plan the management access of the access point before you add its uplink to `cmr-bridge`.
:::

## VLAN provisioning

The [`/cmr/vlan`](/docs/cli-reference/cmr/vlan) menu creates bridge and VLAN configuration on the selected CMR clients. A rule selects the devices by `labels`, selects the ports by `port-labels` (an interface name of a device, for example `ether1`, or a port label assigned to the port in `/cmr/device`, for example `uplink`), defines the `vlan-ids` (a comma-separated list or a range, for example `10,20` or `10-20`), and assigns each port a `role`: `access` (default) or `trunk`. The `port-labels` argument is required, so a rule always names the ports it configures and cannot apply to every port of a device by accident.

On a selected device the rule adds the selected ports to a bridge. The bridge depends on the configuration of the device:

- If the device has one enabled bridge, CMR uses it. Your configuration on the bridge stays in place: its ports, VLAN interfaces, and IP addresses.
- If the device has no enabled bridge, CMR creates a managed bridge named `cmr-bridge` with VLAN filtering enabled.

Keep only one enabled bridge on the device, and do not add the VLANs of a CMR rule manually in `/interface/bridge/vlan`.

On the device, the ports and VLAN entries that CMR adds have the **Y** flag. Each selected port gets one of two roles:

- An `access` port belongs to a single VLAN, the first VLAN in `vlan-ids`, which is set as the port's PVID. It carries untagged frames. On the client, the VLAN appears as a dynamic untagged entry in the bridge's VLAN table while the port has link.
- A `trunk` port carries every VLAN in `vlan-ids`, tagged with 802.1Q headers, and accepts only VLAN-tagged frames.

One rule can select several ports; every selected port is configured the same way. A `trunk` port accepts only VLAN-tagged frames, also when VLAN 1 is in `vlan-ids`, so a port cannot carry untagged and tagged VLANs at the same time. For now, when several rules select the same port, the first rule applies and the others are ignored without a warning.

For example, give the devices with the `office` label one access port on VLAN 10 and one uplink carrying VLANs 10 and 20:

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

Removing or disabling a rule removes the ports and VLAN entries that CMR manages. A port that was a port of the bridge before the rule returns to its previous port configuration. Your bridge and the rest of its configuration are not changed; `cmr-bridge` is removed when the last rule that uses it is removed.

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
