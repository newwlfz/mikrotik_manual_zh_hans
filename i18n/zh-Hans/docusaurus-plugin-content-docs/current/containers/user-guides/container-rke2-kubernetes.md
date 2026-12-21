---
sidebar_key: "containers/user-guides/container-rke2-kubernetes"
sidebar_position: 8
title: "Container - Kubernetes（RKE2）单节点集群"
description: "本指南介绍如何在带有用于 RouterOS 的 RKE2 Container 的 ROSE Data Server (RDS) 上安装单节点 Kubernetes 集群：存储、网络、配置文件、Container 本身，以及使用 kubectl 和 helm 进行访问。"
tags:
  - 'container'
  - 'kubernetes'
  - 'rke2'
source: https://manual.mikrotik.com/docs/containers/user-guides/container-rke2-kubernetes
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T12:00:37.413Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
sidebar_label: "Container - Kubernetes（RKE2）单节点集群"
translation_source: "llm"
---

[RKE2](https://docs.rke2.io/) 是 Rancher 提供的 Kubernetes 发行版。MikroTik 为 RouterOS 发布了 RKE2 Container 镜像 [mikrotik/rke2](https://hub.docker.com/r/mikrotik/rke2)。本指南介绍如何在 ROSE Data Server（RDS）上使用 [Calico](https://docs.tigera.io/calico/latest/about/) 网络插件，以单节点 Kubernetes 集群的方式运行该镜像。

:::warning
该镜像仅供测试使用。Container 以 `privileged=yes` 运行。请在一台可专门用于此任务的路由器上运行。
:::

## 要求 {#requirements}

- 一台 [ROSE Data Server](https://mikrotik.com/product/rds2216)。RKE2 对处理器和内存有其自身的[硬件要求](https://docs.rke2.io/install/requirements#hardware)。
- 两块容量至少为 100 GB 的 U.2 NVMe 磁盘，插入前两个插槽。本指南会删除其中的所有数据。
- `container` 和 `rose-storage` [软件包](../../getting-started/installation-and-upgrade/packages.md)。
- 已在 [device-mode](../../system-information-and-utilities/device-mode.md) 中启用 Container 模式。
- 路由器可访问 Docker Hub 或私有容器注册表。

示例使用以下值。请将其替换为你的网络中的值：

| 值 | 含义 |
| :-- | :-- |
| `bridge` | 可访问集群的网络所在网桥。这是默认配置中的网桥 |
| `192.168.1.1` | 该网络的网关 |
| `192.168.1.2` | 路由器的地址 |
| `192.168.1.3` | RKE2 Container 的地址，也是 Kubernetes API 的地址。请使用没有其他设备占用且位于 DHCP 池之外的地址 |
| `rke2.k8s` | 节点的主机名 |
| `192.168.192.0/19` | 集群内部的 Pod 网络 |
| `192.168.224.0/19` | 集群内部的 Service 网络 |

Pod 网络和 Service 网络仅存在于集群内部。仅当它们与集群必须访问的网络重叠时才修改它们。

## 准备路由器 {#prepare-the-router}

### 软件包和 device-mode {#packages-and-device-mode}

启用这两个软件包。应用更改后，路由器将重新启动。如果两个软件包都已启用，请跳过此步骤：

```ros
/system/package/enable container
/system/package/enable rose-storage
/system/package/apply-changes
```

检查 Container 模式是否已启用：

```ros
/system/device-mode/print
```

如果输出显示 `container: no`，请启用该功能，并在命令提示时通过路由器的重置按钮进行确认。路由器将重启：

```ros
/system/device-mode/update container=yes
```

### 时间 {#time}

当时钟不准确时，Kubernetes 组件会拒绝 TLS 证书。Container 使用路由器的时钟。启用路由器的 NTP 客户端，并使用网络的 NTP 服务器：

```ros
/system/ntp/client/servers/add address=pool.ntp.org
/system/ntp/client/set enabled=yes
```

### 存储 {#storage}

RouterOS 只会将没有文件系统的磁盘添加到阵列中。如果这些磁盘之前已在使用，请先擦除它们：

```ros
/disk/format nvme1 file-system=wipe-quick
/disk/format nvme2 file-system=wipe-quick
```

使用这两块磁盘创建 RAID 1 阵列并进行格式化。Container 和集群的所有数据都存储在该阵列上：

```ros
/disk/add type=raid slot=raid1 raid-type=1 raid-device-count=2
/disk/set nvme1 raid-master=raid1 raid-role=0
/disk/set nvme2 raid-master=raid1 raid-role=1
/disk/format raid1 file-system=ext4 label=containers
```

:::warning
擦除和格式化会删除两块磁盘上的所有数据。
:::

有关 RAID 类型和其他磁盘布局，请参阅 [RAID](/docs/containers/user-guides/docs/storage/raid)。

### Network

Container 通过作为网桥端口的虚拟以太网（veth）接口连接到网络：

```ros
/interface/veth/add name=ens18 address=192.168.1.3/24 \
    gateway=192.168.1.1
/interface/bridge/port/add bridge=bridge interface=ens18
/interface/bridge/settings/set use-ip-firewall=yes
```

集群需要 `use-ip-firewall=yes`。启用该设置后，网桥转发的流量会经过路由器的 IP 防火墙。该设置对路由器的所有网桥生效。

:::warning
Container 是网桥的一个端口，因此该网络中的每台设备都能直接访问它。这包括端口 6443 上的 Kubernetes API。请使用可信的网络，或为集群使用单独的网桥或 VLAN。
:::

## 创建配置文件 {#create-the-configuration-files}

### 目录 {#directories}

为 Container 层以及 RKE2 数据和配置创建目录：

```ros
/file/add type=directory name=raid1/containers/tmp
/file/add type=directory name=raid1/containers/layers
/file/add type=directory name=raid1/rke2/ntp
/file/add type=directory name=raid1/rke2/etc
/file/add type=directory name=raid1/rke2/data/server/manifests
```

RKE2 启动时会安装它在 `raid1/rke2/data/server/manifests` 中找到的每个清单文件。

### NTP

Container 运行其自身的 NTP 守护进程。创建其配置文件，并将服务器替换为你网络中的 NTP 服务器：

```ros
/file/add type=file name=raid1/rke2/ntp/ntp.conf contents="
driftfile /var/lib/ntpsec/ntp.drift
leapfile /usr/share/zoneinfo/leap-seconds.list

server 0.pool.ntp.org iburst
server 1.pool.ntp.org iburst

restrict default kod nomodify nopeer noquery limited
restrict 127.0.0.1
restrict ::1
"
```

### Calico

该文件用于配置 Calico 网络插件：Pod 之间的 VXLAN、iptables 数据平面以及 Pod 网络。`cidr` 必须与 RKE2 Container 的 `--cluster-cidr` 相同，`blockSize` 必须与 `node-cidr-mask-size` 相同。`interface` 是 veth 接口的名称。

```ros
/file/add type=file \
    name=raid1/rke2/data/server/manifests/rke2-calico-config.yaml \
    contents="---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-calico
  namespace: kube-system
spec:
  failurePolicy: abort
  valuesContent: |-
    apiServer:
      enabled: true
    goldmane:
      enabled: true
    whisker:
      enabled: true
    felixConfiguration:
      featureDetectOverride: ChecksumOffloadBroken=false
      logSeverityScreen: Warning
      logSeveritySys: Warning
      wireguardEnabled: false
    installation:
      backend: VXLAN
      calicoNetwork:
        bgp: Disabled
        linuxDataplane: Iptables
        ipPools:
          - blockSize: 21
            cidr: 192.168.192.0/19
            encapsulation: VXLANCrossSubnet
            natOutgoing: Enabled
            nodeSelector: all()
        nodeAddressAutodetectionV4:
          interface: ens18
"
```

在 RouterOS Container 中使用 iptables 数据平面（`linuxDataplane: Iptables`）。所有取值请参阅 [rke2-calico chart](https://github.com/rancher/rke2-charts/tree/main/charts/rke2-calico/rke2-calico)。

第二个文件启用 [Calico Ingress Gateway](https://docs.tigera.io/calico/latest/networking/ingress-gateway/about-calico-ingress-gateway)，它提供 Kubernetes Gateway API：

```ros
/file/add type=file \
    name=raid1/rke2/data/server/manifests/rke2-calico-custom.yaml \
    contents="---
apiVersion: operator.tigera.io/v1
kind: GatewayAPI
metadata:
  name: default
"
```

### 私有仓库（可选） {#private-registry-optional}

如果路由器无法直接访问互联网，RKE2 可以从私有仓库拉取镜像。使用仓库的地址创建[仓库配置](https://docs.rke2.io/install/private_registry)：

```ros
/file/add type=file name=raid1/rke2/registries.yaml contents="
mirrors:
  docker.io:
    endpoint:
      - https://registry.example.com
  ghcr.io:
    endpoint:
      - https://registry.example.com
"
```

### cert-manager 和 Rancher（可选） {#cert-manager-and-rancher-optional}

[Rancher](https://ranchermanager.docs.rancher.com/) 是 Kubernetes 集群的 Web 界面。它需要 cert-manager。如果仅使用 `kubectl` 管理集群，请跳过这两个文件。

```ros
/file/add type=file \
    name=raid1/rke2/data/server/manifests/cert-manager.yaml \
    contents="---
apiVersion: helm.cattle.io/v1
kind: HelmChart
metadata:
  name: cert-manager
  namespace: kube-system
spec:
  bootstrap: true
  chart: cert-manager
  createNamespace: true
  repo: https://charts.jetstack.io
  targetNamespace: cert-manager
  valuesContent: |-
    crds:
      enabled: true
    global:
      priorityClassName: system-cluster-critical
    config:
      gatewayAPI:
        enabled: true
    replicaCount: 1
    podDisruptionBudget:
      enabled: true
      minAvailable: 1
    webhook:
      replicaCount: 1
      podDisruptionBudget:
        enabled: true
        minAvailable: 1
    cainjector:
      replicaCount: 1
      podDisruptionBudget:
        enabled: true
        minAvailable: 1
  version: v1.21.3
"
```

在 RouterOS 命令中，文件内容里的双引号前需要加一个反斜杠：

```ros
/file/add type=file \
    name=raid1/rke2/data/server/manifests/rancher.yaml \
    contents="---
apiVersion: helm.cattle.io/v1
kind: HelmChart
metadata:
  name: rancher
  namespace: kube-system
spec:
  chart: rancher
  createNamespace: true
  repo: https://releases.rancher.com/server-charts/stable
  targetNamespace: cattle-system
  valuesContent: |-
    debug: false
    replicas: 1
    certmanager:
      version: \"1.21.3\"
    useBundledSystemChart: true
    ingress:
      enabled: false
  version: v2.15.3
"
```

每个 Rancher 版本支持一系列 Kubernetes 版本。在选择 RKE2 镜像的标签之前，请查看 [Rancher 支持矩阵](https://www.suse.com/suse-rancher/support-matrix/all-supported-versions/)。

## 创建 Container {#create-the-container}

### Container 设置和挂载 {#container-settings-and-mounts}

将 Container 层和临时文件存储在阵列上。`/container/config` 中的设置适用于路由器的所有 Container：

```ros
/container/config/set tmpdir=raid1/containers/tmp
/container/config/set layer-dir=raid1/containers/layers
```

设置路由器从中下载镜像的 registry。镜像位于 Docker Hub：

```ros
/container/config/set registry-url=https://registry-1.docker.io
```

使用私有 registry 时，改为设置其地址：

```ros
/container/config/set registry-url=https://registry.example.com
```

为 RKE2 数据、其配置和 NTP 配置文件创建挂载：

```ros
/container/mounts/add list=RKE2_DATA src=raid1/rke2/data \
    dst=/var/lib/rancher/rke2 mode=rw
/container/mounts/add list=RKE2_ETC src=raid1/rke2/etc \
    dst=/etc/rancher mode=rw
/container/mounts/add list=RKE2_NTP_CONFIG \
    src=raid1/rke2/ntp/ntp.conf dst=/mnt/rke2-ntp.conf mode=ro
```

使用私有 registry 时，再添加一个挂载：

```ros
/container/mounts/add list=RKE2_REGISTRIES \
    src=raid1/rke2/registries.yaml dst=/mnt/rke2-registries.yaml \
    mode=ro
```

### RKE2 容器 {#rke2-container}

该命令会启动 NTP 守护进程、设备管理器，然后启动 RKE2 服务器。`cmd` 是一个列表，各项之间用逗号分隔：`/bin/bash`、`-c` 和脚本。`bash` 将脚本作为单个参数接收，包括其中的空格（请参阅 [`/container`](../../cli-reference/container.md) 中的 `cmd`）：

```ros
/container/add \
name=rke2 \
remote-image=mikrotik/rke2:v1.36.6-rke2r1-ubuntu2604-beta \
interface=ens18 \
privileged=yes \
root-dir=raid1/containers/rke2 \
stop-time="00:00:30" \
restart-interval="00:00:10" \
restart-max-count=100 \
restart-policy=on-failure \
start-on-boot=yes \
healthcheck-cmd="kubectl get node rke2.k8s | grep --color=none -i ' ready ' || exit 1" \
healthcheck-interval="00:01:00" \
healthcheck-retries=10 \
healthcheck-start-interval="00:00:20" \
healthcheck-start-period="00:03:00" \
entrypoint="" \
cmd="/bin/bash,-c,\
  /usr/sbin/ntpd -c /mnt/rke2-ntp.conf && \
  /usr/lib/systemd/systemd-udevd --daemon && udevadm trigger --wait-daemon=20 && \
  /bin/rke2 server \
  --snapshotter=fuse-overlayfs \
  --kubelet-arg=feature-gates=KubeletInUserNamespace=true \
  --cni=calico \
  --cluster-cidr=192.168.192.0/19 \
  --service-cidr=192.168.224.0/19 \
  --cluster-dns=192.168.224.10 \
  --kube-controller-manager-arg=node-cidr-mask-size=21 \
  --tls-san=192.168.1.3 \
  --tls-san=rke2.k8s \
  --node-name=rke2.k8s \
  --ingress-controller=none \
  --data-dir=/var/lib/rancher/rke2" \
mountlists=RKE2_DATA,RKE2_ETC,RKE2_NTP_CONFIG \
hostname=rke2.k8s
```

需要更改的内容：

- `remote-image` - 标签用于选择 Kubernetes 版本。此命令中的标签是本指南测试时使用的版本。较新的标签列在 [mikrotik/rke2](https://hub.docker.com/r/mikrotik/rke2) 上。
- `--tls-san`、`--node-name`、`hostname` 以及 `healthcheck-cmd` 中的节点名称 - 节点的地址和名称。
- `--cluster-cidr`、`--service-cidr`、`--cluster-dns` 和 `node-cidr-mask-size` - 仅与 Calico 文件一起使用。
- `--snapshotter` - 使用 `fuse-overlayfs` 或 `native`。默认的 RKE2 snapshotter `overlayfs` 在 RouterOS Container 中无法工作。

使用私有镜像仓库时，在 `--ingress-controller` 行之后添加 `--private-registry=/mnt/rke2-registries.yaml \`，并将 `RKE2_REGISTRIES` 添加到 `mountlists`。

### 启动并检查 {#start-and-check}

启动 Container：

```ros
/container/start rke2
```

首次启动会下载并解压镜像，随后 RKE2 安装集群组件。这两个步骤都需要几分钟。检查 Container 的状态：

```ros
/container/print
Flags: H - HEALTHY
Columns: NAME, ROOT-DIR, INTERFACE, MEMORY-CURRENT, CPU-USAGE, CONTAINER-SIZE
#   NAME  ROOT-DIR                INTERFACE  MEMORY  CPU-USAGE  CONTAINER
0 H rke2  /raid1/containers/rke2  ens18      5.3GiB  20.1       2071.4MiB
```

`H` 标志表示节点有响应。集群的 Pod 还需要几分钟才能启动。如果 Container 未获得 `H` 标志，请查看 Container 日志：

```ros
/container/log/print
```

Container 已设置 `start-on-boot=yes`，因此路由器重启后它会再次启动。

## 使用集群 {#use-the-cluster}

### 从路由器 {#from-the-router}

Container 中带有 `kubectl` 和 `helm`。在 Container 中打开 shell：

```ros
/container/shell rke2
```

然后在此 shell 中运行命令。当 `kubectl get pods -A` 显示所有 pod 均为 `Running` 或 `Completed` 时，集群已准备就绪：

```shell
kubectl get node
kubectl get pods -A
helm ls -A
```

### 从你的计算机 {#from-your-computer}

集群的访问文件位于 Container 中的 `/etc/rancher/rke2/rke2.yaml`。在 Container 的 shell 中打印该文件：

```shell
cat /etc/rancher/rke2/rke2.yaml
```

:::warning
该文件提供集群的完全管理员访问权限。请妥善保密。
:::

在计算机上创建目录 `~/.kube`，并将内容保存为 `~/.kube/config`。然后设置该文件仅自己可读：

```shell
mkdir -p ~/.kube
chmod 600 ~/.kube/config
```

在文件中，将 `server` 行改为容器的地址：

```yaml
server: https://192.168.1.3:6443
```

安装 [kubectl](https://kubernetes.io/docs/tasks/tools/)，如需使用 [helm](https://helm.sh/docs/intro/install/) 也请一并安装。然后检查连接：

```shell
kubectl get node
NAME       STATUS   ROLES                AGE    VERSION
rke2.k8s   Ready    control-plane,etcd   112s   v1.36.6+rke2r1
```

### Calico Whisker

Whisker 是 Calico 的流日志 Web 控制台。将其端口转发到计算机，并打开 `http://localhost:8081`：

```shell
kubectl port-forward -n calico-system service/whisker 8081:8081
```

### Rancher

如果已安装 Rancher，请将其端口转发到你的计算机，并打开 `https://localhost:8443`：

```shell
kubectl port-forward -n cattle-system service/rancher 8443:443
```

获取首次登录的密码：

```shell
kubectl get secret --namespace cattle-system bootstrap-secret \
  -o go-template='{{.data.bootstrapPassword|base64decode}}{{"\n"}}'
```

有关通过 Rancher 访问集群的详细信息，请参阅 [Rancher 文档](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/manage-clusters/access-clusters/)。

## 阅读更多 {#read-more}

- [Container](../../containers.md) - Container 软件包及其设置和限制。
- [VETH](../veth.md) - 用于 Container 的虚拟以太网接口。
- [RAID](/docs/containers/user-guides/docs/storage/raid) - 磁盘阵列。
- [RKE2 文档](https://docs.rke2.io/)。
