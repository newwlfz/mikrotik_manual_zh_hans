---
sidebar_key: "management-tools/cmr/client"
sidebar_position: 1
title: "CMR-Client"
description: "CMR-Client 是设备端组件，用于连接 CMR 服务器并由其集中管理。"
tags:
  - 'cmr'
  - 'management'
source: https://manual.mikrotik.com/docs/management-tools/cmr/client
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:45:14.631Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info
CMR 正在积极开发中：菜单、参数和行为可能随 RouterOS 版本变化。
:::

CMR-client 是连接到 CMR 服务器并由其集中管理的 RouterOS 设备。CMR-client 功能包含在 RouterOS 主软件包中。

:::warning
采用 **smips** 和 **powerpc** 架构的设备不支持 CMR-client。
:::

[`CMR-Client CLI Reference`](/docs/management-tools/cmr/client) 详细说明了 `/cmr/client` 菜单中的每个参数和命令。

## Enable the CMR client

客户端必须能够通过 TCP 端口 `54321` 访问 CMR 服务器。在服务器的防火墙以及客户端与服务器之间的所有防火墙中允许连接该端口。连接使用 TLS 加密，详情请参阅[配对后](/docs/management-tools/cmr/docs/management-tools/cmr#after-pairing)。

启用客户端并指定其应连接的 CMR 服务器：

```ros
[admin@MikroTik] > /cmr/client set enabled=yes controller-addresses=192.168.88.1 pairing-requirement=password
```

`controller-addresses` 并非必填项，但需要在客户端连接到特定 CMR 服务器，或客户端无法通过邻居发现或 DNS 自动发现服务器时，建议设置该参数（CMR 指南的[工作原理](/docs/management-tools/cmr/docs/management-tools/cmr#how-it-works)一节对这两种方式均有说明）。

客户端会联系服务器并报告其配对状态。当前状态及其连接的服务器显示在只读参数 `status`、`controller-address` 和 `controller-identity` 中：

```ros
[admin@MikroTik] > /cmr/client print
  enabled: yes
  pairing-requirement: password
  controller-addresses: 192.168.88.1
  status: paired,connected
  controller-identity: CMR-1
  controller-address: 192.168.88.1
```

客户端使用 `cmr` 主题记录其 `status` 的每次变化，例如 `client status changed: paired,connected 192.168.88.1`，后接服务器地址。当与服务器的连接中断时（例如服务器上的 CMR 重启），客户端会使用现有配对重新连接。

## 将客户端与服务器配对 {#pair-the-client-to-the-server}

配对会将客户端与 CMR 服务器关联起来。在本地运行 `pair` 命令始终会从客户端一侧批准配对，无论客户端配置的 `pairing-requirement` 是什么：

```ros
[admin@MikroTik] > /cmr/client/pair username=admin password=secret
Columns: ADDRESS, STATUS
ADDRESS         STATUS
192.168.88.1    paired
```

客户端与 `controller-addresses` 中的服务器配对。仅当服务器配置为 `pairing-requirement=password` 时，才需要用户名和密码来满足服务器的要求。它们是服务器上 RouterOS 用户的凭据；CMR 没有单独的配对密码。提供这些凭据后，客户端即可远程满足服务器的要求。

客户端在 `/cmr/client` 菜单中也有自己的 `pairing-requirement`，用于定义服务器在客户端接受配对之前必须满足的要求。与 CMR 服务器一样，客户端支持 `none`、`password` 和 `confirm`，默认为 `password`。使用 `confirm` 时，只有在客户端上运行 `/cmr/client/pair` 后配对才会完成。[配对](/docs/management-tools/cmr/docs/management-tools/cmr#pairing)一节说明了两台设备上的要求如何共同生效。

## 忘记或禁用客户端 {#forget-or-disable-the-client}

要在客户端上忘记配对：

```ros
[admin@MikroTik] > /cmr/client/forget
```

客户端会保持与服务器的连接并等待新的配对。服务器仍保留对该设备的批准。要撤销该设备，还需在服务器的 `/cmr/device` 中将其移除，详情请参阅[配对之后](/docs/management-tools/cmr/docs/management-tools/cmr#after-pairing)。

禁用客户端（`/cmr/client set enabled=no`）会移除 CMR 在该设备上预配的配置。再次启用后，客户端会使用现有配对重新连接。

## 故障排除 {#troubleshooting}

`/cmr/client print` 中的 `status` 和 `pairing-status` 值显示连接或配对停在哪一步。`pairing-status` 列出服务器地址、服务器的配对状态（`cmr:`）以及客户端自身的配对状态（`device:`）。

- `status: searching` - 客户端未找到 CMR 服务器。将 `controller-addresses` 设置为服务器的 IP 地址，或检查客户端能否通过 TCP 端口 `54321` 访问服务器，以及防火墙是否允许该连接。
- `status: waiting-for-pairing,connected` 且 `pairing-status: 192.168.88.1: cmr:waiting confirmation, device:ok` - 客户端已接受配对并处于连接状态，服务器等待本地批准，因为其 `pairing-requirement` 为 `confirm`。在服务器上，该设备列在 `/cmr/device` 中并带有 **P**（pending）标志。在服务器上为该设备运行 [`/cmr/device/pair`](/docs/cli-reference/cmr/device/pair)。
- `status: paired,disconnected`，且设备未列在服务器上 - 客户端保留了与无法再访问的服务器的配对，例如之前的某个 CMR 服务器。作为变通方法，请清除该配对并重新启用客户端，使其与 `controller-addresses` 中的服务器配对：

  ```ros
  [admin@MikroTik] > /cmr/client/forget
  [admin@MikroTik] > /cmr/client set enabled=yes controller-addresses=192.168.88.1
  ```

在 CMR 服务器本身上，`/cmr/client print` 显示注释“settings ignored because used by local controller”。服务器通过其本地控制器管理自身，服务器上的 `/cmr/client` 设置不起作用。
