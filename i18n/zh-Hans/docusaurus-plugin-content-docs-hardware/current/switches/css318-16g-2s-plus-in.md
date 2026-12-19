---
title: "CSS318-16G-2S+IN"
slug: /css318-16g-2s-plus-in
source: https://manual.mikrotik.com/hardware/css318-16g-2s-plus-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CSS318-16G-2S+IN](/img/d7b7272e9046ba20.jpg)

配备 16 个千兆以太网端口和 2 个 SFP+ 10G 上行端口，无需多余的体积即可获得所需的全部连接能力。将两台设备并排放置在单个 1U 机架空间内，可获得更高的灵活性和可扩展性。完整规格和宣传册请参阅 [CSS318-16G-2S+IN 产品页面](https://mikrotik.com/product/css318_16g_2s_in)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，请了解电路相关的危险，并熟悉预防事故的标准做法。
本产品的最终处置应遵循所有国家法律法规。
设备的安装必须符合当地和国家电气规范。
本产品设计为在户外安装在杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤，可能导致人员危险和系统损坏。
仅使用制造商批准且可在本产品原包装中找到的电源和附件。
将系统连接到电源之前，请阅读安装说明。
无法保证因设备使用不当而不会发生事故或损坏。请小心使用本产品，风险自负！
设备故障时，请断开电源。最快的方法是从电源插座拔下电源插头。
客户有责任遵守当地国家法规，包括在合法频率信道、输出功率、布线要求以及动态频率选择（DFS）要求范围内运行。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 从 https://mikrotik.com/download 下载最新版本的 SwitchOS 软件；
- 将计算机连接到其中一个以太网端口；
- 将设备连接到电源；
- 将计算机的 IP 地址设置为 192.168.88.2；
- 打开 Web 浏览器，默认 IP 管理地址为 192.168.88.1，用户名为 **admin**，无密码（部分型号的用户名和无线密码请查看设备标签）；
- 在 Upgrade 选项卡中通过 Web 浏览器上传文件，升级完成后设备将重启；
- 设置密码以保护设备安全。

## 扩展槽和端口 {#extension-slots-and-ports}

- 十六个千兆以太网端口。
- 两个 10G SFP+ 端口。

## 配置 {#configuration}

可通过 WinBox 实用工具的 Neighbors 列表发现设备。默认管理地址为 192.168.88.1。
SwOS 是专为交换机设计的简单软件。建议先阅读本指南以熟悉其功能：https://mt.lv/help 出于恢复目的，可以让设备引导以重新安装，请参阅 部分。

## 供电 {#powering}

该设备可通过两个 100-240 V AC 输入供电 ⏦。

该设备在最大负载下的功耗最高为 10 W，连接附件时最高为 13 W。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机架式机柜中，也可放置在桌面上。如果指定用途为机架式机柜，请使用十字螺丝刀将机架耳安装到设备两侧：

- 将机架耳安装到设备两侧，拧紧四颗螺钉将其固定到位，如图所示。

![Rackmount ear attached to the front of the device with two screws](/img/837a6d2bb5f312fe.webp)

- 将设备放入机架式机箱中，对准孔位，使设备能够顺利安装。
- 拧紧螺钉，将其固定到位。
设备无防水保护，请确保将设备放置在干燥通风的环境中。
*设备的安装和配置应由具备资质的人员完成。* *建议为设备使用 Cat6 线缆。*

## 按钮和跳线 {#buttons-and-jumpers}

在启动期间按住此按钮，直到 LED 灯开始闪烁。松开按钮即可重置 SwOS 配置并加载备份软件以进行重新安装和升级。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![CSS318-16G-2S+IN accessories: IEC cord, screw set of four and CSS rack ears](/img/ed7ed46dbb739318.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 SwOS 软件。其他操作系统尚未经过测试。
