---
sidebar_key: "wireless/abgn/capsman/ap-controller-capsman"
sidebar_position: 1
title: "CAPsMAN 的工作原理（wireless 软件包）"
description: "无线包的 CAPsMAN 工作方式：CAP 如何发现并连接到 CAPsMAN（Layer 2 或 IP、UDP 5246 和 5247、DTLS）、证书与 CAP 锁定、配置规则如何为每个 radio 分配接口、配置配置文件、本地转发与管理器转发、访问列表、RADIUS 认证、CAP 升级和监控。"
tags:
  - 'capsman'
  - 'wireless-management'
  - 'dtls'
source: https://manual.mikrotik.com/docs/wireless/abgn/capsman/ap-controller-capsman
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:52:09.035Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CAPsMAN 的工作原理（wireless 软件包）"
---

**软件包：** `wireless`

:::info
本页介绍 `wireless` 软件包的 CAPsMAN（`/caps-man`），适用于使用 `/interface/wireless` 的接入点。对于使用 `wifi-qcom` 或 `wifi-qcom-ac` 软件包（`/interface/wifi`）的接入点，请参阅 [WiFi CAPsMAN](/docs/wireless/wifi)。
:::

CAPsMAN（Controlled Access Point system Manager）可通过一台路由器管理多个接入点的 Wi-Fi。这些接入点是 CAP：它们连接到 CAPsMAN，只需配置该连接所需的设置。CAPsMAN 保存 Wi-Fi 设置、对客户端进行身份验证，还可以转发客户端流量。完整设置请参阅 [使用 CAPsMAN 的办公室 Wi-Fi（wireless 软件包）](/docs/wireless/abgn/capsman/capsman-with-vlans)。

## 要求和限制 {#requirements-and-limits}

- 任何安装了 `wireless` 软件包且至少具有 4 级 RouterOS 许可证的 RouterOS 设备都可以作为 CAP。
- CAPsMAN 可运行在任何安装了 `wireless` 软件包的 RouterOS 设备上，即使没有 Wi-Fi 射频。没有 Wi-Fi 射频的路由器可以同时安装 `wireless` 和 `wifi` 软件包，并运行两个 CAPsMAN。
- 一个 CAP 最多可拥有 32 个射频，主接口最多可拥有 32 个虚拟接口。
- 不能使用 Nv2 和 Nstreme。

## CAP 如何连接到 CAPsMAN {#how-a-cap-connects-to-capsman}

CAP 通过二层（MAC）或 IP 连接到 CAPsMAN：

- **二层：** CAP 不需要 IP 地址，但必须与 CAPsMAN 处于同一二层网络。
- **IP：** CAP 需要与 CAPsMAN 建立 IP 连接，也可通过 NAT。CAP 连接到 UDP 端口 5246 进行控制，并在启用 manager forwarding 时连接到 UDP 端口 5247 传输客户端数据。使用默认防火墙时，LAN 中的 CAP 会被接受；对于位于其他接口后面的 CAP，请在 CAPsMAN 路由器的 input 链中接受这些端口。位于其他二层网络的 CAP 需要配置 CAPsMAN 地址，因为发现过程不会跨越路由器。

CAP 会在 `caps-man-addresses` 中的地址、从其 DHCP 服务器获取的地址（选项 138），以及 `discovery-interfaces` 中接口上的广播中查找 CAPsMAN。找到多个 CAPsMAN 时：

- 优先选择 `caps-man-names`（CAPsMAN 的身份标识）中排在最前面的 CAPsMAN；列表为空时，接受任意 CAPsMAN；
- 优先选择通过二层可达的 CAPsMAN，而非通过 IP 可达的 CAPsMAN。

CAPsMAN 仅在 `/caps-man/manager/interface` 允许的接口上响应。在此处添加的条目在启用前处于禁用状态；在默认条目（`all`）上设置 `forbid=yes`，以拒绝所有其他接口：

```ros
/caps-man/manager/interface
set [find default=yes] forbid=yes
add interface=bridge disabled=no
```

要通过 DHCP 选项 138 为 CAP 提供 CAPsMAN 地址，请在 CAP 的 DHCP 网络中设置 `caps-manager`。CAP 会在 `/ip/dhcp-client/print detail` 中显示该地址：

```ros
/ip/dhcp-server/network
set [find address=192.168.99.0/24] caps-manager=192.168.99.1
```

控制连接使用 DTLS 加密。双方通过证书进行身份验证：

