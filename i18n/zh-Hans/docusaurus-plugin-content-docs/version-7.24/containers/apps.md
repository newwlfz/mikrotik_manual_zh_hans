---
title: "应用"
description: "Apps 菜单提供预配置应用目录，这些应用可通过 Container 部署，具备 RouterOS 自动配置能力，并支持多个 Container 镜像仓库。使用前需安装 Container 软件包，初始设置需要物理访问；同时还需考虑证书验证、硬件设备管理等安全事项。"
tags:
  - 'container'
  - 'apps'
  - 'security'
source: https://manual.mikrotik.com/docs/7.24/containers/apps
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "应用"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

#### 摘要 {#summary}

**子菜单：** `/app`  
**所需软件包：** `container`

App 菜单提供应用目录，其中的应用只需点击几下即可部署。每个应用可由一个或多个预配置的 Container 组成，同时会自动应用必要的 RouterOS 配置，例如防火墙规则和地址转换。该目录由 MikroTik 编制和维护，但 Container 镜像来自多个注册表，例如 Docker Hub、GCR 和 Quay。

不过，配置参数可以在启用应用之前编辑，并且所应用的 yaml 文件始终可以查看。

#### 要求 {#requirements}

App 系统与 Container 软件包具有相同的要求：

- **架构支持：** arm64 和 x86 架构。
- **Container 软件包：** 必须安装。
- **设备模式：** 必须启用 Container 模式（需要物理访问权限并重置设备）。
- **外部存储：** 为获得最佳性能，强烈建议使用。
- **内存要求：** 为 Container 操作提供足够的 RAM（16MB SPI 闪存设备可能需要外部存储来存放镜像）。
- **架构限制：** 不支持配备 EN7562CT CPU 的设备（例如 hEX Refresh）。

#### 安全注意事项 {#security-considerations}

与底层 Container 系统一样，App 菜单也继承了安全影响：

- 初次启用 Container 支持需要物理访问。
- 启用后，可远程管理 Container。
- 已被入侵的设备可利用 Container 安装恶意软件。
- 设备安全性等同于运行 Container 的安全性。
- 第三方 Container 镜像可能引入安全漏洞。

## 属性 {#properties}

| 属性 | 类型 | 默认值 | 描述 |
| :-- | :-- | :-- | :-- |
| **auto-update** | *yes* &#124; *no* | *no* | 当有新的 container 镜像版本可用时，启用或禁用自动更新。 |
| **check-certificate** | *yes* &#124; *no* | *yes* | 在拉取 container 镜像之前验证 registry 证书。 |
| **container-command-lines** | *string* | *（空）* | 指定启动 container 时传递给应用程序的命令行参数。 |
| **devices** | *string* | *（空）* | 指定要透传给 container 应用程序的额外硬件设备。 |
| **environment** | *string* | *（空）* | 定义运行中的应用程序可用的环境变量。以键值对列表的形式指定。 |
| **extra-mounts** | *string* | *（空）* | 指定要挂载到 container 的额外挂载点。 |
| **firewall-redirects** | *string* | *（空）* | 配置从主机设备到 container 的端口重定向。 |
| **network** | *default* &#124; *lan* &#124; *internal* | *default* | 指定 container 将使用的网络：**internal**（位于 NAT 之后）、**lan**（位于 LAN 网络上）或 **default**（因应用程序而异；可以是 internal 或 lan）。 |
| **network-outgoing-access** | *yes* &#124; *no* | *yes* | 允许特定 container 应用程序进行网络外发访问；设置为 `no` 时，将创建一条 mangle drop 规则。 |
| **pvid** | *integer* | *1* | 设置 container 虚拟以太网接口在网桥中的端口 VLAN ID（PVID）。 |
| **required-hw-devices** | *string* | *（空）* | 主机上必须存在、container 才能启动的硬件设备。仅在添加 YAML 配置后，该属性才可配置。 <br/><br/><strong>Compose 格式：</strong><code>[host-hw-device]:[device-in-app]</code> |
| **required-mounts** | *string* | *（空）* | 挂载 container 启动所需的目录。仅在添加 YAML 配置后，该属性才可配置。 <br/><br/><strong>Compose 格式：</strong><code>[dir-on-host]:[dir-in-app]</code> |
| **use-https** | *yes* &#124; *no* | *yes* | 对应用程序 URL 使用 HTTPS。该选项在不支持云服务的设备上无效。 |
| **yaml** | *string* | *（空）* | 提供应用程序的 YAML 组合配置。配置示例请参阅文档。 |

