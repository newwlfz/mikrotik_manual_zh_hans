---
sidebar_key: "containers/user-guides/claire-homeassistant"
sidebar_position: 1
title: "在 hAP be³ Media 上将 Claire 与 Home Assistant 配对"
description: "在 hAP be³ Media 上安装支持 Thread 的 Home Assistant 应用，并使用 Home Assistant Companion 应用配对 Claire 空气质量传感器。"
tags:
  - 'container'
  - 'homeassistant'
  - 'matter'
  - 'thread'
source: https://manual.mikrotik.com/docs/containers/user-guides/claire-homeassistant
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "在 hAP be³ Media 上将 Claire 与 Home Assistant 配对"
---

将 Claire 或 Claire Lite 空气质量传感器与 **hAP be³ Media** 上的 Home Assistant 配对，即可在手机或网页浏览器中查看传感器读数，并将其用于自动化和警报。

Claire 通过 **Matter over Thread** 连接。路由器内置的 Thread 无线电提供无线连接，**`homeassistant-thread`** 应用包含 Home Assistant、OpenThread Border Router 和 Matter 服务器。

:::note
在较早的 RouterOS 版本中，该应用名为 **`ha-otbr-matter`**。请选择路由器应用目录中支持 Thread 的应用。
:::

## 开始之前 {#before-you-begin}

hAP be³ Media 开箱即已安装所需软件包，并在 device-mode 中启用了容器支持。可直接进行 Home Assistant 应用安装；USB 驱动器上的应用存储会在该步骤中选择。

准备以下内容：

- 一台可访问互联网的 hAP be³ Media。
- 一个连接到路由器的 USB 驱动器，用于应用存储，并具有数 GB 的可用空间以存放容器镜像。如果该驱动器尚未准备好供 RouterOS 使用，请按照[磁盘设置说明](../../storage.md)操作。
- 一台已通电且在路由器覆盖范围内的 Claire 或 Claire Lite。
- 一部已安装 Home Assistant Companion 应用、已启用 Bluetooth 并可接入路由器 Wi-Fi 网络的手机。

将计算机和手机连接到路由器的本地网络，以进行设置和配对。

如果已重新安装 RouterOS 或重置设备，检查是否已安装 `container` 软件包，并在 [device-mode](../../system-information-and-utilities/device-mode.md) 中启用 Container 支持。必要时恢复这些设置。确认 device-mode 变更需要物理访问路由器。如缺少应用配置，运行 Apps 设置向导。

## 安装 Home Assistant 应用 {#install-the-home-assistant-app}

