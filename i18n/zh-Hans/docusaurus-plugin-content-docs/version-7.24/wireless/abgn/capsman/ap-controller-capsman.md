---
title: "AP Controller (CAPsMAN)"
description: 'CAPsMAN (Controlled Access Point System Manager) centralizes wireless network management by allowing a RouterOS server to configure multiple access points, handling client authentication and data forwarding. It supports unlimited CAPs with specific hardware limits, uses DTLS for secure management connections, and offers options for centralized or local data forwarding.'
tags:
  - 'capsman'
  - 'wireless-management'
  - 'dtls'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/capsman/ap-controller-capsman
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T04:00:57.402Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
本页介绍适用于运行 `wireless` 软件包（`/interface/wireless`）的设备的旧版 CAPsMAN（`/caps-man`）。如果您的设备使用 `/interface/wifi` 菜单（`wifi-qcom` / `wifi-qcom-ac` 软件包），请改为参阅 [WiFi CAPsMAN](/docs/wireless/wifi/capsman)。
:::

---

CAPsMAN 支持从集中配置界面向多台 MikroTik AP 设备应用无线设置。

更具体地说，受控接入点系统管理器（CAPsMAN）可实现无线网络管理的集中化，并可在必要时进行数据处理。使用 CAPsMAN 功能时，网络将由多个提供无线连接的“受控接入点”（CAP）和一个管理 AP 配置的“系统管理器”（CAPsMAN）组成。它还负责客户端认证，并可选进行数据转发。

当 CAP 由 CAPsMAN 控制时，只需为其提供与 CAPsMAN 建立连接所需的最低配置。传统上由 AP 执行的功能（例如访问控制、客户端认证）现在由 CAPsMAN 执行。CAP 设备现在只需负责无线链路层的加密/解密。

根据配置，数据要么转发至 CAPsMAN 进行集中处理（*default*），要么在 CAP 本地转发（本地转发模式）。

## 要求 {#requirements}

- 只要具备至少 Level 4 的 RouterOS 许可证，任何 RouterOS 设备都可以作为受控无线接入点（CAP）。
- CAPsMAN 服务器可以安装在任何 RouterOS 设备上，即使该设备本身没有无线接口。
- CAPsMAN 支持无限数量的 CAP（接入点）。
- 每个 CAP 最多 32 个射频。
- 每个主射频接口最多 32 个虚拟接口。
- 无法使用 Nv2 和 NStreme 专有协议。

---

## CAPsMAN 系统的简单设置 {#simple-setup-of-a-capsman-system}

![](/img/24386f7736bf211a.webp)

在深入了解 CAPsMAN 运行细节之前，先快速说明如何搭建最基本的系统：由一个 MikroTik 路由器管理两个 MikroTik AP 设备。CAPsMAN 的优势在于 CAP 设备无需配置；所有设置都在 CAPsMAN 服务器上完成。

CAPsMAN 的设置包括定义配置模板，然后将模板推送到可控的 AP 设备（CAP）。假设您的主路由器已连接到互联网且工作正常，可继续如下操作。

在中心设备（将作为 CAPsMAN 服务器）上，创建一个仅包含基本设置的新“Configuration”模板（网络名称、国家、本地 LAN 网桥接口、无线密码）：

![](/img/7c8e743432e137ce.webp)Add a new configuration profile:
![](/img/93fa941161ea2b1a.webp)
![](/img/78b31855d8f3b0d5.webp)

然后创建一条新的“Provisioning”规则，用于将已创建的配置模板分配给 CAP 设备：

![](/img/b976b0971eb21c10.webp)

在 CAPsMAN 上，最后只需将其启用：

![](/img/69dbb61f857cb034.webp)

大多数 MikroTik AP 设备开箱即支持 CAP 模式。只需确保它们与 CAPsMAN 位于同一网络，然后按住复位按钮启动设备即可。

例如，在 CAP 设备处于关闭状态时，将其连接到 CAPsMAN 设备的某个 LAN 端口，然后按住 reset 按钮，并给 CAP 设备上电。持续按住该按钮，直到 User LED 常亮，然后松开按钮以开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（按住按钮的总时间约为 10 秒）。

设备现在会出现在 CAPsMAN 的“Remote CAP”菜单中，并会按照 provisioning 设置，使用配置模板完成“预配置”。有关如何手动调整所有设置的更多详情，请继续阅读本文档。

### CAP 与 CAPsMAN 的连接 {#cap-to-capsman-connection}

为使 CAPsMAN 系统正常工作并提供无线连接，CAP 必须与 CAPsMAN 建立管理连接。管理连接可通过 MAC 或 IP 层协议建立，并使用“DTLS”进行安全保护。

CAP 也可以将客户端数据连接转交给 Manager，但该数据连接并不受安全保护。如果认为确有必要，则需要采用其他数据安全手段，例如 IPsec 或加密隧道。

CAP 与 CAPsMAN 之间的连接可通过 2 种传输协议建立（通过二层和三层）。

- MAC 层连接特性：
  - CAP 上无需进行 IP 配置。
  - CAP 与 CAPsMAN 必须位于同一二层网段，无论是物理网段还是虚拟网段（借助 L2 隧道）。
- IP 层（UDP）连接特性：
  - 必要时可以穿越 NAT。
  - CAP 必须能够使用 IP 协议访问到 CAPsMAN。
  - 如果 CAP 与 CAPsMAN 不在同一 L2 网段，则必须为 CAP 配置 CAPsMAN 的 IP 地址，因为基于 IP 多播的发现机制无法在三层网络中工作。

为了与 CAPsMAN 建立连接，CAP 会执行发现过程。在发现期间，CAP 尝试联系 CAPsMAN 并构建可用 CAPsMAN 列表。CAP 尝试使用以下方式联系可用的 CAPsMAN：

- 已配置的管理器 IP 地址列表。
- 从 DHCP server 获取的 CAPsMAN IP 地址列表。
- 在已配置的接口上同时使用 IP 和 MAC 层协议进行广播。

构建可用 CAPsMAN 列表后，CAP 根据以下规则选择 CAPsMAN：

- 如果 **caps-man-names** 参数指定了允许的管理器名称（CAPsMAN 的 `/system/identity`），CAP 会优先选择列表中更靠前的 CAPsMAN；如果列表为空，则连接到任一可用的管理器。
- 具有 MAC 层连通性的合适管理器优先于具有 IP 连通性的管理器。

选择管理器后，CAP 尝试建立 DTLS 连接。支持以下认证模式：

- CAP 和 CAPsMAN 均未配置证书——不进行认证。
- 仅 Manager 配置了证书——CAP 会检查 CAPsMAN 的证书，但 CAP 即使没有合适的受信任 CA 证书也不会失败；CAPsMAN 必须配置 **require-peer-certificate=no**，才能与未持有证书的 CAP 建立连接。
- CAP 和 CAPsMAN 均配置了证书——双向认证。

DTLS 连接建立后，CAP 可选择检查 CAPsMAN 提供的证书的 CommonName 字段。**caps-man-certificate-common-names** 参数包含允许的 CommonName 值列表。如果该列表不为空，则 CAPsMAN 必须配置证书。如果该列表为空，则 CAP 不检查 CommonName 字段。