## 只读属性 {#read-only-properties}

| 属性 | 类型 | 默认值 | 描述 |
| :-- | :-- | :-- | :-- |
| **app-size** | | | 应用程序的总大小。 |
| **app-store-url** | *string* | | 安装该应用程序的应用商店 URL。 |
| **cpu-usage** | | | 应用程序当前的 CPU 使用率。 |
| **custom** | *yes* &#124; *no* | | 指示该应用程序是否为用户创建的自定义应用程序。 |
| **data-size** | | | 应用程序存储的数据大小。 |
| **default-credential** | *string* | | 该应用程序所需的默认凭据。 |
| **default-network** | *lan* &#124; *internal* | | 应用程序使用的默认网络。有效值为 `lan` 或 `internal`。 |
| **description** | *string* | | 应用程序描述，由 YAML 配置中的 `descr` 参数定义。 |
| **from-app-store** | *yes* &#124; *no* | | 指示该应用程序是否从自定义应用商店安装。 |
| **interface** | *string* | | 应用程序使用的 VETH 接口。 |
| **ip-address** | *IP* | | 分配给 VETH 接口的 IP 地址。 |
| **memory-current** | | | 应用程序当前使用的内存量。 |
| **name** | *string* | | 应用程序名称，由 YAML 配置中的 `name` 参数定义。 |
| **project-page** | *string* | | 应用程序项目页面 URL，由 YAML 配置中的 `page` 参数定义。 |
| **running** | | | 指示该应用程序当前是否正在运行。 |
| **status** | *acquire veth* &#124; *configuring container(s)* &#124; *downloading/extracting* &#124; *starting* | | 应用程序的当前状态。可能的值表示应用程序正在获取 VETH 接口、配置 container、下载/解压或启动。 |
| **ui-url** | *string* | | 为应用程序 Web 界面生成的 URL（如果可用）。 |
| **variables-to-be-used-in-environment** | | | 应用程序环境中存在的所有变量的列表。 |

#### 设置向导 {#setup-wizard}

App 菜单包含设置向导（在 GUI 中点击“Setup”按钮，或使用命令 `/app/setup`）。该向导可自动完成原本需要多个手动步骤的网络、存储和镜像仓库设置。

##### 步骤 1：存储选择 {#step-1-storage-selection}

选择用于安装应用程序的存储磁盘。系统会自动检测可用的已格式化磁盘驱动器（例如 nvme1、usb1、disk1 及类似设备）。如果列表中没有合适的磁盘，必须先使用 ext4 或 btrfs 文件系统格式化该磁盘，然后通过 `/disk` 菜单挂载。

**Requirements:**

- 建议顺序读写速度至少为 100 MB/s。
- 建议随机 IOPS（每秒输入/输出操作次数）至少为 10,000。
- 继续操作前，请使用 `/disk/test` 命令验证存储性能。
- 为获得最佳性能，强烈建议使用外部存储设备。

##### 步骤 2：网桥配置 {#step-2-bridge-configuration}

为 Container 网络选择 LAN 网桥接口。此配置可在本地网络上启用自动端口转发和应用程序自动发现。设置向导会自动配置以下内容：

- 创建虚拟以太网（veth）接口
- 将 veth 接口添加到已配置的网桥
- 用于出站连接的 NAT 规则

##### 步骤 3：IP 配置 {#step-3-ip-configuration}

定义路由器的 IP 地址以启用应用访问。系统会自动检测主 IP 地址；但对于复杂的网络环境，也支持手动配置。指定的 IP 地址用于以下用途：

- 生成应用 UI URL。
- 创建自动端口转发规则。
- 提供 WebFig 集成链接。

##### Completion

完成设置向导后，App 系统即可立即使用。你可以直接通过界面启用应用。系统会自动处理所有底层 Container 配置。

#### 配置 {#configuration}

应用配置可通过 `/app/settings` 访问，与手动配置 Container 相比，它提供了简化的设置。

## 属性 {#properties-1}

