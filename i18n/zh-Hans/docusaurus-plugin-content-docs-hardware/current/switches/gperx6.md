---
title: "GPERx6"
slug: /gperx6
source: https://manual.mikrotik.com/hardware/gperx6
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![GPERx6](/img/aee53463176c788e.jpg)

## GPERx6 (CSS606-1G-2Gi-3S+OUT)

使用单根混合线缆，即可在任何位置同时延长供电和光纤，减少线缆杂乱。在远端，GPERx6 将其整齐拆分：SFP+ 用于进一步的长距离上联，PoE-out 用于为其他交换机或接入点供电，DC 输出用于 IoT 设备或专用设备。完整规格和宣传册请参阅 [GPERx6 产品页面](https://mikrotik.com/product/gperx6)。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 从 https://mikrotik.com/download 下载最新版本的 SwOS Lite 软件；
- 将计算机连接到其中一个以太网端口；
- 将设备连接到电源；
- 将计算机的 IP 地址设置为 192.168.88.2；
- 打开 Web 浏览器，默认管理 IP 地址为 192.168.88.1，用户名为 **admin**，密码为空（或对于某些型号，请查看贴纸上的用户名和无线密码）；
- 在 Upgrade 选项卡中通过 Web 浏览器上传文件，设备将在升级后重启；
- 设置密码以保护设备。

## 扩展槽和端口 {#extension-slots-and-ports}

| **Parameter** | **Value** |
| --- | --- |
| **Product Code** | CSS606‑1G‑2Gi‑3S+OUT |
| **Switch Chip Model** | 88E6193X |
| **Operating System** | SwOS |
| **MTBF** | Approx. 200,000 hours at 25 °C |
| **Tested Ambient Temperature** | ‑40 °C to +70 °C |
| **10/100/1000 Ethernet Ports** | 3 |
| **1G Ethernet with PoE‑IN** | One, Ether1 802.3 bt |
| **PoE-In input Voltage 42-57 V** | 42-57 V |
| **1G Ethernet with PoE‑OUT** | Passive PoE up to 57V (Ether2- Ether3) |
| **10G SFP+ Ports** | 3 |
| **Number of DC inputs** | 2 (2-pin screw terminal, PoE-In) |
| **2-pin screw terminal input Voltage** | 12-57 V |
| **Number of DC-out ports** | 3, DC1-DC3 Max total out 3.6 A |
| **Max power consumption (without attachments)** | 6 W |
| **Max power consumption** | 160 W |
| **CPU Temperature Monitor** | Yes |
| **Ingress Protection** | IP66 |
| **Dimensions** | 406 × 116 × 76 mm |

## 配置 {#configuration}

SwOS 的完整文档位于：https://mt.lv/help 可使用 WinBox 实用程序发现设备，方法是单击 Neighbors 列表。默认管理地址为 192.168.88.1。
请参阅 [CSS610 系列 SwOS 手册](./docs/bridging-and-switching/swos/css610/)，以熟悉其功能。
出于恢复目的，可以启动设备进行重新安装，请参阅第 节。

## 按钮和跳线 {#buttons-and-jumpers}

在启动过程中按住 Reset 按钮，直到 LED 灯开始闪烁。松开按钮以重置 SwOS 配置并加载备份软件，用于重新安装和升级。

## 安装 {#mounting}

GPERx6 专为户外使用而设计，可安装在墙面或立杆上。
按照**安装方向标记**（标有“UP”的箭头）对齐设备，以确保朝向正确。

### 将 GPERx6 安装到墙面 {#to-mount-the-gperx6-on-the-wall}

- #### 将支架固定到设备

使用 **K‑93 mounting kit** 中的螺钉，将**三个金属支架**固定到 GPERx6 的背面。

- 放置支架，使其与设备的安装孔对齐。
- 确保**顶部支架**的**较薄部分朝上**，以便正确固定到墙面。
- ![GPERx6 墙面安装：支架和螺钉的两幅示意图，步骤 1 和 2](/img/6522977240101f81.webp)

- #### 将设备安装到墙面

使设备与**安装方向标记（“UP”箭头）**对齐。

- 使用适合墙面类型的螺钉或锚栓将设备固定到墙面，并固定全部三个支架以确保稳固。

### 将 GPERx6 安装到杆上 {#to-mount-the-gperx6-on-a-pole}

- #### 将支架安装到设备上

使用 **K‑93 mounting kit** 中的螺钉将两个金属支架固定到 GPERx6 的背面。

- 确保支架上的**夹紧孔**朝向设备的**背面**。
- ![GPERx6 杆上安装：两幅示意图，分别显示设备上的支架和杆上的卡箍](/img/e8454f9f9e377961.webp)

- #### 安装到杆上

将**软管卡箍**穿过支架上的孔。

- 将 GPERx6 放到杆周围，并将卡箍绕杆滑动。
- 拧紧卡箍，将设备牢固固定。

## 配件 {#accessories}

![GPERx6 accessories: K-93 mounting kit and Hose clamp 2](/img/6f79a405ce455e36.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 SwOS 软件。其他操作系统尚未测试。
