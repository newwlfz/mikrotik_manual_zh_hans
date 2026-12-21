---
sidebar_key: "containers"
title: "Container"
description: "本页介绍 MikroTik RouterOS 的 Container 支持，涵盖配置、虚拟接口、存储和安全注意事项。文中详细说明 restart intervals、DNS 设置、CPU 分配和内存限制等属性，用于运行容器化服务，同时提示相关安全风险。"
tags:
  - 'container'
  - 'security'
source: https://manual.mikrotik.com/docs/containers
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

本节介绍 RouterOS 的 Container 支持，涵盖 Container 配置、虚拟以太网接口、存储和应用示例。可通过本节在 RouterOS 设备上运行受支持的容器化服务。

<DocCardList />

**所需软件包：** `container`

Container 是 MikroTik 对 Linux 容器的实现，允许用户在 RouterOS 内运行容器化环境。Container 兼容来自 Docker Hub、GCR、Quay 或其他提供商的镜像，以及在其它设备上构建的镜像，并使用这些提供商支持的相同格式。尽管 RouterOS 使用的语法与 Docker 不同，但仍能实现类似功能。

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

在添加第一个 Container 之前：

1. 安装 `container` 软件包，请参阅[安装软件包](/docs/getting-started/installation-and-upgrade/packages#install-a-package-from-the-router)。
2. 在 Device-mode 中启用 Container，该选项默认处于关闭状态：

   ```routeros
   /system/device-mode/update container=yes
   ```

3. 在 5 分钟内，通过按下 reset 或 mode 按钮确认更改，或者关闭电源再重新打开；在 CHR 上，停止并启动虚拟机。常规重启会取消该更改。确认后，路由器将重启并启用 Container。详情请参阅 [Device-mode](/docs/system-information-and-utilities/device-mode)。

:::danger

- 建议使用支持至少 100MB/s 顺序读写速度和 10K 随机 iops 的外部磁盘。使用较慢的磁盘时，Container 解压时间可能会变长。
- 对于搭载 EN7562CT CPU 的设备（如 hEX Refresh），仅支持 [arm32v5](https://hub.docker.com/u/arm32v5) Container 镜像，这意味着可运行的 Container 数量有限。
:::

## 示例 {#examples}

### 运行 Pi-hole {#running-pi-hole}

#### 前提条件 {#prerequisites}

   1. 已安装 **container 软件包**的 RouterOS 设备 - [如何安装软件包](/docs/getting-started/installation-and-upgrade/packages)
    2. 需要物理接触设备以启用 container 模式（步骤 1）
    3. 已连接的 HDD、SSD 或 USB 驱动器用于存储 - 使用 RouterOS 支持的文件系统格式化 - [如何格式化/管理磁盘](/docs/hardware/disks)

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
   以下配置相当于 Docker 等其他 Container 引擎中的“bridge”网络模式。也可以创建相当于“host”的配置。

   **重要：** 一个 veth 接口可供多个 Container 使用。可以创建多个 veth 接口，为不同的 Container 创建隔离网络（参见 Isolated Containers）。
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
   /container/add remote-image=pihole/pihole interface=veth1 root-dir=disk1/images/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlists=ENV_PIHOLE name=pihole
   ```

   :::tip
   如果希望在 `/log/print` 中查看 Container 输出，则在创建 Container 时添加 `logging=yes`，root-dir 应指向外部驱动器。不建议将内部存储用于 Container。

   **重要：** 获取 Container 镜像有多种方式，如需其他方式，请参阅“Adding a Container image”章节。

   **重要：** 添加 Container 后将开始下载或解压，Container 本身在添加后不会启动，首次需要在下载/解压完成后手动启动。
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

    ```routeros
    /ip/firewall/nat
    add action=dst-nat chain=dstnat dst-address=192.168.88.1 dst-port=80 protocol=tcp to-addresses=172.17.0.2 to-ports=80
    ```

13. 在浏览器中访问 `http://192.168.88.1/admin/`，应能打开 Pi-hole 的 Web 管理面板。
14. 要在设备上使用 Pi-hole，还需将 DNS 转发到该 Container（将 UDP 和 TCP 端口 53 转发到 `172.17.0.2`），或将设备 DNS 服务器设置为该 Container 的地址。

### 添加 Container 镜像 {#adding-a-container-image}

有多种方法可以在 RouterOS 设备上运行 Container 镜像。

#### 选项 A：从外部库获取镜像 {#option-a-get-an-image-from-an-external-library}

设置 registry-url（用于从 Docker registry 下载 Container），并将解压目录（tmpdir）设置为已连接的 USB 存储设备：

```routeros
/container/config/set registry-url=https://registry-1.docker.io tmpdir=disk1/tmp
```

拉取镜像：

```routeros
/container/add remote-image=pihole/pihole interface=veth1 root-dir=disk1/images/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlists=ENV_PIHOLE name=pihole
```

镜像将自动拉取并解压到 root-dir。可通过以下方式检查状态

```routeros
/container/print
```

#### 选项 B：从 PC 导入镜像 {#option-b-import-image-from-pc}

可使用运行 Docker 或 Podman 的 PC 下载所需的 Container 镜像，并将其保存到归档文件中。推荐使用 [Podman](https://podman.io/docs/installation)，因为使用 Podman 为特定架构构建和下载 Container 更为简便。

1. 根据 RouterOS 设备的架构下载所需的镜像。  

   ```bash
   #适用于 ARM64
   podman pull --arch=arm64 docker.io/pihole/pihole

   #适用于 ARM
   podman pull --arch=arm docker.io/pihole/pihole

   #适用于 AMD64
   podman pull --arch=amd64 docker.io/pihole/pihole
   ```

2. 将 Container 镜像保存到归档文件。  

   ```bash
   podman save pihole > pihole.tar
   ```

3. 将归档文件上传到 RouterOS 设备，例如：  

   ```bash
   scp pihole.tar admin@192.168.88.1:disk1/
   ```

   :::tip
   也可以使用 Winbox 上传文件！
   :::
4. 使用已上传的 Container 镜像归档文件，在 RouterOS 设备上创建 Container。  

   ```routeros
   /container/add file=disk1/pihole.tar interface=veth1 root-dir=disk1/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlists=ENV_PIHOLE name=pihole
   ```

#### 选项 C：在 PC 上构建镜像 {#option-c-build-an-image-on-pc}

你可以在 RouterOS 设备上构建并使用自己的 Container。虽然可以使用 Docker 构建 Container，但我们推荐使用 [Podman](https://podman.io/docs/installation)，因为用 Podman 为特定架构构建 Container 更加简单。

1. 获取所需 Container 镜像的源文件，例如使用 git。  

   ```bash
   git clone https://github.com/pi-hole/docker-pi-hole.git
   cd docker-pi-hole
   ```

2. 指定 Dockerfile 或 Containerfile 以及目标架构，构建 Container 镜像。  

   ```bash
   #适用于 ARM64
   podman build --platform linux/arm64 --tag pihole -f ./src/Dockerfile

   #适用于 ARM
   podman build --platform linux/arm --tag pihole -f ./src/Dockerfile

   #适用于 AMD64
   podman build --platform linux/amd64 --tag pihole -f ./src/Dockerfile
   ```

   使用较新的 Podman 版本。Pi-hole Dockerfile 使用 `ADD --link`，而 Podman 4.9（例如 Ubuntu 24.04 中的版本）会拒绝该用法：`ADD only supports the --chmod=<permissions> and the --chown=<uid:gid> flag`。构建成功时，最后会显示 `Successfully tagged localhost/pihole:latest`。

3. 将 Container 镜像保存到归档文件。如果构建失败，该命令会保存同名的旧镜像（例如在选项 B 中拉取的镜像），因此请先检查构建输出。  

   ```bash
   podman save pihole > pihole.tar
   ```

4. 将归档文件上传到 RouterOS 设备，例如。  

   ```bash
   scp pihole.tar admin@192.168.88.1:disk1/
   ```

   :::tip
   也可以使用 Winbox 上传文件！
   :::
5. 使用已上传的容器镜像归档文件，在 RouterOS 设备上创建 Container。  

   ```routeros
   /container/add file=disk1/pihole.tar interface=veth1 root-dir=disk1/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlists=ENV_PIHOLE name=pihole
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

获取项目及其 Dockerfile，构建镜像并保存为归档文件（必要时调整 `--platform`）。Pi-hole 的 Dockerfile 位于 `src` 文件夹中：

```bash
git clone https://github.com/pi-hole/docker-pi-hole.git
cd docker-pi-hole
docker buildx build --no-cache --platform arm64 --output=type=docker -t pihole -f src/Dockerfile src
docker save pihole > pihole.tar
```

将 `pihole.tar` 上传到 RouterOS 设备，例如上传到 `disk1/`。

Linux 系统上的镜像和对象可以被 `pruned`。

从 tar 镜像创建 Container。

```routeros
/container/add file=disk1/pihole.tar interface=veth1 root-dir=disk1/pihole mountlists=MOUNT_PIHOLE_PIHOLE,MOUNT_PIHOLE_DNSMASQD envlists=ENV_PIHOLE name=pihole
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
  /container/add remote-image=postgres:15 interface=veth1 root-dir=disk1/images/postgres mountlists=MOUNT_POSTGRES envlists=ENV_POSTGRES name=postgres start-on-boot=yes logging=yes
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

路由器在其两个 Container 子网之间进行路由，因此仅靠分离的网桥无法隔离 Container。丢弃子网之间的流量：

  ```routeros
  /ip/firewall/filter
  add chain=forward action=drop src-address=172.17.0.0/24 \
      dst-address=172.18.0.0/24 comment="isolate containers1 from containers2"
  add chain=forward action=drop src-address=172.18.0.0/24 \
      dst-address=172.17.0.0/24 comment="isolate containers2 from containers1"
  ```

  将这些规则放在任何接受这些子网之间转发流量的规则之前。

- 第一个和第二个数据库 Container 配置。  

  ```routeros
  /container/envs/add list=ENV_POSTGRES1 key=POSTGRES_DB value="webapp1"
  /container/envs/add list=ENV_POSTGRES1 key=POSTGRES_PASSWORD value="<changeme>"
  /container/envs/add list=ENV_POSTGRES1 key=POSTGRES_USER value="webapp1"
  /container/envs/add list=ENV_POSTGRES1 key=PGDATA value="/var/lib/postgresql/data/pgdata"
  /container/envs/add list=ENV_POSTGRES1 key=POSTGRES_INITDB_ARGS value="--encoding='UTF8' --lc-collate='C' --lc-ctype='C'"
  /container/mounts/add list=MOUNT_POSTGRES1 src=disk1/volumes/postgres1/data dst=/var/lib/postgresql/data
  /container/add remote-image=postgres:15 interface=veth1 root-dir=disk1/images/postgres1 mountlists=MOUNT_POSTGRES1 envlists=ENV_POSTGRES1 name=postgres1 start-on-boot=yes logging=yes
  ```

  ```routeros
  /container/envs/add list=ENV_POSTGRES2 key=POSTGRES_DB value="webapp2"
  /container/envs/add list=ENV_POSTGRES2 key=POSTGRES_PASSWORD value="<changeme>"
  /container/envs/add list=ENV_POSTGRES2 key=POSTGRES_USER value="webapp2"
  /container/envs/add list=ENV_POSTGRES2 key=PGDATA value="/var/lib/postgresql/data/pgdata"
  /container/envs/add list=ENV_POSTGRES2 key=POSTGRES_INITDB_ARGS value="--encoding='UTF8' --lc-collate='C' --lc-ctype='C'"
  /container/mounts/add list=MOUNT_POSTGRES2 src=disk1/volumes/postgres2/data dst=/var/lib/postgresql/data
  /container/add remote-image=postgres:15 interface=veth2 root-dir=disk1/images/postgres2 mountlists=MOUNT_POSTGRES2 envlists=ENV_POSTGRES2 name=postgres2 start-on-boot=yes logging=yes
  ```

- 第一个和第二个 webapp Container 配置。  

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth1 root-dir=disk1/images/pgadmin1 name=pgadmin1 start-on-boot=yes logging=yes
  ```

  ```routeros
  /container/add remote-image=dpage/pgadmin4 interface=veth2 root-dir=disk1/images/pgadmin2 name=pgadmin2 start-on-boot=yes logging=yes
  ```

配置 drop 规则后，`pgadmin1` 可以访问 `postgres1`，但无法访问 `postgres2`。同样，`pgadmin2` 可以访问 `postgres2`，但无法访问 `postgres1`。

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

在此网络配置中，Container 将能够通过 IPv4 和 IPv6 通信。该解决方案基于 Bridge 与 NAT 网络配置。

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

## Container 设置 {#container-settings}

Container 的所有属性、其状态标志以及只读值均可参阅 [`/container` CLI 参考](/docs/cli-reference/container)。所有 Container 的设置（registry、解压目录、全局内存限制）位于 [`/container/config`](/docs/cli-reference/container/config)，环境变量列表位于 [`/container/envs`](/docs/cli-reference/container/envs)，挂载列表位于 [`/container/mounts`](/docs/cli-reference/container/mounts)。

默认情况下，Container 使用路由器的 DNS 服务器（`/ip/dns`）。如果路由器没有 DNS 服务器，且 Container 未设置 `dns`，则该 Container 不会启动。

使用 `set` 更改正在运行的 Container 的设置（即使只更改其名称或注释）也会重启该 Container。

除 `add`、`set`、`start` 和 `stop` 之外，`/container` 菜单还提供以下命令：

- `shell` - 在运行中的 Container 内打开 shell。
- `run` - 启动 Container 并打开其 shell。
- `restart`、`kill` - 重启或终止运行中的 Container。
- `repull`、`update` - 重新下载并解压镜像。
- `save` - 将 Container 保存为镜像归档（参见“保存 Container”）。

## Registry

如果 `/container/config` 中未设置 `registry-url`，镜像将从 Docker Hub 下载（`assumed-registry-url: docker.io`）。要使用其他仓库，请设置 `registry-url`；若该仓库需要凭据，还需设置 `username` 和 `password`。将 `tmpdir` 设置为所连接磁盘上的目录，下载的镜像会在该目录中解压。

## 保存 Container {#saving-a-container}

`/container` 菜单下的 **save** 命令将容器镜像写出为有效的 OCI 归档，可在 podman、docker 环境或 RouterOS 中导入。该命令会立即返回并在后台写入归档；请等待 `/file/print` 中该文件停止增长后再复制。

默认情况下，save 会写入包括 root-dir 在内的所有文件系统层，但不会在 OCI 格式中包含 root-dir。它会在 tar 包内写入一个特殊的 ros-container.json，其中包含 RouterOS 中指定的附加信息，包括 root-dir 层信息、envlists 等。ros-container.json 在导入 ROS 容器时会被使用；而在 docker 或 podman 中，该文件会被忽略。

使用 **commit** 参数保存时，会将 root-dir 层添加到 OCI 归档格式中，或更改原始镜像配置。在 podman 或 docker 中导入未使用 **commit** 保存的镜像时，不会显示 ROS Container 条目中所做的更改，例如指定的环境变量值、entrypoints、root-dir 中的文件以及其他任何更改。

使用 **commit** 参数，可将根目录层以及在 ROS Container 条目中指定的附加参数一同保存（提交）为 OCI 镜像，以便导入到 podman 或 docker。

### 命令语法 {#command-syntax}

```routeros
/container/save <container> file=<archive> [name=<name>] [commit]
```

有关所有参数，请参阅 [`/container/save`](/docs/cli-reference/container/save)。

### 保存和重新导入 {#save-and-re-import}

本示例保存一个 Container 及其根目录内容，将其删除，然后从保存的文件中重新添加。

添加 Container：

```routeros
/container/add name=alpine remote-image=alpine interface=veth1 root-dir=disk1/alpine logging=yes
```

更改 Container：安装 Python 并添加一个小程序。使用 `/container/run` 打开 Container，并在其 shell 中运行命令：

```text
/container/run alpine
/ # apk add python3
/ # cat <<EOF > /main.py
> import os, sys
> print(sys.argv[1:], os.environ.get("FOO"), os.environ.get("BAR"), os.environ.get("SPAM"))
> EOF
/ # exit
```

设置 entrypoint、arguments 和环境变量，并启动 Container：

```routeros
/container/envs/add list=spam key=SPAM value=spam12
/container/set alpine entrypoint="python main.py" cmd="foo bar" env=FOO=1,BAR=2 envlists=spam
/container/start alpine
```

程序将参数和变量写入 Container 日志：

```text
container,info,debug alpine: ['foo', 'bar'] 1 2 spam12
```

保存 Container 及其根目录内容（OCI 镜像保持不变）：

```routeros
/container/save alpine file=disk1/out.tar
```

归档中还包含 RouterOS 的 Container 设置，例如 `entrypoint`、`cmd`、`env` 和 `envlists`。等待 `/file/print` 中 `disk1/out.tar` 的大小停止增长。

删除该 Container，并从保存的文件重新添加：

```routeros
/container/remove alpine
/container/add file=disk1/out.tar interface=veth1 root-dir=disk1/alpine2 name=alpine logging=yes
/container/start alpine
```

重新添加的 Container 包含已安装的 Python、程序和设置：

```text
container,info,debug alpine: *** started python main.py foo bar
container,info,debug alpine: ['foo', 'bar'] 1 2 spam12
```

### 将更改提交到 OCI {#commit-changes-to-oci}

保存 Container 并将更改提交到 OCI 镜像：

```routeros
/container/save alpine file=disk1/out-commit.tar commit
```

提交后的镜像会将根目录内容作为另一个层，并将 entrypoint、cmd 和环境变量作为标准镜像设置。RouterOS 还会添加 `TZ` 变量。该镜像可在 Podman 或 Docker 中加载：

```shell
$ podman image load < out-commit.tar
...
Writing manifest to image destination
Loaded image: localhost/alpine:latest
$ podman run --rm localhost/alpine:latest
['foo', 'bar'] 1 2 spam12
```

## Healthcheck

Healthcheck 是一种机制，用于帮助验证 Container 内的应用程序是否正常运行。

健康检查依赖标准退出码。用于健康检查的命令在应用健康时应返回 0，在应用不健康时应返回非零退出码。

在大多数情况下，对于运行 Web 界面的 Container，只需向 localhost 发送一个简单的 HTTP GET 请求，即可确认应用是否正常响应。

如果不设置 `healthcheck-cmd`，Container 将使用镜像中定义的健康检查（如有，可在 `/container/print detail` 中查看 `default-healthcheck-cmd`）。在首次检查通过之前，Container 带有 `C` 标记（表示正在进行健康检查且处于启动阶段）；之后为 `H`（健康）或 `U`（不健康）。设置 `stop-on-unhealthy=yes` 后，不健康的 Container 会被停止。时间相关设置（`healthcheck-interval`、`-timeout`、`-retries`、`-start-period`、`-start-interval`）的说明请参阅 [CLI 参考](/docs/cli-reference/container)。

### 健康检查示例 {#healthcheck-example}

本示例将搭建一个 HomeAssistant Container，并为其配置一个简单的健康检查。

有关搭建 HomeAssistant Container 的指南，请参阅 [HomeAssistant 设置指南](/docs/containers/user-guides/container-homeassistant)

要设置 E-mail 工具，请参阅我们的 [E-mail 文档页面](/docs/system-information-and-utilities/e-mail)

1. 检查 Container 名称

    ```text
    [admin@ROSE] > container print 
    Flags: S - STOPPED, R - RUNNING
    Columns: NAME, ROOT-DIR, INTERFACE, MEMORY-CURRENT, CPU-USAGE, CONTAINER-SIZE, DATA-SIZE, TAG
    #   NAME                ROOT-DIR                                        INTERFACE                MEMORY-CURRENT  CPU-USAGE  CONTAINER-SIZE  DATA-SIZE  TAG                                                                   
    1 S home-assistant  /nvme1/apps/home-assistant/home-assistant_root  veth-home-assistant                          0  2201.9MiB       471.9KiB   docker.io/homeassistant/home-assistant:latest
    ```

2. Container 创建完成后，我们可以通过设置 healthcheck 命令为其启用 healthcheck 功能。对于此特定 Container，我们可以增大 healthcheck-interval，并指定 start-period，因为 HomeAssistant 是一个资源占用较大的 Container，在某些设备上启动可能较慢。

    ```routeros
    /container/set home-assistant healthcheck-cmd="curl -f http://localhost:8123" healthcheck-interval="00:01:00" healthcheck-start-period="00:02:00"
    ```

    如果操作成功且 Container 启动，应看到 Container 以“Healthy”状态运行。
    此外，healthcheck-status 字段会填入 Container 的当前状态以及 curl 命令的输出。

    ```text
    [admin@ROSE] > container print proplist=name,healthcheck-status
    Flags: S - STOPPED, R - RUNNING, H - HEALTHY
    Columns: NAME, HEALTHCHECK-STATUS
    #   NAME                HEALTHCHECK-STATUS                                                                           
    
     H home-assistant  good, output:   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                                              Dload  Upload   Total   Spent    Left  Speed     
    ```

作为额外步骤，你可以创建一个脚本，用于轮询 Container 状态，并在 healthcheck 失败时向你的电子邮件发送通知，同时添加一个调度器来定期运行该脚本。

1. 创建脚本：

    ```routeros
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

    ```routeros
    /system scheduler
    add interval=2m name=container-healthcheck-alert on-event="/system/script/run unhealthy-container-alert"
    ```

## Memory

控制 Container 内存行为的参数有三个：`memory-max`、`memory-high` 和 `swap-max`。每个参数都可以针对单个 Container 配置，也可以在 `/container/config` 中全局配置。全局值作为默认值。如果两个级别均设置了限制，则**较低**的限制值生效。

### memory-max

设置 Container RAM 使用量的硬上限（单位：字节）。如果 Container 超出该限制，将被终止。两个级别均设置限制时，例如单个 Container 的限制为 500MB，全局限制为 300MB，则 300MB 的限制生效。如果已启用交换空间，Container 可能会尝试换出超出部分的内存，而不是被终止。

### memory-high

设置 Container RAM 使用量的软上限（单位：字节）。达到该限制后，Container 进程将被节流，并承受较大的内存回收压力——系统将尝试释放内存（包括换出到交换空间）。与 `memory-max` 不同，Container 超出该限制后**从不**会被终止。

### swap-max

定义 Container 可用的交换空间上限（单位：字节）。该参数与 `memory-max` 配合使用——Container 达到其 `memory-max` 限制后，超出部分的内存将被换出，上限为 `swap-max`。例如，如果某个 Container 的 `memory-max` 为 600MB，而某个进程尝试使用 800MB，则剩余的 200MB 将被换入交换空间。必须在设备上启用交换空间（参见 [交换空间](/docs/hardware/disks)）。

## 提示与技巧 {#tips-and-tricks}

Container 会占用大量磁盘空间。强烈建议使用 USB/SATA、NVMe 附加介质。对于带 USB 端口的设备，可使用 USB 转 SATA 适配器搭配 2.5 英寸硬盘，以获得额外存储和更快的文件操作。
要在路由器重启后启动 Container，请使用 start-on-boot 选项：

  ```text
  /container/print
    0 name="2e679415-2edd-4300-8fab-a779ec267058" tag="test_arm64:latest" os="linux" arch="arm" interface=veth2 
      root-dir=disk1/alpine mountlists="" dns="" logging=yes start-on-boot=yes status=running 

  /container/set 0 start-on-boot=yes
  ```

可以进入 **正在运行** 的 Container shell：

  ```routeros
  /container/shell 0
  ```

- 可以设置 Container 超时时间（以秒为单位），否则它会无限期保持打开：

  ```routeros
  /container/shell 0 timeout=120
  ```

- 启用日志记录以获取 Container 的输出：

  ```routeros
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

- 一个 veth 接口可以拥有多个地址，也包括 IPv6 地址：

  ```routeros
  /interface/veth/add address=172.17.0.3/16,fd8d:5ad2:24:2::2/64 gateway=172.17.0.1 gateway6=fd8d:5ad2:24:2::1
  ```

- Container 中正在运行的 /dev/ 节点：

  ```text
  /dev/full	/dev/null	/dev/random		/dev/tty	/dev/urandom	/dev/zero	/dev/console	/dev/net/tun	/dev/kvm	/dev/fuse
  ```

使用 `devices` 参数，可以将串行终端暴露给 Container。

  ```routeros
  /container/set your-container devices=serial0:""
  ```

:::info
要允许 Container 使用串口控制台端口，必须先释放 RouterOS 在 `/system/console` 下占用的串口控制台。
:::
