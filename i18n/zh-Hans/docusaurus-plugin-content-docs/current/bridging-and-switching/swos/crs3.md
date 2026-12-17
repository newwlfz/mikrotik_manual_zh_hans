---
sidebar_key: "bridging-and-switching/swos/crs3"
sidebar_position: 1
title: "CRS3xx 和 CSS3xx 系列手册"
tags:
  - 'swos'
  - 'switchos'
source: https://manual.mikrotik.com/docs/bridging-and-switching/swos/crs3
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T14:46:15.379Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "CRS3xx 和 CSS3xx 系列手册"
---

## 摘要 {#summary}

SwOS 是专为管理 MikroTik 交换机产品而设计的操作系统。它提供基本的管理型交换机功能，以及端口到端口转发、广播风暴控制、通过 ACL 规则进行 MAC/IP/端口过滤、VLAN 配置、流量镜像和带宽限制等高级功能。

SwOS 仅可通过 IPv4 上的 Web 浏览器（HTTP）进行管理。不支持控制台访问、SSH、API 或其他管理接口。

---

## 连接交换机 {#connecting-to-the-switch}

打开 Web 浏览器并输入默认管理 IP 地址。

![Swos login css326](/img/6264ffe6828480e0.webp)

* **Default IP Address**: `192.168.88.1`
* **Default Username**: `admin`
* **Default Password**: *(blank)*

---

## System 选项卡 {#system-tab}

System 选项卡用于管理常规配置参数、设备发现选项和管理安全设置。

![Swos system css326](/img/704f07a7a77e557f.webp)

### 系统管理设置 {#system-management-settings}

| 属性 | 说明 |
| :--- | :--- |
| **Address Acquisition** | 指定要使用的地址获取方式：<br/><code>DHCP with fallback</code> - 交换机每秒发送 DHCP 请求，在没有 DHCP 服务器应答时，立即使用配置的 <strong>Static IP Address</strong> 值。当服务器应答时，交换机在 1-2 秒内获得租约，并在租约时间过半时续租。如果续租未收到应答，交换机在 5 秒后恢复为 <strong>Static IP Address</strong> 值，并重新每秒发送请求。<br/><code>static</code> - 地址设置为 <strong>Static IP Address</strong> 值（仅限 IPv4）<br/><code>DHCP only</code> - 交换机使用 DHCPv4 客户端获取地址 |
| **Static IP Address** | 指定用于管理访问的静态 IPv4 地址。 |
| **Identity** | 为交换机标识设置可自定义的名称。 |
| **Allow From** | 将管理 Web 访问限制为指定的 IP 范围或子网。 |
| **Allow From Ports** | 将 Web 访问限制为指定的交换机物理接口。 |
| **Allow From VLAN** | 将访问限制为特定的入站 VLAN ID 配置文件。 |

![SwOS Management](/img/ca29c618018d3a59.webp)

### DHCP & PPPoE Snooping

SwOS 内置安全机制，可在指定的非信任接口上阻止未经授权或恶意的 DHCP 服务器以及 PPPoE 发现序列。

![CSS326 DHCP Snooping](/img/0f3d52a9da17fa79.webp)

### 配置安全与维护 {#configuration-security-and-maintenance}

下半部分用于处理备份和管理密码。

![Swos system3 css326](/img/3ba4a76afdcc03bc.webp)

* **Change Password**: 更新设备访问密钥。
* **Backup Configuration**: 将当前设置保存到本地文件。
* **Restore Configuration**: 上传并应用现有配置状态。

---

## Link 选项卡 {#link-tab}

Link 选项卡用于配置物理链路参数，并监控各接口的活动连接属性。

![Swos link css326](/img/8dec2ad5f0c9b5e2.webp)

* **Link Profiles**：管理接口状态，切换速率/双工自动协商，并控制流控暂停帧。

---

## PoE Tab

（适用于支持 Power over Ethernet 供电分发功能的设备）

![SwOS PoE](/img/ca06196fd522c5cd.webp)

* 支持配置供电设置（`auto`、`on`、`off`），并在功率受限事件中确定端口优先级。

---

## SFP Tab

为已连接的 SFP/SFP+ 光模块提供可视化诊断。

![Swos sfp1 css326](/img/d2e58a862ecccc20.webp)

* 监控内部诊断信息，例如工作温度、激光供电电压、TX/RX 功率电平以及硬件序列化字符串。

---

## 转发与端口隔离 {#forwarding-and-port-isolation}

在交换架构中管理二层数据包转发表。

![Swos forw css326](/img/cfc3bfc9dda03800.webp)
![Swos ivl system](/img/b0001fc2ceb3b1a6.webp)

### 端口隔离与隔离组 {#port-isolation-and-isolated-groups}

端口隔离在内部划分广播域，无需增加子网层即可控制客户端通信。

![SwOS Isolated Groups](/img/284614f24611b0f4.webp)
![SwO isolation example3](/img/de28135343d9795b.webp)

---

## LAG (Link Aggregation)

通过动态 LACP 链路或静态阵列，将物理接口绑定为单个高吞吐量通道。

![Swos lag css326](/img/42eb242aaffa0ae3.webp)

---

## RSTP（快速 Spanning Tree Protocol） {#rstp-rapid-spanning-tree-protocol}

提供环路避免架构和结构冗余参数。

![Swos rstp css326](/img/6e7df850ef26634b.webp)

* 支持利用经典短路径或现代长路径评估结构配置自定义网桥路径开销。

---

## VLAN 和 VLAN 矩阵配置 {#vlan--vlans-matrix-configuration}

VLAN 路由规则将入口数据包分类行为与出口格式表分离。

