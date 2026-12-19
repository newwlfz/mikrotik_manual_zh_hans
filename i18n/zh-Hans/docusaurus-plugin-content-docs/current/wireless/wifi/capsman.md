---
sidebar_key: "wireless/wifi/capsman"
title: "WiFi CAPsMAN"
description: "WiFi CAPsMAN 通过一台路由器管理 wifi-qcom 和 wifi-qcom-ac 软件包的接入点（CAP）：CAP 如何发现 CAPsMAN 及其使用的端口，预配规则如何为每个射频分配配置，客户端流量在何处转发（在 CAP 上还是 CAPsMAN 上），CAP 连接所需的证书，升级、监控，以及 MLO 和 OWE 示例。"
tags:
  - 'wifi'
  - 'caps-man'
  - 'capsman'
source: https://manual.mikrotik.com/docs/wireless/wifi/capsman
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**Package:** `wifi-qcom`, `wifi-qcom-ac`

CAPsMAN（Controlled Access Point system Manager）通过一台路由器管理多个接入点。这些接入点是 CAP（受控接入点）：它们连接到 CAPsMAN，从 CAPsMAN 获取 Wi-Fi 设置，并为客户端提供服务。设置仅保存在 CAPsMAN 路由器上，因此在此处更改设置会应用到所有接入点。

本页介绍 WiFi 菜单中的 CAPsMAN，适用于使用 `wifi-qcom` 和 `wifi-qcom-ac` 软件包的接入点。使用旧版 `wireless` 软件包的接入点使用不同的 CAPsMAN：请参阅 [wireless 软件包的 CAPsMAN](/docs/wireless/wifi/capsman)。WiFi CAP 仅连接到 WiFi CAPsMAN，而 `wireless` CAP 仅连接到 `wireless` 软件包的 CAPsMAN。

要逐步搭建网络，请从 [使用 CAPsMAN 的办公室 Wi-Fi](/docs/wireless/wifi/capsman/office-network) 开始。

## 各部分运行位置 {#what-runs-where}

| | CAPsMAN router | CAP (access point) |
| :-- | :-- | :-- |
| Service | `/interface/wifi/capsman` with `enabled=yes` | `/interface/wifi/cap` with `enabled=yes` |
| Wi-Fi settings | Configuration, channel, security and datapath profiles; provisioning rules | Each radio has `configuration.manager=capsman` and gets its settings from CAPsMAN; the CAP keeps its bridge, its datapath and, for `wifi-qcom-ac`, its VLAN settings |
| Wi-Fi interfaces | One interface for each radio and SSID of every CAP, in `/interface/wifi` | Its own radios, set by CAPsMAN |
| Client traffic | Only when the CAPs send it to CAPsMAN | Forwarded by the CAP itself, unless sent to CAPsMAN |

CAPsMAN 路由器不需要自带 Wi-Fi 射频。`wifi-qcom` 接入点的 CAP 设置同样适用于使用 `wifi-mediatek` 软件包的接入点。要将 CAP 的射频纳入 CAPsMAN 管理，请在 CAP 自身的 `/interface/wifi` 中设置 `configuration.manager`；不要在 CAPsMAN 的自动配置规则或配置模板中下发该参数。接入点的 CAP 模式（`/system/reset-configuration caps-mode=yes`）会在所有射频上设置该参数。

### 手动设置 CAP {#set-up-a-cap-by-hand}

对于未处于 CAP 模式的接入点，请在不加载默认配置（默认配置自带 LAN、地址和防火墙）的情况下，使用 `/system/reset-configuration no-defaults=yes` 启动，并创建包含其以太网端口的网桥 `bridgeLocal`。然后为网桥创建 datapath，将射频交由 CAPsMAN，并启用 CAP 服务。此处网桥为 `bridgeLocal`，CAPsMAN 位于 `192.168.99.1`：