- 没有证书时，不进行任何身份验证。
- 仅在 CAPsMAN 上有证书时，CAP 会检查该证书，但即使没有证书颁发机构也会连接；CAPsMAN 需要设置 `require-peer-certificate=no`。
- 双方都有证书时，它们会相互验证身份。CAP 发送给 CAPsMAN 的客户端数据（manager forwarding）未加密：如果 CAP 通过不受信任的网络到达 CAPsMAN，请使用 IPsec 或其他隧道进行保护。CAPsMAN 和 CAP 大约在 10 到 20 秒后才会发现连接已断开。

## 证书与 CAP 锁定 {#certificates-and-cap-locking}

没有证书时，任何 CAP 都可以连接，而且 CAP 会接受任何 CAPsMAN。使用证书时：

- 在 `/caps-man/manager` 中，`certificate` 和 `ca-certificate` 默认是 `none`。设为 `auto` 时，CAPsMAN 会创建其证书颁发机构 `CAPsMAN-CA-<MAC>` 及其证书 `CAPsMAN-<MAC>`，有效期至 2038-01-18。
- 在 `/interface/wireless/cap` 上设置 `certificate=request`，会使 CAP 向该机构申请证书 `CAP-<MAC>`；`requested-certificate` 显示该证书。随后 CAPsMAN 按此名称（而非其基础 MAC 地址）列出该 CAP。
- CAP 上的 `lock-to-caps-man=yes` 会记录其连接的 CAPsMAN 的证书名称（`locked-caps-man-common-name`），此后只接受该 CAPsMAN。要将 CAP 锁定到另一个 CAPsMAN，先将其设为 `no`，再设为 `yes`。`caps-man-certificate-common-names` 手动设置可接受的名称；当其非空时，CAPsMAN 需要证书。
- CAPsMAN 上的 `require-peer-certificate=yes` 会拒绝没有来自其机构证书的 CAP。开启期间，新 CAP 无法获取首个证书：先将该项设为 `no` 直至新 CAP 获得证书，再设回 `yes`。更改该项会重新连接所有 CAP。

自动证书不会续期或吊销。如需完整的证书颁发机构，请自行签发证书，例如使用下方的 SCEP。

### 示例：使用 SCEP 的证书 {#example-certificates-with-scep}

在 CAPsMAN 上，创建并签发证书颁发机构和 CAPsMAN 证书，导出该机构的证书（不带密码短语，不导出私钥），并启动 SCEP 服务器。设置 `require-peer-certificate=yes` 会断开尚无证书的 CAP：

```ros
/certificate
add name=CA-temp common-name=CA
add name=CAPsMAN-temp common-name=CAPsMAN
sign CA-temp ca-crl-host=192.168.99.1 name=CA
sign CAPsMAN-temp ca=CA name=CAPsMAN
export-certificate CA
/certificate/scep-server
add ca-cert=CA path=/scep/CAPsMAN
/caps-man/manager
set ca-certificate=CA certificate=CAPsMAN
set require-peer-certificate=yes
```

将导出的文件 `cert_export_CA.crt` 复制到每台 CAP，例如使用 WinBox 或 SFTP。在每台 CAP 上导入该文件，使用 SCEP 请求证书并使用该证书：

```ros
/certificate

add name=CAP1 common-name=CAP1
add-scep template=CAP1 scep-url="https://192.168.99.1/scep/CAPsMAN"
/interface/wireless/cap
set certificate=CAP1
```

然后在 CAPsMAN 上批准该请求，例如 `/certificate/scep-server/requests/grant numbers=0`。

## CAP 接入点 {#the-cap}

在 CAP 上，`/interface/wireless/cap` 设置 CAPsMAN 管理哪些无线接口（`interfaces`）、在何处查找 CAPsMAN，以及用于本地转发的网桥（`bridge`）。CAP 上受管接口的无线设置会被忽略，但 `antenna-gain` 和 `antenna-mode` 除外；其余设置由 CAPsMAN 下发。CAP 模式（`/system/reset-configuration caps-mode=yes`，或按设备硬件页面所述使用复位按钮）会将所有端口加入网桥 `bridgeLocal`，并将 CAP 设置为管理所有无线接口、在 `bridgeLocal` 上查找 CAPsMAN，以及使用该网桥进行本地转发。

CAP 上的接口注释显示其状态，例如 `managed by CAPsMAN`，并带有信道、SSID 和转发模式。在管理端转发模式下，CAP 的无线接口处于禁用状态，并且不在 CAP 上转发流量。在本地转发模式下，这些接口处于启用状态，虚拟（从属）接口为动态接口；CAP 为这些接口显示的无线设置并非 CAPsMAN 应用的设置。设置 `static-virtual=yes` 后，CAP 会将虚拟接口创建为静态接口，这些接口可以拥有地址。CAP 通过 MAC 地址记住静态接口；对于两个具有相同 MAC 地址的静态接口，设置可以按任意顺序应用。

## 配置方案 {#configuration-profiles}

