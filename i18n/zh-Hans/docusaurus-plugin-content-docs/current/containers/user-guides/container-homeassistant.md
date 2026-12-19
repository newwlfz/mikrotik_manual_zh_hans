---
sidebar_key: "containers/user-guides/container-homeassistant"
sidebar_position: 4
title: "Container - HomeAssistant"
description: "在 RouterOS Container 中运行 Home Assistant：网络、配置挂载、时区、镜像下载、首次启动和资源占用。"
tags:
  - 'container'
  - 'homeassistant'
source: https://manual.mikrotik.com/docs/containers/user-guides/container-homeassistant
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## 简介 {#introduction}

借助 Container，RouterOS 可以运行原本需要网络中单独设备或机器才能运行的服务器。

[Home Assistant](https://www.home-assistant.io/) 是一个家庭自动化平台：它从传感器收集数据，并通过大量集成控制设备。本指南在路由器上的 Container 中运行 Home Assistant，并打开其 Web 界面。

镜像为 [Docker Hub 上的 homeassistant/home-assistant](https://hub.docker.com/r/homeassistant/home-assistant)。查看其 [tags](https://hub.docker.com/r/homeassistant/home-assistant/tags) 以了解其支持的架构；撰写本文时，这些架构为 ARM64 和 AMD64（CHR 和 x86）。

## 摘要 {#summary}

先阅读 [Container](/docs/containers) 指南，尤其是[免责声明](/docs/containers#disclaimer)和[要求](/docs/containers#requirements)：必须安装 `container` 软件包，并在 Device-mode 中启用 Container。

Home Assistant 所需的资源比大多数 Container 更多。该镜像下载约需 650 MiB，解压后约占用 2.3 GiB；请为安装预留约 3 GB 的磁盘空间。本示例将其解压到外部磁盘 `disk1`。在未启用集成的情况下运行时，它大约占用 500 MB 内存（参见[资源](/docs/containers/user-guides/container-homeassistant#resources)）。

## Container 配置 {#container-configuration}

### 网络 {#networking}

为 Container 添加 veth 接口：

```routeros
/interface/veth/add name=veth4 address=172.21.0.2/24 gateway=172.21.0.1
```

为 Container 创建网桥，为其分配地址，并将 veth 接口添加到该网桥：

```routeros
/interface/bridge/add name=ha
/ip/address/add address=172.21.0.1/24 interface=ha
/interface/bridge/port/add bridge=ha interface=veth4
```

Home Assistant 使用互联网服务，例如检查警报。为其出站流量添加 NAT：

```routeros
/ip/firewall/nat/add chain=srcnat action=masquerade src-address=172.21.0.0/24
```

如果没有此规则，Home Assistant 仍会启动并提供 Web 界面，但日志会显示错误，例如 `Cannot connect to host alerts.home-assistant.io:443`。

### 配置挂载与时间区域 {#configuration-mount-and-time-zone}

Home Assistant 将其配置保存在 `/config` 文件夹中。在该处挂载磁盘上的一个文件夹，这样即使在移除或更新 Container 后配置也能保留：

```routeros
/container/mounts/add list=ha_config src=disk1/ha_config dst=/config
```

使用 `TZ` 环境变量设置时间区域；请使用自己的[时区名称](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)：

```routeros
/container/envs/add list=ha_env key=TZ value=America/Los_Angeles
```

### Image

本示例从 Docker Hub 下载镜像（参见 [Registry](/docs/containers#registry)）；也可以从 [.tar](/docs/containers#option-b-import-image-from-pc) 文件导入镜像。设置解压已下载镜像的目录：

```routeros
/container/config/set tmpdir=disk1/pull
```

添加 Container：

```routeros
/container/add remote-image=homeassistant/home-assistant:latest \
    interface=veth4 root-dir=disk1/ha mountlists=ha_config \
    envlists=ha_env logging=yes name=homeassistant
```

RouterOS 会下载并解压镜像，这需要几分钟。使用 `/container/print` 检查进度；解压完成后，Container 状态为 `stopped`。

### 启动 Container {#start-the-container}

```routeros
/container/start [find where name=homeassistant]
```

首次启动时，Home Assistant 会在 `disk1/ha_config` 中创建其配置文件。需要几分钟后 Web 界面才会响应。

## Home Assistant 设置 {#home-assistant-setup}

在浏览器中打开 Web 界面 `http://172.21.0.2:8123`。路由器 LAN 中的设备通过路由器访问 Container 网络。

如需改为通过路由器的 LAN 地址打开，请将 TCP 端口 8123 转发到 Container（`192.168.88.1` 为路由器的 LAN 地址）：

```routeros
/ip/firewall/nat/add chain=dstnat action=dst-nat dst-address=192.168.88.1 \
    dst-port=8123 protocol=tcp to-addresses=172.21.0.2 to-ports=8123
```

然后打开 `http://192.168.88.1:8123`。

第一页开始引导流程：

![Home Assistant onboarding page](/img/c36eaec2e33c6a0b.webp)

创建所有者账户，并按 [Home Assistant 入门指南](https://www.home-assistant.io/getting-started/onboarding/) 中所述继续操作。

## 资源 {#resources}

[Home Assistant 网站](https://www.home-assistant.io/installation/linux/) 指出，在虚拟机中运行 Home Assistant 的最低配置为 2 GB 内存和两个 CPU 核心。在 Container 中，不含集成的 Home Assistant 约占 500 MB 内存。使用 `/container/print` 检查 Container 的内存使用情况：

```routeros
/container/print proplist=name,memory-current,container-size where name=homeassistant
```

```text
Flags: R - RUNNING
Columns: NAME, MEMORY-CURRENT, CONTAINER-SIZE
#   NAME           MEMORY-CURRENT  CONTAINER-SIZE
0 R homeassistant  478.2MiB        2318.3MiB     
```

若要限制 Container 的内存，请设置 `memory-high` 或 `memory-max`（见[内存](/docs/containers#memory)）。

本指南中使用的命令请参阅 [`/container`](/docs/cli-reference/container)、[`/container/config`](/docs/cli-reference/container/config)、[`/container/mounts`](/docs/cli-reference/container/mounts) 和 [`/container/envs`](/docs/cli-reference/container/envs)。