| 属性 | 类型 | 默认值 | 说明 |
| :-- | :-- | :-- | :-- |
| **app-store-urls** | *string* | *（空）* | 自定义应用商店的 URL。该 URL 必须指向一个 YAML 数组，其中每个应用都是该数组中的一个元素。 |
| **auto-update** | *yes* &#124; *no* | *no* | 全局设置，为所有已安装的应用包启用自动更新。 |
| **disk** | *string* | *（空）* | 全局设置，指定存储操作使用哪个磁盘。 |
| **download-path** | *string* | *（空）* | 手动指定存储所有下载内容的目录路径。 |
| **lan-bridge** | *string* | *（空）* | 手动指定代表局域网的网桥接口。 |
| **media-path** | *string* | *（空）* | 手动指定存储所有媒体文件的目录路径。 |
| **registry-mirrors** | *string* | *（空）* | 指定一个或多个镜像仓库镜像 URL 地址，用于拉取容器镜像。 |
| **router-ip** | *IP* | *（空）* | 手动指定可访问当前 RouterOS 设备的 IP 地址。 |
| **show-in-webfig** | *yes* &#124; *no* | *yes* | 控制是否在 WebFig 登录页面显示已启用应用的链接。 |

### 自动配置的设置 {#auto-configured-settings}

某些参数会根据网络检测自动完成初始配置。如有需要，可随时手动覆盖这些值。

| 属性 | 类型 | 默认值 | 说明 |
| :-- | :-- | :-- | :-- |
| **assumed-router-ip** | *IP* | *（自动检测）* | 自动检测到的 RouterOS 设备网络 IP 地址。 |
| **assumed-lan-bridge** | *string* | *（自动检测）* | 自动检测到的用于 LAN 连接的网桥接口。 |
| **assumed-media-path** | *string* | *disk/media* | 默认媒体存储路径，通常位于系统磁盘上。 |
| **assumed-download-path** | *string* | *disk/media/downloads* | 默认下载目录路径，通常位于媒体存储区域内。 |

#### 应用管理 {#application-management}

应用通过 `/app` 接口进行管理，该接口提供状态监控和生命周期控制，与底层的 `/container` 系统类似：

```
/app> print 
Flags: X - DISABLED, R - RUNNING
Columns: NAME, UI-URL, MEMORY-CURRENT, APP-SIZE, DATA-SIZE, CATEGORY, DESCRIPTION
```

##### 状态指示与元数据 {#status-indicators-and-metadata}

- **标志：**
  - X（DISABLED）- 可表示两种状态：未下载/未安装（APP-SIZE 和 DATA-SIZE 为空），或已下载但被禁用（APP-SIZE 和 DATA-SIZE 显示存储占用）。
  - R（RUNNING）- 应用正在运行且可访问。
- **UI-URL：** 应用运行时可直接访问的 Web 界面 URL。
- **MEMORY-CURRENT：** 实时内存占用，单位为 MiB（仅在运行时显示）。
- **APP-SIZE：** Container 镜像存储占用，单位为 MiB（下载后显示已用空间）。
- **DATA-SIZE：** 应用持久化数据大小，单位为 KiB/MiB（包含配置和用户数据）。
- **CATEGORY：** 应用的功能分类。
- **DESCRIPTION：** 应用功能说明。

##### 应用生命周期管理 {#application-lifecycle-management}

### 部署流程 {#deployment-process}

手动 Container 部署需要多个配置步骤（veth 接口、网桥设置、环境变量、挂载和防火墙规则），而 App 部署可自动完成整个流程：

1. **选择：** 通过 CLI 或 WebFig 从目录中选择应用。
2. **下载：** 自动下载并解压 Container 镜像。
3. **网络设置：** 自动配置 veth 接口和网桥。
4. **端口转发：** 自动创建用于 Web 访问的防火墙规则。
5. **启动：** 使用预配置设置初始化 Container。
6. **访问：** UI-URL 将变为可用，以便立即访问 Web 界面。

#### 清理命令 {#cleanup-command}

清理命令可完全移除应用，包括所有关联数据。此操作具有破坏性且不可逆：

```
/app> cleanup pihole 
App data will be lost, continue? [y/N]:
```

**清理过程：**

1. 停止正在运行的 Container。
2. 删除所有应用数据和配置文件。
3. 从存储中删除 Container 镜像。
4. 将应用重置为未安装状态（APP-SIZE 和 DATA-SIZE 为空）。
5. 移除该应用专用的网络配置。

:::warning

所有用户数据、配置设置和应用状态都将永久丢失。清理后，应用将恢复到其原始目录状态，并且需要完全重新配置。
:::

#### 用户可添加的应用 {#user-addable-apps}

