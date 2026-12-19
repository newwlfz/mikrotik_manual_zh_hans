---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation/proxmox"
sidebar_position: 5
title: "CHR: Proxmox VE Installation"
description: 'Install MikroTik CHR on Proxmox VE: create the virtual machine, download and convert the raw disk image to qcow2, attach it as the system disk, or do all of it with a script; supported network adapters and disk controllers.'
tags:
  - 'proxmox'
  - 'chr'
  - 'kvm'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/proxmox
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:45:46.251Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Proxmox VE 使用 KVM/QEMU 运行虚拟机。CHR 从原始磁盘镜像运行，该镜像需转换为 qcow2 格式。请在 Proxmox 主机的 shell 中运行本页中的命令。安装脚本会在一次运行中完成所有步骤。

## 逐步安装 CHR {#install-chr-step-by-step}

### 步骤 1：创建虚拟机 {#step-1-create-a-virtual-machine}

- 在 Proxmox VE Web 界面中创建新的虚拟机。
- 为其分配所需的 CPU、内存和网络接口（系统要求见 [CHR: Installation](/docs/getting-started/installation-and-upgrade/install/chr-installation)）。
- 不要安装操作系统。手动附加 CHR 磁盘。

### Step 2: Download and extract the CHR image

Download the raw disk image from the [MikroTik download page](https://mikrotik.com/download/chr) to
the Proxmox host, and extract it. Set `VERSION` to the RouterOS version you want:

```bash
VERSION=7.x.y
wget https://download.mikrotik.com/routeros/$VERSION/chr-$VERSION.img.zip
unzip chr-$VERSION.img.zip
```

The archive contains the image `chr-<version>.img`.

### Step 3: Convert the image into the storage of the virtual machine

The default Proxmox local storage keeps the disks of a virtual machine in
`/var/lib/vz/images/<VM_ID>/`. Create the directory if it does not exist, and convert the raw image
to a qcow2 disk there, in the same shell as step 2 (the commands use `$VERSION`). Replace `<VM_ID>`
with the ID of the virtual machine:

```bash
mkdir -p /var/lib/vz/images/<VM_ID>
qemu-img convert -f raw -O qcow2 chr-$VERSION.img \
    /var/lib/vz/images/<VM_ID>/vm-<VM_ID>-disk-1.qcow2
```

The qcow2 disk has the size of the image (128 MiB). To give CHR more disk space, resize the disk in
Proxmox before you start the virtual machine for the first time.

### Step 4: Attach the disk to the virtual machine

Attach the disk in the Proxmox web interface or in the configuration file of the virtual machine,
`/etc/pve/qemu-server/<VM_ID>.conf`, and make it the boot disk.

:::tip
Try a change of the configuration file on a test virtual machine first, to check its syntax.
:::

## Installation script

This Bash script runs on the Proxmox host. It:

- creates the directory `/root/temp`,
- downloads the CHR image of the version you enter, extracts it and converts it to qcow2,
- creates a virtual machine with the ID you enter and attaches the disk as its boot disk.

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

The script gives the virtual machine 512 MB of memory and one network adapter. Change `--memory`
and add network adapters for a router in use.

If you copy the script through a Windows computer, remove the Windows line endings before you run
it:

```bash
sed -i -e 's/\r$//' *.sh
```

## Supported network adapters and disk controllers

Network adapters:

- VirtIO (paravirtualized)
- Intel E1000
- VMware vmxnet3

Disk controllers:

- IDE
- SATA
- VirtIO Block
- VirtIO SCSI

Prefer the VirtIO network adapter.

If IPv6 does not work through a Linux bridge of the host, see
[CHR: Troubleshooting](/docs/getting-started/installation-and-upgrade/install/chr-installation/troubleshooting).