```ros
/interface/wifi/datapath
add name=capdp bridge=bridgeLocal
/interface/wifi
set [find default-name=wifi1] configuration.manager=capsman \
    datapath=capdp
set [find default-name=wifi2] configuration.manager=capsman \
    datapath=capdp
/interface/wifi/cap
set enabled=yes caps-man-addresses=192.168.99.1 \
    discovery-interfaces="" slaves-datapath=capdp
```

## CAP 如何发现 CAPsMAN {#how-a-cap-finds-capsman}

CAP 通过以下方式之一查找 CAPsMAN：

- **地址：** `/interface/wifi/cap` 中的 `caps-man-addresses` 列出 CAPsMAN 的 IP 地址或主机名。
- **二层发现：** CAP 在 `discovery-interfaces` 中的接口上查找 CAPsMAN。CAPsMAN 在其 `interfaces` 设置中的接口上响应。CAP 会连接到其发现的任何 CAPsMAN：在拥有多个 CAPsMAN 的 LAN 中，CAP 可能连接到错误的一个。设置 `caps-man-addresses` 和 `discovery-interfaces=""` 可仅连接到一个 CAPsMAN。
- **DHCP 选项 138：** 来自 DHCP 服务器的 CAPsMAN 地址，采用十六进制 IPv4 地址格式（四个数字各为两位十六进制数：`192.168.88.1` 为 `0xC0A85801`）。当 CAP 具有 `caps-man-addresses` 时不需要此项。对于位于 `192.168.99.1` 的 CAPsMAN，使用 `/ip/dhcp-server/option/add name=capsman code=138 value=0xC0A86301` 创建选项，并通过 `dhcp-option=capsman` 将其添加到 CAP 的 DHCP 网络中。
- **DNS：** CAP 解析 `_capsman._tcp.<domain>`，其中 `<domain>` 来自 DHCP 选项 15，或默认来自 `_capsman._tcp.lan`。包含 CAPsMAN 地址的 A 记录即可，例如在作为 CAP 的 DNS 服务器的路由器上，在 `/ip/dns/static` 中添加静态条目。
- **邻居：** CAP 还会连接到其邻居列表（`/ip/neighbor`）中的 CAPsMAN，即使 `discovery-interfaces=none` 也是如此：当它没有 `caps-man-addresses` 时，以及当它无法访问 `caps-man-addresses` 中的 CAPsMAN 时。带有 `lock-to-caps-man` 的证书可使 CAP 不连接其他 CAPsMAN。

CAP 会打开到 CAPsMAN 端口 5246 的 TCP 连接以进行控制。当在 CAPsMAN 上处理客户端流量时，CAP 还会向端口 5248 发送 UDP。使用默认防火墙时，LAN 中的 CAP 会被接受。对于位于其他路由器接口之后的 CAP，请在 CAPsMAN 路由器的 input 链中接受这些端口。

`/interface/wifi/capsman/remote-cap/print` 列出已连接的 CAP，以及其地址、身份、型号、版本和状态。

## 预配置 {#provisioning}

配置（Provisioning）会为 CAP 的每个射频分配其 Wi-Fi 接口。当 CAP 连接时，CAPsMAN 按以下顺序处理其每个射频：

