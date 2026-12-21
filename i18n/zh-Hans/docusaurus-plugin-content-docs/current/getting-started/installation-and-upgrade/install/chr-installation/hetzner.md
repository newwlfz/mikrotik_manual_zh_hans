---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation/hetzner"
sidebar_position: 3
title: "CHR：Hetzner Cloud 安装"
description: "在 Hetzner Cloud 服务器上安装 MikroTik CHR：启动 rescue system，将 CHR 原始磁盘镜像写入系统磁盘，重启，并加固路由器。"
tags:
  - 'chr'
  - 'hetzner'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/hetzner
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CHR：Hetzner Cloud 安装"
---

要在 [Hetzner Cloud](https://www.hetzner.com/cloud) 上运行 CHR，请在救援系统中启动一台云服务器，并将 CHR 原始磁盘镜像写入其系统磁盘。

## 安装 CHR {#install-chr}

1. **创建 Hetzner Cloud 服务器。** 选择配备 x86 CPU 的服务器：以下步骤使用 x86 CHR 镜像。
2. **启动救援系统。**
   - 在 Hetzner Cloud Console 中打开该服务器，然后选择 **ENABLE RESCUE & POWER CYCLE**。
   - 选择 `linux64` 作为救援操作系统。
   - 控制台会显示用户名和密码。使用它们通过 SSH 登录救援系统。
3. **将 CHR 镜像写入磁盘。** 在救援系统中，下载 CHR 原始磁盘镜像，并将其写入服务器的系统磁盘。将 `VERSION` 设置为所需的 RouterOS 版本（参见 [MikroTik 下载页面](https://mikrotik.com/download/chr)）：

   ```bash
   VERSION=7.x.y
   curl -L https://download.mikrotik.com/routeros/$VERSION/chr-$VERSION.img.zip \
       | funzip | dd of=/dev/sda bs=1M
   ```

   :::note
   系统磁盘的设备名称（命令中的 `/dev/sda`）可能因云服务商配置而异。写入镜像前，请先在救援系统中确认该名称。
   :::

4. **重启服务器**，执行 `reboot` 命令。服务器将启动 CHR，且 CHR 会使用整个磁盘。
5. **登录**：以 `admin` 身份、无需密码，通过 SSH 登录服务器的公网 IP 地址，或在 Hetzner Cloud Console 的服务器控制台中登录。

## 安装之后 {#after-the-installation}

:::warning
CHR 启动时使用用户 `admin` 且没有密码，其服务器具有公共 IP 地址。请在首次登录时设置强密码，并[保护路由器安全](/docs/getting-started/securing-your-router)。
:::

保持 RouterOS 为最新版本（请参阅[升级](/docs/getting-started/installation-and-upgrade/upgrade)）。
