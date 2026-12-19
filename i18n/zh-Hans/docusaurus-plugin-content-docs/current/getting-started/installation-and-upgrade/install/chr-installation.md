---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation"
title: "CHR：安装"
description: "使用 Cloud Hosted Router（CHR）将 RouterOS 作为虚拟机或云实例运行：系统要求、磁盘映像格式、创建虚拟机、虚拟网络适配器和磁盘控制器、首次登录和许可证级别，以及各平台指南。"
tags:
  - 'chr'
  - 'virtualization'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CHR：安装"
---

Cloud Hosted Router（CHR）是 RouterOS 的一个版本，以虚拟机或云实例的形式运行。它与 MikroTik 设备上的 RouterOS 具有相同的路由、防火墙、VPN 和管理功能。新的 CHR 运行于免费许可级别，该级别将每个接口的上传速度限制为 1 Mbit/s。付费级别和 60 天试用请参阅 [CHR 许可](/docs/getting-started/routeros-licensing/chr/chr-licensing)。

要安装 CHR，请下载磁盘镜像，将其作为系统磁盘挂载到新的虚拟机上，然后启动该虚拟机。没有安装程序：磁盘镜像中已包含 RouterOS。

## 选择平台 {#choose-a-platform}

以下页面介绍单个平台的操作步骤：

- 虚拟机：[VMware ESXi](/docs/getting-started/installation-and-upgrade/install/chr-installation/esxi)、[Proxmox VE (KVM/QEMU)](/docs/getting-started/installation-and-upgrade/install/chr-installation/proxmox)、[Hyper-V](/docs/getting-started/installation-and-upgrade/install/chr-installation/hyperv)
  和 [VirtualBox](/docs/getting-started/installation-and-upgrade/install/chr-installation/virtualbox)。
- 云平台：[Amazon Web Services (AWS)](/docs/getting-started/installation-and-upgrade/install/chr-installation/aws)、[Hetzner Cloud](/docs/getting-started/installation-and-upgrade/install/chr-installation/hetzner) 和 [Vultr](/docs/getting-started/installation-and-upgrade/install/chr-installation/vultr)。
- [CHR：故障排查](/docs/getting-started/installation-and-upgrade/install/chr-installation/troubleshooting) 涵盖未离开虚拟机的流量、
  VLAN、巨型帧和虚拟机管理程序工具。

CHR 还可运行于 VMware Fusion 和 Xen Server，以及 Google Cloud Platform、Linode 和 Microsoft
Azure，这些平台没有单独的页面。在 Hyper-V 上，仅支持第 1 代虚拟机。CHR 无法在 bhyve 虚拟机管理程序上运行。任何虚拟机管理程序均不支持半虚拟化虚拟机。半虚拟化设备（例如
virtio-net 或 vmxnet3 网络适配器）可正常工作。

## 系统要求 {#system-requirements}

- **CPU**：支持虚拟化的 64 位处理器。
- **RAM**：最低 256 MB，建议 512 MB。
- **Disk**：128 MB 或更大。磁盘映像为 128 MiB。如果首次启动前虚拟磁盘大于
  映像，CHR 将使用整个磁盘。

使用中的 CHR 所需内存会随 CPU 和接口数量增加而增长。可用以下公式估算大致数值（单位：MiB）：

`RAM = 512 + [ 8 × (CPU_COUNT) × (INTERFACE_COUNT - 1) ]`

在 1 个 CPU 和 1 个接口的情况下，该公式给出的推荐值为 512 MiB。最大内存和磁盘大小取决于 RouterOS 的 Linux 内核以及硬件。

RouterOS v6 的 CHR 有其自身的限制：公式为 `RAM = 128 + [ 8 × (CPU_COUNT) × (INTERFACE_COUNT - 1) ]`，且最大虚拟磁盘为 16 GB。

## 下载磁盘镜像 {#download-the-disk-image}

