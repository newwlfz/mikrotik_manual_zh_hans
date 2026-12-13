---
title: "CHR: VirtualBox Installation"
description: 'This page provides a step-by-step guide for installing MikroTik RouterOS Cloud Hosted Router (CHR) in VirtualBox, covering VM creation, configuration, and initial setup with login instructions.'
tags:
  - 'virtualbox'
  - 'routeros-configuration'
  - 'network-adapters'
source: https://manual.mikrotik.com/docs/7.24/getting-started/installation-and-upgrade/install/chr-installation/virtualbox
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:43:16.703Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## CHR VirtualBox 安装视频 {#chr-virtualbox-installation-video}

**[![](/img/b1b6f1c2752c2ba1.png)](https://www.youtube.com/watch?v=oHXkaHkSVVo)**

1. **下载 VirtualBox**  
   从官方网站安装最新版本的 VirtualBox。

2. **下载 CHR 磁盘映像**  
   从 [MikroTik 下载页面](https://mikrotik.com/download) 下载并解压最新 Long-Term、Stable 或 Testing 版本的 Cloud Hosted Router (CHR) VDI 映像。

![](/img/b8bbe080282650df.png)

## 步骤 1：创建新虚拟机 {#step-1-create-a-new-virtual-machine}

- 启动 VirtualBox。
- 点击 **New** 创建新的虚拟机。

![](/img/72af47c1e8a1a068.png)

### 名称和操作系统 {#name-and-operating-system}

- **名称**：输入虚拟机名称（例如 MikroTik_CHR）
- **类型**：Linux
- **版本**：其他 Linux（64 位）

![](/img/093f05cdebabf23f.png)

## 步骤 2：配置内存大小 {#step-2-configure-memory-size}

- Allocate at least **512 MB RAM** (RouterOS 7 minimum requirement)
- Assign the desired number of CPUs

![](/img/4e95cf301fba533d.png)

## Step 3: Add a Virtual Hard Disk

- Select **Use an Existing Virtual Hard Disk File**
- Choose the downloaded `.vdi` image

![](/img/dd215579bb02c177.png)

Click **Finish** to create the VM.

## Step 4: Configure Virtual Machine Settings

Select the VM → click **Settings**

![](/img/0fc6a478e46dae13.png)

### System

- Disable **Floppy** and **Optical** from boot order

![](/img/10efb5ed4436b0bf.png)

### Processor

- Set the desired number of CPUs

### Network

- Adapter 1:
  - Enable network adapter
  - Attach to **Bridged Adapter** or **NAT** (depending on your setup)

![](/img/a9efaeab9a73ba15.png)

## Step 5: Start the Virtual Machine

- Click **Start** to boot the VM

![](/img/38b5dcfb21bfadc3.png)

- Login credentials:
  - Username: `admin`
  - Password: *(empty, set immediately after first login)*

![](/img/c90c90493a21cb3c.png)

## Congratulations

You have successfully installed MikroTik CHR on VirtualBox.

You can now proceed with initial RouterOS configuration using the console, WinBox, or WebFig.

## Supported Network and Disk Interfaces

### Network Adapters

- E1000
- RTL8139
- Virtio (paravirtual)

### Disk Controllers

- IDE

> **Warning:** Avoid using the E1000 network adapter unless no better synthetic or paravirtualized option is available. Virtio provides better performance on VirtualBox.
