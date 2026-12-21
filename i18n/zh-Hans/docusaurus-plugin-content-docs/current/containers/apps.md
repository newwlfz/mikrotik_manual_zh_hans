---
sidebar_key: "containers/apps"
title: "应用"
description: "使用 RouterOS Apps 菜单安装、管理并创建 Container 应用程序，包括设置向导和自定义 compose YAML 文件。"
tags:
  - 'container'
  - 'apps'
  - 'security'
source: https://manual.mikrotik.com/docs/containers/apps
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "应用"
---

Apps 菜单提供可在 RouterOS 上运行的应用程序目录。一个应用可以包含一个或多个 Container，RouterOS 会创建所需的 Container 配置、VETH 接口、网桥端口、防火墙规则和反向代理条目。该目录由 MikroTik 维护，镜像来自 Docker Hub、GCR、Quay 和其他注册表。启用应用前可以编辑其配置，并随时查看其 YAML。

[可用 Apps 列表](/docs/containers/apps/available-apps)展示了该目录。目录应用和自定义应用使用相同的 YAML 格式。

## 前提条件 {#prerequisites}

- 安装 `container` 软件包。
- 使用 arm64、arm32 或 x86 设备。配备 EN7562CT CPU 的设备（例如 hEX Refresh）仅能运行 arm32v5 镜像，因此只有 `supported-archs` 中列出 `arm_v5` 的应用可用。
- 使用 `/system/device-mode/update container=yes` 启用 Container 模式。这需要物理接触，并通过复位按钮确认；在 x86 上则需要冷重启。请参阅 [Device mode](/docs/system-information-and-utilities/device-mode)。
- 将存储磁盘格式化为 ext4、btrfs 或 xfs，并挂载到 `/disk`。建议使用外部存储。配备 16 MB SPI 闪存的设备需要外部存储来存放 Container 镜像。
- 为 Container 提供足够的内存。应用当前的内存使用量显示在 `/app/print detail` 的 `memory-current` 中。
- 在 `/app/settings` 中或通过[设置向导](/docs/containers/apps#setup-wizard)配置应用磁盘、路由器 IP 地址和 LAN 网桥。
- 对于 HTTPS 应用 URL，路由器需要从云服务获取可用的应用证书。

:::warning
运行第三方 Container 镜像会使设备面临与镜像本身相同的安全风险。被入侵的路由器还可能利用 Container 安装恶意软件。启用 Container 模式前，请查阅 [Container](/docs/containers)。
:::

## 设置向导 {#setup-wizard}

在终端中运行 `/app/setup`，或在 WebFig 中选择 Setup。向导会将各项值写入 `/app/settings`，之后可在其中修改。

### 选择应用磁盘 {#select-the-app-disk}

向导会列出已格式化并已挂载的磁盘。在运行向导之前，请先在 `/disk` 中使用 ext4、Btrfs 或 xfs 格式化磁盘。

使用顺序读写速度至少为 100 MB/s、随机 IOPS 至少为 10,000 的磁盘。使用 `/disk/test` 验证磁盘。

向导会将媒体路径设置为 `<disk>/media`，将下载路径设置为 `<disk>/media/downloads`。应用镜像和数据存储在 `<disk>/apps` 下。

### 选择 LAN 网桥 {#select-the-lan-bridge}

选择代表你的 LAN 的网桥。带有 `network=lan` 的应用会将其 VETH 接口连接到该网桥，并从 LAN 的 DHCP server 获取地址，因此 LAN 需要有一个 DHCP server。部分应用使用 LAN 进行自动发现。

### 设置路由器 IP {#set-the-router-ip}

选择客户端用于访问路由器的 IP 地址。应用会在生成的 URL 和端口转发规则中使用该地址，因此在启用应用之前请先设置。未设置 `router-ip` 时，`/app/settings/print` 会显示 `assumed-router-ip`，即 RouterOS 改用该地址（例如 LAN 网桥的地址）。在未配置任何路由器 IP 的情况下启用的应用会保持 `status=waiting for router ip to be configured`。

### 检查设置 {#review-the-settings}

向导会将所选值存储在 `/app/settings` 中。检查方式如下：

```routeros
/app/settings/print
```

## 安装并运行应用 {#install-and-run-an-app}

目录应用已存在但处于禁用状态。在 WebFig 或终端中启用应用：

```routeros
/app/print
/app/enable <app>
```

首次启用时，会拉取并解压镜像、创建网络并启动 Container。查看进度：

```routeros
/app/print detail where name="<app>"
```

应用启动期间，`status` 显示 `downloading/extracting` 或 `starting`。应用运行后，`status` 为空，出现标志 `R`，且 `ui-url` 包含访问 URL。

使用 `use-https=yes` 时，RouterOS 会创建反向代理规则，并使用 `/app/settings` 中的应用证书。URL 使用云主机名。如果没有有效的应用证书，带有 `use-https=yes` 的应用会停留在 `status=wait for reverse proxy`；此时在应用上设置 `use-https=no` 以改用纯 HTTP。使用 `use-https=no` 时，URL 为 `http://<router-ip>:<port>`。端口名为 `web` 的应用会获得 UI URL。反向代理的详细信息，请参阅 [Container 应用](/docs/network-management/proxy/reverse-proxy#container-apps)。

## 管理应用 {#manage-apps}

### 标志和状态 {#flags-and-status}

| 标志 | 含义 |
| :-- | :-- |
| `X` | 应用已禁用。 |
| `R` | 应用正在运行。 |
| `c` | 应用为自定义应用。 |
| `s` | 应用来自自定义应用商店。 |

`app print` 可能根据终端宽度显示不同的列。使用 `print detail` 或 `proplist` 读取特定字段。

应用运行期间，`status` 为空。在启动期间或发生故障后，它可能显示诸如 `waiting for router ip to be configured`、`wait for reverse proxy`、`downloading/extracting` 或 `starting` 之类的值。

### 更新、重启和停止应用 {#update-restart-and-stop-apps}

```routeros
/app/update <app>
/app/restart <app>
/app/disable <app>
/app/enable <app>
```

`/app/update` 会重新拉取应用镜像、解压镜像并重启应用；当镜像未发生变化时，日志中显示 `skip importing same version`，并启动现有镜像。`/app/restart` 停止并启动容器，但不拉取镜像。`/app/disable` 停止容器，并保留容器和应用数据。

在应用上设置 `auto-update=yes`，使其在重启后启动时检查新镜像。`/app/settings` 中的全局 `auto-update` 设置提供已安装应用的默认值。当镜像未发生变化时，RouterOS 跳过导入并启动现有镜像。

### 移除应用 {#remove-apps}

`/app/cleanup` 停止应用并删除其 Container、数据和网络配置。应用条目保留，但处于禁用状态。此操作无法撤销：

```text
/app/cleanup <app>
App data will be lost, continue? [y/N]:
```

使用 `/app/remove` 删除应用条目本身。先运行 cleanup 以删除应用数据。

:::warning
Cleanup 会永久删除应用数据、配置和状态。继续操作前，请备份所需数据。
:::

### 网络设置 {#network-settings}

- `network` 选择应用网络。`internal` 将应用置于 NAT 之后，`lan` 将 VETH 接口连接到 LAN 网桥，`default` 使用应用的默认网络。
- `network-pvid` 设置应用网桥端口的 PVID。默认值为 `1`。
- `network-outgoing-access=no` 通过 Mangle drop 规则阻止应用的出站连接。注意，这可能干扰现有防火墙。
- `use-https` 控制应用是使用 HTTPS 反向代理和云端 URL，还是使用普通 HTTP 并将端口转发到路由器 IP。

## 自定义应用 {#custom-apps}

当目录中不包含所需服务，或需要不同的 Container 配置时，创建自定义应用。自定义应用使用与目录应用相同的 compose YAML 格式，并带有标志 `c`。还可以在自定义应用商店中发布自定义应用。

### 创建空白应用 {#create-a-blank-app}

创建应用并将其分配给 LAN 网络：

```routeros
/app/add network=lan
```

该应用创建时处于禁用状态，名称为 `app`，且不含服务 Container。在终端中添加 YAML 配置：

```routeros
/app/edit app yaml
```

粘贴 YAML，按 <kbd>Control</kbd>+<kbd>O</kbd> 保存，然后启用该应用。

### 导入 YAML 文件 {#import-a-yaml-file}

保存 compose 文件，将其上传到设备，并使用其内容作为应用 YAML：

```routeros
/app/add yaml=[/file/get <filename> contents]
```

应用创建后处于禁用状态。请在检查导入的配置后再启用它。

### 添加自定义应用商店 {#add-a-custom-app-store}

在 `/app/settings` 中设置一个或多个应用商店 URL：

```routeros
/app/settings/set app-store-urls="<url>"
```

每个 URL 都必须返回一个 YAML 数组，其中每个元素都是一个应用定义。从自定义存储加载的应用会带有标志 `s`。

### 为自定义应用编写 YAML {#write-yaml-for-a-custom-app}

此示例使用已包含 iperf3 的 openEuler 镜像创建 iperf3 服务器：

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

该镜像已包含 `iperf3`，端口会转发到路由器 IP，并且 `command` 会在 Container 启动时启动服务器。

要在 Container 启动时安装 iperf3，请使用纯基础镜像：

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

此示例会安装 iperf3，并在每次 Container 启动时启动它。Container 需要访问互联网才能下载软件包。`networks` 部分会把应用直接放在 LAN 上，而不是转发端口。

仅在缺少软件包时安装软件包，请使用条件命令：

```yaml
command: /bin/sh -c "if ! command -v iperf3 >/dev/null 2>&1; then apk add --no-cache iperf3; fi; exec iperf3 -s"
```

### 映射端口 {#map-ports}

使用 `<router-port>:<container-port>` 或 `<router-port>:<container-port>:<name>`：

```yaml
ports:
  - 8080:80:web
  - 9000:9000:api
  - 6000:6000/udp:dns
```

除非添加 `/udp`，否则端口均为 TCP。如果没有任何端口命名为 `web`，则第一个 TCP 端口会成为 Web 端口。命名为 `web` 的端口会获得反向代理条目和 UI URL。如果 `web` 端口在 Container 内没有监听器，应用会一直处于 `starting` 状态，因此请显式命名端口。

### 设置 URL 路径 {#set-a-url-path}

使用 `url-path` 在生成的应用 URL 后面追加路径：

```yaml
url-path: /admin
```

UI URL 随后以 `/admin` 结尾。

## YAML 参考 {#yaml-reference}

YAML 文档定义一个应用。应用级部分包含元数据，`services` 部分包含一个或多个 Container 定义。

### 应用级字段 {#app-level-fields}

| 字段 | 类型 | 描述 |
| :-- | :-- | :-- |
| `name` | *字符串* | 应用的唯一名称。 |
| `descr` | *字符串* | 应用描述。 |
| `page` | *字符串* | 项目页面的 URL，显示为 `project-page` 属性。 |
| `category` | *字符串* | 应用列表中显示的分类组。 |
| `default-credentials` | *字符串* | `username:password` 格式的登录凭据。仅供参考。 |
| `icon` | *字符串* | WebFig 中显示的图标 URL。 |
| `url-path` | *字符串* | 追加到应用 URL 的路径，例如 `/login` 或 `/web`。 |
| `auto-update` | *布尔值* | 有新镜像可用时更新应用。 |
| `supported-archs` | *字符串列表* | 支持的架构：`arm`、`arm64`、`arm_v5` 和 `x86`。应用目录使用此列表为设备选择应用。 |
| `compatible-boards` | *字符串列表* | 支持的板卡名称，例如 `RDS2216`。接受 `*` 通配符。应用目录使用此列表为设备选择应用。 |
| `services` | *映射* | Container 服务定义。至少需要一个服务。 |
| `volumes` | *映射* | 服务使用的命名卷声明。 |
| `secrets` | *映射* | 在 `environment` 中使用 `[secret:name]` 引用的密钥名称。 |
| `configs` | *映射* | 挂载到服务中的配置文件声明。 |
| `networks` | *映射* | 服务使用的网络声明。 |

即使自定义应用的 `supported-archs` 值与设备不匹配，它仍会保持可见。

### 服务字段 {#service-fields}

| 字段 | 类型 | 描述 |
| :-- | :-- | :-- |
| `image` | *string* | 用于 Container 的 App 镜像。必填。 |
| `container_name` | *string* | 在 `/container` 中用于 Container 的名称。 |
| `command` | *string* | 在 Container 内执行的启动命令。 |
| `entrypoint` | *string* | 用作 Container 入口点的可执行文件。 |
| `environment` | *list 或 map* | 传递给 Container 的环境变量。 |
| `volumes` | *list* | 挂载到 Container 的挂载点。 |
| `ports` | *list* | 从路由器到 Container 的端口映射。 |
| `expose` | *list* | 向其他 Container 暴露但不发布到路由器上的端口。 |
| `restart` | *string* | 重启策略：`unless-stopped`、`always` 或 `on-failure`。 |
| `depends_on` | *list* | 必须先于本服务启动的服务名称。 |
| `healthcheck` | *map* | 检查服务是否正在运行的探测。 |
| `shm_size` | *string* | 共享内存大小，例如 `512mb` 或 `1gb`。 |
| `stop_grace_period` | *string* 或 *int* | 优雅关机的超时时间，例如 `30s` 或 `0`。 |
| `devices` | *list* | 透传给 Container 的硬件设备。 |
| `user` | *string* | Container 运行所使用的 Linux 用户或 UID。 |
| `hostname` | *string* | 在 Container 中设置的主机名。 |
| `security_opt` | *list* | Container 安全选项。 |
| `build` | *map* | 用于本地构建镜像的构建配置。 |
| `secrets` | *list* | 本服务可用的 secret 名称，以文件形式位于 `/run/secrets/<name>`。 |
| `configs` | *list* | 挂载到本服务的配置文件。 |

### Healthcheck

健康检查会探测服务，当命令以退出码 0 退出时，即视为服务健康。对于可执行文件，请使用 `CMD` 并分别提供各参数：

```yaml
healthcheck:
  test: ["CMD", "wget", "-qO-", "http://localhost/"]
  interval: 30s
  retries: 3
  start_period: 30s
  timeout: 10s
```

当命令包含 `||` 或管道等 shell 语法时，请使用 `CMD-SHELL`：

```yaml
healthcheck:
  test: ["CMD-SHELL", "wget -qO- http://localhost/ || exit 1"]
  interval: 30s
  retries: 3
  start_period: 30s
  timeout: 10s
```

`CMD` 中每个列表元素都会成为一个参数。放在单个 `CMD` 参数中的 shell 表达式会作为文本传递并失败。

### 运行时占位符 {#runtime-placeholders}

环境值和 `default-credentials` 可以包含占位符，RouterOS 会在应用运行时替换这些占位符。

| 占位符 | 说明 |
| :-- | :-- |
| `[accessIP]` | 用于从外部访问应用的 IP 地址或主机名。 |
| `[accessPort]` | 映射到应用 Web 接口的路由器端口。 |
| `[accessProto]` | 用于访问应用的协议：`http` 或 `https`。 |
| `[containerIP]` | 分配给 Container 的 IP 地址。 |
| `[containerInterface]` | Container 内部 VETH 接口的名称。名称长度限制为 15 个字符。 |
| `[routerIP]` | 来自 `/app/settings router-ip` 的路由器 IP 地址。 |
| `[networkRouterIP]` | 路由器在应用网络上的 IP 地址。 |
| `[env:variable]` | 应用的环境变量值。 |
| `[env:service:variable]` | 指定服务的环境变量值。 |
| `[secret:name]` | 在应用级 `secrets` 部分中声明的机密值。 |

示例环境值：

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
      - data:/data
      - appdata/conf:/etc/app
```

`data` 是应用存储中的命名卷。`appdata/conf` 等路径是应用存储的子目录，会挂载到 `/etc/app`。

### Secrets

在应用级 `secrets` 段中声明密钥，并使用 `[secret:name]` 引用。RouterOS 会在应用运行时生成该值：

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

要将密钥挂载为文件，请在服务下列出该密钥。该文件位于 `/run/secrets/<name>`：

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

配置以文本形式向 Container 提供配置文件。在应用级 `configs` 段中声明内容，并使用 `source`、`target` 以及可选的 `mode` 将其挂载到服务中：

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

`source` 是应用级配置声明的名称，`target` 是容器内的路径，`mode` 是文件权限。

### Networks

默认情况下，应用运行在 NAT 后面的内部网络上，服务通过映射端口访问。要将应用直接放到网络上，请使用外部网络定义默认网络：

```yaml
networks:
  default:
    name: lan
    external: true
```

随后，应用会将其 VETH 接口连接到 `/app/settings` 中的 LAN 网桥。

### 自定义应用商店 {#custom-app-store}

自定义应用商店是一个 YAML 数组，其中每个元素都是一个应用定义。该文件必须能被路由器访问：

```yaml
- name: code-server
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

添加更多列表项以发布更多应用。

## 应用属性 {#app-properties}

应用菜单具有以下属性。`/app/add` 会创建默认处于禁用状态的新应用。

| 属性 | 类型 | 默认值 | 描述 |
| :-- | :-- | :-- | :-- |
| **auto-update** | *yes* &#124; *no* | *no* | 重启后应用启动时检查是否有新镜像。 |
| **check-certificate** | *yes* &#124; *no* | *yes* | 根据路由器证书存储验证仓库证书。 |
| **container-command-lines** | *string* | *（空）* | 根据 YAML 生成的 Container 命令。 |
| **devices** | *string* | *（空）* | 传递给 Container 的附加硬件设备。 |
| **disabled** | *yes* &#124; *no* | *yes* | 应用是否已禁用。新建的应用默认处于禁用状态。 |
| **environment** | *string* | *（空）* | 格式为 `service:key=value` 的环境变量。 |
| **extra-mounts** | *string* | *（空）* | 附加到 Container 的挂载点。 |
| **firewall-redirects** | *string* | *（空）* | 格式为 `router-port:container-port:protocol:name` 的端口重定向。 |
| **network** | *default* &#124; *lan* &#124; *internal* | *default* | 应用使用的网络。`default` 使用应用的默认网络。 |
| **network-outgoing-access** | *yes* &#124; *no* | *yes* | 允许应用发起出站连接。设置为 `no` 时，RouterOS 会添加一条 Mangle 丢弃规则。 |
| **network-pvid** | *integer* | *1* | 应用网桥端口的 PVID。 |
| **required-hw-devices** | *string* | *（空）* | 应用启动时必须存在的硬件设备。 |
| **required-mounts** | *string* | *（空）* | 应用所需的挂载目录。 |
| **use-https** | *yes* &#124; *no* | *yes* | 为应用 URL 使用 HTTPS 和反向代理。 |
| **yaml** | *string* | *（空）* | 定义应用的 Compose YAML。 |

只读值：

| 属性 | 描述 |
| :-- | :-- |
| **app-size** | 应用镜像的大小，单位为 MiB。 |
| **app-store-url** | 应用来源的自定义应用商店 URL。 |
| **data-size** | 应用数据的大小。 |
| **default-credentials** | YAML 中的默认登录凭据。 |
| **default-network** | YAML 中的默认网络。 |
| **description** | YAML 中的应用描述。 |
| **interface** | 应用使用的 VETH 接口。 |
| **ip-address** | 分配给 VETH 接口的 IP 地址。 |
| **memory-current** | 应用的当前内存使用量。 |
| **name** | 应用名称。 |
| **project-page** | YAML 中的项目页面 URL。 |
| **status** | 当前启动或错误状态。应用运行期间为空。 |
| **ui-url** | 为应用 Web 界面生成的 URL。 |
| **variables-to-use-in-environment** | 占位符及其当前值。 |

`/app/settings` 参数在 CLI 参考中有说明。

## 技术细节 {#technical-details}

已启用的应用会创建以下对象：

- 名为 `veth-app-<app>` 的 VETH 接口。
- 内部网桥或 LAN 网桥上的网桥端口。
- 对于内部网络，使用 `internal` 网桥、`172.18.0.1/24` 地址和一条源 NAT 伪装规则。
- 为每个映射的端口创建一条目的 NAT 规则。
- 当 `use-https=yes` 时，为 `web` 端口创建一条反向代理规则。
- 每个服务一个容器。单服务应用的容器名为 `app-<app>`。
- 启用第一个应用时，在 `/disk` 中添加一个交换文件 `<disk>/swap`（约 1 GiB），作为带有 `swap=yes` 的文件磁盘。

所选磁盘上的存储路径：

- `<disk>/apps/layers` 存放共享镜像层。
- `<disk>/apps/<app>/<service>_root` 存放容器根目录。
- `<disk>/apps/<app>/<volume>` 存放命名卷。
- `<disk>/apps/<app>/secret-<name>` 存放密钥文件。
- `<disk>/apps/<app>/config-<name>` 存放配置文件。

启用应用前，请先设置 `router-ip`，以便生成的 URL 和环境值使用最终地址。

## 相关主题 {#related-topics}

- [Container](/docs/containers) 用于手动配置 Container。
- [VETH](/docs/containers/veth) 用于虚拟以太网接口。
- [反向代理](/docs/network-management/proxy/reverse-proxy#container-apps) 用于 HTTPS 应用 URL。
- [证书](/docs/authentication-authorization-accounting/certificates) 用于证书管理。
- [可用应用列表](/docs/containers/apps/available-apps)。
