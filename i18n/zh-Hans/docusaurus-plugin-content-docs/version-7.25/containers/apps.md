---
title: "Apps"
description: 'The Apps menu provides a catalog of pre-configured applications deployable via containers, with automatic RouterOS configuration and support for multiple container registries. It requires Container package installation, physical access for initial setup, and includes security considerations such as certificate verification and hardware device management.'
tags:
  - 'container'
  - 'apps'
  - 'security'
source: https://manual.mikrotik.com/docs/7.25/containers/apps
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T02:40:14.265Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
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

| 属性 | 类型 | 默认值 | 说明 |
| :-- | :-- | :-- | :-- |
| **auto-update** | *yes* &#124; *no* | *no* | 当有新的 Container 镜像版本可用时，启用或禁用自动更新。 |
| **check-certificate** | *yes* &#124; *no* | *yes* | 在拉取 Container 镜像之前，根据路由器的[证书存储](/docs/authentication-authorization-accounting/certificates)验证注册表证书。 |
| **container-command-lines** | *string* | *(empty)* | 指定启动 Container 时传递给应用的命令行参数。 |
| **devices** | *string* | *(empty)* | 指定传递给 Container 应用的其他硬件设备。 |
| **environment** | *string* | *(empty)* | 定义运行中的应用程序可用的环境变量。以键值对列表形式指定。 |
| **extra-mounts** | *string* | *(empty)* | 指定要附加到 Container 的其他挂载点。 |
| **firewall-redirects** | *string* | *(empty)* | 配置从主机设备到 Container 的端口重定向。 |
| **network** | *default* &#124; *lan* &#124; *internal* | *default* | 指定 Container 使用的网络：**internal**（位于 NAT 之后）、**lan**（位于 LAN 网络上）或 **default**（因应用而异；可以是 internal 或 lan）。 |
| **network-outgoing-access** | *yes* &#124; *no* | *yes* | 允许指定 Container 应用出站访问网络；设置为 `no` 时，将创建一条 mangle drop 规则。 |
| **pvid** | *integer* | *1* | 设置网桥中 Container 虚拟以太网接口的 Port VLAN ID（PVID）。 |
| **required-hw-devices** | *string* | *(empty)* | Container 启动要求主机上必须存在这些硬件设备。仅在添加 YAML 配置后才能配置此属性。 <br/><br/><strong>Compose 格式：</strong><code>[host-hw-device]:[device-in-app]</code> |
| **required-mounts** | *string* | *(empty)* | Container 启动所需的挂载目录。仅在添加 YAML 配置后才能配置此属性。 <br/><br/><strong>Compose 格式：</strong><code>[dir-on-host]:[dir-in-app]</code> |
| **use-https** | *yes* &#124; *no* | *yes* | 使用 HTTPS 作为应用 URL。该选项在不支持云服务的设备上无法工作。 |
| **yaml** | *string* | *(empty)* | 提供应用的 YAML 编排。配置示例请参阅文档。 |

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

## 自定义应用 {#custom-apps}

自 RouterOS v7.22 起，可使用 “compose” YAML 文件创建自定义应用。该功能使有经验的用户能够构建符合其特定网络需求的解决方案。

工作原理：

- 在 YAML 格式中定义应用内部结构和有限的 RouterOS 配置
- RouterOS 拉取指定的镜像并创建应用
- 该应用运行在 RouterOS 硬件上，并免费提供新功能
- 可选：使其与我们的 API 交互

为何使用：

- 为网络精确构建所需功能
- 无需等待官方应用发布
- 非常适合自动化、自定义路由或专用服务
- 声明式配置让管理更轻松

### 如何添加应用 {#how-to-add-apps}

有三种方法，但都基于 YAML。

#### 方法 1：创建空白应用并编辑 YAML {#method-1-create-a-blank-app-and-edit-yaml}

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

#### 方法 2：从文件导入 {#method-2-import-from-a-file}

或者，将 compose 文本保存到文件，并将其上传到设备。然后，使用以下命令将该文件设置为应用的 YAML：

```routeros
/app/add yaml=[/file/get alpine-iperf.yml contents]
```