从 Cloud Hosted Router 部分下载镜像，即 [MikroTik 下载页面](https://mikrotik.com/download/chr) 上的相应文件。选择发布通道（各通道说明见[升级](/docs/getting-started/installation-and-upgrade/upgrade)），然后选择虚拟化平台所使用的格式：

| 镜像 | 文件 | 用于 |
| :-- | :-- | :-- |
| RAW disk | `chr-<version>.img.zip` | KVM/QEMU 和 Proxmox VE，以及写入云服务器的磁盘 |
| VDI | `chr-<version>.vdi.zip` | VirtualBox |
| VMDK | `chr-<version>.vmdk.zip` | VMware |
| VHDX | `chr-<version>.vhdx.zip` | Hyper-V |
| VirtualPC | `chr-<version>.vhd.zip` | Virtual PC（VHD 格式） |
| OVA | `chr-<version>.ova` | 支持导入 OVA 虚拟设备的虚拟化平台 |

RAW、VDI、VMDK、VHDX 和 VHD 镜像均为 ZIP 压缩包：请先解压，再挂载镜像。OVA 虚拟设备则是普通的 `.ova` 文件。该页面还提供适用于 64 位 ARM 主机的 RAW disk 和 VDI 镜像（`chr-<version>-arm64.img.zip` 和 `chr-<version>-arm64.vdi.zip`）。

:::note
这些镜像是磁盘镜像，并非安装程序或应用程序。请将镜像作为系统磁盘挂载到虚拟机上。
:::

## 创建虚拟机 {#create-the-virtual-machine}

1. 在虚拟机管理程序中创建新虚拟机，不安装操作系统。
2. 按照系统要求为其分配 CPU 和 RAM。
3. 将解压后的 CHR 镜像作为系统磁盘挂载。如需为 CHR 分配更多磁盘空间，请在首次启动前扩大虚拟磁盘。
4. 添加网络适配器。
5. 启动虚拟机。

### 虚拟网络适配器和磁盘控制器 {#virtual-network-adapters-and-disk-controllers}

平台页面列出了 CHR 在各虚拟机管理程序上支持的网络适配器和磁盘控制器。当虚拟机管理程序提供半虚拟化或合成适配器时，请避免使用模拟的 E1000 适配器（KVM 上的 virtio-net、VMware 上的 vmxnet3、Hyper-V 上的合成适配器）：这些适配器的性能更好。

在 RouterOS v7 中，[Fast Path](/docs/firewall-and-quality-of-service/packet-flow-in-routeros) 在 vmxnet3 和 virtio-net 适配器上受支持。RouterOS v6 CHR 不支持 Fast Path。

## 首次登录 {#first-login}

连接到虚拟机的控制台，或通过 SSH、WinBox 或 WebFig 连接到 `ether1` 获取的地址。首次启动时，CHR 会在 `ether1` 上运行 DHCP Client。

- 用户名：`admin`
- 密码：无

首次交互式登录时，RouterOS 会要求你为 `admin` 设置新密码（`Change your password (Ctrl-C to skip)`）。在控制台上，它首先询问是否显示软件许可。设置强密码，然后按照[保护路由器](/docs/getting-started/securing-your-router)操作。云镜像可能有所不同：例如在 AWS Marketplace 镜像上，使用实例密钥对登录（参见 [CHR：AWS 安装](/docs/getting-started/installation-and-upgrade/install/chr-installation/aws)）。

使用 `/system/license/print` 检查许可级别。新的 CHR 显示 `level: free`：

```ros
/system/license/print
```

```text
  system-id: BtolBavES8B
      level: free
```

要开始付费级别的 60 天试用，或激活已购买的许可，请使用你的 MikroTik 账户运行 [`/system/license/renew`](/docs/cli-reference/system/license/renew)（参见 [CHR 许可](/docs/getting-started/routeros-licensing/chr/chr-licensing)）。