1. 如果 `/interface/wifi` 中已存在与该射频 MAC 地址对应的静态接口，CAPsMAN 将使用该接口。
2. 否则，CAPsMAN 按顺序遍历 `/interface/wifi/provisioning` 中的规则，并使用第一条与该射频匹配的规则。
3. 如果没有规则匹配，则由 `/interface/wifi/network` 中 `labels` 与该射频匹配的网络为其分配配置。请参阅 [Network](/docs/wireless/wifi/docs/wireless/wifi#network)。
4. 如果没有任何匹配项，CAPsMAN 会为该射频创建一个禁用的静态接口，名称为 `cap-wifi1`、`cap-wifi2` 等。

CAPsMAN 通过 MAC 地址区分射频，因此无法管理两个 MAC 地址相同的射频。匹配规则中若设置 `action=none`，则该射频保持未配置状态。

规则可通过 `radio-mac`、`supported-bands`、`supported-hw-caps`、`identity-regexp`、`common-name-regexp` 或 `address-ranges` 匹配射频。若 `supported-bands` 中包含多个频段，则射频必须支持所有这些频段。射频支持的频段多于其最新标准所对应的频段：`ax` 射频同样支持其所在频率的 `ac` 和 `n` 频段，因此请将 `ax` 射频的规则放在较旧射频的规则之前。`/interface/wifi/radio/print detail` 会显示每个射频的 `bands`。

规则的 `action` 决定后续行为：

- `create-dynamic-enabled`：CAPsMAN 创建已启用的动态接口。这些接口无法手动编辑，也无法在其他菜单中引用，因为 CAP 重新连接时会再次创建它们。
- `create-enabled`、`create-disabled`：CAPsMAN 创建静态接口，可启用或禁用。它们会保留在 `/interface/wifi` 中并保留其设置。
- `use-network-config`：无线接口从 `/interface/wifi/network` 获取其设置。
- `none`：无线接口保持未配置状态。

该规则会使用 `master-configuration` 创建一个主接口，并为 `slave-configurations` 中的每个条目创建一个从接口（同一无线接口上的另一个 SSID）。`name-format` 用于命名主接口：`%I` 是 CAP 的身份标识，`%C` 是其证书的通用名称，`%R` 或 `%r` 是无线接口的 MAC 地址。从接口会在主接口名称后添加一个数字，例如 `ap-meeting-5g2`。如果未设置 `name-format`，接口将命名为 `cap-wifi1`、`cap-wifi1-virtual1` 等。

### 更改并重新配置 {#changes-and-provisioning-again}

修改配置、信道、安全或 datapath 配置文件后，更改会作用于所有使用该配置文件的 CAP 接口，无需预配。位于 DFS 信道上的 radio 在更改后会重新执行雷达检测，其客户端将重新连接。

新增或更改的预配规则不会改变已预配的 radio。要应用该规则，请再次对 CAP 执行预配：

```ros
/interface/wifi/capsman/remote-cap/provision [find identity=ap-meeting]
```

`/interface/wifi/radio/provision` 用于预配单个 radio。预配会删除该 radio 的接口并重新创建：客户端将重新连接，接口可能获得新的名称和内部 ID，从而破坏对它们的引用，例如网桥端口中的引用。第 4 步中禁用的静态接口在规则匹配后也会被替换。

### CAPsMAN 路由器的本地 radio {#local-radios-of-the-capsman-router}

CAPsMAN 不会通过 `configuration.manager=capsman` 管理自身路由器的射频。请手动在这些接口上设置配置配置文件，结果与 CAP 相同。也可以在 `/interface/wifi/radio` 中对它们进行自动配置。之后如需再次手动配置它们，请禁用匹配的自动配置规则并重新自动配置；这会将本地接口恢复为未配置状态。

## 客户端流量的转发位置 {#where-client-traffic-is-forwarded}

datapath 中的 `traffic-processing` 决定客户端流量从 Wi-Fi 接口发出的位置：

- `on-cap`（默认）：CAP 自行转发流量。CAP 将自己的接口添加到自己的网桥中：主接口使用各射频的 datapath，从接口使用 `/interface/wifi/cap` 中的 `slaves-datapath`。CAP 模式将两者都设置为 datapath `capdp`，该 datapath 使用网桥 `bridgeLocal`。若来自 CAPsMAN 的 datapath 中带有 `vlan-id`，则 `wifi-qcom` CAP 会发送带有该 VLAN 标签的客户端流量，而无需在 CAP 上配置 VLAN 设置；带标签的流量会到达 CAP 网桥的每个端口。
- `on-capsman-secure`：CAP 将所有客户端流量加密后发送给 CAPsMAN。CAPsMAN 将 CAP 接口作为动态端口添加到 `datapath.bridge` 中的网桥，并将其 PVID 设为 `vlan-id`。这样，CAP 与 CAPsMAN 之间的交换机便无需承载 VLAN。
- `on-capsman`：相同，但不加密。

当在 CAPsMAN 上处理流量时，CAPsMAN 路由器会承载其所有 CAP 的客户端流量，从而增加自身负载。

`/interface/wifi/print` 中每个接口的注释显示模式，例如 `traffic processing on CAPsMAN (no encryption)`。

使用 `wifi-qcom-ac` 软件包的接入点不会从 CAPsMAN 获取 `vlan-id`（`vlan-id configured, but interface does not support assigning vlans`），也无法向 CAPsMAN 发送客户端流量（`data channel not supported`）。将这些接口放入其自身网桥上的 VLAN 中，如[办公室指南](/docs/wireless/wifi/capsman/office-network)所述。多链路操作（MLO）不支持在 CAPsMAN 上处理流量。

## 证书 {#certificates}

CAPsMAN 可使用证书确保只有已知的 CAP 才能连接，并且 CAP 仅连接到已知的 CAPsMAN：

- `/interface/wifi/capsman` 中的 `ca-certificate=auto certificate=auto` 会使 CAPsMAN 创建其证书颁发机构 `WiFi-CAPsMAN-CA-<MAC>` 及其证书 `WiFi-CAPsMAN-<MAC>`。
- `/interface/wifi/cap` 中的 `certificate=request` 会使 CAP 从该颁发机构请求证书 `CAP-<MAC>`。`/interface/wifi/capsman/remote-cap/print detail` 会将其显示为 CAP 的 `common-name`。
- CAP 上的 `lock-to-caps-man=yes` 会将其锁定到所连接 CAPsMAN 的证书；`locked-caps-man-common-name` 会显示该证书。
- CAPsMAN 上的 `require-peer-certificate=yes` 会拒绝没有证书的 CAP（`ssl: empty certificate chain received`）。该选项启用期间，新 CAP 无法请求其首个证书。待所有 CAP 都获得证书后再启用该选项。更改该选项会重新连接所有 CAP。

如果 CAPsMAN 丢失其证书颁发机构（例如在重置后），则 CAP 会被拒绝并显示 `ssl: unknown CA certificate`，直到每个 CAP 都移除其证书并请求新证书。相关步骤请参阅[办公室网络指南](/docs/wireless/wifi/capsman/office-network)。

## 升级 CAPs {#upgrade-the-caps}

CAPsMAN 可以在 CAP 连接时将其 RouterOS 升级到 CAPsMAN 自身的版本。`/interface/wifi/capsman` 中的 `upgrade-policy` 决定升级时机：

- `none`：CAPsMAN 不升级 CAP。
- `suggest-same-version`：CAPsMAN 提供升级；如果升级失败，CAP 仍会被配置。
- `require-same-version`：CAPsMAN 提供升级；如果升级失败，CAP 不会被配置（手动配置仍可用）。

CAPsMAN 从 `package-path` 指定的文件夹（例如路由器文件中的 `/upgrade`）获取软件包：将 CAPsMAN 版本的 `routeros` 软件包和 Wi-Fi 软件包（例如 `wifi-qcom`）按 CAP 的架构放入该文件夹。使用 `suggest-same-version` 时，运行其他版本的 CAP 会安装这些软件包、重启并再次连接，因此其客户端会离线几分钟；请在非办公时间启用升级。更改 CAPsMAN 设置会重新连接所有 CAP。如果 `package-path` 为空，CAPsMAN 会使用自身的软件包，并且只能升级架构相同的 CAP。`/interface/wifi/capsman/remote-cap/upgrade` 用于启动所选 CAP 的升级。

## 监控网络 {#monitor-the-network}

在 CAPsMAN 路由器上：

- `/interface/wifi/capsman/remote-cap/print`：已连接的 CAP 及其状态。
- `/interface/wifi/radio/print`：所有 CAP 的射频及其 MAC 地址和接口。CAPsMAN 路由器的本地射频标记为 `L`。
- `/interface/wifi/print`：接口；注释显示 CAP、流量处理模式以及诸如正在运行的 DFS 检查之类的问题。
- `/interface/wifi/registration-table/print`：客户端，包含接口（因此也包括 CAP 和 SSID）及其 DHCP 地址。

`/interface/wifi/capsman/remote-cap/set-identity` 可从 CAPsMAN 更改 CAP 的身份。在 CAP 再次完成配置之前，接口名称仍保留旧身份。

## 示例：多链路操作 {#example-multi-link-operation}

支持 Wi-Fi 7 的 CAP 可以在一个 MLD 接口中合并多个频段的接口（多链路操作，MLO）。MLD 的所有接口使用相同的 SSID。以下示例配置所有射频，并将主接口和从接口都设为 MLO：

```ros
/interface/wifi/configuration
add country=Latvia mode=ap name=cfg-main \
    security.authentication-types=wpa3-psk \
    security.passphrase=HaveAg00dDay ssid=main
add country=Latvia mode=ap name=cfg-iot \
    security.authentication-types=wpa3-psk \
    security.passphrase=HaveAg00dDay ssid=IoT
/interface/wifi/provisioning
add action=create-dynamic-enabled master-configuration=cfg-main \
    multi-link-mode=auto slave-configurations=cfg-iot
/interface/wifi/capsman
set ca-certificate=auto enabled=yes
```

- 使用 `multi-link-mode=master` 时，只有主接口为 MLO，从接口为普通接口。
- MLO 不支持 `wpa2-psk`：配置中只能使用 `wpa3-psk`。
- 使用 VLAN 时，在配置规则中匹配 Wi-Fi 7 频段（例如 `supported-bands=5ghz-be,2ghz-be`），或者省略 `supported-bands` 并为所有频段保留一条规则。
- 在 CAP 上，`/interface/wifi/cap` 中的 `mld-datapath` 必须指向一个数据路径，该路径将 MLD 接口添加到正确的网桥，例如 `mld-datapath=capdp`。CAP 模式会设置该项。

## 示例：OWE 过渡模式 {#example-owe-transition-mode}

机会无线加密（OWE）对开放网络的流量进行加密。在过渡模式下，较旧的客户端使用开放 SSID，而 OWE 客户端在同一射频上使用隐藏的 OWE SSID。请参阅 [带 OWE 过渡模式的开放 AP](/docs/wireless/wifi/docs/wireless/wifi#open-ap-with-owe-transition-mode)：

```ros
/interface/wifi/configuration
add country=Latvia hide-ssid=yes name=OWE \
    security.authentication-types=owe \
    security.owe-transition-interface=auto ssid=MikroTik_OWE
add country=Latvia name=open security.owe-transition-interface=auto \
    ssid=Mikrotik_open
/interface/wifi/provisioning
add action=create-dynamic-enabled master-configuration=open \
    slave-configurations=OWE
/interface/wifi/capsman
set ca-certificate=auto enabled=yes
```

## 部分接入点的注意事项 {#notes-for-some-access-points}

- 在 hAP ax² 和 hAP ax³ CAP 上，请在 CAP 的网桥上启用 RSTP。

## 本节内容 {#in-this-section}

- [使用 CAPsMAN 的办公室 Wi-Fi](/docs/wireless/wifi/capsman/office-network)：在 VLAN 中配置员工和访客 SSID、每个接入点的例外、`wifi-qcom-ac` 接入点、在 CAPsMAN 上处理流量、证书。
- [在接入点之间引导客户端](/docs/wireless/wifi/configuring-steering)
- [为单个 SSID 配置每设备密码和 VLAN](/docs/wireless/wifi/configuring-ppsk)
- [使用 User Manager 配置企业级 Wi-Fi 和 MAC 认证](/docs/wireless/wifi/configuring-enterprise-and-mac-authentication)
- CLI 参考：[`/interface/wifi/capsman`](/docs/wireless/wifi/capsman)、[`/interface/wifi/capsman/remote-cap`](/docs/cli-reference/interface/wifi/capsman/remote-cap)、[`/interface/wifi/provisioning`](/docs/cli-reference/interface/wifi/provisioning)、[`/interface/wifi/cap`](/docs/cli-reference/interface/wifi/cap)、[`/interface/wifi/datapath`](/docs/cli-reference/interface/wifi/datapath)。
