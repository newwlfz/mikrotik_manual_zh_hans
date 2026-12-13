---
title: "Container"
description: 'This page documents MikroTik RouterOS container support, covering configuration, virtual interfaces, storage, and security considerations. It details properties like restart intervals, DNS settings, CPU allocation, and memory limits for running containerized services while warning of security risks.'
tags:
  - 'container'
  - 'security'
source: https://manual.mikrotik.com/docs/7.24/containers
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T05:17:48.459Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

#### Option A: Get an image from an external library

Set registry-url (for downloading containers from the Docker registry)  and set extract directory (tmpdir) to the attached USB media:

```ros
/container/config/set registry-url=https://registry-1.docker.io tmpdir=disk1/tmp
```

pull an image:

```ros
/container/add remote-image=pihole/pihole interface=veth1 root-dir=disk1/images/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlist=ENV_PIHOLE name=pihole
```

The image will be automatically pulled and extracted to root-dir. Status can be checked by using

```ros
/container/print
```

#### Option B: Import image from PC

You can use your PC running either Docker or Podman to download your required container image and save it to an archive. We recommend using [Podman](https://podman.io/docs/installation) since it is easier to build and download containers for specific architectures using Podman.

1. Download your required image based on the architecture of your RouterOS device.  

   ```routeros
   #For ARM64
   podman pull --arch=arm64 docker.io/pihole/pihole

   #For ARM
   podman pull --arch=arm docker.io/pihole/pihole

   #For AMD64
   podman pull --arch=amd64 docker.io/pihole/pihole
   ```

2. Save the container image to an archive.  

   ```routeros
   podman save pihole > pihole.tar
   ```

3. Upload the archive to your RouterOS device, for example:  

   ```routeros
   rsync -av pihole.tar admin@192.168.88.1:/data/disk1/
   ```

   :::tip
   You can also use Winbox to upload files!
   :::
4. Create a Container on your RouterOS device using the uploaded container image archive file.  

   ```routeros
   /container/add file=disk1/pihole.tar interface=veth1 root-dir=disk1/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlist=ENV_PIHOLE name=pihole
   ```

#### Option C: Build an image on PC

You can build your own Containers and use them on your RouterOS device. While you can build Containers using Docker, we recommend using [Podman](https://podman.io/docs/installation) since it is easier to build Containers for a specific architecture using Podman.

1. Get source files for your required Container image, for example by using git.  

   ```routeros
   git clone https://github.com/pi-hole/docker-pi-hole.git
   cd docker-pi-hole
   ```

2. Build the Container image by specifying the Dockerfile or Containerfile and the target architecture.  

   ```routeros
   #For ARM64
   podman build --platform linux/arm64 --tag pihole -f ./src/Dockerfile

   #For ARM
   podman build --platform linux/arm --tag pihole -f ./src/Dockerfile

   #For AMD64
   podman build --platform linux/amd64 --tag pihole -f ./src/Dockerfile
   ```

3. Save the container image to an archive.  

   ```routeros
   podman save pihole > pihole.tar
   ```

4. Upload the archive to your RouterOS device, for example.  

   ```routeros
   rsync -av pihole.tar admin@192.168.88.1:/data/disk1/
   ```

   :::tip
   You can also use Winbox to upload files!
   :::
5. Create a Container on your RouterOS device using the uploaded container image archive file.  

   ```routeros
   /container/add file=disk1/pihole.tar interface=veth1 root-dir=disk1/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlist=ENV_PIHOLE name=pihole
   ```

##### Alternative: Using Docker to build Container images

To use Dockerfile and make your own docker package - docker needs to be installed as well as buildx or another builder toolkit.

After installation check if extra architectures are available:

```bash
docker buildx ls
```

should return:

```bash
NAME/NODE DRIVER/ENDPOINT STATUS  PLATFORMS
default * docker
  default default         running linux/amd64, linux/arm64, linux/riscv64, linux/ppc64le, linux/s390x, linux/386, linux/arm/v7, linux/arm/v6
```

If not - install extra architectures:

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Pull or create your project with Dockerfile included  and build, extract image (adjust --platform if needed):

```bash
git clone https://github.com/pi-hole/docker-pi-hole.git
cd docker-pi-hole
docker buildx build  --no-cache --platform arm64 --output=type=docker -t pihole .
docker save pihole > pihole.tar
```

Upload *pihole.tar* to your RouterOS device.

Images and objects on the Linux system can be `pruned`

Create a container from the tar image

```ros
/container/add file=pihole.tar interface=veth1 mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlist=ENV_PIHOLE name=pihole
```

### Networking examples

#### Bridge with NAT

In this networking setup, all Containers use the same veth interface and communicate with each other without any Firewall restrictions, but you need to forward ports in order to allow access to a Container's port.

For example, a database Container needs to communicate with a web application Container; the web application needs the port `80` to be exposed to the world, but the database Container does not need any ports to be exposed to the world.

- The network configuration:  

  ```routeros
  /interface/veth/add name=veth1 address=172.17.0.2/24 gateway=172.17.0.1
  /interface/bridge/add name=containers
  /ip/address/add address=172.17.0.1/24 interface=containers
  /interface/bridge/port/add bridge=containers interface=veth1
  /ip/firewall/nat
  add chain=srcnat action=masquerade src-address=172.17.0.0/24
  add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=80 protocol=tcp to-addresses=172.17.0.2 to-ports=80
  ```

- The database Container configuration:  

  ```routeros
  /container/envs/add list=ENV_POSTGRES key=POSTGRES_DB value="webapp"
  /container/envs/add list=ENV_POSTGRES key=POSTGRES_PASSWORD value="<changeme>"
  /container/envs/add list=ENV_POSTGRES key=POSTGRES_USER value="webapp"
  /container/envs/add list=ENV_POSTGRES key=PGDATA value="/var/lib/postgresql/data/pgdata"
  /container/envs/add list=ENV_POSTGRES key=POSTGRES_INITDB_ARGS value="--encoding='UTF8' --lc-collate='C' --lc-ctype='C'"
  /container/mounts/add list=MOUNT_POSTGRES src=disk1/volumes/postgres/data dst=/var/lib/postgresql/data
  /container/add remote-image=postgres:15 interface=veth1 root-dir=disk1/images/postgres mountlists=MOUNT_POSTGRES envlist=ENV_POSTGRES name=postgres start-on-boot=yes logging=yes
  ```

- The webapp Container configuration:  

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth1 root-dir=disk1/images/pgadmin name=pgadmin start-on-boot=yes logging=yes
  ```

In this example, the `pgadmin` port 80 is accessible to everyone, but the `postgres` port 5432 is not accessible to everyone; it can only be accessed through either `pgadmin` as `127.0.0.1` or through the RouterOS device running the Container as `172.17.0.2`.

#### Isolated Containers

In this networking setup, you have multiple Containers and you want to make sure that some of them can communicate without Firewall restrictions, but some need to be isolated from other Containers. For example, you might want to create two database Containers and isolate them.

- The network configuration.  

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

- The first and second database container configurations.  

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

- The first and second webapp container configurations.  

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth1 root-dir=disk1/images/pgadmin1 name=pgadmin1 start-on-boot=yes logging=yes
  ```

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth2 root-dir=disk1/images/pgadmin2 name=pgadmin2 start-on-boot=yes logging=yes
  ```

In this example, `pgadmin1` is able to reach `postgres1`, but is not able to reach `postgres2`. Similarly, `pgadmin2` is able to reach `postgres2`, but is not able to reach `postgres1`.

#### Container in Layer2 network

In this networking setup, your Container is directly attached to a Layer2 network with other physical network devices. This networking setup is equivalent to "host" networking mode on other Container engines such as Docker.

:::danger
In this networking setup, all the ports on your Container are exposed. This is considered insecure, but does slightly improve the Container's networking performance.
:::

- The networking configuration.  

  ```routeros
  /interface/veth/add name=veth1 address=192.168.88.2/24 gateway=192.168.88.1
  /interface/bridge/port/add bridge=bridge interface=veth1
  ```

- In case your RouterOS device has services running on the same port, you need to disable them.  

  ```routeros
  /ip/service/disable [find where name=www]
  ```

- The webapp configuration.  

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth1 root-dir=disk1/images/pgadmin name=pgadmin start-on-boot=yes logging=yes
  ```

In this example, `pgadmin` Container does not need port forwarding, but all other ports that the Container is using are now accessible to others on the same Layer2 network. This type of setup should only be used when your application requires that the Container has an IP address in the same Layer2 network such as applications that use broadcast traffic for service discovery (in most cases such requirements can still be bypassed by using NAT).

### IPv4 and IPv6 for Container

In this networking setup your Container will be able to communicate over IPv4 and IPv6. The solution is based on the [Bridge with NAT](/docs/containers#bridge-with-nat) networking setup.

- The network configuration.  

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

- The webapp container configuration.

  ```routeros
  /container/add remote-image=nginx interface=veth1 root-dir=disk1/images/nginx name=nginx start-on-boot=yes logging=yes
  ```

## Healthcheck

Starting RouterOS 7.23 healthcheck support has been implemented in RouterOS.
Healthcheck is a mechanism that helps verify that the application within the container is running correctly.

Healthchecks rely on standard exit codes. The command used for the healthcheck should return 0 when the application is healthy and a non-zero exit code when it is unhealthy.

In most cases, on containers running a web interface, a simple HTTP GET request to localhost is enough to verify if the application is responding properly.

| Property | Description |
| :-- | :-- |
| **healthcheck-cmd** (*string*; *Default*:)| command used for healthcheck |
| **healthcheck-interval** (*time*; *Default*: 00:00:30)| time interval in format HH:MM:SS |
| **healthcheck-retries** (*int*; *Default*: 3)| in the case of a failed check - number of retries before container application is considered unhealthy|
| **healthcheck-start-interval** (*time*; *Default*: 00:00:05)| time between healthchecks in the start period |
| **healthcheck-start-period** (*time*; *Default*: 00:00:00) | provides time for the container to start. any failures within the start period will not be added to the retries counter|
| **healthcheck-status** (*string*)| current health status of container. displays the current status of the application within the container as well as the output from the probe|
| **healthcheck-timeout** (*time*; *Default*: 00:00:30)| if healthcheck probing takes longer than the specified period, the check will count as a fail |

### Healthcheck example

For this example we will be setting up a HomeAssistant container and set up a simple healthcheck on it.

For a guide on setting up a HomeAssistant container, please refer to our [HomeAssistant setup guide](/docs/containers/user-guides/container-homeassistant)

To set up the E-mail tool. Please refer to our [E-mail documentation page](/docs/system-information-and-utilities/e-mail)

1. Check your container name

    ```ros
    [admin@ROSE] > container print 
    Flags: S - STOPPED, R - RUNNING
    Columns: NAME, ROOT-DIR, INTERFACE, MEMORY-CURRENT, CPU-USAGE, CONTAINER-SIZE, DATA-SIZE, TAG
    #   NAME                ROOT-DIR                                        INTERFACE                MEMORY-CURRENT  CPU-USAGE  CONTAINER-SIZE  DATA-SIZE  TAG                                                                   
    1 S home-assistant  /nvme1/apps/home-assistant/home-assistant_root  veth-home-assistant                          0  2201.9MiB       471.9KiB   docker.io/homeassistant/home-assistant:latest
    ```

2. After a container has been created, we can enable healthcheck on it by setting the healthcheck command. For this specific container. We can increase the healthcheck-interval as well as specify a start-period as HomeAssistant is a heavy container and may start slower on some devices.

    ```ros
    /container/set home-assistant healthcheck-cmd="curl -f http://localhost:8123" healthcheck-interval="00:01:00" healthcheck-start-period="00:02:00"
    ```

    If successful and the container starts - you should see the container running with the "Healthy" status.
    Additionally, the healthcheck-status field is populated with the current status of the container as well as the output from the curl command.

    ```ros
    [admin@ROSE] > container print proplist=name,healthcheck-status
    Flags: S - STOPPED, R - RUNNING, H - HEALTHY
    Columns: NAME, HEALTHCHECK-STATUS
    #   NAME                HEALTHCHECK-STATUS                                                                           
    
     H home-assistant  good, output:   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                                              Dload  Upload   Total   Spent    Left  Speed     
    ```

As an extra step, you can create a script that polls the container status and sends a notification to your e-mail if healthcheck fails and add a scheduler to run the script regularly.

1. Create the script:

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
    Make sure to replace admin@example.com with your email.
    :::

2. Create the scheduler:

    ```ros
    /system scheduler
    add interval=2m name=container-healthcheck-alert on-event="/system/script/run unhealthy-container-alert"
    ```

## Tips and tricks

- Containers use up a lot of disk space. USB/SATA, NVMe attached media is highly recommended. For devices with USB ports - USB to SATA adapters can be used with 2.5" drives - for extra storage and faster file operations.
- RAM usage can be limited by using:

```ros
/container/config/set memory-high=200M
```

this will soft limit RAM usage - if RAM usage goes over the high boundary, the processes of the cgroup are throttled and put under heavy reclaim pressure.

- For starting containers after a router reboot use the start-on-boot option (starting from 7.6beta6):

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

- It's possible to set the container timeout in seconds, otherwise it will stay open indefinitely:

  ```ros
  /container/shell 0 timeout=120
  ```

- Enable logging to get output from the container:

  ```ros
  /container/set 0 logging=yes
  ```

- Some containers will require additional privileges in order to be able to run properly:  

  ```routeros
  /container/set 0 user=0:0
  ```

- You can execute commands inside a Container with a specific user and without invoking `/bin/sh`:  

  ```routeros
  /container/shell nextcloud user=www-data cmd="php /var/www/html/cron.php" no-sh
  ```

- Starting from version 7.11beta5 multiple addresses and ipv6 addresses can be added:

  ```ros
  /interface/veth/add address=172.17.0.3/16,fd8d:5ad2:24:2::2/64 gateway=172.17.0.1 gateway6=fd8d:5ad2:24:2::1
  ```

- Active running /dev/ nodes to container:

  ```shell
  /dev/full	/dev/null	/dev/random		/dev/tty	/dev/urandom	/dev/zero	/dev/console	/dev/net/tun	/dev/kvm	/dev/fuse
  ```

- Using the `Devices` parameter, it is possible to allow the serial terminal to be exposed to the container.

```ros
/container/set your-container devices=serial0:""
```

:::info
To allow the container to use the serial console port, you must first free the serial console used by RouterOS under `/system/console`
:::
