---
title: "Container"
description: "本页介绍 MikroTik RouterOS 的 Container 支持，涵盖配置、虚拟接口、存储和安全注意事项。文中详细说明 restart intervals、DNS 设置、CPU 分配和内存限制等属性，用于运行容器化服务，同时提示相关安全风险。"
tags:
  - 'container'
  - 'security'
source: https://manual.mikrotik.com/docs/7.24/containers
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T05:45:38.120Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "Container"
---

本节介绍 RouterOS 的 Container 支持，涵盖 Container 配置、虚拟以太网接口、存储和应用示例。可通过本节在 RouterOS 设备上运行受支持的容器化服务。

<DocCardList />

**所需软件包：** `container`

Container 是 MikroTik 对 Linux 容器的实现，允许用户在 RouterOS 中运行容器化环境。Container 功能可在最新的 MikroTik RouterOS v7.x 版本中使用。Container 兼容来自 Docker Hub、GCR、Quay 或其他提供商的镜像，也兼容在其他设备上构建的镜像，前提是使用这些提供商支持的相同格式。尽管 RouterOS 使用的语法与 Docker 不同，但仍能实现类似功能。

## Disclaimer

:::danger
要启用 Container 功能支持，需要物理访问 RouterOS 设备；该功能默认禁用；

- 一旦启用 Container 功能，即可远程添加/配置/启动/停止/删除 Container！
- 如果 RouterOS 设备被入侵，可通过 Container 在 RouterOS 设备上以及通过网络轻松安装恶意软件；
- 你在 Container 中运行的内容有多安全，RouterOS 设备就有多安全；
- 如果你运行 Container，则不存在任何形式的安全保证；
- 在 RouterOS 设备上运行第三方 Container 镜像可能会引入安全漏洞/攻击途径/攻击面；
- 掌握漏洞利用程序构建方法的专家将能够越狱/提升至 root 权限；
:::

### 安全风险 {#security-risks}

- 当安全专家公开其漏洞利用研究后，任何人都能使用该漏洞利用。
- 他人可以构建一个既能利用该漏洞、又能提供 Linux root shell 的 Container 镜像。
- 借助 root shell，即使 Container 镜像已被移除且 Container 功能已被禁用，他也可能在你的 RouterOS 系统中留下永久后门或漏洞。
- 如果漏洞被注入主 RouterBOOT 或备用 RouterBOOT（或厂商 pre-loader），那么即便是 Netinstall 也可能无法修复。

## 要求 {#requirements}

Container 软件包兼容 **arm, arm64** 和 **x86** 架构。使用远程镜像（类似 docker pull）功能需要主内存中有大量可用空间；配备 16MB SPI flash 的板子可以使用 USB 或其他磁盘介质上的预构建镜像。

:::danger

