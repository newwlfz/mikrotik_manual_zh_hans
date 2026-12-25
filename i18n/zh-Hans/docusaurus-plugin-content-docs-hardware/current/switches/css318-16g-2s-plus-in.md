---
title: "CSS318-16G-2S+IN"
slug: /css318-16g-2s-plus-in
source: https://manual.mikrotik.com/hardware/css318-16g-2s-plus-in
captured_at: '2026-12-24T07:49:32.659Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

![CSS318-16G-2S+IN](/img/d7b7272e9046ba20.jpg)

配备 16 个千兆以太网端口和 2 个 SFP+ 10G 上行端口，无需多余的体积即可获得所需的全部连接能力。将两台设备并排放置在单个 1U 机架空间内，可获得更高的灵活性和可扩展性。完整规格和宣传册请参阅 [CSS318-16G-2S+IN 产品页面](https://mikrotik.com/product/css318_16g_2s_in)。

## 安全警告 {#safety-warnings}

在进行任何设备操作之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵循所有国家法律和法规。
设备的安装必须符合当地和国家的电气规范。
本产品设计用于安装在户外的杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作流程，可能导致人员处于危险境地并损坏系统。
仅使用制造商批准且可在本产品原包装中找到的电源和附件。
将系统连接到电源之前，请阅读安装说明。
我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 从 https://mikrotik.com/download 下载最新版本的 SwitchOS 软件；
- 将计算机连接到其中一个以太网端口；
- 将设备连接到电源；
- 将计算机的 IP 地址设置为 192.168.88.2；
- 打开 Web 浏览器，默认管理 IP 地址为 192.168.88.1，用户名为 **admin**，无密码（或对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 在 Upgrade 选项卡中通过 Web 浏览器上传文件，设备将在升级后重启；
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

- 将设备放入机架式机箱并对准孔位，以便顺利安装到位。
- 拧紧螺钉以固定设备。
设备不具备防水保护，请确保将设备放置在干燥、通风的环境中。
*本设备的安装和配置应由具备资质的人员完成。* *建议为设备使用 Cat6 网线。*

## 按钮和跳线 {#buttons-and-jumpers}

在启动过程中按住此按钮，直到 LED 灯开始闪烁。松开按钮即可重置 SwOS 配置，并加载备份软件以进行重新安装和升级。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![CSS318-16G-2S+IN accessories: IEC cord, screw set of four and CSS rack ears](/img/ed7ed46dbb739318.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 SwOS 软件。其他操作系统尚未测试。
