---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation/esxi"
sidebar_position: 2
title: "CHR：VMware ESXi 安装"
description: "在 VMware ESXi 上运行 MikroTik CHR：支持的网络适配器（vmxnet3、E1000）和磁盘控制器、用于 VLAN 的混杂模式，以及使用更高 MTU 的巨型帧。"
tags:
  - 'vmware-esxi'
  - 'mtu'
  - 'jumbo-frames'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/esxi
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CHR：VMware ESXi 安装"
---

按照 [CHR：安装](/docs/getting-started/installation-and-upgrade/install/chr-installation) 中的说明创建虚拟机，使用下载页面中的 VMDK 镜像或 OVA 虚拟设备，并使用本页中的网络适配器和磁盘控制器。

## 支持的网络适配器和磁盘控制器 {#supported-network-adapters-and-disk-controllers}

网络适配器：

- vmxnet3
- E1000

磁盘控制器：

- IDE
- VMware Paravirtual SCSI
- LSI Logic SAS
- LSI Logic Parallel

建议优先使用 vmxnet3，而非 E1000。

## VLAN（虚拟局域网） {#vlans}

要在 CHR 上使用 VLAN 接口，请在虚拟机使用的端口组或虚拟交换机中启用混杂模式。详情请参阅 VMware 文章[在虚拟交换机或特定端口组上配置混杂模式](https://knowledge.broadcom.com/external/article?legacyId=1004099)。

## 巨型帧 {#jumbo-frames}

ESXi 支持的 MTU 值最高为 9000 字节。要在 CHR 上使用巨型帧，请先在
ESXi 网络配置中提高 MTU。

只有在 MTU 更改**之后**添加的虚拟网络适配器才支持巨型帧。在更改之前添加的适配器
会保留旧的 MTU：请将其从虚拟机中移除，然后重新添加。

本示例中，`ether1` 是在 MTU 更改之后添加的，`ether2` 是在更改之前添加的：

```text
[admin@chr-vm] > interface ethernet print
Flags: X - disabled, R - running, S - slave
 #    NAME           MTU MAC-ADDRESS       ARP
 0 R  ether1        9000 00:0C:29:35:37:5C enabled
 1 R  ether2        1500 00:0C:29:35:37:66 enabled
```

更多虚拟化管理程序相关主题请参阅 [CHR：故障排除](/docs/getting-started/installation-and-upgrade/install/chr-installation/troubleshooting)。
