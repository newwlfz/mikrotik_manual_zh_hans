---
title: "CHR: Proxmox VE Installation"
description: 'This page provides an overview and detailed installation steps for deploying MikroTik Cloud Hosted Router (CHR) on Proxmox VE virtual environments, covering VM creation, image handling, and configuration methods.'
tags:
  - 'proxmox'
  - 'chr'
  - 'kvm'
source: https://manual.mikrotik.com/docs/7.24/getting-started/installation-and-upgrade/install/chr-installation/proxmox
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:43:16.703Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 概述 {#overview}

Cloud Hosted Router (CHR) 是 MikroTik RouterOS 的一个版本，专为在 x86_64 虚拟化环境中运行而设计。它提供完整的路由、防火墙、VPN 和管理功能，适用于本地部署和基于云的虚拟基础设施（例如 Proxmox VE）。

Proxmox VE（KVM/QEMU）支持使用 raw 或 qcow2 磁盘映像灵活部署 CHR，并提供多种存储后端和网络适配器选项。

## 安装步骤 {#installation-steps}

### 步骤 1：创建虚拟机 {#step-1-create-a-virtual-machine}

- 在 Proxmox VE 中使用 Web 界面创建新虚拟机。
- 根据需要分配 CPU、内存和网络接口。
- 不要安装操作系统（CHR 磁盘将手动挂载）。

### 步骤 2：下载并解压 CHR 镜像 {#step-2-download-and-extract-chr-image}

将最新的 CHR 镜像从 MikroTik 下载页面下载到 Proxmox 主机：https://mikrotik.com/download

```bash
wget https://download.mikrotik.com/routeros/7.21.4/chr-7.21.4.img.zip
```

:::warning
请将 URL 替换为 MikroTik [下载页面](https://mikrotik.com/download) 上提供的最新 CHR 版本。
:::

解压镜像：

```bash
unzip chr-7.21.4.img.zip
```

将生成一个用于安装的 `.img` 文件。

### 步骤 3：将镜像移动到虚拟机存储 {#step-3-move-the-image-to-vm-storage}

Proxmox 本地存储的默认位置：

```bash
/var/lib/vz/images/<VM_ID>/
```

如需要，创建目录：

```bash
mkdir -p /var/lib/vz/images/<VM_ID>
```

移动镜像：

```bash
mv chr-7.21.4.img /var/lib/vz/images/<VM_ID>/
```

### 步骤 4：将镜像转换为 QCOW2 {#step-4-convert-image-to-qcow2}

将原始 CHR 镜像转换为 qcow2 格式：

```bash
qemu-img convert -f raw -O qcow2 /var/lib/vz/images/<VM_ID>/chr-7.21.4.img /var/lib/vz/images/<VM_ID>/vm-<VM_ID>-disk-1.qcow2
```

### 步骤 5：将磁盘挂载到虚拟机 {#step-5-attach-disk-to-vm}

虚拟机配置文件位置：

```bash
/etc/pve/qemu-server/<VM_ID>.conf
```

通过虚拟机配置文件或 Proxmox Web 界面手动挂载磁盘。

:::tip
先使用测试虚拟机验证配置语法是否正确。
:::

## 基于图形界面的替代方法 {#alternative-gui-based-method}

1. 通过 Proxmox Web 界面创建一台基础虚拟机。
2. 确保将存储设置为本地存储。
3. 将 CHR 镜像上传到：`/var/lib/vz/images/<VM_ID>/`
4. 将镜像转换为 qcow2：

```bash
qemu-img convert -f raw -O qcow2 chr.img vm-<VM_ID>-disk-1.qcow2
```

1. 通过 Proxmox GUI 或 `.conf` 文件挂载磁盘。

## 自动化安装脚本 {#automated-installation-script}

CHR 也可以在 Proxmox 主机上通过 Bash 脚本部署。

**What the script does:**

- 创建临时目录（/root/temp）。
- 下载 CHR 镜像。
- 解压并转换该镜像。
- 创建 VM 并挂载磁盘。

```bash
#!/bin/bash

version="nil"
vmID="nil"

echo "############## Start of Script ##############"

if [ ! -d /root/temp ]; then
    mkdir /root/temp
fi

read -p "Enter CHR version (e.g. 7.21.4): " version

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

### 实用提示 {#utility-tip}

修复脚本中的 Windows 换行符：

```bash
sed -i -e 's/\r$//' *.sh
```

## 支持的网络与磁盘接口 {#supported-network-and-disk-interfaces}

### Proxmox VE (KVM/QEMU)

**网络适配器：**

- Virtio（半虚拟化）
- E1000

**磁盘控制器：**

- IDE
- SATA
- Virtio（半虚拟化）