如果 CAPsMAN 或 CAP 与网络断开连接，则将在约 10-20 秒内检测到 CAP 与 CAPsMAN 之间的连接丢失。

#### CAP 自动锁定到 CAPsMAN {#cap-auto-locking-to-capsman}

CAP 可配置为自动锁定到特定的 CAPsMAN 服务器。锁定功能的实现方式是：记录 CAP 所锁定到的 CAPsMAN 的证书 CommonName，并在后续所有连接中检查该 CommonName。由于此功能使用证书 CommonName 实现，因此必须使用证书才能正常进行锁定。

使用以下命令启用锁定：

```
[admin@CAP] > /interface/wireless/cap/set lock-to-caps-man=yes
```

当 CAP 连接到合适的 CAPsMAN 并锁定到该服务器后，将显示如下：

```
[admin@wtp] > /interface/wireless/cap/print
...
        locked-caps-man-common-name: CAPsMAN-000C424C30F3
```

此后，CAP 将仅连接到具有该 CommonName 的 CAPsMAN，直到通过设置 **lock-to-caps-man=no** 清除锁定要求为止。如果需要强制 CAP 锁定到另一个 CAPsMAN，则必须采用此方法：先设置 **lock-to-caps-man=no**，再设置 **lock-to-caps-man=yes**。

请注意，通过设置 **caps-man-certificate-common-names**，可以手动将 CAP“锁定”到 CAPsMAN。

#### 自动证书 {#auto-certificates}

在需要证书时（例如用于自动锁定功能），为简化 CAPsMAN 和 CAP 的配置，可以将 CAPsMAN 配置为自动生成所需证书，并将 CAP 配置为向 CAPsMAN 请求证书。

**自动证书不提供完整的公钥基础设施**，仅用于简单部署。如果需要更复杂的 PKI（支持合适的证书有效期、多级 CA 证书、证书续期），则必须使用其他方式，例如手动分发证书或 SCEP。

CAPsMAN has the following certificate settings:

- **certificate** - this is a CAPsMAN certificate, private key must be available for this certificate. If set to **none**, CAPsMAN will operate in no-certificate mode and none of the certificate requiring features will work. If set to **auto**, CAPsMAN will attempt to issue a certificate to itself using the CA certificate (see **ca-certificate** description). Note that CommonName for the automatically issued certificate will be `CAPsMAN-<mac address>` and validity period will be the same as for the CA certificate.
- **ca-certificate** - this is the CA certificate that CAPsMAN will use when issuing a certificate for itself if necessary (see **certificate** description) and when signing certificate requests from CAPs. If set to **none**, CAPsMAN will not be able to issue a certificate to itself or sign certificate requests from CAPs. If set to **auto**, CAPsMAN will generate a self-signed CA certificate to use as CA certificate. CommonName for this certificate will take the form `CAPsMAN-CA-<mac address>` and validity period will be from 1970-01-01 until 2038-01-18.

When CAPsMAN auto-generates certificates, this will be reflected like this:

```
[admin@CM] /caps-man/manager> pr
                   enabled: yes
               certificate: auto
            ca-certificate: auto
  require-peer-certificate: no
     generated-certificate: CAPsMAN-000C424C30F3
  generated-ca-certificate: CAPsMAN-CA-000C424C30F3
```

And certificates:

```
[admin@CM] /certificate> print detail
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, 
A - authority, I - issued, R - revoked, E - expired, T - trusted 
 0 K   A T name="CAPsMAN-CA-000C424C30F3" common-name="CAPsMAN-CA-000C424C30F3" key-size=2048 
           days-valid=24854 trusted=yes 
           key-usage=digital-signature,key-encipherment,data-encipherment,key-cert-sign,crl-sign 
           serial-number="1" fingerprint="69d77bbb45c50afd2d6c1785c2a3d72596b8a5f6" 
           invalid-before=1970-01-01 00:00:01 invalid-after=2038-01-18 03:14:07 

 1 K   I   name="CAPsMAN-000C424C30F3" common-name="CAPsMAN-000C424C30F3" key-size=2048 
           days-valid=24854 trusted=no key-usage=digital-signature,key-encipherment 
           ca=CAPsMAN-CA-000C424C30F3 serial-number="1" 
           fingerprint="e853ddb9d41fc139083a176ab164331bc24bc5ed" 
           invalid-before=1970-01-01 00:00:01 invalid-after=2038-01-18 03:14:07 
```

CAP can be configured to request a certificate from CAPsMAN. In order for this to work, CAP must be configured with the setting **certificate=request** and CAPsMAN must have a CA certificate available (either specified in the **ca-certificate** setting or auto-generated).

CAP will initially generate a private key and a certificate request with CommonName of the form `CAP-<mac address>`. When CAP establishes connection with CAPsMAN, CAP will request CAPsMAN to sign its certificate request. If this succeeds, CAPsMAN will send CA certificate and newly issued certificate to CAP. CAP will import these certificates into its certificate store:

```
[admin@CAP] > /interface/wireless/cap/print
...
              requested-certificate: cert_2
        locked-caps-man-common-name: CAPsMAN-000C424C30F3
[admin@CAP] > /certificate/print detail 
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, 
A - authority, I - issued, R - revoked, E - expired, T - trusted 
 0       T name="cert_1" issuer=CN=CAPsMAN-CA-000C424C30F3 common-name="CAPsMAN-CA-000C424C30F3" 
            key-size=2048 days-valid=24837 trusted=yes 
            key-usage=digital-signature,key-encipherment,data-encipherment,key-cert-sign,crl-sign 
            serial-number="1" fingerprint="69d77bbb45c50afd2d6c1785c2a3d72596b8a5f6" 
            invalid-before=1970-01-01 00:00:01 invalid-after=2038-01-18 03:14:07 

 1 K     T name="cert_2" issuer=CN=CAPsMAN-CA-000C424C30F3 common-name="CAP-000C4200C032" 
            key-size=2048 days-valid=24837 trusted=yes 
            key-usage=digital-signature,key-encipherment serial-number="2" 
            fingerprint="2c85bf2fbc9fc0832e47cd2773a6f4b6af35ef65" 
            invalid-before=1970-01-01 00:00:01 invalid-after=2038-01-18 03:14:07 
```

On subsequent connections to CAPsMAN, CAP will use the generated certificate.

---

## CAP Configuration

When an AP is configured to be controlled by CAPsMAN, configuration of the managed wireless interfaces on the AP is ignored *(exceptions: antenna-gain, antenna-mode)*. Instead, the AP accepts configuration for the managed interfaces from CAPsMAN.

:::warning
The CAP wireless interfaces that are managed by CAPsMAN and whose traffic is being forwarded to CAPsMAN (i.e., they are not in *local forwarding* mode) are shown as *disabled*, with the note **Managed by CAPsMAN**. Those interfaces that are in *local forwarding* mode (traffic is locally managed by CAP, and only management is done by CAPsMAN) are not shown disabled, but the note **Managed by CAPsMAN** is shown
:::