### VLAN 选项卡（入口控制） {#vlan-tab-ingress-control}

处理入站流量流的端口行为。

![Swos vlan css326](/img/871181dce551f5b8.webp)

* **VLAN Modes**：配置 `disabled`、`optional`、`enabled` 和 `strict` 模式下的入口约束。

![Swos strict vlans](/img/d34e6c2d13d78d19.webp)

* **Default VLAN ID**: 设置分配给传入未标记流量的 Port VLAN ID（PVID）。

![Default vlan id](/img/1d9f62b52b3efa1f.webp)

### VLANs 选项卡（出口映射） {#vlans-tab-egress-mapping}

定义各目标中继端口的广播成员关系与处理方式。

![Swos vlans css326](/img/9d38b9ee9d82a8c1.webp)
![Swos vlans menu](/img/e5c63db80488b834.webp)

#### 传统模式模板 {#traditional-mode-templates}

* **接入接口**：将标准的未打标签端点与特定的目标 VLAN 标签配对。

  ![Access ports](/img/dcbdce357964f958.webp)

* **Trunk 和 Hybrid 选项**：在主要核心上行链路上，将多个带标签数据流与可选的未打标签本征路由路径混合。

  ![Hybrid ports](/img/90b987271e134d95.webp)
  ![Swos hybrid](/img/2fb81eda61c231cd.webp)
  ![Swos hybrid vlan](/img/330b019789c2b24b.webp)

---

## Private VLANs

在共享基础设施空间中强制执行安全的端口通信结构化配置。

![SwOS Private VLAN](/img/606fbb63c2620b62.webp)

---

## Hosts 选项卡 {#hosts-tab}

显示通过入站源地址发现的硬件转发数据库（FDB）动态表项。

![Swos shost css326](/img/24da5f09ba887bf8.webp)

---

## IGMP Snooping

过滤组播分发，跟踪活动组订阅以阻止组播泛洪。

![IGMP snooping](/img/a5464dca06492640.webp)
![CSSxx IGMP](/img/8404b127eb3f6c84.webp)
![IGMP vlantab](/img/2c8b3d4fcf937b4d.webp)

---

## SNMP Tab

通过标准 SNMP 结构启用监控。

![Swos snmp2 1](/img/f3b87569bbcad587.webp)

---

## ACL 选项卡（访问控制列表） {#acl-tab-access-control-lists}

执行硬件卸载的过滤规则，在 L2/L3/L4 帧头中匹配模式，以丢弃或重定向数据包。

![CRS326 ACL table](/img/7e4fb4e7daa01ec1.webp)

---

## 诊断：统计、错误和直方图 {#diagnostics-stats-errors-and-histograms}

跟踪接口计数器、丢弃帧、错误模式以及详细的链路历史结构诊断。

![Swos stat1 css326](/img/bc002e2ae29c54ca.webp)
![Swos stat2 css326](/img/a1256a0deac7e870.webp)
![Swos stat3 css326](/img/4dc5d6afd153aab3.webp)

---

## 健康选项卡 {#health-tab}

监控硬件运行环境，跟踪系统核心温度与工作输入电压。

![SwOS CRS328 health](/img/c32f28c61507fb8f.webp)

---

## 双启动运行 {#dual-boot-operation}

许多 CRS 硬件设备支持双启动设计，可在 RouterOS 和 SwOS 之间切换运行。

![Router board settings](/img/206e2364a9ea20ec.webp)
![Router board settings webfig](/img/e5f83f41c903b22e.webp)
![Dual boot option](/img/59c51ae05cc7ea21.webp)

通过 RouterOS CLI 接口切换到 SwOS 操作系统时，需使用以下系统命令结构：

```bash
/system routerboard settings set boot-os=swos
```

## 重置并重新安装 {#reset-and-reinstall}

可以使用 System 菜单中的“Reset Configuration”按钮重置 SwOS 配置。如果 SwOS Web 管理不可用，仍可使用其他选项重置配置。

CSS326-24G-2S+ 和 CSS318-16G-2S+IN 设备内置备份 SwOS 固件，当标准固件损坏或升级失败时可加载该固件：

* 在 CSS326-24G-2S+ 和 CSS318-16G-2S+IN 启动时按住 Reset 按钮数秒，将重置配置并加载备份固件。
* 加载备份固件后，即可使用 Web 浏览器连接 192.168.88.1（或从 DHCP server 租用的地址）并安装新的 SwOS 固件。

Dual Boot 设备可使用 Reset 按钮启动 RouterOS。按住 Reset 按钮为设备上电，并等待用户 LED 开始闪烁（约 5 秒）。这会重置 RouterOS 配置，设备随后将启动进入 RouterOS。设备可通过 RouterOS 访问后，即可升级并重置 SwOS 配置。请参阅文章：使用 RouterOS 配置 SwOS。

带有串行控制台的 CRS3xx 设备还提供其他选项。

要在 RouterOS 和 SwOS 之间切换，请执行以下步骤：

1. 使用串行控制台连接设备
2. 进入 RouterBOOT 设置
3. 选择“j - boot os”
4. 选择 RouterOS 或 SwOS

如果标准固件损坏或升级失败，可以加载 SwOS 备份固件：

1. 使用串行控制台连接设备
2. 启动 SwOS
3. 选择“p - boot primary SwOS”
4. 加载备份固件后，可以使用 Web 浏览器连接到 192.168.88.1（或从 DHCP 服务器租用的地址），并安装新的 SwOS 固件。

要重置 SwOS 配置：

1. 使用串行控制台连接设备
2. 启动 SwOS
3. 选择“r - reset configuration”

![Swos reset](/img/88b172351cb761c2.webp)