当已有预先配置好的 YAML 文件可供导入时，此方法非常有用。

#### 方法 3：添加自定义 app-store URL {#method-3-add-custom-app-store-url}

如果您或您认识的人已在 web 服务器上托管了自己的应用或应用列表，只需在 APP 设置中添加该 URL 即可。这样即可获取动态更新的自定义应用目录。

```routeros
/app/settings set app-store-urls="<custom_url>"
```

为确保功能正常运行，该 URL 应直接返回 YAML 文件的文本内容，其中按标准 YAML 语法以简单列表形式列出多个应用。

### 为自定义应用编写 YAML {#writing-yaml-for-a-custom-app}

本示例使用现有的 openEuler 基础镜像创建 iperf3 应用。

```yaml
name: openeuler-iperf
descr: openEuler container running iperf3 server
page: https://iperf.fr/
category: networking
default-credentials: none
services:
  iperf:
    image: docker.io/openeuler/iperf:latest
    ports:
      - 5201:5201:tcp
      - 5201:5201/udp:udp
    command: /bin/sh -c "iperf3 -s"

```

主要区别：
- 基础镜像已预装 iperf
- 必要端口已转发/映射到路由器 IP
- 'command' 在 Container 启动时执行，并运行 iperf3

或者，可以使用 Alpine Linux 这类纯净的基础镜像，并通过 'command' 安装 iperf3。

```yaml
name: alpine-iperf
descr: Alpine Linux container running iperf3 server
page: https://iperf.fr/
category: networking
default-credentials: none
services:
  iperf:
    image: docker.io/alpine:latest
    command: /bin/sh -c "apk add --no-cache iperf3 && iperf3 -s"
networks:
  default:
    name: lan
    external: true

```

主要区别：
- 纯净的基础镜像
- 每次启动时安装并运行 iperf3
- 将应用的网络设置为您的 LAN（端口转发之外的替代方案）

可选，如需确保 'command' 仅执行一次，可考虑使用如下条件单行命令：

```yaml
command: /bin/sh -c "if ! command -v iperf3 >/dev/null 2>&1; then apk add --no-cache iperf3; fi; exec iperf3 -s"
```

### 端口映射 {#port-mapping}

映射端口时，请使用 X:Y 或 X:Y:Z 语法，其中 X 为路由器上的端口，Y 为 Container 上的端口，Z 为端口命名；但某些名称具有特殊功能，例如 'web' 将使 RouterOS 设置带自动生成 URL 的反向代理。
以下为有效示例：

```yaml
2211:21
888:80:web
9000:9000:api
9001:9001:api-secure

```

所有端口默认设置为 TCP，除非将其定义为 UDP，例如：

```yaml
6000:6000/udp:udp
8000:8000/udp:custom_name

```

:::warning
默认情况下，端口 `80` 视为 Web 端口，除非显式将其设置为其他类型。健康检查会探测该端口；如果没有服务监听，该应用将停留在 `starting` 状态。端口 `80` 未映射时，改用第一个定义的端口。为避免歧义，请显式命名所用端口。
:::

## YAML 字段参考 {#yaml-field-reference}

YAML 文档定义一个 App：包含 App 元数据的 App 级部分和包含一个或多个 Container 定义的 `services` 部分。

### App 级字段 {#app-level-fields}

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | *string* | App 的唯一名称。 |
| `descr` | *string* | App 的说明。 |
| `page` | *string* | 项目页面 URL，作为 App 的 `project-page` 属性显示。 |
| `category` | *string* | 在 App 列表中显示的分类组（例如 network、system、utilities）。 |
| `default-credentials` | *string* | 采用 `username:password` 格式的登录凭据。仅供参考，可留空。 |
| `icon` | *string* | 在 WebFig 着陆页显示的图标图像 URL。 |
| `url-path` | *string* | 附加到 App URL 的路径，例如 `/login` 或 `/web`。 |
| `auto-update` | *boolean* | 当为 `true` 时，若有新的 Container 镜像可用，App 将自动更新。 |
| `supported-archs` | *list of strings* | App 支持的 CPU 架构：`arm`、`arm64`、`arm_v5` 和 `x86`。不符合指定架构的设备不会显示该 App。 |
| `compatible-boards` | *list of strings* | App 支持的主板名称，例如 `RDS2216`。接受 `*` 通配符。不符合指定主板名称的设备不会显示该 App。 |
| `services` | *map* | Container 服务定义。至少需要一个服务。 |
| `volumes` | *map* | 服务使用的命名卷声明。 |
| `secrets` | *map* | App 的密钥名称，在 `environment` 中通过 `[secret:name]` 引用。 |
| `configs` | *map* | 挂载到服务中的配置文件声明。 |
| `networks` | *map* | 服务使用的网络声明。 |