CAP behavior of AP is configured in the `/interface/wireless/cap` menu. From there you can:

- Disable or enable CAP feature on the device.
- Set list of wireless interfaces to be controlled by Manager.
- Set list of interfaces over which CAP should attempt to discover Manager.
- Set list of Manager IP addresses that CAP will attempt to contact during discovery.
- Set list of Manager names that CAP will attempt to connect.
- Set list of Manager certificate CommonNames that CAP will connect to.
- Set bridge to which interfaces should be added when local forwarding mode is used.

Each wireless interface on a CAP that is under CAPsMAN control appears as a virtual interface on the CAPsMAN. This provides maximum flexibility in data forwarding control using regular RouterOS features, such as routing, bridging, firewall, etc.

## CAPsMAN Configuration Concepts

Many wireless interface settings are able to be grouped together into named groups ('profiles') that simplify the reuse of configuration - for example, common configuration settings can be configured in a 'configuration profile' and multiple interfaces can then refer to that profile. At the same time, any profile setting can be overridden directly in an interface configuration for maximum flexibility.

Currently there are the following setting groups:

- channel - Channel related settings, such as frequency and width.
- datapath - Data forwarding related settings, such as bridge to which a particular interface should be automatically added as a port.
- security - Security related settings, such as allowed authentication types or passphrase.
- configuration - Main wireless settings group, includes settings such as SSID, and additionally binds together other setting groups - that is, configuration profile can refer to channel, security, etc., named setting groups. Additionally, any setting can be overridden directly in configuration profile.

Interface settings bind together all setting groups, but additionally any setting can be overridden directly in interface settings.

By means of setting groups, configuration is organized in a hierarchical structure with the interface (actual user of configuration) as the root. In order to figure out the effective value of some setting, this structure is consulted in a fashion where a higher level setting value overrides a lower level value.

For example, when the WPA2 passphrase to be used by a particular interface needs to be found, the following places are consulted and the first place with the WPA2 passphrase configured specifies the effective passphrase. "->" denotes referring to the setting profile (if configured):

- interface passphrase
- interface->security passphrase
- interface->configuration passphrase
- interface->configuration->security passphrase

There are 2 types of interfaces on CAPsMAN - "master" and "slave". The master interface holds the configuration for an actual wireless interface (radio), while a slave interface links to the master interface and is intended to hold the configuration for a Virtual-AP (multiple SSID support). There are settings that are meaningful only for the master interface, i.e. mainly hardware setup related settings such as radio channel settings. Note that in order for a radio to accept clients, its master interface needs to be enabled. Slave interfaces will become operational only if enabled and the master interface is enabled.

Interfaces on CAPsMAN can be static or dynamic. Static interfaces are stored in RouterOS configuration and will persist across reboots. Dynamic interfaces exist only while a particular CAP is connected to CAPsMAN.

### CAPsMAN Global Configuration

Settings to enable CAPsMAN functionality are found in the `/caps-man/manager` menu:

| Property | Description |
| :-- | :-- |
| **enabled** (*yes \| no*; Default: **no**) | Disable or enable CAPsMAN functionality |
| **certificate** (*auto \| certificate name \| none*; Default: **none**) | Device certificate |
| **ca-certificate** (*auto \| certificate name \| none*; Default: **none**) | Device CA certificate |
| **require-peer-certificate** (*yes \| no*; Default: **no**) | Require all connecting CAPs to have a valid certificate |
| **package-path** (*string \|*; Default: ) | Folder location for the RouterOS packages. For example, use "/upgrade" to specify the upgrade folder from the files section. If an empty string is set, CAPsMAN can use built-in RouterOS packages, note that in this case only CAPs with the same architecture as CAPsMAN will be upgraded. |
| **upgrade-policy** (*none \| require-same-version \| suggest-same-version*; Default: **none**) | Upgrade policy options<ul><li>none - do not perform an upgrade</li><li>require-same-version - CAPsMAN suggests to upgrade the CAP RouterOS version and if it fails it will not provision the CAP. (Manual provision is still possible)</li><li>suggest-same-version - CAPsMAN suggests to upgrade the CAP RouterOS version and if it fails it will still be provisioned</li></ul> |

### Radio Provisioning

CAPsMAN distinguishes between CAPs based on an identifier. The identifier is generated based on the following rules:

- if CAP provided a certificate, the identifier is set to the Common Name field in the certificate.
- Otherwise the identifier is based on Base-MAC provided by CAP in the form: '[XX:XX:XX:XX:XX:XX]'.

When the DTLS connection with the CAP is successfully established (which means that the CAP identifier is known and valid), CAPsMAN makes sure there is no stale connection with the CAP using the same identifier. Currently connected CAPs are listed in the `/caps-man/remote-cap` menu:

```
[admin@CM] /caps-man> remote-cap print
 # ADDRESS                                    IDENT           STATE               RADIOS
 0 00:0C:42:00:C0:32/27044                    MT-000C4200C032 Run                      1
```

CAPsMAN distinguishes between actual wireless interfaces (radios) based on their builtin MAC address (radio-mac). This implies that it is impossible to manage two radios with the same MAC address on one CAPsMAN. Radios currently managed by CAPsMAN (provided by connected CAPs) are listed in the `/caps-man/radio` menu:

```
[admin@CM] /caps-man> radio print
Flags: L - local, P - provisioned 
 #    RADIO-MAC         INTERFACE                               REMOTE-AP-IDENT
 0  P 00:03:7F:48:CC:07 cap1                                    MT-000C4200C032
```

When CAP connects, CAPsMAN at first tries to bind each CAP radio to CAPsMAN master interface based on radio-mac. If an appropriate interface is found, the radio gets set up using master interface configuration and configuration of slave interfaces that refer to the particular master interface. At this moment the interfaces (both master and slaves) are considered bound to the radio and the radio is considered provisioned.

If no matching master interface for radio is found, CAPsMAN executes 'provisioning rules'. Provisioning rules are an ordered list of rules that contain settings that specify which radio to match and settings that specify what action to take if a radio matches.

Provisioning rules for matching radios are configured in `/caps-man/provisioning` menu:

| Property | Description |
| :-- | :-- |
| **action** (*create-disabled \| create-enabled \| create-dynamic-enabled \| none*; Default: **none**) | Action to take if a rule match is specified by the following settings:<ul><li><strong>create-disabled</strong> - create disabled static interfaces for the radio. I.e., the interfaces will be bound to the radio, but the radio will not be operational until the interface is manually enabled;</li><li><strong>create-enabled</strong> - create enabled static interfaces. I.e., the interfaces will be bound to the radio and the radio will be operational;</li><li><strong>create-dynamic-enabled</strong> - create enabled dynamic interfaces. I.e., the interfaces will be bound to the radio, and the radio will be operational;</li><li><strong>none</strong> - do nothing, leave the radio in a non-provisioned state;</li></ul> |
| **comment** (*string*; Default: ) | Short description of the Provisioning rule |
| **common-name-regexp** (*string*; Default: ) | Regular expression to match radios by common name |
| **hw-supported-modes** (*a\|a-turbo\|ac\|an\|b\|g\|g-turbo\|gn*; Default: ) | Match radios by supported wireless modes |
| **identity-regexp** (*string*; Default: ) | Regular expression to match radios by router identity |
| **ip-address-ranges** (*IpAddressRange[,IpAddressRanges] max 100x*; Default: **""**) | Match CAPs with IPs within the configured address range. |
| **master-configuration** (*string*; Default: ) | If **action** specifies creating interfaces, then a new master interface with its configuration set to this configuration profile will be created |
| **name-format** (*cap \| identity \| prefix \| prefix-identity*; Default: **cap**) | Specify the syntax of the CAP interface name creation<ul><li>cap - default name</li><li>identity - CAP boards <code>/system/identity</code> name</li><li>prefix - name from the name-prefix value</li><li>prefix-identity - name from the name-prefix value and the CAP boards <code>/system/identity</code> name</li></ul> |
| **name-prefix** (*string*; Default: ) | Name prefix which can be used in the name-format for creating the CAP interface names |
| **radio-mac** (*MAC address*; Default: **00:00:00:00:00:00**) | MAC address of radio to be matched, empty MAC (00:00:00:00:00:00) means match all MAC addresses |
| **slave-configurations** (*string*; Default: ) | If **action** specifies creating interfaces, then a new slave interface for each configuration profile in this list is created. |

:::warning
If no rule matches the radio, then an implicit default rule with action **create-enabled** and no configurations set is executed.
:::

To get the active provisioning matchers:

```
[admin@CM] /caps-man/provisioning> print
Flags: X - disabled 
 0   radio-mac=00:00:00:00:00:00 action=create-enabled master-configuration=main-cfg 
     slave-configurations=virtual-ap-cfg name-prefix=""
```

For user's convenience there are commands that allow the re-execution of the provisioning process for some radio or all radios provided by some AP:

```
[admin@CM] > /caps-man/radio/provision 0
```

and:

```
[admin@CM] > /caps-man/remote-cap/provision 0
```

### Interface Configuration

CAPsMAN interfaces are managed in the `/caps-man/interface` menu:

```
[admin@CM] > /caps-man/interface/print          
Flags: M - master, D - dynamic, B - bound, X - disabled, I - inactive, R - running 
 #      NAME                                 RADIO-MAC         MASTER-INTERFACE                               
 0 M BR cap2                                 00:0C:42:1B:4E:F5 none                                           
 1   B  cap3                                 00:00:00:00:00:00 cap2                   

```

### Master Configuration Profiles

Configuration profiles permit pre-defined 'top level' master settings to be applied to CAP radios being provisioned.

Configuration Profiles are configured in the `/caps-man/configuration` menu:

| Property | Description |
| :-- | :-- |
| **channel** (*list*; Default: ) | User defined list taken from Channel names (`/caps-man/channels`) |
| **channel.band** (*2ghz-b \| 2ghz-b/g \| 2ghz-b/g/n \| 2ghz-onlyg \| 2ghz-onlyn \| 5ghz-a \| 5ghz-a/n \| 5ghz-onlyn \| 5ghz-a/n/ac \| 5ghz-only-ac*; Default: ) | Defines a set of used channels. |
| **channel.control-channel-width** (*40mhz-turbo \| 20mhz \| 10mhz \| 5mhz*; Default: ) | Defines a set of used channel widths. |
| **channel.extension-channel** (*Ce \| Ceee \| eC \| eCee \| eeCe \| eeeC \| xx \| xxxx \| disabled*; Default: ) | Extension channel configuration. (E.g. Ce = extension channel is above Control channel, eC = extension channel is below Control channel) |
| **channel.frequency** (*integer [0..4294967295]*; Default: ) | Channel frequency value in MHz on which the AP will operate. If left blank, CAPsMAN will automatically determine the best frequency that is least occupied. |
| **channel.reselect-interval** (*time [00:00:00]*; *[00:00:00..00:00:00];* Default: ) | The interval after which the least occupied frequency is chosen, can be defined as a random interval, ex. as "30m..60m". Works only if **channel.frequency** is left blank. |
| **channel.save-selected** (*yes \| no*; Default: **no**) | If channel frequency is chosen automatically and **channel.reselect-interval** is used, then the last picked frequency is saved. |
| **channel.secondary-frequency** (*integer [0..4294967295]*; Default: **auto**) | Specifies the second frequency that will be used for 80+80MHz configuration. Set it to **Disabled** in order to disable 80+80MHz capability. |
| **channel.skip-dfs-channels** (*yes \| no*; Default: **no**) | If **channel.frequency** is left blank, the selection will skip DFS channels |
| **channel.tx-power** (*integer [-30..40]*; Default: ) | TX Power for CAP interface (for the whole interface not for individual chains) in dBm. It is not possible to set higher than allowed by country regulations or interface. By default max allowed by country or interface is used. |
| **channel.width** (; Default: ) | Sets Channel Width in MHz. |
| **comment** (*string*; Default: ) | Short description of the Configuration profile |
| **country** (*name of the country \| no\_country\_set*; Default: **no\_country\_set**) | Limits available bands, frequencies and maximum transmit power for each frequency. Also specifies default value of **scan-list**. Value *no\_country\_set* is an FCC-compliant set of channels. |
| **datapath** (*list*; Default: ) | User defined list taken from Datapath names (`/caps-man/datapath`) |
| **datapath.bridge** (*list*; Default: ) | Bridge to which particular interface should be automatically added as a port |
| **datapath.bridge-cost** (*integer [1..*200000000*]*; Default: ) | bridge port cost to use when adding as a bridge port |
| **datapath.bridge-horizon** (*integer [0..4294967295]*; Default: ) | bridge horizon to use when adding as bridge port |
| **datapath.client-to-client-forwarding** (*yes \| no*; Default: **no**) | controls if client-to-client forwarding between wireless clients connected to interface should be allowed, In local forwarding mode, this function is performed by CAP; otherwise, it is performed by CAPsMAN |
| **datapath.interface-list** (; Default: ) |  |
| **datapath.l2mtu** (; Default: ) | set Layer2 MTU size |
| **datapath.local-forwarding** (*yes \| no*; Default: **no**) | controls forwarding mode |
| **datapath.mtu** (; Default: ) | set MTU size |
| **datapath.openflow-switch** (; Default: ) | OpenFlow switch port (when enabled) to add interface to |
| **datapath.vlan-id** (*integer [1..4095]*; Default: ) | VLAN ID to assign to interface if vlan-mode enables use of VLAN tagging |
| **datapath.vlan-mode** (*use-service-tag \| use-tag*; Default: ) | Enables and specifies the type of VLAN tag to be assigned to the interface (causes all received data to get tagged with VLAN tag and allows the interface to only send out data tagged with given tag) |
| **disconnect-timeout** (; Default: ) |  |
| **distance** (; Default: ) |  |
| **frame-lifetime** (; Default: ) |  |
| **guard-interval** (*any \| long*; Default: **any**) | Whether to allow the use of short guard interval (refer to 802.11n MCS specification to see how this may affect throughput). "any" will use either short or long, depending on data rate, "long" will use long only. |
| **hide-ssid** (*yes \| no*; Default: ) | <ul><li><em>yes</em> - AP does not include SSID in the beacon frames and does not reply to probe requests that have broadcast SSID.</li><li><em>no</em> - AP includes SSID in the beacon frames and replies to probe requests that have broadcast SSID.</li></ul>This property has effect only in AP mode. Setting it to <em>yes</em> can remove this network from the list of wireless networks that are shown by some client software. Changing this setting does not improve the security of the wireless network, because SSID is included in other frames sent by the AP. |
| **hw-protection-mode** (; Default: ) |  |
| **hw-retries** (; Default: ) |  |
| **installation** (*any \| indoor \| outdoor*; Default: **any**) |  |
| **keepalive-frames** (*enabled \| disabled*; Default: **enabled**) |  |
| **load-balancing-group** (*string*; Default: ) | Tags the interface to the load balancing group. For a client to connect to interface in this group, the interface should have the same number of already connected clients as all other interfaces in the group or smaller. Useful in setups where ranges of CAPs mostly overlap. |
| **max-sta-count** (*integer [1..2007]*; Default: ) | Maximum number of associated clients. |
| **mode** (; Default: **ap**) | Set operational mode. Only ap is currently supported. |
| **multicast-helper** (*default \| disabled \| full*; Default: **default**) | When set to full multicast packets will be sent with unicast destination MAC address, resolving multicast problems on a wireless link. This option should be enabled only on the access point; clients should be configured in <strong>station-bridge</strong> mode.<ul><li>disabled - disables the helper and sends multicast packets with multicast destination MAC addresses</li><li>full - all multicast packet mac addresses are changed to unicast mac addresses prior to sending them out</li><li>default - default choice that currently is set to <em>disabled</em>. Value can be changed in future releases.</li></ul> |
| **name** (*string*; Default: ) | Descriptive name for the Configuration Profile |
| **rates** (; Default: ) | User defined list taken from Rates names (`/caps-man/rates`) |
| **rates.basic** (*1Mbps \| 2Mbps \| 5.5Mbps \| 6Mbps \| 9Mbps \| 11Mbps \| 12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps*; Default: ) |  |
| **rates.supported** (*1Mbps \| 2Mbps \| 5.5Mbps \| 6Mbps \| 9Mbps \| 11Mbps \| 12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps*; Default: ) |  |
| **rates.ht-basic-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7**) | [Modulation and Coding Schemes](https://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates) that every connecting client must support. Refer to 802.11n for MCS specification. |
| **rates.ht-supported-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7; mcs-8; mcs-9; mcs-10; mcs-11; mcs-12; mcs-13; mcs-14; mcs-15; mcs-16; mcs-17; mcs-18; mcs-19; mcs-20; mcs-21; mcs-22; mcs-23**) | [Modulation and Coding Schemes](https://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates) that this device advertises as supported. Refer to 802.11n for MCS specification. |
| **rates.vht-basic-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **none**) | <a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">Modulation and Coding Schemes</a> that every connecting client must support. Refer to 802.11ac for MCS specification. You can set MCS interval for each of Spatial Stream <br/><ul><li><em>none</em> - will not use selected Spatial Stream</li><li><em>MCS 0-7</em> - client must support MCS-0 to MCS-7</li><li><em>MCS 0-8</em> - client must support MCS-0 to MCS-8</li><li><em>MCS 0-9</em> - client must support MCS-0 to MCS-9</li></ul> |
| **rates.vht-supported-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **none**) | <a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">Modulation and Coding Schemes</a> that this device advertises as supported. Refer to 802.11ac for MCS specification. You can set MCS interval for each of Spatial Stream <br/><ul><li><em>none</em> - will not use selected Spatial Stream</li><li><em>MCS 0-7</em> - devices will advertise as supported MCS-0 to MCS-7</li><li><em>MCS 0-8</em> - devices will advertise as supported MCS-0 to MCS-8</li><li><em>MCS 0-9</em> - devices will advertise as supported MCS-0 to MCS-9</li></ul> |
| **rx-chains** (*list of integer [0..3]*; Default: **0**) | Which antennas to use for receiving. |
| **security** (*string*; Default: **none**) | Name of security configuration from `/caps-man/security` |
| **security.authentication-types** (*list of string*; Default: **none**) | Specify the type of Authentication from **wpa-psk**, **wpa2-psk**, **wpa-eap** or **wpa2-eap** |
| **security.disable-pmkid** (; Default: ) |  |
| **security.eap-methods** (*eap-tls \| passthrough*; Default: **none**) | <ul><li>eap-tls - Use built-in EAP TLS authentication.</li><li>passthrough - Access point will relay authentication process to the RADIUS server.</li></ul> |
| **security.eap-radius-accounting** (; Default: ) |  |
| **security.encryption** (*aes-ccm \| tkip*; Default: ) | Set type of unicast encryption algorithm used |
| **security.group-encryption** (*aes-ccm \| tkip*; Default: **aes-ccm**) | Access Point advertises one of these ciphers, multiple values can be selected. Access Point uses it to encrypt all broadcast and multicast frames. Client attempts connection only to Access Points that use one of the specified group ciphers.<ul><li>tkip - Temporal Key Integrity Protocol - encryption protocol, compatible with legacy WEP equipment, but enhanced to correct some of the WEP flaws.</li><li>aes-ccm - more secure WPA encryption protocol, based on the reliable AES (Advanced Encryption Standard). Networks free of WEP legacy should use only this cipher.</li></ul> |
| **security.group-key-update** (*time: 30s..1h*; Default: **5m**) | Controls how often Access Point updates the group key. This key is used to encrypt all broadcast and multicast frames. property only has effect for Access Points. |
| **security.passphrase** (*string*; Default: ) | WPA or WPA2 pre-shared key |
| **security.tls-certificate** (*none \| name*; Default: ) | Access Point always needs a certificate when `security.tls-mode` is set to a value other than `no-certificates`. |
| **security.tls-mode** (*verify-certificate \| dont-verify-certificate \| no-certificates \| verify-certificate-with-crl*; Default: ) | This property has effect only when <strong>security.eap-methods</strong> contains <em>eap-tls</em>.<ul><li>verify-certificate - Require the remote device to have a valid certificate. Check that it is signed by a known certificate authority. No additional identity verification is done. The certificate may include information about time period during which it is valid. If the router has incorrect time and date, it may reject valid certificate because router's clock is outside that period. See also the <a href="/docs/authentication-authorization-accounting/certificates"> Certificates</a> configuration.</li><li>dont-verify-certificate - Do not check certificate of the remote device. Access Point will not require client to provide certificate.</li><li>no-certificates - Do not use certificates. TLS session is established using 2048 bit anonymous Diffie-Hellman key exchange.</li><li>verify-certificate-with-crl - Same as verify-certificate but also checks if the certificate is valid by checking the Certificate Revocation List.</li></ul> |
| **ssid** (*string (0..32 chars)*; Default: ) | SSID (service set identifier) is a name broadcast in the beacons that identifies wireless network. |
| **tx-chains** (*list of integer [0..3]*; Default: **0**) | Which antennas to use for transmission. |