CAP 接口的设置来自命名配置文件：`channel`、`datapath`、`security` 和 `rates`，以及 `configuration`，后者引用其他配置文件并包含主要设置（SSID、国家/地区、模式）。一项设置也可以带上配置文件前缀，直接设置在配置文件中或接口上，例如 `datapath.vlan-id=10`。RouterOS 按以下顺序使用其找到的第一个值（以 WPA2 密码短语为例）：

1. 接口；
2. 接口的安全配置文件；
3. 接口的配置配置文件；
4. 该配置配置文件的安全配置文件。

主接口保存射频的设置；从接口是其主接口的射频上的虚拟接入点（另一个 SSID）。射频仅在其主接口启用时才接受客户端；从接口仅在其自身和主接口均启用时才工作。

## 预配置 {#provisioning}

CAPsMAN 通过其证书的通用名称识别 CAP，或在没有证书时通过其基础 MAC 地址（`[48:8F:5A:A4:65:EF]`）识别，并通过 MAC 地址识别无线射频；具有相同 MAC 地址的两个无线射频无法管理。CAP 连接时：

1. 如果无线射频已有使用其 MAC 地址的静态主接口，则使用该接口。
2. 否则，CAPsMAN 按顺序遍历 `/caps-man/provisioning`。第一条匹配该无线射频的规则（依据 `radio-mac`、`hw-supported-modes`、`identity-regexp`、`common-name-regexp` 或 `ip-address-ranges`）会创建接口：一个使用 `master-configuration` 的主接口，以及为 `slave-configurations` 中的每一项创建一个从接口。
3. 当没有规则匹配时，CAPsMAN 会创建未配置的已启用静态接口，且该无线射频无需你的设置即可作为接入点启动。请保留匹配所有无线射频的规则，或保留最后一条带有 `action=none` 且不匹配任何设置的规则；后者会匹配所有无线射频并使其保持未预配置状态。

`action` 的取值为 `create-dynamic-enabled`（动态接口，在 CAP 重新连接时会再次创建）、`create-enabled` 或 `create-disabled`（保留在 `/caps-man/interface` 中的静态接口），或 `none`。`name-format` 用于命名接口：`cap`（`cap1`、`cap2`）、`identity`（CAP 的 identity）、`prefix`（`name-prefix`），或 `prefix-identity`（`name-prefix`、一个连字符和 identity，例如 `5g-ap-reception-1`）；从接口会获得主接口的名称和一个编号。

规则更改后，如需再次运行预配置，请对 CAP 的所有无线射频使用 `/caps-man/remote-cap/provision`，或对单个无线射频使用 `/caps-man/radio/provision`。静态主接口会保持绑定到其无线射频（步骤 1）；请先将其删除，使规则生效。如需在不新建配置文件的情况下更改单个无线射频，请为其提供静态接口（使用带有 `action=create-enabled` 的规则），并在该接口上配置所需设置，例如 `channel.frequency`；动态接口无法编辑。`/caps-man/radio/print` 会列出各无线射频，其中 `P` 表示已预配置。

## 客户端流量：本地转发还是管理器转发 {#client-traffic-local-or-manager-forwarding}

`local-forwarding` 在数据路径中决定客户端流量的走向。同一个 CAP 的各接口之间可以不同：

- **本地转发**（`local-forwarding=yes`）：CAP 自行在 CAP 上设置的网桥中转发流量。使用 `vlan-mode=use-tag` 和 `vlan-id` 时，CAP 使用 VLAN 标记客户端流量；CAP 与路由器之间的交换机必须承载这些 VLAN。
- **管理器转发**（`local-forwarding=no`，默认）：CAP 将所有客户端流量以未加密方式发送给 CAPsMAN（通过 IP 连接的 CAP 使用 UDP 端口 5247），CAPsMAN 使用 `vlan-id` 中的 VLAN 将 CAP 接口作为动态端口添加到 `bridge`。CAPsMAN 还会在客户端之间转发流量。CAP 与 CAPsMAN 之间的交换机只能看到此流量，而看不到其中的 VLAN。

`client-to-client-forwarding` 允许同一接口的客户端之间通信；默认关闭。不同接口（另一频段、另一 CAP）的客户端仍可在同一 VLAN 内互相访问。

## 访问列表 {#access-list}

`/caps-man/access-list` 决定哪些客户端可以连接到任意 CAP。客户端连接时，CAPsMAN 按顺序检查规则并使用第一条匹配的规则；如果没有匹配的规则，则接受该客户端。规则可按 MAC 地址（使用 `mac-address-mask` 表示范围，例如 `mac-address=18:34:51:00:00:00 mac-address-mask=FF:FF:FF:00:00:00`）、接口、时间、SSID 或信号范围进行匹配，`action` 可接受、拒绝或查询 RADIUS 服务器（`query-radius`）。接受规则可以设置客户端的连接参数，例如 VLAN、速率限制或专用密码短语。