### 服务字段 {#service-fields}

| 字段 | 类型 | 说明 |
|---|---|---|
| `image` | *string* | 用于 Container 的 App 镜像。必填。 |
| `container_name` | *string* | 与指定镜像配合使用的名称，在 `/container` 菜单中显示。 |
| `command` | *string* | 在 Container 内执行的启动命令。 |
| `entrypoint` | *string* | 用作 Container 入口点的可执行文件。 |
| `environment` | *list or map* | 传递给 Container 的环境变量。 |
| `volumes` | *list* | 附加到 Container 的挂载点。 |
| `ports` | *list* | 从路由器到 Container 的端口映射。 |
| `expose` | *list* | 向其他 Container 公开、但不在路由器上发布的端口。 |
| `restart` | *string* | Container 的重启策略：`unless-stopped`、`always` 和 `on-failure`。 |
| `depends_on` | *list* | 必须在本服务之前启动的服务名称。 |
| `healthcheck` | *map* | Container 启动时运行健康检查。示例见下文。 |
| `shm_size` | *string* | 共享内存大小，例如 `512mb` 或 `1gb`。 |
| `stop_grace_period` | *string* or *int* | 优雅停机的超时时间，例如 `30s` 或 `0`。默认 30 秒。 |
| `devices` | *list* | 传递到 Container 的硬件设备，例如 `- /dev/ttyACM0:/dev/ttyACM0`。 |
| `user` | *string* | Container 运行的 Linux 用户或 UID。 |
| `hostname` | *string* | 在 Container 中设置的主机名。 |
| `security_opt` | *list* | Container 安全选项。 |
| `build` | *map* | 本地构建镜像的构建配置。 |
| `secrets` | *list* | 此服务可用的密钥名称，以文件形式挂载到 `/run/secrets/<name>`。 |
| `configs` | *list* | 挂载到此服务的配置文件。 |

### Healthcheck

健康检查探测服务，以验证应用程序是否正确运行。'test' 参数在 Container 内运行；命令返回退出码 0 时，服务即处于健康状态：

```yaml
healthcheck:
  test: ["CMD", "curl -f http://localhost:8080/ || exit 1"]
  interval: 30s
  retries: 3
  start_period: 30s
  timeout: 10s
```

### 运行时占位符 {#runtime-placeholders}

环境变量值和 default-credentials 字段可以包含占位符，RouterOS 会在应用运行时替换这些占位符。

| 占位符 | 说明 |
|---|---|
| `[accessIP]` | 从外部访问该应用时使用的 IP 地址或主机名。 |
| `[accessPort]` | 映射到该应用 Web 接口的路由器端口。 |
| `[accessProto]` | 用于访问该应用的协议，`http` 或 `https`。 |
| `[containerIP]` | 分配给 Container 的 IP 地址。 |
| `[containerInterface]` | 为该应用创建的 VETH 接口名称。 |
| `[routerIP]` | 该应用网络中路由器的 IP 地址。 |
| `[env:variable]` | 该应用环境变量的值。 |
| `[env:service:variable]` | 指定服务环境变量的值。 |
| `[secret:name]` | 应用级 `secrets` 部分中声明的密钥的值。 |

使用环境变量值中的占位符自动配置服务：

```yaml
environment:
  - NEXTCLOUD_TRUSTED_DOMAINS=[accessIP]
  - APP_URL=[accessProto]://[accessIP]:[accessPort]
```

### Volumes

为服务添加持久化数据：