### Channel Groups

Channel group settings allow for the configuration of lists of radio channel related settings, such as radio band, frequency, Tx Power extension channel and width.

Channel group settings are configured in the Channels profile menu `/caps-man/channels`

| Property | Description |
| :-- | :-- |
| **band** (*2ghz-b \| 2ghz-b/g \| 2ghz-b/g/n \| 2ghz-onlyg \| 2ghz-onlyn \| 5ghz-a \| 5ghz-a/n \| 5ghz-onlyn*; Default: ) | Defines operational radio frequency band and mode taken from hardware capability of wireless card |
| **comment** (*string*; Default: ) | Short description of the Channel Group profile |
| **extension-channel** (*Ce \| Ceee \| eC \| eCee \| eeCe \| eeeC \| disabled*; Default: ) | Extension channel configuration. (E.g. Ce = extension channel is above Control channel, eC = extension channel is below Control channel) |
| **frequency** (*integer [0..4294967295]*; Default: ) | Channel frequency value in MHz on which the AP will operate. |
| **name** (*string*; Default: ) | Descriptive name for the Channel Group Profile |
| **tx-power** (*integer [-30..40]*; Default: ) | TX Power for the CAP interface (for the whole interface not for individual chains) in dBm. It is not possible to set higher than allowed by country regulations or interface. By default, the max allowed by country or interface is used. |
| **width** (; Default: ) | Sets Channel Width in MHz. (E.g. 20, 40) |
| **save-selected** (; Default: **yes**) | Saves selected channel for the CAP Radio - will select this channel after the CAP reconnects to CAPsMAN and use it till the channel Re-optimize is done for this CAP. |

### Datapath Configuration

Datapath settings control data forwarding related aspects. On CAPsMAN datapath settings are configured in the datapath profile menu `/caps-man/datapath` or directly in a configuration profile or an interface menu as settings with the **datapath.** prefix.

There are 2 major forwarding modes:

- Local forwarding mode, where CAP is locally forwarding data to and from the wireless interface.
- Manager forwarding mode, where CAP sends to CAPsMAN all data received over wireless and only sends out the wireless data received from CAPsMAN. In this mode even client-to-client forwarding is controlled and performed by CAPsMAN.

Forwarding mode is configured on a per-interface basis - so if one CAP provides 2 radio interfaces, one can be configured to operate in local forwarding mode and the other in manager forwarding mode. The same applies to Virtual-AP interfaces - each can have a different forwarding mode from the master interface or other Virtual-AP interfaces.

Most of the datapath settings are used only when in manager forwarding mode, because in local forwarding mode CAPsMAN does not have control over data forwarding.

There are the following datapath settings:

- bridge -- bridge interface to add interface to, as a bridge port, when enabled.
- bridge-cost -- bridge port cost to use when adding as a bridge port.
- bridge-horizon -- bridge horizon to use when adding as a bridge port.
- client-to-client-forwarding -- controls if client-to-client forwarding between wireless clients connected to the interface should be allowed, in local forwarding mode this function is performed by CAP, otherwise it is performed by CAPsMAN.
- local-forwarding -- controls forwarding mode.
- openflow-switch -- OpenFlow switch to add interface to, as a port when enabled.
- vlan-id -- VLAN ID to assign to the interface if vlan-mode enables use of VLAN tagging.
- vlan-mode -- VLAN tagging mode specifies if VLAN tag should be assigned to the interface (causes all received data to get tagged with the VLAN tag and allows the interface to only send out data tagged with the given tag).

### Local Forwarding Mode

In this mode, the wireless interface on the CAP behaves as a normal interface and takes part in normal data forwarding. The wireless interface will accept/pass data to the networking stack on the CAP. CAPsMAN will not participate in data forwarding and will not process any of the data frames. It will only control interface configuration and client association process.

The wireless interface on CAP will change its configuration to 'enabled' and its state and some relevant parameters (e.g. mac-address, arp, mtu) will reflect that of the interface on CAPsMAN. Note that wireless-related configuration **will not** reflect the actual interface configuration as applied by CAPsMAN:

```
[admin@CAP] /interface/wireless> pr
Flags: X - disabled, R - running 
 0  R ;;; managed by CAPsMAN
      ;;; channel: 5180/20-Ceee/ac, SSID: master, local forwarding
      name="wlan2" mtu=1500 mac-address=00:03:7F:48:CC:07 arp=enabled 
      interface-type=Atheros AR9888 mode=ap-bridge ssid="merlin" 
      frequency=5240 band=5ghz-a/n channel-width=20/40mhz-eC scan-list=default
      ...
```

Virtual-AP interfaces in local forwarding mode will appear as enabled and dynamic Virtual-AP interfaces:

```
[admin@CAP] /interface> pr
Flags: D - dynamic, X - disabled, R - running, S - slave 
 #     NAME                                TYPE         MTU L2MTU  MAX-L2MTU
 ...
 2  RS ;;; managed by CAPsMAN
       ;;; channel: 5180/20-Ceee/ac, SSID: master, local forwarding
       wlan2                               wlan        1500  1600
 3 DRS ;;; managed by CAPsMAN
       ;;; SSID: slave, local forwarding
       wlan6                               wlan        1500  1600
 ...
[admin@CAP] /interface> wireless pr   
Flags: X - disabled, R - running 
 ...
 2  R ;;; managed by CAPsMAN
      ;;; SSID: slave, local forwarding
      name="wlan6" mtu=1500 mac-address=00:00:00:00:00:00 arp=enabled 
      interface-type=virtual-AP master-interface=wlan2 
```

The fact that Virtual-AP interfaces are added as dynamic somewhat limits static configuration possibilities on CAP for data forwarding, such as assigning addresses to the Virtual-AP interface. This does not apply to the master wireless interface.

To overcome this, it is possible to use the static-virtual setting on the CAP which will create Static Virtual Interfaces instead of Dynamic and allows the possibility to assign IP configuration to those interfaces. The MAC address is used to remember each static-interface when applying the configuration from the CAPsMAN. If two or more static interfaces have the same MAC address the configuration could be applied in random order.

To facilitate data forwarding configuration, CAP can be configured with a bridge to which interfaces are automatically added as ports when interfaces are enabled by CAPsMAN. This can be done in the `/interface/wireless/cap` menu.

### Manager Forwarding Mode

In this mode CAP sends all data received over wireless to CAPsMAN and only sends out over wireless data received from CAPsMAN. CAPsMAN has full control over data forwarding including client-to-client forwarding. The wireless interface on CAP is disabled and does not participate in networking:

```
 ...
 1 X  ;;; managed by CAPsMAN
      ;;; channel: 5180/20-Ceee/ac, SSID: master, manager forwarding
      name="wlan2" mtu=1500 mac-address=00:03:7F:48:CC:07 arp=enabled 
      interface-type=Atheros AR9888 mode=ap-bridge ssid="merlin" 
 ...
```

Virtual-AP interfaces are also created as 'disabled' and do not take part in data forwarding on the CAP.