要让仅列出的设备连接到 CAP，请在 CAPsMAN 路由器上添加规则：为每个设备添加一条接受规则，并在列表末尾添加一条拒绝规则。

在添加拒绝规则之前，先在设备处于连接状态时从注册表中获取每个设备的 MAC 地址。请通过有线连接进行更改，或先将你用于操作的设备列入列表。

```ros
/caps-man/access-list
add mac-address=02:00:00:00:30:01 action=accept comment=laptop
add action=reject comment="reject other clients"
```

列表更改后，已连接的客户端会根据新规则进行检查，被规则拒绝的客户端将断开连接。

`add` 会将新规则添加到列表末尾，位于 reject 规则之后。若要允许另一台设备稍后连接，请将其规则放在 reject 规则之前：

```ros
/caps-man/access-list
add mac-address=02:00:00:00:20:01 action=accept comment=phone \
    place-before=[find comment="reject other clients"]
```

检查是否只有列表中列出的设备已连接。注册表会显示每个客户端所匹配接受规则的注释：

```ros
/caps-man/registration-table/print
```

```text
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, RX-SIGNAL
#  INTERFACE  SSID      MAC-ADDRESS        UPTIME      RX-SIGNAL
;;; laptop
0  cap2       ACL-Test  02:00:00:00:30:01  1m19s630ms  -45
;;; phone
1  cap1       ACL-Test  02:00:00:00:20:01  22s330ms    -45
```

日志会显示每次被拒绝的连接尝试及其客户端的 MAC 地址，此处为添加规则之前的手机：

```ros
/log/print where message~"forbidden by access-list"
```

```text
 2026-11-27 13:42:18 caps,info 02:00:00:00:20:01@cap1 rejected, forbidden by access-list
 2026-11-27 13:42:20 caps,info 02:00:00:00:20:01@cap1 rejected, forbidden by access-list
 2026-11-27 13:42:52 caps,info 02:00:00:00:20:01@cap1 rejected, forbidden by access-list
```

## RADIUS 认证 {#radius-authentication}

对于 WPA2 Enterprise，CAPsMAN 会将客户端认证转交给 RADIUS 服务器，此处位于 `192.168.99.10`。RADIUS 服务器会收到来自 CAPsMAN 路由器的请求，因此请在该服务器上将其地址添加为客户端：

```ros
/caps-man/security
add name=sec-radius authentication-types=wpa2-eap \
    eap-methods=passthrough encryption=aes-ccm
/radius
add address=192.168.99.10 secret="change-this-secret" service=wireless
/caps-man/configuration
set [find ssid=Office] security=sec-radius
```

为每个 SSID 配置一个 RADIUS 服务器时，设置 `/caps-man/aaa/set called-format=ssid`（默认的 `mac:ssid` 不匹配），并为每个 RADIUS 条目指定 `called-id=<SSID>`。`/caps-man/aaa` 还设置 MAC 认证时客户端 MAC 地址的写法，以及计费更新的频率。

## 升级 CAPs {#upgrade-the-caps}

CAPsMAN 可以将 CAPs 升级到其自身的 RouterOS 版本；它仅比较版本号，并忽略 CAP 的更新通道。`/caps-man/manager` 中的 `upgrade-policy` 为 `none`（默认）、`suggest-same-version`（升级失败时仍会配置 CAP）或 `require-same-version`（不会配置）。CAPsMAN 从 `package-path` 获取软件包，例如 `/upgrade`；路径为空时，它使用自身的软件包，并且只能升级架构与其相同的 CAPs。

## Monitor

- `/caps-man/remote-cap/print`：已连接的 CAPs，包含其地址、名称和状态（`Run`）。
- `/caps-man/radio/print`：无线设备及其接口。
- `/caps-man/interface/print detail`：各接口，包含 `current-state`、`current-channel` 和客户端数量。
- `/caps-man/registration-table/print`：各客户端，包含其接口、SSID 和信号。

## 相关页面 {#related-pages}

- [使用 CAPsMAN（wireless 软件包）的办公室 Wi-Fi](/docs/wireless/abgn/capsman/capsman-with-vlans)
- [用于 wireless 软件包的 CAPsMAN](/docs/wireless/abgn/capsman/docs/wireless/abgn/capsman)
- [WiFi CAPsMAN](/docs/wireless/wifi)，适用于 `wifi-qcom` 和 `wifi-qcom-ac` 接入点。
- CLI 参考：[`/caps-man/manager`](/docs/cli-reference/caps-man/manager) 及其他 `/caps-man` 菜单。
