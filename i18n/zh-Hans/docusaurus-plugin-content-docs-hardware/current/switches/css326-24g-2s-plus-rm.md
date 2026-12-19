---
title: "CSS326-24G-2S+RM"
slug: /css326-24g-2s-plus-rm
source: https://manual.mikrotik.com/hardware/css326-24g-2s-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CSS326-24G-2S+RM](/img/3118eeab69136873.jpg)

CSS 是一款配备 24 个千兆以太网端口和两个 SFP+ 端口的交换机。所有端口均通过交换芯片连接。该设备运行专为交换机设计的 SwOS 操作系统。完整规格和宣传册请参阅 [CSS326-24G-2S+RM 产品页面](https://mikrotik.com/product/CSS326-24G-2SplusRM)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终报废处理应按照所有国家和地区的法律法规执行。
设备的安装必须符合当地和国家的电气规范。
本设备设计用于安装在机架中。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
仅使用制造商批准的电源和配件，这些均可在本产品的原包装中找到。
将系统连接到电源之前，请阅读安装说明。
我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 从 https://mikrotik.com/download 下载最新版本的 SwitchOS 软件；
- 将计算机连接到其中一个以太网端口；
- 将设备接通电源；
- 将计算机的 IP 地址设置为 192.168.88.2；
- 打开 Web 浏览器，默认管理 IP 地址为 192.168.88.1，用户名为 **admin**，无密码（或对于某些型号，请在标签上查看用户和无线密码）；
- 在 Upgrade 选项卡中通过 Web 浏览器上传文件，升级后设备将重启；
- 设置密码以保护设备安全。

## 供电 {#powering}

设备可由电源插孔或第一个以太网端口（Passive PoE）供电。

- 直接输入电源插孔（外径 5.5mm、内径 2mm，母头，正极插针插头）接受 11-30V DC。
- 第一个以太网端口接受 11-30V DC Passive PoE 输入。
- 功耗 19 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 24 个独立千兆以太网端口，支持自动识别交叉/直连网线（Auto MDI/X），因此可使用直连或交叉网线连接其他网络设备。
- 2 个 SFP+ 端口，用于 10G SFP+、1.25G 光纤或铜缆以太网模块

## 规格 {#specifications}

请访问 wiki 页面，查看 MikroTik SFP 模块兼容性表：MikroTik 有线接口兼容性

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机架式机柜中，也可放置在桌面上。如果指定用途为机架式机柜，请使用十字螺丝刀将机架耳安装到设备两侧：

- 将机架耳安装到设备两侧，拧紧四颗螺钉将其固定到位，如图所示。

![Rackmount ear attached to the front of the device with two screws](/img/837a6d2bb5f312fe.webp)

- 将设备放入机架式机箱中，并对准孔位，使设备能够顺利安装。
- 拧紧螺钉以固定设备。
本设备的 IP 防护等级为 IPX0。该设备无防水保护，请确保将设备放置在干燥、通风的环境中。
*本设备的安装和配置应由合格人员完成。* *建议对设备使用 Cat6 网线。*

## Reset 按钮 {#reset-button}

按住此按钮直到启动期间 LED 灯开始闪烁。松开按钮可重置 SwOS 配置，并加载备份软件以进行重新安装和升级。

## 操作系统支持 {#operating-system-support}

该设备运行 SwOS，这是该设备唯一支持的操作系统。有关 SwOS 的信息：CRS3xx 和 CSS3xx 系列手册
