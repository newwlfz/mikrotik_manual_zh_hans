---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation/troubleshooting"
sidebar_position: 6
title: "CHR：故障排查"
description: "排查 MikroTik CHR 虚拟机问题：经由启用 IGMP snooping 的 Linux 网桥传输 IPv6、来自 VLAN、EoIP 或网桥接口的流量被虚拟化管理程序安全设置阻止、虚拟化管理程序侧的 VLAN 标记，以及缺少 VMware Tools 和客户机代理支持。"
tags:
  - 'chr'
  - 'vlan'
  - 'igmp'
  - 'security-settings'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/troubleshooting
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CHR：故障排查"
---

## IPv6 无法通过 Linux 网桥工作 {#ipv6-does-not-work-through-a-linux-bridge}

如果主机的 Linux 网桥启用了 IGMP snooping，且 IPv6 流量无法通过，请在该网桥上禁用 IGMP snooping。IGMP snooping 会干扰 IPv6 的 MLD 数据包（组播），使其无法通过网桥。对于网桥 `vmbr0`，请在主机上运行：

```bash
echo -n 0 > /sys/class/net/vmbr0/bridge/multicast_snooping
```

## 来自 VLAN、EoIP 或网桥接口的流量无法离开主机 {#traffic-from-a-vlan-eoip-or-bridge-interface-does-not-leave-the-host}

**问题：** 在 CHR 上配置软件接口（VLAN、EoIP、网桥等）后，路由器停止向外部转发数据。

**解决方案：** 检查 hypervisor 或云平台中虚拟交换机的安全设置。确保其允许通过：

- 源 MAC 地址与虚拟适配器不同的帧，
- 带有 VLAN 标签的帧。

根据需要更改设置：例如，启用 MAC 地址欺骗或允许一段 MAC 地址范围。对于 VLAN 接口，通常可以设置允许的 VLAN ID 或其范围。

## hypervisor 上的 VLAN {#vlans-on-the-hypervisor}

CHR 不控制虚拟机外部的 VLAN 标记。它只处理从虚拟网络适配器接收到的 VLAN 标签。在某些虚拟机管理程序上，请先在虚拟机管理程序一侧配置 VLAN，然后再在 CHR 中使用：

- VMware ESXi：启用混杂模式（请参阅 [CHR: VMware ESXi Installation](/docs/getting-started/installation-and-upgrade/install/chr-installation/esxi)）。
- Hyper-V：Microsoft 文档，
  [Configure virtual local area networks for Hyper-V](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/deploy/configure-virtual-local-area-networks-for-hyper-v)，
  以及将 VLAN 中继到虚拟机，
  [Set-VMNetworkAdapterVlan](https://learn.microsoft.com/en-us/powershell/module/hyper-v/set-vmnetworkadaptervlan?view=windowsserver2025-ps)。

## VMware Tools 和客户机代理 {#vmware-tools-and-guest-agents}

CHR 不支持 VMware Tools 或任何客户机代理集成。客户机级别的自动化，例如通过 VMware Tools、VIX 或 vSphere API 在 CHR 内部运行脚本，均不可用。虚拟机管理程序在 CHR 上只能使用其基本功能，例如电源管理和资源分配。
