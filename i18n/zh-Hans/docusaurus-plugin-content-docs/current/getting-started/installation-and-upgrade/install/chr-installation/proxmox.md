---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation/proxmox"
sidebar_position: 5
title: "CHR：Proxmox VE 安装"
description: "在 Proxmox VE 上安装 MikroTik CHR：创建虚拟机，下载 raw 磁盘镜像并将其转换为 qcow2，再将其作为系统盘挂载，或使用脚本完成全部操作；介绍支持的网卡和磁盘控制器。"
tags:
  - 'proxmox'
  - 'chr'
  - 'kvm'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/proxmox
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CHR：Proxmox VE 安装"
---

Proxmox VE 使用 KVM/QEMU 运行虚拟机。CHR 从原始磁盘镜像运行，该镜像需转换为 qcow2 格式。请在 Proxmox 主机的 shell 中运行本页中的命令。安装脚本会在一次运行中完成所有步骤。

## 逐步安装 CHR {#install-chr-step-by-step}

### 步骤 1：创建虚拟机 {#step-1-create-a-virtual-machine}

- 在 Proxmox VE Web 界面中创建新的虚拟机。
- 为其分配所需的 CPU、内存和网络接口（系统要求见 [CHR: Installation](/docs/getting-started/installation-and-upgrade/install/chr-installation)）。
- 不要安装操作系统。手动附加 CHR 磁盘。

### 步骤 2：下载并解压 CHR 镜像 {#step-2-download-and-extract-the-chr-image}

从 [MikroTik 下载页面](https://mikrotik.com/download/chr) 下载 raw 磁盘镜像到 Proxmox 主机，并解压。将 `VERSION` 设置为所需的 RouterOS 版本：

```bash
VERSION=7.x.y
wget https://download.mikrotik.com/routeros/$VERSION/chr-$VERSION.img.zip
unzip chr-$VERSION.img.zip
```

压缩包中包含镜像 `chr-<version>.img`。

### 步骤 3：将镜像转换到虚拟机的存储 {#step-3-convert-the-image-into-the-storage-of-the-virtual-machine}

Proxmox 默认的 local 存储将虚拟机磁盘保存在 `/var/lib/vz/images/<VM_ID>/` 中。如果该目录不存在，请创建它，然后在步骤 2 所用的同一个 shell 中，将 raw 镜像转换为存放于该目录的 qcow2 磁盘（这些命令使用 `$VERSION`）。将 `<VM_ID>` 替换为虚拟机的 ID：

```bash
mkdir -p /var/lib/vz/images/<VM_ID>
qemu-img convert -f raw -O qcow2 chr-$VERSION.img \
    /var/lib/vz/images/<VM_ID>/vm-<VM_ID>-disk-1.qcow2
```

qcow2 磁盘的大小与镜像相同（128 MiB）。若要为 CHR 提供更多磁盘空间，请在首次启动虚拟机之前，在 Proxmox 中调整磁盘大小。

### 步骤 4：将磁盘挂载到虚拟机 {#step-4-attach-the-disk-to-the-virtual-machine}

在 Proxmox Web 界面或虚拟机的配置文件 `/etc/pve/qemu-server/<VM_ID>.conf` 中挂载磁盘，并将其设为启动磁盘。

:::tip
先在测试虚拟机上尝试更改配置文件，以检查其语法。
:::

## 安装脚本 {#installation-script}

此 Bash 脚本在 Proxmox 主机上运行。它会：

- 创建目录 `/root/temp`，
- 下载你输入的版本的 CHR 镜像，将其解压并转换为 qcow2，
- 创建使用你输入的 ID 的虚拟机，并将该磁盘附加为其启动磁盘。

```bash
#!/bin/bash

version="nil"
vmID="nil"

echo "############## Start of Script ##############"

if [ ! -d /root/temp ]; then
    mkdir /root/temp
fi

read -p "Enter CHR version: " version

cd /root/temp

wget https://download.mikrotik.com/routeros/$version/chr-$version.img.zip
unzip chr-$version.img.zip

read -p "Enter VM ID: " vmID

mkdir -p /var/lib/vz/images/$vmID

qemu-img convert -f raw -O qcow2 \
chr-$version.img \
/var/lib/vz/images/$vmID/vm-$vmID-disk-1.qcow2

qm create $vmID \
  --name chr-$version \
  --net0 virtio,bridge=vmbr0 \
  --bootdisk virtio0 \
  --ostype l26 \
  --memory 512 \
  --sockets 1 \
  --cores 1 \
  --virtio0 local:$vmID/vm-$vmID-disk-1.qcow2

echo "############## End of Script ##############"
```

该脚本为虚拟机分配 512 MB 内存和一个网络适配器。对于实际使用的路由器，请更改 `--memory` 并添加网络适配器。

如果通过 Windows 计算机复制脚本，请在运行前移除 Windows 行尾符：

```bash
sed -i -e 's/\r$//' *.sh
```

## 支持的网络适配器和磁盘控制器 {#supported-network-adapters-and-disk-controllers}

网络适配器：

- VirtIO（半虚拟化）
- Intel E1000
- VMware vmxnet3

磁盘控制器：

- IDE
- SATA
- VirtIO Block
- VirtIO SCSI

优先使用 VirtIO 网络适配器。

如果 IPv6 无法通过主机的 Linux 网桥正常工作，请参阅
[CHR：故障排查](/docs/getting-started/installation-and-upgrade/install/chr-installation/troubleshooting)。