从 RouterOS v7.22 开始，你可以使用 compose YAML 文件创建自己的自定义应用。这使有经验的用户能够构建满足其特定网络需求的解决方案。

工作原理：

- 编写 compose YAML 文件，用于定义应用的结构和行为
- RouterOS 处理该文件，以构建可运行的应用包
- 自定义应用可与 RouterOS 的功能和 API 配合使用

为何使用：

- 为网络精确构建所需功能
- 无需等待官方应用发布
- 非常适合自动化、自定义路由或专用服务
- 声明式配置让管理更轻松

## 使用 YAML 创建自定义应用 {#creating-a-custom-app-with-yaml}

可以使用 YAML 配置文件创建自定义 Container 应用。本示例演示如何设置一个运行 iperf3 服务器的 Alpine Linux Container，用于网络性能测试。

### YAML 配置示例 {#yaml-configuration-example}

```routeros
name: alpine-iperf
descr: Alpine Linux container running iperf3 server
page: https://iperf.fr/
category: network
default-credential: none
services:
  iperf:
    image: docker.io/alpine:latest
    ports:
      - 5201:5201:tcp
      - 5201:5201:udp
    command: /bin/sh -c "apk add --no-cache iperf3 && iperf3 -s"
```

### 配置字段参考 {#configuration-field-reference}

| 字段 | 说明 |
|---|---|
| `name` | 自定义应用的唯一标识符 |
| `descr` | 应用用途的易读描述 |
| `page` | 项目官方文档或网站的 URL |
| `category` | 分类组（例如 network、system、utilities） |
| `default-credential` | 身份验证要求（none，或指定用户名/密码） |
| `services` | Container 服务定义 |
| `image` | Container 使用的 Docker 镜像 |
| `ports` | 端口映射，格式为 `host:container:protocol` |
| `command` | 在 Container 内执行的启动命令 |

### 本示例的工作原理 {#how-this-example-works}

1. **基础镜像**：使用 Docker Hub 上官方提供的 Alpine Linux 镜像
2. **软件包安装**：安装 iperf3 网络性能测试工具
3. **服务器模式**：以服务器模式（`-s` 标志）运行 iperf3，用于接受客户端连接
4. **端口映射**：将 TCP 和 UDP 端口 5201（iperf3 的默认端口）映射到主机

该配置创建了一个 Container，用作网络吞吐量测试服务器，可用于测量客户端与该 Container 之间的带宽。

## 添加自定义应用 {#adding-a-custom-app}

创建自定义应用有两种方式：导入 .yml 文件，或创建一个空白应用并直接编辑其 YAML。

在此示例中，我们将添加之前使用 compose 文件创建的 alpine-iperf 应用。为便于使用，我们将其放入 LAN 网桥，这样网络中的设备无需 NAT 即可轻松访问它。

### 方法 1：创建空白应用并编辑 YAML {#method-1-create-a-blank-app-and-edit-yaml}

首先，创建应用并将其分配到 LAN 网络：

```routeros
/app/add network=lan
```

默认情况下，应用的名称为“app”。

接下来，添加 YAML 配置。在终端中运行：

```routeros
/app/edit app yaml
```

这将打开一个文本编辑器，你可以在其中粘贴 YAML。粘贴后，按 <kbd>Control</kbd>+<kbd>O</kbd> 保存更改。最后，启用应用以使其开始运行。

### 方法 2：从文件导入 {#method-2-import-from-a-file}

或者，将 compose 文本保存到文件，并将其上传到设备。然后，使用以下命令将该文件设置为应用的 YAML：

```routeros
/app/add yaml=[/file/get alpine-iperf.yml contents]
```

当已有预先配置好的 YAML 文件可供导入时，此方法非常有用。

#### 提示与最佳实践 {#tips-and-best-practices}

- **存储：** 为获得最佳性能和更大容量，建议使用外部存储设备，例如 USB 驱动器、SATA 驱动器或 NVMe SSD。

- **内存：** 在终端中运行 `/app/print` 命令，跟踪应用的内存占用情况。

- **更新：** 仅在确有需要且确认必要时更新系统。自动更新虽然可以提供安全补丁和新功能，但在启用或应用更新之前，请先评估你的具体使用场景是否需要更新。

- **网络：** 应用会自动管理端口转发，并生成外部访问所需的 URL。

- **数据持久化：** 应用数据存储在指定的存储路径中，即使应用重启或系统重启，数据也会保持完好。