### Access List

The access list on CAPsMAN is an ordered list of rules that is used to allow/deny clients to connect to any CAP under CAPsMAN control. When a client attempts to connect to a CAP that is controlled by CAPsMAN, CAP forwards that request to CAPsMAN. As a part of the registration process, CAPsMAN consults the access list to determine if the client should be allowed to connect. The default behaviour of the access list is to allow connection.

Access list rules are processed one by one until a matching rule is found. Then the action in the matching rule is executed. If the action specifies that the client should be accepted, the client is accepted, potentially overriding its default connection parameters with ones specified in the access list rule.

The Access list is configured in the `/caps-man/access-list` menu. There are the following parameters for access list rules:

- Client matching parameters:
  - address - MAC address of client (or, if mask is specified, only those parts will be checked as per the mask, so to match vendor D8 from "D8:1C:79:6E:1E:FE", simply enter a bogus entry, such as "D8:00:00:00:00:00" and then use the mask as per the next line).
  - mask - MAC address mask to apply when comparing client address. For example, use FF:00:00:00:00:00 to match only the first octet of the specified MAC address. In the above example, regardless of the entered MAC, it will match only the first octet. Similarly, entering 00:00:00:00:00:FF will only match the last octet (FE) of a hypothetical MAC "D8:1C:79:6E:1E:FE"). So in the mac line, you could just enter 00:00:00:00:00:FE, if you would use such a mask.
  - interface - optional interface to compare with interface to which the client actually connects.
  - time - time of day and days when the rule matches.
  - signal-range - range in which the client signal must fit for the rule to match.
- Action parameter - specifies action to take when the client matches:
  - accept - accept client.
  - reject - reject client.
  - query-radius - query RADIUS server if a particular client is allowed to connect.
- Connection parameters:
  - ap-tx-limit - tx speed limit in the direction to the client.
  - client-tx-limit - tx speed limit in the direction to the AP (applies to RouterOS clients only).
  - client-to-client-forwarding - specifies whether to allow forwarding data received from this client to other clients connected to the same interface.
  - private-passphrase - PSK passphrase to use for this client if some PSK authentication algorithm is used.
  - radius-accounting - specifies if RADIUS traffic accounting should be used if RADIUS authentication gets done for this client.
  - vlan-mode - VLAN tagging mode specifies if traffic coming from the client should get tagged (and untagged when going to the client).
  - vlan-id - VLAN ID to use if doing VLAN tagging.

### Registration Table

The Registration table contains a list of clients that are connected to radios controlled by CAPsMAN and is available in the `/caps-man/registration-table` menu:

```
[admin@CM] /caps-man> registration-table print
 # INTERFACE                   MAC-ADDRESS       UPTIME                RX-SIGNAL
 0 cap1                        00:03:7F:48:CC:0B 1h38m9s210ms                -36
```

## Examples

### Basic configuration with master and slave interface

Create a security profile for WPA2 PSK, without specifying a passphrase:

```
[admin@CM] /caps-man/security>add name="wpa2psk" authentication-types=wpa2-psk encryption=aes-ccm
```

Create a configuration profile to be used by the master interface:

- Specify WPA2 passphrase in the configuration.
- Specify channel settings in the configuration.

```
[admin@CM] /caps-man/configuration> add name=master-cfg ssid=master security=wpa2psk
security.passphrase=12345678 channel.frequency=5180 channel.width=20 channel.band=5ghz-a
```

Create a configuration profile to be used by the virtual AP interface:

- Specify a different WPA2 passphrase in the configuration.

```
[admin@CM] /caps-man/configuration> add name=slave-cfg ssid=slave security=wpa2psk
security.passphrase=87654321
```

Create a provisioning rule that matches any radio and creates dynamic interfaces using master-cfg and slave-cfg:

```
[admin@CM] /caps-man/provisioning> add action=create-dynamic-enabled master-configuration=master-cfg
slave-configurations=slave-cfg
```

Now when an AP connects and is provisioned, 2 dynamic interfaces (one master and one slave) will get created:

```
[admin@CM] /caps-man/interface> print detail 
Flags: M - master, D - dynamic, B - bound, X - disabled, I - inactive, R - running 
 0 MDB  name="cap1" mtu=1500 l2mtu=2300 radio-mac=00:0C:42:1B:4E:F5 master-interface=none 
        configuration=master-cfg 

 1  DB  name="cap2" mtu=1500 l2mtu=2300 radio-mac=00:00:00:00:00:00 master-interface=cap1 
        configuration=slave-cfg 
```

Consider an AP that does not support configured frequency connects and can not become operational:

```
[admin@CM] /caps-man/interface> pr
Flags: M - master, D - dynamic, B - bound, X - disabled, I - inactive, R - running 
 #      NAME                                 RADIO-MAC         MASTER-INTERFACE                               
 0 MDB  ;;; unsupported band or channel
        cap3                                 00:0C:42:1B:4E:FF none    
 ...
```

We can override channel settings for this particular radio in interface settings, without affecting the master-cfg profile:

```
[admin@CM] /caps-man/interface> set cap3 channel.frequency=2142 channel.band=2ghz-b/g
```

Allow specific MAC address range to match the Access-list, for example, match all the Apple devices:

```
[admin@CM] /caps-man/access-list> add mac-address=18:34:51:00:00:00 mac-address-mask=FF:FF:FF:00:00:00 action=accept
```

Configuring DHCP Server Option 138 for setting the CAPsMAN address on the CAP boards

```
[admin@CM] /ip/dhcp-server/network/set <network-id> caps-manager=<capsman-server-ip>
```

The DHCP client will see this CAPsMAN IP in `/ip/dhcp-client/print detail`.

### Configuration with certificates

You would want to configure certificates in your CAPsMAN to use options such as *Require Peer Certificate* and *Lock To Caps Man*. These options increase security and in some cases stability of your CAPsMAN network. CAPs won't connect to CAPsMAN without a specific certificate and vice versa.

#### Fast and easy configuration

