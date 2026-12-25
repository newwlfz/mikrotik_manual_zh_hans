---
title: "CHR：VMWare ESXi 安装"
description: "本页介绍在 VMware ESXi 上安装和配置 MikroTik CHR，涵盖支持的网络接口（vmxnet3、E1000）和磁盘控制器（IDE、VMware Paravirtual SCSI），并说明如何通过调整 MTU 设置和重新配置接口来启用巨型帧。"
tags:
  - 'vmware-esxi'
  - 'mtu'
  - 'jumbo-frames'
source: https://manual.mikrotik.com/docs/7.25/getting-started/installation-and-upgrade/install/chr-installation/esxi
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "CHR：VMWare ESXi 安装"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

## 支持的网络与磁盘接口 {#supported-network-and-disk-interfaces}

### VMware ESXi

**网络适配器：**

- vmxnet3
- E1000

**磁盘控制器：**

- IDE
- VMware Paravirtual SCSI
- LSI Logic SAS
- LSI Logic Parallel

#### ESXi

在用于 VM 的端口组或虚拟交换机上启用混杂模式。

**ESXi 文档：**

- https://kb.vmware.com/kb/1004099

### 在 VMware ESXi 上运行 {#running-on-vmware-esxi}

#### 更改 MTU {#changing-mtu}

VMware ESXi 支持最高 9000 字节的 MTU 值。要使用巨型帧，请调整 ESXi 安装以允许更高的 MTU。

**重要：** 在更改 MTU **之后**添加的虚拟以太网接口将正确支持巨型帧。但是，在更改 MTU **之前**添加的接口将受限于原始 MTU 值。如果有在更改 MTU 之前配置的接口，必须将其移除并重新添加到虚拟机中。

**示例：** 添加到 ESXi 虚拟机的两个接口会根据添加时间显示不同的 MTU 值：

```
[admin@chr-vm] > interface ethernet print 
Flags: X - disabled, R - running, S - slave 
 #    NAME           MTU MAC-ADDRESS       ARP       
 0 R  ether1        9000 00:0C:29:35:37:5C enabled   
 1 R  ether2        1500 00:0C:29:35:37:66 enabled
```