1. 使用 WinBox 或 WebFig 连接到 hAP be³ Media，并打开 **App** 菜单。
2. 若尚未配置应用存储和网络，选择 **Setup**。选择 USB 存储设备、LAN 网桥和路由器的 LAN IP 地址。详情请参阅 [Apps 设置向导](../apps.md#setup-wizard)。

   ![WinBox App setup wizard with usb1 selected as the Apps Disk.](/img/5a42992dfe165dd4.webp)

3. 选择 **`homeassistant-thread`**，或在较早的 RouterOS 版本中选择 **`ha-otbr-matter`**，然后选择 **Enable**。

   ![WinBox app catalog showing homeassistant-thread with Home Assistant, OpenThread Border Router, and Matter server.](/img/b37796d295e13187.webp)

4. 等待应用下载、解压并启动。该应用包含多个容器镜像，因此安装可能需要数分钟。首次安装时，在路由器取得应用证书之前，应用状态为 `wait for reverse proxy`。
5. 打开应用的 **UI URL** 链接以访问 Home Assistant。该链接会在应用运行时显示。

**UI URL** 是路由器云主机名下的一个 HTTPS 地址。它解析为路由器的 LAN IP 地址，因此只能从路由器本地网络中的设备打开。有关应用状态值和 URL 格式，请参阅[安装并运行应用](../apps.md#install-and-run-an-app)。

Apps 系统自动配置各 Container 及其网络设置。

## 在手机上设置 Home Assistant {#set-up-home-assistant-on-your-phone}

1. 在 Home Assistant 欢迎页面创建管理员账户，并完成初始设置。
2. 打开手机上的 Home Assistant Companion 应用。
3. 选择 Home Assistant 实例。如果未自动发现，请输入在 **UI URL** 中打开的相同 URL。
4. 使用在 Home Assistant 中创建的用户名和密码登录。
5. 允许配对时请求的权限，包括 Bluetooth 和相机访问权限。

使用手机上的 Companion app 与 Claire 配对。配对后，可在 Companion app 或 Home Assistant Web 界面中查看其读数。

## 配对 Claire {#pair-claire}

1. 在 Home Assistant Companion app 中，打开 **Settings → Devices & services**，然后选择 **Matter**。
2. 选择 **Add device**。如果提示询问设备是否已在使用中，对于未配对的 Claire，请选择 **No, it's new**。按照提示操作，打开二维码扫描器。
3. 在 Claire 上按住侧面按钮 **3 秒**，打开设置菜单。
4. 短按按钮，选中 **Pairing code**。
5. 按住按钮 **1 秒**，显示 Matter 配对二维码。
6. 使用 Companion app 扫描 Claire 屏幕上的二维码，等待配对完成。设置过程中，请将手机保持在 Claire 附近。
7. 为设备命名，并将其分配到区域，例如 **Living room**。

Claire 在 30 秒无按钮操作后返回主屏幕。如果二维码在扫描前消失，请重新打开 **Pairing code**。

## 查看传感器读数 {#view-sensor-readings}

在 Home Assistant 中，打开 **Settings → Devices & services → Matter**，然后选择你已配对的设备。如果你在配对时没有为它命名，Home Assistant 会以设备报告的名称列出它。其设备页面会显示可用的传感器读数。Claire 提供二氧化碳、挥发性有机化合物、PM2.5、PM10、温度、湿度和空气质量读数。显示的传感器取决于你的 Claire 型号。

将读数添加到仪表板，或创建自动化（例如在 CO₂ 超过自选阈值时发送通知）。确保 Claire 保持通电，且处于 Thread 覆盖范围内，以便 Home Assistant 能够接收更新。

## 如果配对未完成 {#if-pairing-does-not-finish}

### 手机和 QR code {#phone-and-qr-code}

- 在手机上的 **Home Assistant Companion app** 中配对。配对后，使用 Web 界面查看读数。
- 启用 Bluetooth，并在提示时允许该应用使用相机、Bluetooth 或附近设备以及本地网络权限。配对时将手机放在 Claire 附近。
- 如果 iPhone 多次无法配对，请重启 iPhone，重新打开 Companion app，然后重试。
- 如果 QR code 消失，请再次在 Claire 上打开 **Pairing code**。30 秒内无按钮操作时，其屏幕将返回主视图。

### Home Assistant 和 Thread {#home-assistant-and-thread}

- 确认 **`homeassistant-thread`** 应用（在较早的 RouterOS 版本中为 **`ha-otbr-matter`**）已完成启动，且其 **UI URL** 可打开。
- 将手机保持连接在路由器的本地 Wi-Fi 网络上。即使 Home Assistant 网页可以打开，启用了客户端隔离的访客网络或手机上的 VPN 也可能阻止本地发现和通信。断开手机的 VPN，并使用主 LAN 进行配对。
- Matter 使用本地 IPv6 和多播发现。如果已自定义路由器的网络或防火墙配置，请检查是否已允许 IPv6，以及 Home Assistant、手机和 Thread 边界路由器之间所需的本地通信。
- 在 Home Assistant 中检查 **Settings → Devices & services** 下的 **Matter**、**Thread** 和 **OpenThread Border Router** 集成。重试之前，请解决所有已报告的设置错误。
- 如果手机提示需要 Thread 边界路由器，请检查 Thread 集成，并确认 hAP be³ Media 的 Thread 网络可用。如果有多个 Thread 网络，请检查首选的网络是哪个。在 Home Assistant 和 Companion app 中完成所有 Thread 凭据转移或同步提示后，再重试。
- 设置期间，将 Claire 移近 hAP be³ Media。配对后，使其保持在 Thread 覆盖范围内，以便读数保持可用。

### 现有配对和传感器更新 {#existing-pairing-and-sensor-updates}

- 如果 Claire 已与另一个家庭配对，且需要替换该配对，请先在 Claire 的设置菜单中使用 **Unpairing**，然后再重复执行上述步骤。此操作将删除现有配对。
- 上电后，请预留最长 10 分钟时间，待 Claire 的传感器稳定。各读数更新间隔不同：CO₂ 每 30 秒更新一次，颗粒物每 5 分钟更新一次。读数在短时间内保持不变，并不一定表示连接存在问题。

有关按钮控制和取消配对说明，请参阅 [Claire 硬件手册](/hardware/iaqm-thc2pv-w-and-iaqm-thc2pv-g)。