This is a basic configuration for using certificates in your CAPsMAN setup. This example assumes that you already have basic configuration on your CAPsMAN and CAP. It is best to use this configuration in CAPsMAN networks which are not constantly growing. For more details read about [CAP to CAPsMAN Connection](#cap-to-capsman-connection).

**CAPsMAN device:**

In the CAPsMAN Manager menu set *Certificate* and *CA Certificate* to *auto*:

```
/caps-man/manager
set ca-certificate=auto certificate=auto
```

Print output:

```
[admin@CAPsMAN] /caps-man/manager/print 
                   enabled: yes
               certificate: auto
            ca-certificate: auto
              package-path: 
            upgrade-policy: none
  require-peer-certificate: no
     generated-certificate: CAPsMAN-D4CA6D987C26
  generated-ca-certificate: CAPsMAN-CA-D4CA6D987C26
```

The CAPsMAN device will first generate *CA-Certificate* and then it will generate a *Certificate* which depends on *CA-Certificate*.

**CAP device:**

Set in CAP configuration to *request* a certificate:

```
/interface/wireless/cap
set certificate=request
```

CAP will connect to CAPsMAN and request a certificate. CAP will receive *CA-Certificate* from CAPsMAN and another certificate will be created for use on CAP.

**In Result**

On the CAP device in the CAP menu *Requested Certificate* is set:

```
[admin@CAP] /interface/wireless/cap/print
                            enabled: yes
                         interfaces: wlan1
                        certificate: request
                   lock-to-caps-man: no
               discovery-interfaces: ether1
                 caps-man-addresses: 
                     caps-man-names: 
  caps-man-certificate-common-names: 
                             bridge: none
                     static-virtual: no
         -->  requested-certificate: CAP-D4CA6D7F45BA  <--
```

Also, two certificates are gained and are seen in the *Certificate* menu:

```
[admin@CAP] > /certificate/print 
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, A - authority, I - issued, R - revoked, E - expired, T - trusted 
 #          NAME              COMMON-NAME              SUBJECT-ALT-NAME                                           FINGERPRINT             
 0     A  T _0                CAPsMAN-CA-D4CA6D987C26                                                             383e63d7b...
 1 K        CAP-D4CA6D7F45BA  CAP-D4CA6D7F45BA                                                                    d495d1a94...
```

On the CAPsMAN device in the Certificate menu three certificates are created. CAPsMAN and CAPsMAN-CA certificates, as well as a certificate which is issued to CAP:

```
[admin@CAPsMAN] > /certificate/print 
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, A - authority, I - issued, R - revoked, E - expired, T - trusted 
 #          NAME                     COMMON-NAME              SUBJECT-ALT-NAME                                    FINGERPRINT         
 0 K   A  T CAPsMAN-CA-D4CA6D987C26  CAPsMAN-CA-D4CA6D987C26                                                      383e63d7b...
 1 K    I   CAPsMAN-D4CA6D987C26     CAPsMAN-D4CA6D987C26                                                         02b0f7ff4...
 2      I   issued_1                 CAP-D4CA6D7F45BA                                                             d495d1a94...
```

**Additionally**

If you want to allow only CAPs with a valid certificate to connect to this CAPsMAN you can set *Require Peer Certificate* to *yes* on the CAPsMAN device:

```
/caps-man/manager
set require-peer-certificate=yes
```

However, when you want to add new CAP devices to your CAPsMAN network you will have to set this option to *no* and then back to *yes* after CAP has gained certificates. Every time you change this option CAPsMAN will drop all dynamic interfaces and CAPs will try to connect again.

If you want to lock CAP to a specific CAPsMAN and be sure it won't connect to other CAPsMANs you should set the option *Lock To CAPsMAN* to *yes*. Additionally, you can specify the CAPsMAN to lock to by setting *CAPsMAN Certificate Common Names* on the CAP device:

```
/interface/wireless/cap
set lock-to-caps-man=yes
set caps-man-certificate-common-names=CAPsMAN-D4CA6D987C26
```

#### Manual certificates and issuing with SCEP

With this example, you can create your own certificates for CAPsMAN and take control over issuing certificates to CAPs. This configuration can be useful in big, growing CAPsMAN networks. Many segments of this example can be done differently depending on your situation and needs. At this point, some knowledge about [Certificates](/docs/authentication-authorization-accounting/certificates) and their [application](/docs/authentication-authorization-accounting/certificates#sign-certificate) can be useful.

**CAPsMAN device:**

In the *Certificate* menu add certificate templates for CA certificate and CAPsMAN server certificate:

```
/certificate
add name=CA-temp common-name=CA
add name=CAPsMAN-temp common-name=CAPsMAN
```

Now *Sign* the certificate templates. First *Sign* the CA certificate and use CAPsMAN device IP as *CA CRL Host*:

```
/certificate
sign CA-temp ca-crl-host=10.5.138.157 name=CA
sign CAPsMAN-temp ca=CA name=CAPsMAN
```

Alternatively, the previous two steps can be done with auto setting in *Certificate* and *CA-Certificate* options in CAPsMAN Manager menu, see the [Fast and easy configuration](#fast-and-easy-configuration).

*Export* CA certificate. You will have to *Import* it on the CAP device. You can use *Download -> Drag&Drop* to the CAP device, in this example the *fetch* command is used later from the CAP device. Using a long passphrase is advisable - a longer passphrase will take longer to crack if it gets into the wrong hands:

```
/certificate
export-certificate CA export-passphrase=thelongerthebetterpassphrase
```

Create an *SCEP server* which will be used to issue and grant certificates to CAP devices:

```
/certificate/scep-server
add ca-cert=CA path=/scep/CAPsMAN
```

Set certificates in the CAPsMAN Manager menu and set *Require Peer Certificate* to yes:

```
/caps-man/manager
set ca-certificate=CA certificate=CAPsMAN
set require-peer-certificate=yes
```

At this point, only CAPs with a valid certificate will be able to connect.

**CAP device**

Download the export of the CA certificate from the CAPsMAN device to the CAP device. In this example *fetch* is used; however, there are multiple other ways:

```
/tool/fetch address=10.5.138.157 src-path=cert_export_CA.crt user=admin password="123" mode=ftp
```

Import CA certificate from CAPsMAN device in the *Certificate* menu:

```
/certificate> import file-name=cert_export_CA.crt passphrase=thelongerthebetterpassphrase
```

Add a certificate template for CAP:

```
/certificate
add name=CAP1 common-name=CAP1
```

Ask the CAPsMAN device to grant this certificate with a key using SCEP:

```
/certificate
add-scep template=CAP1 scep-url="https://10.5.138.157/scep/CAPsMAN"
```

You will have to return to the CAPsMAN device to grant the key to this certificate.

In the CAP menu set the just created certificate:

```
/interface/wireless/cap
set certificate=CAP1
```

**CAPsMAN device:**

Return to the CAPsMAN device to grant a key to the CAP certificate in the *Certificate Request* menu:

```
/certificate/scep-server/requests
grant numbers=0
```

**In Result**

Now CAP should be able to connect to CAPsMAN. See in *CAPsMAN interfaces* if it connects. In the CAPsMAN device *Certificate* menu three certificates can be seen: CA, CAPsMAN, and the one which is issued to CAP:

```
[admin@CAPsMAN] /certificate/print 
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, A - authority, I - issued, R - revoked, 
E - expired, T - trusted 
 #          NAME        COMMON-NAME      SUBJECT-ALT-NAME                                   FINGERPRINT     
 0 K L A  T CA          CA                                                                  752775b457a37...
 1 K   A    CAPsMAN     CAPsMAN                                                             12911ba445b3b...
 2      I   issued_1    CAP1                                                                5b9a52b6ce3fb...
```

In the CAP devices' *Certificate* menu two acquired certificates can be seen:

```
[admin@CAP1] /interface/wireless> /certificate/print 
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, A - authority, I - issued, R - revoked, 
E - expired, T - trusted 
 #          NAME        COMMON-NAME      SUBJECT-ALT-NAME                                   FINGERPRINT     
 0   L A  T cert_exp... CA                                                                  752775b457a37...
 1 K      T CAP1        CAP1                                                                5b9a52b6ce3fb...
```
