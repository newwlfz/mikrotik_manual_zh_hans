---
title: "Container - HomeAssistant"
description: "本页介绍 MikroTik RouterOS 中的 Container 功能：用户可以直接在路由器上运行 HomeAssistant 等服务器。文中提供分步说明，涵盖启用 Container 模式、配置网络、设置挂载与环境变量，以及获取 HomeAssistant 的 Docker 镜像。"
tags:
  - 'container'
  - 'homeassistant'
source: https://manual.mikrotik.com/docs/7.25/containers/user-guides/container-homeassistant
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T02:40:14.265Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

RouterOS 引入 **Container** 功能后，可以直接在路由器上运行各类服务器。对于希望尽量减少网络中设备数量的用户来说，这一点尤其有价值。无需在单独的机器上部署服务器，现在可以将其托管在路由器内部。

本指南演示如何在 RouterOS 上安装并运行 **Home‑Assistant** 服务器。

Home‑Assistant 是一个流行的平台，用于从众多传感器收集数据，并对各种 **集成** 提供广泛支持。

## 摘要 {#summary}

在进行配置之前，请确保已阅读 [container](/docs/user-guides) 指南。此外，请参阅 [免责声明](/docs/user-guides#disclaimer) 和 [要求](/docs/user-guides#requirements) 章节，了解所有相关风险及可能需要采取的必要步骤。

支持的架构请见[链接](https://hub.docker.com/r/homeassistant/home-assistant/tags)。

本指南发布时，**home-assistant** 镜像可用于 ARM64 和 AMD64（CHR 和 x86）设备。

根据 [Home Assistant 网站](https://www.home-assistant.io/installation/linux/)的信息，推荐要求如下：

- 2 GB RAM
- 32 GB 存储

但我们会尝试在配置较低的设备上运行。

## Container 配置 {#container-configuration}

**子菜单：** `/container`

***注意**：* 需要 **container** 软件包。

### Container 模式 {#container-mode}

启用 Container 模式：

```ros
/system/device-mode/update container=yes
```

在 X86 上使用 Container 时，需要通过按下复位按钮或执行冷重启来确认 device-mode。

### 网络 {#networking}

添加 veth 接口：

```ros
/interface/veth/add name=veth2 address=172.19.0.2/24 gateway=172.19.0.1
```

为 Container 创建网桥，并将 veth 接口添加到该网桥中：

```ros
/interface/bridge/add name=ha
/ip/address/add address=172.19.0.1/24 interface=ha
/interface/bridge/port/add bridge=ha interface=veth2
```

如需 NAT（可选），请转发 TCP 8123 以用于 home-assistant 管理（其中 192.168.88.1 是设备的 LAN IP 地址）：

```ros
/ip/firewall/nat/add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=8123 protocol=tcp to-addresses=172.19.0.2 to-ports=8123
```

### Environment variables and mounts

根据 home-assistant 文档，为配置文件定义挂载（其中 `/usb1` 是外部 USB 存储文件夹）：

```ros
/container/mounts/add dst=/config list=ha_config src=/usb1/ha_config
```

为 home-assistant 创建环境变量：

```ros
/container/envs/add key=TZ list=ha_env value=America/Los_Angeles
```

### 获取镜像 {#getting-image}

为简化配置，将从外部库获取镜像。

请确保已正确设置“Registry URL”，限制 RAM 使用量（如有必要），并为镜像创建目录：

```ros
/container/config/set registry-url=https://registry-1.docker.io tmpdir=/usb1/pull
```

拉取 home-assistant 镜像并等待其提取完成：

```ros
/container/add remote-image=homeassistant/home-assistant:latest interface=veth2 root-dir=/usb1/ha mountlists=ha_config envlists=ha_env logging=yes
```

运行该命令后，RouterOS 应开始“extracting”该软件包。检查“File System”中新建的文件夹，并使用命令 `/container/print` 监控 Container 状态。

### 启动 Container {#starting-the-container}

在使用 `/container/print` 确认 Container 已添加且状态已变为 `status=stopped` 后 → 即可启动它：

```ros
/container/start 0
```

### Home-Assistant 设置 {#home-assistant-setup}

打开常用的 Web 浏览器，指定管理端口“:8123”，访问 Home-Assistant 管理门户：

![](/img/c36eaec2e33c6a0b.webp)

继续完成设置。更多信息请参阅 [Home-Assistant 入门指南](https://www.home-assistant.io/getting-started/onboarding/)。

## 资源 {#resources}

仅运行 **Home Assistant**（无任何负载/流量）就会占用约 300-400 MB 的 RAM：

```ros
/system/resource/print
                   uptime: 4m27s
                  version: 7.13.3 (stable)
               build-time: 2024-01-24 13:16:46
         factory-software: 7.10
              free-memory: 143.0MiB
             total-memory: 448.0MiB
```