- 建议使用支持至少 100MB/s 顺序读写速度和 10K 随机 iops 的外接磁盘。使用较慢的磁盘时，Container 解压时间可能会变长。
- 需要安装 Container 软件包
- 对于搭载 EN7562CT CPU 的设备（如 hEX Refresh），仅支持 [arm32v5](https://hub.docker.com/u/arm32v5) Container 镜像，这意味着可运行的 Container 数量有限。
:::

**子菜单：** `/container`

## 属性 {#properties}

| Property | Description |
| :-- | :-- |
| **restart-interval** (*string*; Default: ) | 指定 Container 发生故障后重新启动的时间间隔。示例：10s |
| **cmd** (*string*; Default: ) | CMD 的主要作用是为运行的容器提供默认值。这些默认值可以包含可执行文件，也可以省略可执行文件；若省略，则还必须指定 ENTRYPOINT 指令。 |
| **comment** (*string*; Default: ) | 简短说明 |
| **dns** (*string*; Default: ) | 如果容器需要使用不同的 DNS，可在此处配置 |
| **domain-name** (*string*; Default: ) |  |
| **entrypoint** (*string*; Default: ) | ENTRYPOINT 允许指定启动容器时运行的可执行文件。示例：`/bin/sh` |
| **envlist** (*string*; Default: ) | 与该容器一起使用的环境变量列表（在 *`/container/envs`* 下配置） |
| **file** (*string*; Default: ) | 若容器从文件导入，则为容器的 \*tar.gz 归档文件 |
| **hostname** (*string*; Default: ) | 为容器分配主机名有助于更轻松地识别和管理容器 |
| **interface** (*string*; Default: ) | 与该容器一起使用的 veth 接口 |
| **logging** (*string*; Default: ) | 若设为 yes，容器生成的所有输出都会显示在 RouterOS 日志中 |
| **start-on-boot** (*string*; Default: ) | 若设为 yes，容器将在设备启动时自动启动。 |
| **mountlists** (*string*; Default: ) | 与此容器一起使用的、来自 /container/mounts/ 子菜单的挂载项 |
| **mount** (*string*; Default: ) | 指定用作挂载的目录 |
| **remote-image** (*string*; Default: ) | 若使用外部仓库（在 `/container/config/set` registry-url=... 下配置），则为要安装的容器镜像名称 |
| **root-dir** (*string*; Default: ) | 用于将容器存储保存到主内存之外 |
| **stop-signal** (*string*; Default: 15) | 定义若容器在 10 秒后仍在运行，则发送哪个 Linux 信号来终止它。不同的信号可实现优雅关闭、立即终止或触发特定于应用的操作 |
| **workdir** (*string*; Default: ) | cmd entrypoint 的工作目录 |
| **devices** (*string*; Default: ) | 将物理设备透传给容器 |
| **cpu-list** (*string*; Default: ) | 指定允许容器运行在哪些 CPU 核心上 |
| **user** (*string*; Default: ) | 设置容器进程在执行前所运行的用户和组。 |
| **memory-high** (*int*; Default: ) | 特定容器的 RAM 使用上限（字节） |
| **memory-max** (*int*; Default: ) | 每个容器的最大 RAM 使用上限（字节）（若 memory-max 的值小于容器的 memory-current，容器进程将被终止）<br/> 从 7.23 开始，该参数不能设置为低于 1MB，以避免容器在启动过程中过早被终止 |
| **stop-time** (*string*; Default: ) | 发送 stop-signal 之前容器优雅停止的时间限制。 |
| **tmpfs** (*string*; Default: ) | 容器的临时文件系统挂载点。格式：`size@dir`，例如 `64M@/tmp`。 |
| **layer-dir** (*string*; Default: ) | 用于存储容器镜像层的目录，用于容器之间的共享层存储。 |
| **shm-size** (*int*; Default: ) | 容器的 `/dev/shm` 共享内存文件系统大小（字节）。 |
| **default-dns** (*string*; Default: ) | 从系统 `/ip/dns` 配置继承的默认 DNS 服务器。 |
| **hosts** (*string*; Default: ) | 容器的自定义主机名到 IP 地址映射。格式：`host=ip`。 |
| **restart-policy** (*string*; Default: ) | 定义容器的重启策略：`no`（从不重启）、`on-failure`（仅在退出码非零时重启）或 `always`（始终重启）。 |
| **restart-max-count** (*int*; Default: ) | 在 restart-interval 时间范围内允许的最大重启尝试次数。 |
| **stop-on-unhealthy** (*string*; Default: ) | 若设为 `yes`，当健康检查状态变为不健康时，容器将自动停止。 |

:::warning
默认情况下，容器使用 `/ip/dns` 子菜单中配置的相同 DNS。如果此处未配置 DNS，且未指定容器的 `dns` 参数，容器将无法启动！
:::

### 菜单专用命令 {#menu-specific-commands}

| Property | Description |
| :-- | :-- |
| **update** | 更新容器镜像。自动从容器仓库拉取并解压，替换原有镜像。 |
| **kill** | 终止指定的运行中容器。 |
| **restart** | 重启指定的运行中容器。 |
| **repull** | 重新拉取/解压容器镜像。 |
| **shell** | 进入运行中容器的容器 shell。 |
| **run** | 启动容器并进入其 shell。适用于容器运行后即关闭的情况。 |

## Container 配置 {#container-configuration}

**子菜单：** `/container/config`

| 属性 | 描述 |
| :-- | :-- |
| **registry-url** | 用于下载 Container 的外部 registry URL（默认：`https://lscr.io/`） |
| **tmpdir** | Container 解压目录 |
| **layer-dir** | 用于存储 Container 镜像层的目录，便于在 Container 之间共享层存储 |
| **memory-high** | RAM 使用上限，单位为字节；1 表示不限制 |
| **memory-max** | 每个 Container 的最大 RAM 使用上限，单位为字节。如果 memory-max 的值小于 Container 的 memory-current，则 Container 进程会被终止 |
| **username** | 指定用于认证的用户名（从 ROS 7.8 开始） |
| **password** *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 指定用于认证的密码（从 ROS 7.8 开始） |

### 只读属性 {#read-only-properties}

| 属性 | 说明 |
| :-- | :-- |
| **assumed-registry-url** | 自动检测到的 Registry URL。 |
| **memory-current** | 所有 Container 当前的内存总占用，单位为字节。 |

## 示例 {#examples}

### 运行 Pi-hole {#running-pi-hole}

#### 前提条件 {#prerequisites}

   1. 运行 RouterOS v7.4beta 或更高版本的 RouterOS 设备，且**已安装 Container 软件包**：[如何安装软件包](/docs/getting-started/installation-and-upgrade/packages)
   2. 对设备具有物理访问权限，以启用 Container 模式——下文将说明
   3. 已连接用于存储的 HDD、SSD 或 USB 驱动器，并使用 RouterOS 支持的文件系统格式化：[如何格式化/管理磁盘](/docs/hardware/disks)

#### 运行 Pi-hole 的步骤 {#steps-to-run-pi-hole}

1. 启用 Container 模式，并按照该命令给出的说明操作（详情请参阅 [Device-mode](/docs/system-information-and-utilities/device-mode)。你需要按下[复位按钮](/docs/getting-started/configuration-management/routeros-configuration-reset)，或执行冷重启（如果在 x86 上使用 Container），以确认 device-mode）：  

   ```routeros
   /system/device-mode/update container=yes 
   ```

   :::danger
   [Device-mode](/docs/system-information-and-utilities/device-mode) 默认会限制 Container 的使用；在授予 Container 模式访问权限之前，请确保设备已具备充分的安全防护。
   :::
2. 创建一个新的 veth 接口，并分配一个 IP 地址，确保该地址所在的地址段在你的网络中唯一：  

   ```routeros
   /interface/veth/add name=veth1 address=172.17.0.2/24 gateway=172.17.0.1
   ```

   :::info
   以下配置等同于 Docker 等其他 Container 引擎中的“bridge”网络模式。也可以创建“host”等效配置。

   **重要：** 一个 veth 接口可供多个 Container 使用。你可以创建多个 veth 接口，为不同的 Container 创建[隔离](/docs/containers#isolated-containers)网络。
   :::
3. 创建将用于 Container 的新[网桥](/docs/bridging-and-switching)，并分配与 veth 接口网关相同的 IP 地址：  

   ```routeros
   /interface/bridge/add name=containers
   /ip/address/add address=172.17.0.1/24 interface=containers
   ```

4. 将 veth 接口添加到新建的网桥：  

   ```routeros
   /interface/bridge/port/add bridge=containers interface=veth1
   ```

5. 为出站流量创建 NAT：  

   ```routeros
   /ip/firewall/nat/add chain=srcnat action=masquerade src-address=172.17.0.0/24
   ```

6. 为 Container 创建环境变量：  

   ```routeros
   /container/envs/add list=ENV_PIHOLE key=TZ value="Europe/Riga"
   /container/envs/add list=ENV_PIHOLE key=FTLCONF_webserver_api_password value="mysecurepassword"
   /container/envs/add list=ENV_PIHOLE key=DNSMASQ_USER value="root"
   ```

7. 为 Container 创建挂载卷：  

   ```routeros
   /container/mounts/add list=MOUNT_PIHOLE_PIHOLE src=disk1/volumes/pihole/pihole dst=/etc/pihole
   /container/mounts/add list=MOUNT_PIHOLE_DNSMASQD src=disk1/volumes/pihole/dnsmasq.d dst=/etc/dnsmasq.d
   ```

   :::warning
   `src=` 指向 RouterOS 位置（也可以是 `src=disk1/etc_pihole`，例如，当你决定将配置文件放在外部 USB 存储介质上时），`dst=` 指向指定的位置（关于应指向何处，请查阅 Container 手册/wiki/github）。如果首次使用时 `src` 目录不存在，则会用 Container 在 `dst` 位置中的内容填充该目录。
   :::

   :::warning
   强烈建议将任何 Container 卷放置在连接到 RouterOS 设备的磁盘上。避免将 Container 卷放在内置存储上。
   :::
8. 配置为使用特定的 Container 仓库，例如，使用 Docker.io：  

   ```routeros
   /container/config/set registry-url=https://registry-1.docker.io tmpdir=disk1/tmp
   ```

9. 添加 Container：  

   ```routeros
   /container/add remote-image=pihole/pihole interface=veth1 root-dir=disk1/images/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlist=ENV_PIHOLE name=pihole
   ```

   :::tip
   如果希望在 `/log/print` 中查看 Container 输出，则在创建 Container 时添加 `logging=yes`，root-dir 应指向外部驱动器。不建议将内部存储用于 Container。

   **重要：** 获取 Container 镜像的方式有多种，如需其他添加 Container 镜像的方式，请参阅[添加 Container 镜像](/docs/containers#adding-a-container-image)小节。

   **重要：** 添加 Container 会开始下载或解压它；添加后 Container 本身不会启动，首次下载/解压完成后需要手动启动。
   :::
10. 检查 Container 的状态，等待下载/解压完成且显示 `status=stopped`：  

    ```routeros
    /container/print
    ```

11. 启动 Container：  

    ```routeros
    /container/start pihole
    ```

12. 为 Container 创建端口转发：  

    ```ros
    /ip/firewall/nat
    add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=80 protocol=tcp to-addresses=172.17.0.2 to-ports=80
    ```

13. 在浏览器中访问 `http://192.168.88.1/admin/`，应能打开 Pi-hole Web 面板。
14. 要在各设备上开始使用 Pi-hole，请将其 DNS 配置改为使用 `192.168.88.1` 作为 DNS 服务器。

### 添加 Container 镜像 {#adding-a-container-image}

有多种方式可在 RouterOS 设备上运行 Container 镜像。请查看以下示例。

#### 选项 A：从外部库获取镜像 {#option-a-get-an-image-from-an-external-library}

设置 registry-url（用于从 Docker registry 下载 Container），并将解压目录（tmpdir）设置为已连接的 USB 存储设备：

```ros
/container/config/set registry-url=https://registry-1.docker.io tmpdir=disk1/tmp
```

拉取镜像：

```ros
/container/add remote-image=pihole/pihole interface=veth1 root-dir=disk1/images/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlist=ENV_PIHOLE name=pihole
```

镜像将自动拉取并解压到 root-dir。可通过以下方式检查状态

```ros
/container/print
```

#### 选项 B：从 PC 导入镜像 {#option-b-import-image-from-pc}

可使用运行 Docker 或 Podman 的 PC 下载所需的 Container 镜像，并将其保存到归档文件中。推荐使用 [Podman](https://podman.io/docs/installation)，因为使用 Podman 为特定架构构建和下载 Container 更为简便。

1. 根据 RouterOS 设备的架构下载所需的镜像。  

   ```routeros
   #For ARM64
   podman pull --arch=arm64 docker.io/pihole/pihole

   #For ARM
   podman pull --arch=arm docker.io/pihole/pihole

   #For AMD64
   podman pull --arch=amd64 docker.io/pihole/pihole
   ```

2. 将 Container 镜像保存到归档文件。  

   ```routeros
   podman save pihole > pihole.tar
   ```

3. 将归档文件上传到 RouterOS 设备，例如：  

   ```routeros
   rsync -av pihole.tar admin@192.168.88.1:/data/disk1/
   ```

   :::tip
   也可以使用 Winbox 上传文件！
   :::
4. 使用已上传的 Container 镜像归档文件，在 RouterOS 设备上创建 Container。  

   ```routeros
   /container/add file=disk1/pihole.tar interface=veth1 root-dir=disk1/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlist=ENV_PIHOLE name=pihole
   ```

#### 选项 C：在 PC 上构建镜像 {#option-c-build-an-image-on-pc}

你可以在 RouterOS 设备上构建并使用自己的 Container。虽然可以使用 Docker 构建 Container，但我们推荐使用 [Podman](https://podman.io/docs/installation)，因为用 Podman 为特定架构构建 Container 更加简单。

1. 获取所需 Container 镜像的源文件，例如使用 git。  

   ```routeros
   git clone https://github.com/pi-hole/docker-pi-hole.git
   cd docker-pi-hole
   ```

2. 指定 Dockerfile 或 Containerfile 以及目标架构，构建 Container 镜像。  

   ```routeros
   #For ARM64
   podman build --platform linux/arm64 --tag pihole -f ./src/Dockerfile

   #For ARM
   podman build --platform linux/arm --tag pihole -f ./src/Dockerfile

   #For AMD64
   podman build --platform linux/amd64 --tag pihole -f ./src/Dockerfile
   ```

3. 将 Container 镜像保存为归档文件。  

   ```routeros
   podman save pihole > pihole.tar
   ```

4. 将归档文件上传到 RouterOS 设备，例如。  

   ```routeros
   rsync -av pihole.tar admin@192.168.88.1:/data/disk1/
   ```

   :::tip
   也可以使用 Winbox 上传文件！
   :::
5. 使用已上传的容器镜像归档文件，在 RouterOS 设备上创建 Container。  

   ```routeros
   /container/add file=disk1/pihole.tar interface=veth1 root-dir=disk1/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlist=ENV_PIHOLE name=pihole
   ```

##### 替代方案：使用 Docker 构建 Container 镜像 {#alternative-using-docker-to-build-container-images}

要使用 Dockerfile 构建自己的 docker 软件包，需要安装 docker，以及 buildx 或其他构建工具。

安装完成后，检查是否可以使用额外的架构：

```bash
docker buildx ls
```

应返回：

```bash
NAME/NODE DRIVER/ENDPOINT STATUS  PLATFORMS
default * docker
  default default         running linux/amd64, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/arm/v7, linux/arm/v6
```

如果没有，请安装额外的架构：

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

拉取或创建包含 Dockerfile 的项目并构建，导出镜像（按需调整 --platform）：

```bash
git clone https://github.com/pi-hole/docker-pi-hole.git
cd docker-pi-hole
docker buildx build  --no-cache --platform arm64 --output=type=docker -t pihole .
docker save pihole > pihole.tar
```

将 *pihole.tar* 上传到 RouterOS 设备。

Linux 系统上的镜像和对象可以被 `pruned`。

从 tar 镜像创建 Container。

```ros
/container/add file=pihole.tar interface=veth1 mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlist=ENV_PIHOLE name=pihole
```

### 网络示例 {#networking-examples}

#### 带 NAT 的网桥 {#bridge-with-nat}

在此网络配置中，所有 Container 都使用同一个 veth 接口，彼此通信不受任何防火墙限制，但你需要转发端口，才能访问 Container 的端口。

例如，数据库 Container 需要与 Web 应用 Container 通信；Web 应用需要将端口 `80` 暴露给外部网络，而数据库 Container 则无需向外部网络暴露任何端口。

- 网络配置：  

  ```routeros
  /interface/veth/add name=veth1 address=172.17.0.2/24 gateway=172.17.0.1
  /interface/bridge/add name=containers
  /ip/address/add address=172.17.0.1/24 interface=containers
  /interface/bridge/port/add bridge=containers interface=veth1
  /ip/firewall/nat
  add chain=srcnat action=masquerade src-address=172.17.0.0/24
  add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=80 protocol=tcp to-addresses=172.17.0.2 to-ports=80
  ```

- 数据库 Container 配置：  

  ```routeros
  /container/envs/add list=ENV_POSTGRES key=POSTGRES_DB value="webapp"
  /container/envs/add list=ENV_POSTGRES key=POSTGRES_PASSWORD value="<changeme>"
  /container/envs/add list=ENV_POSTGRES key=POSTGRES_USER value="webapp"
  /container/envs/add list=ENV_POSTGRES key=PGDATA value="/var/lib/postgresql/data/pgdata"
  /container/envs/add list=ENV_POSTGRES key=POSTGRES_INITDB_ARGS value="--encoding='UTF8' --lc-collate='C' --lc-ctype='C'"
  /container/mounts/add list=MOUNT_POSTGRES src=disk1/volumes/postgres/data dst=/var/lib/postgresql/data
  /container/add remote-image=postgres:15 interface=veth1 root-dir=disk1/images/postgres mountlists=MOUNT_POSTGRES envlist=ENV_POSTGRES name=postgres start-on-boot=yes logging=yes
  ```

- webapp Container 配置：  

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth1 root-dir=disk1/images/pgadmin name=pgadmin start-on-boot=yes logging=yes
  ```

在此示例中，`pgadmin` 的 80 端口对所有人可访问，但 `postgres` 的 5432 端口并非对所有人可访问；只能通过作为 `127.0.0.1` 的 `pgadmin`，或通过以 `172.17.0.2` 运行 Container 的 RouterOS 设备访问。

#### 隔离 Container {#isolated-containers}

在此网络设置中，你有多个 Container，需要确保其中一些可以在不受防火墙限制的情况下通信，而另一些则要与其他 Container 隔离。例如，你可能想创建两个数据库 Container 并将它们隔离。

- 网络配置。  

  ```routeros
  /interface/veth/add name=veth1 address=172.17.0.2/24 gateway=172.17.0.1
  /interface/veth/add name=veth2 address=172.18.0.2/24 gateway=172.18.0.1
  /interface/bridge/add name=containers1
  /interface/bridge/add name=containers2
  /ip/address/add address=172.17.0.1/24 interface=containers1
  /ip/address/add address=172.18.0.1/24 interface=containers2
  /interface/bridge/port/add bridge=containers1 interface=veth1
  /interface/bridge/port/add bridge=containers2 interface=veth2
  /ip/firewall/nat
  add chain=srcnat action=masquerade src-address=172.17.0.0/24
  add chain=srcnat action=masquerade src-address=172.18.0.0/24
  add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=81 protocol=tcp to-addresses=172.17.0.2 to-ports=80
  add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=82 protocol=tcp to-addresses=172.18.0.2 to-ports=80
  ```

- 第一个和第二个数据库 Container 配置。  

  ```routeros
  /container/envs/add list=ENV_POSTGRES1 key=POSTGRES_DB value="webapp1"
  /container/envs/add list=ENV_POSTGRES1 key=POSTGRES_PASSWORD value="<changeme>"
  /container/envs/add list=ENV_POSTGRES1 key=POSTGRES_USER value="webapp1"
  /container/envs/add list=ENV_POSTGRES1 key=PGDATA value="/var/lib/postgresql/data/pgdata"
  /container/envs/add list=ENV_POSTGRES1 key=POSTGRES_INITDB_ARGS value="--encoding='UTF8' --lc-collate='C' --lc-ctype='C'"
  /container/mounts/add list=MOUNT_POSTGRES1 src=disk1/volumes/postgres1/data dst=/var/lib/postgresql/data
  /container/add remote-image=postgres:15 interface=veth1 root-dir=disk1/images/postgres1 mountlists=MOUNT_POSTGRES1 envlist=ENV_POSTGRES1 name=postgres1 start-on-boot=yes logging=yes
  ```

  ```routeros
  /container/envs/add list=ENV_POSTGRES2 key=POSTGRES_DB value="webapp2"
  /container/envs/add list=ENV_POSTGRES2 key=POSTGRES_PASSWORD value="<changeme>"
  /container/envs/add list=ENV_POSTGRES2 key=POSTGRES_USER value="webapp2"
  /container/envs/add list=ENV_POSTGRES2 key=PGDATA value="/var/lib/postgresql/data/pgdata"
  /container/envs/add list=ENV_POSTGRES2 key=POSTGRES_INITDB_ARGS value="--encoding='UTF8' --lc-collate='C' --lc-ctype='C'"
  /container/mounts/add list=MOUNT_POSTGRES2 src=disk1/volumes/postgres2/data dst=/var/lib/postgresql/data
  /container/add remote-image=postgres:15 interface=veth2 root-dir=disk1/images/postgres2 mountlists=MOUNT_POSTGRES2 envlist=ENV_POSTGRES2 name=postgres2 start-on-boot=yes logging=yes
  ```

- 第一个和第二个 webapp Container 配置。  

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth1 root-dir=disk1/images/pgadmin1 name=pgadmin1 start-on-boot=yes logging=yes
  ```

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth2 root-dir=disk1/images/pgadmin2 name=pgadmin2 start-on-boot=yes logging=yes
  ```

在此示例中，`pgadmin1` 可以访问 `postgres1`，但无法访问 `postgres2`。同样，`pgadmin2` 可以访问 `postgres2`，但无法访问 `postgres1`。

#### Layer2 网络中的 Container {#container-in-layer2-network}

在此网络配置中，你的 Container 直接接入 Layer2 网络，并与其他物理网络设备共处该网络。此网络配置等同于 Docker 等其他 Container 引擎上的“host”网络模式。

:::danger
在此网络配置中，Container 的所有端口均被暴露。这被视为不安全，但会略微提升 Container 的网络性能。
:::

- 网络配置。  

  ```routeros
  /interface/veth/add name=veth1 address=192.168.88.2/24 gateway=192.168.88.1
  /interface/bridge/port/add bridge=bridge interface=veth1
  ```

- 如果 RouterOS 设备在同一端口上运行了服务，需要禁用这些服务。  

  ```routeros
  /ip/service/disable [find where name=www]
  ```

- webapp 配置。  

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth1 root-dir=disk1/images/pgadmin name=pgadmin start-on-boot=yes logging=yes
  ```

在此示例中，`pgadmin` Container 不需要端口转发，但 Container 正在使用的所有其他端口现在都可被同一 Layer2 网络中的其他设备访问。仅当应用要求 Container 在同一 Layer2 网络中拥有 IP 地址时才应使用此类设置，例如使用广播流量进行服务发现的应用（在大多数情况下，此类需求仍可通过使用 NAT 来绕过）。

### Container 的 IPv4 和 IPv6 {#ipv4-and-ipv6-for-container}

在此网络设置中，Container 将能够通过 IPv4 和 IPv6 进行通信。该解决方案基于 [带 NAT 的网桥](/docs/containers#bridge-with-nat) 网络设置。

- 网络配置。  

  ```routeros
  /ip/address
  add address=172.17.0.1/24 interface=containers
  /ip/firewall/nat
  add action=masquerade chain=srcnat src-address=172.17.0.0/24
  add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=80 protocol=tcp to-addresses=172.17.0.2 to-ports=80
  /ipv6/address
  add address=fd8d:5ad2:24:2::1 interface=containers
  /ipv6/firewall/nat
  add action=masquerade chain=srcnat src-address=fd8d:5ad2:24:2::/64
  add action=dst-nat chain=dstnat dst-address=fd8d:5ad2:24:2::1 dst-port=80 protocol=tcp to-addresses=fd8d:5ad2:24:2::2 to-ports=80
  /interface/veth
  add address=172.17.0.2/24,fd8d:5ad2:24:2::2/64 gateway=172.17.0.1 gateway6=fd8d:5ad2:24:2::1 name=veth1
  /interface/bridge/port/add bridge=containers interface=veth1
  ```

- webapp Container 配置。

  ```routeros
  /container/add remote-image=nginx interface=veth1 root-dir=disk1/images/nginx name=nginx start-on-boot=yes logging=yes
  ```

## Healthcheck

从 RouterOS 7.23 开始，RouterOS 已支持健康检查（healthcheck）。
健康检查是一种机制，用于帮助确认 Container 内的应用是否正常运行。

健康检查依赖标准退出码。用于健康检查的命令在应用健康时应返回 0，在应用不健康时应返回非零退出码。

在大多数情况下，对于运行 Web 界面的 Container，只需向 localhost 发送一个简单的 HTTP GET 请求，即可确认应用是否正常响应。

| Property | Description |
| :-- | :-- |
| **healthcheck-cmd** (*string*；*默认*：)| 用于健康检查的命令 |
| **healthcheck-interval** (*time*；*默认*：00:00:30)| 时间间隔，格式为 HH:MM:SS |
| **healthcheck-retries** (*int*；*默认*：3)| 检查失败时，在 Container 应用被判定为不健康之前重试的次数|
| **healthcheck-start-interval** (*time*；*默认*：00:00:05)| 启动期内各次健康检查之间的时间 |
| **healthcheck-start-period** (*time*；*默认*：00:00:00) | 为 Container 启动预留的时间。启动期内的任何失败都不会计入重试次数|
| **healthcheck-status** (*string*)| Container 当前的健康状况。同时显示 Container 内应用的当前状态和探测输出|
| **healthcheck-timeout** (*time*；*默认*：00:00:30)| 如果健康检查探测耗时超过指定时间，该次检查将被计为失败 |

### 健康检查示例 {#healthcheck-example}

本示例将搭建一个 HomeAssistant Container，并为其配置一个简单的健康检查。

有关搭建 HomeAssistant Container 的指南，请参阅 [HomeAssistant 设置指南](/docs/containers/user-guides/container-homeassistant)

要设置 E-mail 工具，请参阅我们的 [E-mail 文档页面](/docs/system-information-and-utilities/e-mail)

1. 检查 Container 名称

    ```ros
    [admin@ROSE] > container print 
    Flags: S - STOPPED, R - RUNNING
    Columns: NAME, ROOT-DIR, INTERFACE, MEMORY-CURRENT, CPU-USAGE, CONTAINER-SIZE, DATA-SIZE, TAG
    #   NAME                ROOT-DIR                                        INTERFACE                MEMORY-CURRENT  CPU-USAGE  CONTAINER-SIZE  DATA-SIZE  TAG                                                                   
    1 S home-assistant  /nvme1/apps/home-assistant/home-assistant_root  veth-home-assistant                          0  2201.9MiB       471.9KiB   docker.io/homeassistant/home-assistant:latest
    ```

2. Container 创建完成后，我们可以通过设置 healthcheck 命令为其启用 healthcheck 功能。对于此特定 Container，我们可以增大 healthcheck-interval，并指定 start-period，因为 HomeAssistant 是一个资源占用较大的 Container，在某些设备上启动可能较慢。

    ```ros
    /container/set home-assistant healthcheck-cmd="curl -f http://localhost:8123" healthcheck-interval="00:01:00" healthcheck-start-period="00:02:00"
    ```

    如果操作成功且 Container 启动，应看到 Container 以“Healthy”状态运行。
    此外，healthcheck-status 字段会填入 Container 的当前状态以及 curl 命令的输出。

    ```ros
    [admin@ROSE] > container print proplist=name,healthcheck-status
    Flags: S - STOPPED, R - RUNNING, H - HEALTHY
    Columns: NAME, HEALTHCHECK-STATUS
    #   NAME                HEALTHCHECK-STATUS                                                                           
    
     H home-assistant  good, output:   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                                              Dload  Upload   Total   Spent    Left  Speed     
    ```

作为额外步骤，你可以创建一个脚本，用于轮询 Container 状态，并在 healthcheck 失败时向你的电子邮件发送通知，同时添加一个调度器来定期运行该脚本。

1. 创建脚本：

    ```ros
    /system script
    add name=unhealthy-container-alert source="
    :global lastState\
        \n:local currentState \"\"\
        \n:local msg \"\"\
        \n:foreach i in=[/container find where unhealthy] do={\
        \n:local name [/container get \$i name]\
        \n:set currentState (\$currentState . \$name . \";\")\
        \n}\
        \n:if ([:len \$currentState] = 0) do={\
        \n:set lastState \"\"\
        \n} else={\
        \n:if (\$currentState != \$lastState) do={\
        \n:set lastState \$currentState\
        \n:foreach i in=[/container find where unhealthy] do={\
        \n:local name [/container get \$i name]\
        \n:set msg (\$msg . \$name . \" is UNHEALTHY\\n\")\
        \n}\
        \n/tool e-mail send to=\"admin@example.com\" subject=\"Unhealthy container(s)\" body=\$msg\
        \n}\
        \n}"
    ```

    :::warning
    确保将 admin@example.com 替换为你的电子邮件地址。
    :::

2. 创建调度器：

    ```ros
    /system scheduler
    add interval=2m name=container-healthcheck-alert on-event="/system/script/run unhealthy-container-alert"
    ```

## 提示与技巧 {#tips-and-tricks}

- Container 会占用大量磁盘空间。强烈建议使用 USB/SATA、NVMe 连接的存储介质。对于带 USB 端口的设备，可将 USB 转 SATA 适配器与 2.5 英寸硬盘配合使用，以获得额外存储空间和更快的文件操作速度。
- 可通过以下方式限制 RAM 使用量：

```ros
/container/config/set memory-high=200M
```

这会软限制 RAM 使用量：如果 RAM 使用量超过 high 边界，cgroup 的进程会被限流，并承受较大的回收压力。

- 要在路由器重启后启动 Container，请使用 start-on-boot 选项（从 7.6beta6 开始）：

  ```ros
  /container/print
    0 name="2e679415-2edd-4300-8fab-a779ec267058" tag="test_arm64:latest" os="linux" arch="arm" interface=veth2 
      root-dir=disk1/alpine mountlists="" dns="" logging=yes start-on-boot=yes status=running 

  /container/set 0 start-on-boot=yes
  ```

- It is possible to get to a **running** container shell:

  ```ros
  /container/shell 0
  ```

- 可以设置 Container 超时时间（以秒为单位），否则它会无限期保持打开：

  ```ros
  /container/shell 0 timeout=120
  ```

- 启用日志记录以获取 Container 的输出：

  ```ros
  /container/set 0 logging=yes
  ```

- 某些 Container 需要额外权限才能正常运行：  

  ```routeros
  /container/set 0 user=0:0
  ```

- 可以在 Container 内以指定用户执行命令，而无需调用 `/bin/sh`：  

  ```routeros
  /container/shell nextcloud user=www-data cmd="php /var/www/html/cron.php" no-sh
  ```

- 从 7.11beta5 版本开始，可添加多个地址和 ipv6 地址：

  ```ros
  /interface/veth/add address=172.17.0.3/16,fd8d:5ad2:24:2::2/64 gateway=172.17.0.1 gateway6=fd8d:5ad2:24:2::1
  ```

- Container 中正在运行的 /dev/ 节点：

  ```shell
  /dev/full	/dev/null	/dev/random		/dev/tty	/dev/urandom	/dev/zero	/dev/console	/dev/net/tun	/dev/kvm	/dev/fuse
  ```

- 使用 `Devices` 参数，可以允许将串行终端暴露给 Container。

```ros
/container/set your-container devices=serial0:""
```

:::info
要允许 Container 使用串口控制台端口，必须先释放 RouterOS 在 `/system/console` 下占用的串口控制台。
:::