```yaml
services:
  app:
    image: docker.io/example/app:latest
    volumes:
      - data:/data              # persistent directory in the App storage
      - appdata/conf:/etc/app   # sub-directory, mounted at /etc/app
      - ./custom:/custom        # relative to the storage path
```

### Secrets

使用 secrets 可将密码和密钥与环境分离存储。在应用级别的 `secrets` 部分声明 secrets，并在环境值和 default-credentials 中使用 `[secret:name]` 引用。RouterOS 在 App 运行时生成 secret 值：

```yaml
secrets:
  db_password:
  admin_password:
services:
  db:
    image: docker.io/postgres:17
    environment:
      POSTGRES_PASSWORD: "[secret:db_password]"
  server:
    image: docker.io/example/server:latest
    environment:
      ADMIN_PASSWORD: "[secret:admin_password]"
```

或者，将 secret 列在服务下，并将其挂载为 `/run/secrets/<name>` 处的文件：

```yaml
services:
  server:
    image: docker.io/example/server:latest
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
```

### Configs

使用 configs 以文本形式向 Container 提供配置文件。在应用级别的 `configs` 部分声明内容，并使用 `source`、`target` 和可选的 `mode` 将其挂载到服务中。

```yaml
configs:
  mosquitto_conf:
    content: |
      listener 1883
      allow_anonymous true
services:
  mosquitto:
    image: docker.io/eclipse-mosquitto:latest
    configs:
      - source: mosquitto_conf
        target: /mosquitto/config/mosquitto.conf
        mode: 0644
```

`source` 是应用级配置声明的名称，`target` 是 Container 内部的路径，`mode` 是文件权限。

### Networks

默认情况下，App 运行在 NAT 之后的内部网络上，服务通过映射端口访问。如需将 App 直接置于网络上，在应用级 `networks` 部分中将默认网络定义为外部网络。

```yaml
networks:
  default:
    name: lan
    external: true
```

## 自定义应用商店 {#custom-app-store}

App 系统支持以 YAML 数组形式提供的自定义应用商店，数组的每个元素均为一个应用定义。该文件必须托管在设备可通过网络访问的服务器上。

包含两个应用的 YAML 数组示例：

```yaml
- name: code-server-xxx
  descr: Code-server is VS Code running on a remote server, accessible through the browser.
  page: https://coder.com
  category: development
  icon: https://raw.githubusercontent.com/linuxserver/docker-templates/master/linuxserver.io/img/code-server-logo.png
  default-credentials: <no_username>:password
  services:
    code-server:
      image: lscr.io/linuxserver/code-server:latest
      container_name: code-server
      user: "0:0"
      environment:
        PUID: 0
        PGID: 0
        PASSWORD: password
        PWA_APPNAME: code-server
      volumes:
        - config:/config
        - media:/data/media
      ports:
        - 8443:8443:web
- name: code-server-yyy
  descr: Code-server is VS Code running on a remote server, accessible through the browser.
  page: https://coder.com
  category: development
  icon: https://raw.githubusercontent.com/linuxserver/docker-templates/master/linuxserver.io/img/code-server-logo.png
  default-credentials: <no_username>:password
  services:
    code-server:
      image: lscr.io/linuxserver/code-server:latest
      container_name: code-server
      user: "0:0"
      environment:
        PUID: 0
        PGID: 0
        PASSWORD: password
        PWA_APPNAME: code-server
      volumes:
        - config:/config
        - media:/data/media
      ports:
        - 8443:8443:web
```

## 提示和最佳实践 {#tips-and-best-practices}

- **存储：** 为获得最佳性能和更大容量，建议使用外部存储设备，例如 USB 驱动器、SATA 驱动器或 NVMe SSD。

- **内存：** 在终端中运行 `/app/print` 命令，跟踪应用的内存占用情况。

- **更新：** 仅在确有需要且确认必要时更新系统。自动更新虽然可以提供安全补丁和新功能，但在启用或应用更新之前，请先评估你的具体使用场景是否需要更新。

- **网络：** 应用会自动管理端口转发，并生成外部访问所需的 URL。

- **数据持久化：** 应用数据存储在指定的存储路径中，即使应用重启或系统重启，数据也会保持完好。
