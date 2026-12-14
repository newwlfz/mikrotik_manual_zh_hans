---
title: "AP 控制器（CAPsMAN）"
description: "CAPsMAN（Controlled Access Point System Manager，受控接入点系统管理器）通过让 RouterOS 服务器配置多个接入点来集中管理无线网络，并负责客户端认证与数据转发。它支持数量不限的 CAP（具体受硬件条件限制），使用 DTLS 保障管理连接的安全，并提供集中式或本地数据转发两种选项。"
tags:
  - 'capsman'
  - 'wireless-management'
  - 'dtls'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/capsman/ap-controller-capsman
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T10:12:59.177Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "AP 控制器（CAPsMAN）"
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

CAPsMAN 具有以下证书设置：

- **certificate** - 这是 CAPsMAN 证书，必须为此证书提供私钥。如果设置为 **none**，CAPsMAN 将以无证书模式运行，所有需要证书的功能都将无法使用。如果设置为 **auto**，CAPsMAN 将尝试使用 CA 证书为自身签发证书（参见 **ca-certificate** 的说明）。请注意，自动签发的证书的 CommonName 将为 `CAPsMAN-<mac address>`，有效期与 CA 证书相同。
- **ca-certificate** - 这是 CAPsMAN 在必要时为自身签发证书（参见 **certificate** 的说明）以及签署来自 CAP 的证书请求时将使用的 CA 证书。如果设置为 **none**，CAPsMAN 将无法为自身签发证书，也无法签署来自 CAP 的证书请求。如果设置为 **auto**，CAPsMAN 将生成一个自签名 CA 证书用作 CA 证书。此证书的 CommonName 将采用 `CAPsMAN-CA-<mac address>` 形式，有效期将从 1970-01-01 到 2038-01-18。

当 CAPsMAN 自动生成证书时，将如下所示：

```
[admin@CM] /caps-man/manager> pr
                   enabled: yes
               certificate: auto
            ca-certificate: auto
  require-peer-certificate: no
     generated-certificate: CAPsMAN-000C424C30F3
  generated-ca-certificate: CAPsMAN-CA-000C424C30F3
```

以及证书：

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

可将 CAP 配置为向 CAPsMAN 请求证书。为此，CAP 必须设置 **certificate=request**，并且 CAPsMAN 必须具有可用的 CA 证书（可在 **ca-certificate** 设置中指定，或自动生成）。

CAP 最初会生成一个私钥和一个证书请求，其 CommonName 形式为 `CAP-<mac address>`。当 CAP 与 CAPsMAN 建立连接时，CAP 会请求 CAPsMAN 对其证书请求进行签名。如果签名成功，CAPsMAN 会将 CA 证书和新签发的证书发送给 CAP。CAP 会将这些证书导入其证书存储：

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

后续连接到 CAPsMAN 时，CAP 将使用已生成的证书。

---

## CAP 配置 {#cap-configuration}

当 AP 配置为由 CAPsMAN 控制时，AP 上受管无线接口的配置会被忽略 *（例外：antenna-gain、antenna-mode）*。此时，AP 转而从 CAPsMAN 接受受管接口的配置。

:::warning
由 CAPsMAN 管理且流量正转发到 CAPsMAN 的 CAP 无线接口（即不处于 *local forwarding* 模式）显示为 *disabled*，并带有备注 **由 CAPsMAN 管理**。处于 *local forwarding* 模式的接口（流量由 CAP 本地管理，CAPsMAN 仅负责管理）不会显示为 *disabled*，但会显示备注 **由 CAPsMAN 管理**。
:::

AP 的 CAP 行为在 `/interface/wireless/cap` 菜单中配置。在该菜单中可以：

- 禁用或启用设备上的 CAP 功能。
- 设置由管理器控制的无线接口列表。
- 设置 CAP 尝试发现管理器时使用的接口列表。
- 设置 CAP 在发现过程中尝试联系的管理器 IP 地址列表。
- 设置 CAP 尝试连接的管理器名称列表。
- 设置 CAP 将连接的管理器证书 CommonNames 列表。
- 设置使用 local forwarding 模式时应将接口添加到的网桥。

在受 CAPsMAN 控制的 CAP 上，每个无线接口都会在 CAPsMAN 上显示为虚拟接口。这样可利用 RouterOS 的常规功能（如路由、网桥、防火墙等）控制数据转发，从而提供最大的灵活性。

## CAPsMAN 配置概念 {#capsman-configuration-concepts}

许多无线接口设置可以归入命名组（“配置模板”），以简化配置复用。例如，可在“配置模板”中设置通用配置，随后让多个接口引用该模板。同时，任何模板设置都可直接在接口配置中覆盖，以获得最大灵活性。

目前有以下设置分组：

- channel - 与信道相关的设置，例如频率和带宽。
- datapath - 与数据转发相关的设置，例如应将特定接口作为端口自动添加到哪个网桥。
- security - 与安全相关的设置，例如允许的认证类型或口令。
- configuration - 主无线设置组，包含 SSID 等设置，并且还会将其他设置组绑定在一起，也就是说，配置配置文件可以引用 channel、security 等命名设置组。此外，任何设置都可以直接在配置配置文件中覆盖。

接口设置会将所有设置组绑定在一起，但此外，任何设置都可以直接在接口设置中覆盖。

借助设置组，配置以接口（配置的实际用户）为根组织成层次结构。为了确定某个设置的有效值，查询此结构时，较高层级的设置值会覆盖较低层级的值。

例如，当需要查找特定接口要使用的 WPA2 口令时，会查询以下位置，并且第一个配置了 WPA2 口令的位置将指定有效口令。“->”表示引用设置配置文件（如果已配置）：

- interface passphrase
- interface->security passphrase
- interface->configuration passphrase
- interface->configuration->security passphrase

CAPsMAN 上有 2 种接口：“master”和“slave”。master 接口保存实际无线接口（radio）的配置，而 slave 接口链接到 master 接口，用于保存 Virtual-AP（支持多个 SSID）的配置。有些设置仅对 master 接口有意义，主要是与硬件设置相关的设置，例如无线信道设置。请注意，无线接口要接受客户端，必须启用其 master 接口。只有在 slave 接口已启用且 master 接口也已启用时，slave 接口才能正常工作。

CAPsMAN 上的接口可以是静态或动态的。静态接口存储在 RouterOS 配置中，重启后仍会保留。动态接口仅在特定 CAP 连接到 CAPsMAN 时存在。

### CAPsMAN 全局配置 {#capsman-global-configuration}

启用 CAPsMAN 功能的设置位于 `/caps-man/manager` 菜单中：

| 属性 | 说明 |
| :-- | :-- |
| **enabled** (*yes \| no*; Default: **no**) | 禁用或启用 CAPsMAN 功能 |
| **certificate** (*auto \| certificate name \| none*; Default: **none**) | 设备证书 |
| **ca-certificate** (*auto \| certificate name \| none*; Default: **none**) | 设备 CA 证书 |
| **require-peer-certificate** (*yes \| no*; Default: **no**) | 要求所有连接的 CAP 都具有有效证书 |
| **package-path** (*string \|*; Default: ) | RouterOS 软件包的文件夹位置。例如，使用“/upgrade”指定文件部分中的升级文件夹。如果设置为空字符串，CAPsMAN 可以使用内置的 RouterOS 软件包；请注意，在这种情况下，只有与 CAPsMAN 架构相同的 CAP 才会被升级。 |
| **upgrade-policy** (*none \| require-same-version \| suggest-same-version*; Default: **none**) | 升级策略选项<ul><li>none - 不执行升级</li><li>require-same-version - CAPsMAN 建议升级 CAP 的 RouterOS 版本；如果失败，则不会配置该 CAP。（仍可手动配置）</li><li>suggest-same-version - CAPsMAN 建议升级 CAP 的 RouterOS 版本；如果失败，仍会进行配置</li></ul> |

### 射频配置 {#radio-provisioning}

CAPsMAN 根据标识符区分各 CAP。该标识符按以下规则生成：

- 如果 CAP 提供了证书，则标识符设置为证书中的 Common Name 字段。
- 否则，标识符基于 CAP 提供的 Base-MAC，格式为“[XX:XX:XX:XX:XX:XX]”。

当与 CAP 的 DTLS 连接成功建立（这意味着 CAP 标识符已知且有效）时，CAPsMAN 会确保不存在与该 CAP 使用相同标识符的过期连接。当前已连接的 CAP 列于 `/caps-man/remote-cap` 菜单中：

```
[admin@CM] /caps-man> remote-cap print
 # ADDRESS                                    IDENT           STATE               RADIOS
 0 00:0C:42:00:C0:32/27044                    MT-000C4200C032 Run                      1
```

CAPsMAN 根据实际无线接口（radio）的内置 MAC 地址（radio-mac）来区分它们。这意味着无法在同一个 CAPsMAN 上管理两个 MAC 地址相同的 radio。当前由 CAPsMAN 管理的 radio（由已连接的 CAP 提供）列于 `/caps-man/radio` 菜单中：

```
[admin@CM] /caps-man> radio print
Flags: L - local, P - provisioned 
 #    RADIO-MAC         INTERFACE                               REMOTE-AP-IDENT
 0  P 00:03:7F:48:CC:07 cap1                                    MT-000C4200C032
```

当 CAP 连接时，CAPsMAN 首先尝试根据 radio-mac 将每个 CAP radio 绑定到 CAPsMAN 主接口。如果找到合适的接口，则使用主接口的配置，以及引用该特定主接口的从接口的配置来设置该 radio。此时，接口（包括主接口和从接口）被视为已绑定到该 radio，该 radio 即视为已完成配置。

如果未找到与 radio 匹配的主接口（master interface），CAPsMAN 将执行“provisioning rules”。Provisioning rules 是一个有序的规则列表，其中包含用于指定匹配哪个 radio 的设置，以及指定 radio 匹配后执行何种操作的设置。

匹配 radio 的 provisioning rules 在 `/caps-man/provisioning` 菜单中配置：

| 属性 | 说明 |
| :-- | :-- |
| **action** (*create-disabled \| create-enabled \| create-dynamic-enabled \| none*; Default: **none**) | 当规则匹配由以下设置指定时要执行的操作：<ul><li><strong>create-disabled</strong> - 为 radio 创建禁用的静态接口。即接口将绑定到 radio，但在手动启用接口之前 radio 不会工作；</li><li><strong>create-enabled</strong> - 创建已启用的静态接口。即接口将绑定到 radio，且 radio 将进入工作状态；</li><li><strong>create-dynamic-enabled</strong> - 创建已启用的动态接口。即接口将绑定到 radio，且 radio 将进入工作状态；</li><li><strong>none</strong> - 不执行任何操作，使 radio 保持未配置状态；</li></ul> |
| **comment** (*string*; Default: ) | Provisioning 规则的简短说明 |
| **common-name-regexp** (*string*; Default: ) | 用于按 common name 匹配 radio 的正则表达式 |
| **hw-supported-modes** (*a\|a-turbo\|ac\|an\|b\|g\|g-turbo\|gn*; Default: ) | 按支持的无线模式匹配 radio |
| **identity-regexp** (*string*; Default: ) | 用于按路由器 identity 匹配 radio 的正则表达式 |
| **ip-address-ranges** (*IpAddressRange[,IpAddressRanges] max 100x*; Default: **""**) | 匹配 IP 地址位于所配置地址范围内的 CAP。 |
| **master-configuration** (*string*; Default: ) | 如果 **action** 指定创建接口，则将创建新的主接口，其配置设置为该 configuration profile |
| **name-format** (*cap \| identity \| prefix \| prefix-identity*; Default: **cap**) | 指定 CAP 接口名称的生成语法<ul><li>cap - 默认名称</li><li>identity - CAP 设备的 <code>/system/identity</code> 名称</li><li>prefix - 取自 name-prefix 值的名称</li><li>prefix-identity - 由 name-prefix 值和 CAP 设备的 <code>/system/identity</code> 名称组成的名称</li></ul> |
| **name-prefix** (*string*; Default: ) | 名称前缀，可在 name-format 中用于生成 CAP 接口名称 |
| **radio-mac** (*MAC address*; Default: **00:00:00:00:00:00**) | 要匹配的 radio 的 MAC 地址，空 MAC（00:00:00:00:00:00）表示匹配所有 MAC 地址 |
| **slave-configurations** (*string*; Default: ) | 如果 **action** 指定创建接口，则将为该列表中的每个 configuration profile 创建一个新的从接口。 |

:::warning
如果没有规则匹配该 radio，则执行一条隐式默认规则，其 action 为 **create-enabled** 且未设置任何配置。
:::

要获取活动的配置匹配器：

```
[admin@CM] /caps-man/provisioning> print
Flags: X - disabled 
 0   radio-mac=00:00:00:00:00:00 action=create-enabled master-configuration=main-cfg 
     slave-configurations=virtual-ap-cfg name-prefix=""
```

为方便用户，提供了相关命令，可对某个射频或某个 AP 提供的所有射频重新执行配置过程：

```
[admin@CM] > /caps-man/radio/provision 0
```

and:

```
[admin@CM] > /caps-man/remote-cap/provision 0
```

### 接口配置 {#interface-configuration}

CAPsMAN 接口在 `/caps-man/interface` 菜单中管理：

```
[admin@CM] > /caps-man/interface/print          
Flags: M - master, D - dynamic, B - bound, X - disabled, I - inactive, R - running 
 #      NAME                                 RADIO-MAC         MASTER-INTERFACE                               
 0 M BR cap2                                 00:0C:42:1B:4E:F5 none                                           
 1   B  cap3                                 00:00:00:00:00:00 cap2                   

```

### 主配置模板 {#master-configuration-profiles}

配置模板允许将预定义的“顶层”主设置应用到正在配置的 CAP 无线设备。

配置模板在 `/caps-man/configuration` 菜单中配置：

| 属性 | 说明 |
| :-- | :-- |
| **channel** (*list*; Default: ) | 用户自定义列表，取自 Channel 名称（`/caps-man/channels`） |
| **channel.band** (*2ghz-b \| 2ghz-b/g \| 2ghz-b/g/n \| 2ghz-onlyg \| 2ghz-onlyn \| 5ghz-a \| 5ghz-a/n \| 5ghz-onlyn \| 5ghz-a/n/ac \| 5ghz-only-ac*; Default: ) | 定义所使用的信道集合。 |
| **channel.control-channel-width** (*40mhz-turbo \| 20mhz \| 10mhz \| 5mhz*; Default: ) | 定义所使用的信道宽度集合。 |
| **channel.extension-channel** (*Ce \| Ceee \| eC \| eCee \| eeCe \| eeeC \| xx \| xxxx \| disabled*; Default: ) | 扩展信道配置。（例如 Ce 表示扩展信道位于控制信道之上，eC 表示扩展信道位于控制信道之下） |
| **channel.frequency** (*integer [0..4294967295]*; Default: ) | AP 工作所使用的信道频率值，单位为 MHz。若留空，CAPsMAN 将自动确定占用最少的合适频率。 |
| **channel.reselect-interval** (*time [00:00:00]*; *[00:00:00..00:00:00];* Default: ) | 选择占用最少频率的时间间隔，可定义为随机区间，例如 “30m..60m”。仅在 **channel.frequency** 留空时生效。 |
| **channel.save-selected** (*yes \| no*; Default: **no**) | 如果信道频率是自动选择的，并且使用了 **channel.reselect-interval**，则保存最后选定的频率。 |
| **channel.secondary-frequency** (*integer [0..4294967295]*; Default: **auto**) | 指定用于 80+80MHz 配置的第二个频率。将其设置为 **Disabled** 可禁用 80+80MHz 能力。 |
| **channel.skip-dfs-channels** (*yes \| no*; Default: **no**) | 如果 **channel.frequency** 留空，选择时将跳过 DFS 信道 |
| **channel.tx-power** (*integer [-30..40]*; Default: ) | CAP 接口的发射功率（针对整个接口，而非单条链），单位为 dBm。无法设置为高于国家法规或接口所允许的值。默认使用国家或接口允许的最大值。 |
| **channel.width** (; Default: ) | 以 MHz 为单位设置信道宽度。 |
| **comment** (*string*; Default: ) | Configuration Profile 的简短描述 |
| **country** (*name of the country \| no\_country\_set*; Default: **no\_country\_set**) | 限制可用的频段、频率以及每个频率的最大发射功率。同时指定 **scan-list** 的默认值。*no\_country\_set* 值是符合 FCC 规范的信道集合。 |
| **datapath** (*list*; Default: ) | 用户自定义列表，取自 Datapath 名称（`/caps-man/datapath`） |
| **datapath.bridge** (*list*; Default: ) | 将特定接口作为端口自动添加到的网桥 |
| **datapath.bridge-cost** (*integer [1..*200000000*]*; Default: ) | 作为网桥端口添加时使用的网桥端口开销 |
| **datapath.bridge-horizon** (*integer [0..4294967295]*; Default: ) | 作为网桥端口添加时使用的网桥 horizon |
| **datapath.client-to-client-forwarding** (*yes \| no*; Default: **no**) | 控制是否允许连接到该接口的无线客户端之间进行客户端到客户端转发。在本地转发模式下，该功能由 CAP 执行；否则由 CAPsMAN 执行 |
| **datapath.interface-list** (; Default: ) |  |
| **datapath.l2mtu** (; Default: ) | 设置二层 MTU 大小 |
| **datapath.local-forwarding** (*yes \| no*; Default: **no**) | 控制转发模式 |
| **datapath.mtu** (; Default: ) | 设置 MTU 大小 |
| **datapath.openflow-switch** (; Default: ) | 将接口添加到的 OpenFlow 交换机端口（启用时） |
| **datapath.vlan-id** (*integer [1..4095]*; Default: ) | 若 vlan-mode 启用了 VLAN 标记，则分配给接口的 VLAN ID |
| **datapath.vlan-mode** (*use-service-tag \| use-tag*; Default: ) | 启用并指定要分配给接口的 VLAN 标记类型（使所有接收的数据都带上 VLAN 标记，并允许该接口只发送带有指定标记的数据） |
| **disconnect-timeout** (; Default: ) |  |
| **distance** (; Default: ) |  |
| **frame-lifetime** (; Default: ) |  |
| **guard-interval** (*any \| long*; Default: **any**) | 是否允许使用短保护间隔（关于这可能如何影响吞吐量，请参阅 802.11n MCS 规范）。“any”将根据数据速率使用短或长保护间隔，“long”仅使用长保护间隔。 |
| **hide-ssid** (*yes \| no*; Default: ) | <ul><li><em>yes</em> - AP 不在信标帧中包含 SSID，也不回复具有广播 SSID 的探测请求。</li><li><em>no</em> - AP 在信标帧中包含 SSID，并回复具有广播 SSID 的探测请求。</li></ul>该属性仅在 AP 模式下生效。将其设置为 <em>yes</em> 可能会使某些客户端软件显示的无线网络列表中不再出现该网络。更改此设置不会提高无线网络的安全性，因为 AP 发送的其他帧中仍包含 SSID。 |
| **hw-protection-mode** (; Default: ) |  |
| **hw-retries** (; Default: ) |  |
| **installation** (*any \| indoor \| outdoor*; Default: **any**) |  |
| **keepalive-frames** (*enabled \| disabled*; Default: **enabled**) |  |
| **load-balancing-group** (*string*; Default: ) | 将接口标记到负载均衡组。为使客户端能连接到该组中的接口，该接口已连接的客户端数量应与其他所有组内接口相同或更少。适用于各 CAP 覆盖范围大部分重叠的场景。 |
| **max-sta-count** (*integer [1..2007]*; Default: ) | 关联客户端的最大数量。 |
| **mode** (; Default: **ap**) | 设置运行模式。目前仅支持 ap。 |
| **multicast-helper** (*default \| disabled \| full*; Default: **default**) | 设置为 full 时，组播数据包将以单播目标 MAC 地址发送，从而解决无线链路上的组播问题。该选项应仅在接入点上启用；客户端应配置为 <strong>station-bridge</strong> 模式。<ul><li>disabled - 禁用该辅助功能，并以组播目标 MAC 地址发送组播数据包</li><li>full - 在发送前将所有组播数据包的 MAC 地址改为单播 MAC 地址</li><li>default - 默认选项，目前设置为 <em>disabled</em>。该值在未来的版本中可能会更改。</li></ul> |
| **name** (*string*; Default: ) | Configuration Profile 的描述性名称 |
| **rates** (; Default: ) | 用户自定义列表，取自 Rates 名称（`/caps-man/rates`） |
| **rates.basic** (*1Mbps \| 2Mbps \| 5.5Mbps \| 6Mbps \| 9Mbps \| 11Mbps \| 12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps*; Default: ) |  |
| **rates.supported** (*1Mbps \| 2Mbps \| 5.5Mbps \| 6Mbps \| 9Mbps \| 11Mbps \| 12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps*; Default: ) |  |
| **rates.ht-basic-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7**) | 每个连接的客户端都必须支持的[调制与编码方案](https://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates)。MCS 规范请参阅 802.11n。 |
| **rates.ht-supported-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7; mcs-8; mcs-9; mcs-10; mcs-11; mcs-12; mcs-13; mcs-14; mcs-15; mcs-16; mcs-17; mcs-18; mcs-19; mcs-20; mcs-21; mcs-22; mcs-23**) | 该设备声明支持的[调制与编码方案](https://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates)。MCS 规范请参阅 802.11n。 |
| **rates.vht-basic-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **none**) | 每个连接的客户端都必须支持的<a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">调制与编码方案</a>。MCS 规范请参阅 802.11ac。可以为每个空间流设置 MCS 区间 <br/><ul><li><em>none</em> - 不使用所选空间流</li><li><em>MCS 0-7</em> - 客户端必须支持 MCS-0 至 MCS-7</li><li><em>MCS 0-8</em> - 客户端必须支持 MCS-0 至 MCS-8</li><li><em>MCS 0-9</em> - 客户端必须支持 MCS-0 至 MCS-9</li></ul> |
| **rates.vht-supported-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **none**) | 该设备声明支持的<a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">调制与编码方案</a>。MCS 规范请参阅 802.11ac。可以为每个空间流设置 MCS 区间 <br/><ul><li><em>none</em> - 不使用所选空间流</li><li><em>MCS 0-7</em> - 设备将声明支持 MCS-0 至 MCS-7</li><li><em>MCS 0-8</em> - 设备将声明支持 MCS-0 至 MCS-8</li><li><em>MCS 0-9</em> - 设备将声明支持 MCS-0 至 MCS-9</li></ul> |
| **rx-chains** (*list of integer [0..3]*; Default: **0**) | 用于接收的天线。 |
| **security** (*string*; Default: **none**) | 取自 `/caps-man/security` 的安全配置名称 |
| **security.authentication-types** (*list of string*; Default: **none**) | 从 **wpa-psk**、**wpa2-psk**、**wpa-eap** 或 **wpa2-eap** 中指定认证类型 |
| **security.disable-pmkid** (; Default: ) |  |
| **security.eap-methods** (*eap-tls \| passthrough*; Default: **none**) | <ul><li>eap-tls - 使用内置的 EAP TLS 认证。</li><li>passthrough - 接入点将把认证过程转发到 RADIUS 服务器。</li></ul> |
| **security.eap-radius-accounting** (; Default: ) |  |
| **security.encryption** (*aes-ccm \| tkip*; Default: ) | 设置所使用的单播加密算法类型 |
| **security.group-encryption** (*aes-ccm \| tkip*; Default: **aes-ccm**) | 接入点会通告其中的一种加密算法，可同时选择多个值。接入点使用它加密所有广播和组播帧。客户端只会尝试连接到使用所指定组加密算法之一的接入点。<ul><li>tkip - Temporal Key Integrity Protocol - 加密协议，与旧版 WEP 设备兼容，但经过增强以修正部分 WEP 缺陷。</li><li>aes-ccm - 更安全的 WPA 加密协议，基于可靠的 AES（高级加密标准）。不依赖旧版 WEP 的网络应仅使用此算法。</li></ul> |
| **security.group-key-update** (*time: 30s..1h*; Default: **5m**) | 控制接入点更新组密钥的频率。该密钥用于加密所有广播和组播帧。该属性仅对接入点生效。 |
| **security.passphrase** (*string*; Default: ) | WPA 或 WPA2 预共享密钥 |
| **security.tls-certificate** (*none \| name*; Default: ) | 当 `security.tls-mode` 设置为 `no-certificates` 以外的值时，接入点始终需要证书。 |
| **security.tls-mode** (*verify-certificate \| dont-verify-certificate \| no-certificates \| verify-certificate-with-crl*; Default: ) | 该属性仅在 <strong>security.eap-methods</strong> 包含 <em>eap-tls</em> 时生效。<ul><li>verify-certificate - 要求远程设备具有有效证书。检查该证书是否由已知的证书颁发机构签名。不进行额外的身份验证。证书中可能包含有关其有效期的信息。如果路由器的时间和日期不正确，可能会因为路由器时钟不在该有效期内而拒绝有效证书。另请参阅<a href="/docs/authentication-authorization-accounting/certificates"> 证书</a>配置。</li><li>dont-verify-certificate - 不检查远程设备的证书。接入点不会要求客户端提供证书。</li><li>no-certificates - 不使用证书。TLS 会话使用 2048 位匿名 Diffie-Hellman 密钥交换建立。</li><li>verify-certificate-with-crl - 与 verify-certificate 相同，但还会通过检查证书吊销列表来验证证书是否有效。</li></ul> |
| **ssid** (*string (0..32 chars)*; Default: ) | SSID（服务集标识符）是在信标中广播的名称，用于标识无线网络。 |
| **tx-chains** (*list of integer [0..3]*; Default: **0**) | 用于发送的天线。 |

### 信道组 {#channel-groups}

信道组设置可用于配置与无线信道相关的设置列表，例如频段、频率、发射功率、扩展信道和宽度。

信道组设置在 Channels 配置文件菜单 `/caps-man/channels` 中配置

| 属性 | 描述 |
| :-- | :-- |
| **band** (*2ghz-b \| 2ghz-b/g \| 2ghz-b/g/n \| 2ghz-onlyg \| 2ghz-onlyn \| 5ghz-a \| 5ghz-a/n \| 5ghz-onlyn*；默认：) | 定义无线网卡硬件能力所支持的工作射频频段和模式 |
| **comment** (*string*；默认：) | 频道组配置文件的简短描述 |
| **extension-channel** (*Ce \| Ceee \| eC \| eCee \| eeCe \| eeeC \| disabled*；默认：) | 扩展信道配置。（例如 Ce 表示扩展信道位于控制信道之上，eC 表示扩展信道位于控制信道之下） |
| **frequency** (*integer [0..4294967295]*；默认：) | AP 工作的信道频率值，单位为 MHz。 |
| **name** (*string*；默认：) | 频道组配置文件的描述性名称 |
| **tx-power** (*integer [-30..40]*；默认：) | CAP 接口的发射功率（针对整个接口，而非单个链路），单位为 dBm。无法设置高于国家法规或接口所允许的值。默认使用国家或接口允许的最大值。 |
| **width** (；默认：) | 设置信道宽度，单位为 MHz。（例如 20、40） |
| **save-selected** (；默认：**yes**) | 为 CAP 无线电台保存选定的信道 — 在 CAP 重新连接到 CAPsMAN 后将选择该信道并使用它，直到对该 CAP 完成信道重新优化。 |

### Datapath 配置 {#datapath-configuration}

Datapath 设置控制与数据转发相关的各个方面。在 CAPsMAN 上，datapath 设置在 datapath 配置文件菜单 `/caps-man/datapath` 中配置，也可以直接在配置配置文件或接口菜单中作为带有 **datapath.** 前缀的设置进行配置。

主要的转发模式有 2 种：

- 本地转发模式，在此模式下 CAP 在本地转发往来于无线接口的数据。
- 管理器转发模式，在此模式下 CAP 将无线接收到的所有数据发送给 CAPsMAN，并且只发送从 CAPsMAN 接收到的无线数据。在该模式下，甚至客户端到客户端的转发也由 CAPsMAN 控制和执行。

转发模式按接口分别配置，因此如果一个 CAP 提供 2 个射频接口，可以将其中一个配置为以本地转发模式运行，另一个配置为管理器转发模式。Virtual-AP 接口也同样如此，每个接口的转发模式都可以与主接口或其他 Virtual-AP 接口不同。

大多数 datapath 设置仅在管理器转发模式下使用，因为在本地转发模式下，CAPsMAN 无法控制数据转发。

数据路径设置如下：

- bridge -- 启用时，将接口作为网桥端口添加到该网桥接口。
- bridge-cost -- 作为网桥端口添加时要使用的网桥端口开销。
- bridge-horizon -- 作为网桥端口添加时要使用的网桥水平分割值。
- client-to-client-forwarding -- 控制是否允许连接到该接口的无线客户端之间进行客户端到客户端转发；在本地转发模式下，此功能由 CAP 执行，否则由 CAPsMAN 执行。
- local-forwarding -- 控制转发模式。
- openflow-switch -- 启用时，将接口作为端口添加到该 OpenFlow 交换机。
- vlan-id -- 如果 vlan-mode 启用 VLAN 标记，则分配给接口的 VLAN ID。
- vlan-mode -- VLAN 标记模式指定是否应为接口分配 VLAN 标记（使所有接收到的数据都打上该 VLAN 标记，并允许接口仅发送带有指定标记的数据）。

### 本地转发模式 {#local-forwarding-mode}

在此模式下，CAP 上的无线接口表现得像普通接口一样，并参与正常的数据转发。无线接口会接收数据并将数据传递给 CAP 上的网络协议栈。CAPsMAN 不参与数据转发，也不会处理任何数据帧。它只控制接口配置和客户端关联过程。

CAP 上的无线接口会将其配置更改为 'enabled'，其状态和某些相关参数（例如 mac-address、arp、mtu）将反映 CAPsMAN 上接口的对应值。请注意，与无线相关的配置**不会**反映 CAPsMAN 实际应用的接口配置：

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

本地转发模式下的 Virtual-AP 接口将显示为已启用且动态的 Virtual-AP 接口：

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

Virtual-AP 接口以动态方式添加，这在一定程度上限制了 CAP 上数据转发的静态配置可能性，例如为 Virtual-AP 接口分配地址。这不适用于主无线接口。

为克服此限制，可以在 CAP 上使用 static-virtual 设置，该设置将创建静态虚拟接口而非动态接口，并允许为这些接口分配 IP 配置。应用来自 CAPsMAN 的配置时，MAC 地址用于记住每个静态接口。如果两个或多个静态接口具有相同的 MAC 地址，配置可能以随机顺序应用。

为便于数据转发配置，可为 CAP 配置一个网桥；当 CAPsMAN 启用接口时，接口会自动作为端口加入该网桥。此操作可在 `/interface/wireless/cap` 菜单中完成。

### 管理器转发模式 {#manager-forwarding-mode}

在此模式下，CAP 将通过无线接收的所有数据发送至 CAPsMAN，并且仅通过无线发送从 CAPsMAN 接收的数据。CAPsMAN 完全控制数据转发，包括客户端到客户端的转发。CAP 上的无线接口处于禁用状态，不参与网络通信：

```
 ...
 1 X  ;;; managed by CAPsMAN
      ;;; channel: 5180/20-Ceee/ac, SSID: master, manager forwarding
      name="wlan2" mtu=1500 mac-address=00:03:7F:48:CC:07 arp=enabled 
      interface-type=Atheros AR9888 mode=ap-bridge ssid="merlin" 
 ...
```

Virtual-AP 接口同样以“disabled”创建，不参与 CAP 上的数据转发。

### 访问列表 {#access-list}

CAPsMAN 上的访问列表是一个有序的规则列表，用于允许或拒绝客户端连接到 CAPsMAN 控制的任意 CAP。当客户端尝试连接到由 CAPsMAN 控制的 CAP 时，CAP 会将该请求转发给 CAPsMAN。作为注册过程的一部分，CAPsMAN 会查询访问列表，以确定是否允许该客户端连接。访问列表的默认行为是允许连接。

访问列表规则会逐条处理，直到找到匹配的规则。然后执行匹配规则中的操作。如果操作指定应接受该客户端，则接受该客户端，并可能使用访问列表规则中指定的参数覆盖其默认连接参数。

访问列表在 `/caps-man/access-list` 菜单中配置。访问列表规则有以下参数：

- 客户端匹配参数：
  - address - 客户端的 MAC 地址（或者，如果指定了 mask，则只会按掩码检查相应的部分，因此要匹配来自 “D8:1C:79:6E:1E:FE” 的厂商 D8，只需输入一个虚构的条目，例如 “D8:00:00:00:00:00”，然后按下一行所述使用掩码）。
  - mask - 比较客户端地址时应用的 MAC 地址掩码。例如，使用 FF:00:00:00:00:00 仅匹配指定 MAC 地址的第一个字节。在上述示例中，无论输入的 MAC 是什么，都只会匹配第一个字节。类似地，对于假设的 MAC “D8:1C:79:6E:1E:FE”，输入 00:00:00:00:00:FF 只会匹配最后一个字节（FE）。因此，如果要使用这样的掩码，在 mac 行中只需输入 00:00:00:00:00:FE。
  - interface - 可选的接口，用于与客户端实际连接的接口进行比较。
  - time - 规则匹配的时刻和星期。
  - signal-range - 客户端信号必须落入的范围，规则才会匹配。
- 操作参数 - 指定客户端匹配时要执行的操作：
  - accept - 接受客户端。
  - reject - 拒绝客户端。
  - query-radius - 查询 RADIUS 服务器，确定是否允许特定客户端连接。
- 连接参数：
  - ap-tx-limit - 发往客户端方向的发送速率限制。
  - client-tx-limit - 发往 AP 方向的发送速率限制（仅适用于 RouterOS 客户端）。
  - client-to-client-forwarding - 指定是否允许将从该客户端接收的数据转发给连接到同一接口的其他客户端。
  - private-passphrase - 如果使用某种 PSK 认证算法，则为该客户端使用的 PSK 口令。
  - radius-accounting - 指定在对此客户端进行 RADIUS 认证时，是否应使用 RADIUS 流量计费。
  - vlan-mode - VLAN 标记模式，指定来自客户端的流量是否应打上标记（在发往客户端时去除标记）。
  - vlan-id - 进行 VLAN 标记时使用的 VLAN ID。

### 注册表 {#registration-table}

Registration table 包含已连接到由 CAPsMAN 控制的无线接口的客户端列表，可在 `/caps-man/registration-table` 菜单中查看：

```
[admin@CM] /caps-man> registration-table print
 # INTERFACE                   MAC-ADDRESS       UPTIME                RX-SIGNAL
 0 cap1                        00:03:7F:48:CC:0B 1h38m9s210ms                -36
```

## 示例 {#examples}

### 使用主接口和从接口进行基本配置 {#basic-configuration-with-master-and-slave-interface}

为 WPA2 PSK 创建安全配置文件，但不指定密码短语：

```
[admin@CM] /caps-man/security>add name="wpa2psk" authentication-types=wpa2-psk encryption=aes-ccm
```

创建供主接口使用的配置配置文件：

- 在配置中指定 WPA2 密码短语。
- 在配置中指定信道设置。

```
[admin@CM] /caps-man/configuration> add name=master-cfg ssid=master security=wpa2psk
security.passphrase=12345678 channel.frequency=5180 channel.width=20 channel.band=5ghz-a
```

创建供虚拟 AP 接口使用的配置模板：

- 在配置中指定不同的 WPA2 密码短语。

```
[admin@CM] /caps-man/configuration> add name=slave-cfg ssid=slave security=wpa2psk
security.passphrase=87654321
```

创建一条匹配任意射频接口并使用 master-cfg 和 slave-cfg 创建动态接口的预置规则：

```
[admin@CM] /caps-man/provisioning> add action=create-dynamic-enabled master-configuration=master-cfg
slave-configurations=slave-cfg
```

现在，当 AP 连接并完成预置后，将创建 2 个动态接口（一个主接口，一个从接口）：

```
[admin@CM] /caps-man/interface> print detail 
Flags: M - master, D - dynamic, B - bound, X - disabled, I - inactive, R - running 
 0 MDB  name="cap1" mtu=1500 l2mtu=2300 radio-mac=00:0C:42:1B:4E:F5 master-interface=none 
        configuration=master-cfg 

 1  DB  name="cap2" mtu=1500 l2mtu=2300 radio-mac=00:00:00:00:00:00 master-interface=cap1 
        configuration=slave-cfg 
```

考虑一种情况：AP 不支持所配置的频率仍尝试连接，因而无法进入运行状态：

```
[admin@CM] /caps-man/interface> pr
Flags: M - master, D - dynamic, B - bound, X - disabled, I - inactive, R - running 
 #      NAME                                 RADIO-MAC         MASTER-INTERFACE                               
 0 MDB  ;;; unsupported band or channel
        cap3                                 00:0C:42:1B:4E:FF none    
 ...
```

可以在接口设置中为该 radio 单独覆盖信道设置，而不影响 master-cfg 配置文件：

```
[admin@CM] /caps-man/interface> set cap3 channel.frequency=2142 channel.band=2ghz-b/g
```

允许特定 MAC 地址范围匹配 Access-list，例如匹配所有 Apple 设备：

```
[admin@CM] /caps-man/access-list> add mac-address=18:34:51:00:00:00 mac-address-mask=FF:FF:FF:00:00:00 action=accept
```

配置 DHCP Server 的 Option 138，以在 CAP 板卡上设置 CAPsMAN 地址

```
[admin@CM] /ip/dhcp-server/network/set <network-id> caps-manager=<capsman-server-ip>
```

DHCP Client 将在 `/ip/dhcp-client/print detail` 中看到该 CAPsMAN IP。

### 使用证书进行配置 {#configuration-with-certificates}

要使用 *Require Peer Certificate* 和 *Lock To Caps Man* 等选项，请在 CAPsMAN 中配置证书。这些选项可提高 CAPsMAN 网络的安全性，并在某些情况下提高其稳定性。没有特定证书时，CAPs 无法连接到 CAPsMAN，反之亦然。

#### 快速简便的配置 {#fast-and-easy-configuration}

这是在 CAPsMAN 部署中使用证书的基本配置。本示例假设您的 CAPsMAN 和 CAP 上已有基本配置。最好在规模不持续扩大的 CAPsMAN 网络中使用此配置。详情请参阅 [CAP 到 CAPsMAN 的连接](#cap-to-capsman-connection)。

**CAPsMAN 设备：**

在 CAPsMAN Manager 菜单中将 *Certificate* 和 *CA Certificate* 设置为 *auto*：

```
/caps-man/manager
set ca-certificate=auto certificate=auto
```

打印输出：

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

CAPsMAN 设备会先生成 *CA-Certificate*，然后生成依赖于 *CA-Certificate* 的 *Certificate*。

**CAP 设备：**

在 CAP 配置中设置为*请求*证书：

```
/interface/wireless/cap
set certificate=request
```

CAP 将连接到 CAPsMAN 并请求证书。CAP 将从 CAPsMAN 接收 *CA-Certificate*，并将创建另一个证书供 CAP 使用。

**结果**

在 CAP 设备上，*Requested Certificate* 已在 CAP 菜单中设置：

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

此外，还获得两个证书，并可在 *Certificate* 菜单中看到：

```
[admin@CAP] > /certificate/print 
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, A - authority, I - issued, R - revoked, E - expired, T - trusted 
 #          NAME              COMMON-NAME              SUBJECT-ALT-NAME                                           FINGERPRINT             
 0     A  T _0                CAPsMAN-CA-D4CA6D987C26                                                             383e63d7b...
 1 K        CAP-D4CA6D7F45BA  CAP-D4CA6D7F45BA                                                                    d495d1a94...
```

在 CAPsMAN 设备的 Certificate 菜单中创建了三个证书：CAPsMAN 和 CAPsMAN-CA 证书，以及颁发给 CAP 的证书：

```
[admin@CAPsMAN] > /certificate/print 
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, A - authority, I - issued, R - revoked, E - expired, T - trusted 
 #          NAME                     COMMON-NAME              SUBJECT-ALT-NAME                                    FINGERPRINT         
 0 K   A  T CAPsMAN-CA-D4CA6D987C26  CAPsMAN-CA-D4CA6D987C26                                                      383e63d7b...
 1 K    I   CAPsMAN-D4CA6D987C26     CAPsMAN-D4CA6D987C26                                                         02b0f7ff4...
 2      I   issued_1                 CAP-D4CA6D7F45BA                                                             d495d1a94...
```

**Additionally**

如果只允许持有有效证书的 CAP 连接到该 CAPsMAN，可在 CAPsMAN 设备上将 *Require Peer Certificate* 设置为 *yes*：

```
/caps-man/manager
set require-peer-certificate=yes
```

但是，如果要向 CAPsMAN 网络中添加新的 CAP 设备，则必须先将该选项设置为 *no*，待 CAP 获取证书后再设置回 *yes*。每次更改该选项，CAPsMAN 都会移除所有动态接口，CAP 会尝试重新连接。

如果要将 CAP 锁定到特定的 CAPsMAN，并确保它不会连接到其他 CAPsMAN，应将 *Lock To CAPsMAN* 选项设置为 *yes*。此外，还可以在 CAP 设备上设置 *CAPsMAN Certificate Common Names*，以指定要锁定到的 CAPsMAN：

```
/interface/wireless/cap
set lock-to-caps-man=yes
set caps-man-certificate-common-names=CAPsMAN-D4CA6D987C26
```

#### 手动证书与使用 SCEP 签发 {#manual-certificates-and-issuing-with-scep}

通过本示例，你可以为 CAPsMAN 创建自己的证书，并掌控向 CAP 签发证书的过程。在大型且不断扩展的 CAPsMAN 网络中，此配置会很有用。根据实际情况和需求，本示例中的许多部分可以采用不同的做法。此时，了解一些关于[证书](/docs/authentication-authorization-accounting/certificates)及其[应用](/docs/authentication-authorization-accounting/certificates#sign-certificate)的知识会很有帮助。

**CAPsMAN 设备：**

在 *Certificate* 菜单中，为 CA 证书和 CAPsMAN 服务器证书添加证书模板：

```
/certificate
add name=CA-temp common-name=CA
add name=CAPsMAN-temp common-name=CAPsMAN
```

现在对证书模板执行 *Sign*。首先对 CA 证书执行 *Sign*，并将 CAPsMAN 设备 IP 用作 *CA CRL Host*：

```
/certificate
sign CA-temp ca-crl-host=10.5.138.157 name=CA
sign CAPsMAN-temp ca=CA name=CAPsMAN
```

或者，也可以使用 CAPsMAN Manager 菜单中 *Certificate* 和 *CA-Certificate* 选项的自动设置完成前两个步骤，请参阅[快速简便配置](#fast-and-easy-configuration)。

*Export* CA 证书。需要在 CAP 设备上执行 *Import*。可以使用 *Download -> Drag&Drop* 将文件传到 CAP 设备；本示例稍后会在 CAP 设备上使用 *fetch* 命令。建议使用较长的密码短语；密码短语越长，一旦落入他人之手，破解所需时间就越长：

```
/certificate
export-certificate CA export-passphrase=thelongerthebetterpassphrase
```

创建 *SCEP server*，用于向 CAP 设备签发并授予证书：

```
/certificate/scep-server
add ca-cert=CA path=/scep/CAPsMAN
```

在 CAPsMAN Manager 菜单中设置证书，并将 *Require Peer Certificate* 设置为 yes：

```
/caps-man/manager
set ca-certificate=CA certificate=CAPsMAN
set require-peer-certificate=yes
```

此时，只有持有有效证书的 CAP 才能连接。

**CAP 设备**

将 CA 证书的导出文件从 CAPsMAN 设备下载到 CAP 设备。本示例中使用 *fetch*；不过，还有其他多种方式：

```
/tool/fetch address=10.5.138.157 src-path=cert_export_CA.crt user=admin password="123" mode=ftp
```

在 *Certificate* 菜单中从 CAPsMAN 设备导入 CA 证书：

```
/certificate> import file-name=cert_export_CA.crt passphrase=thelongerthebetterpassphrase
```

为 CAP 添加证书模板：

```
/certificate
add name=CAP1 common-name=CAP1
```

请求 CAPsMAN 设备使用 SCEP 为此证书授予密钥：

```
/certificate
add-scep template=CAP1 scep-url="https://10.5.138.157/scep/CAPsMAN"
```

必须返回 CAPsMAN 设备，将密钥授予该证书。

在 CAP 菜单中设置刚创建的证书：

```
/interface/wireless/cap
set certificate=CAP1
```

**CAPsMAN 设备：**

返回 CAPsMAN 设备，在 *Certificate Request* 菜单中为 CAP 证书签发密钥：

```
/certificate/scep-server/requests
grant numbers=0
```

**结果**

现在 CAP 应该能够连接到 CAPsMAN。请在 *CAPsMAN interfaces* 中查看是否已连接。在 CAPsMAN 设备的 *Certificate* 菜单中可以看到三个证书：CA、CAPsMAN，以及签发给 CAP 的那个证书：

```
[admin@CAPsMAN] /certificate/print 
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, A - authority, I - issued, R - revoked, 
E - expired, T - trusted 
 #          NAME        COMMON-NAME      SUBJECT-ALT-NAME                                   FINGERPRINT     
 0 K L A  T CA          CA                                                                  752775b457a37...
 1 K   A    CAPsMAN     CAPsMAN                                                             12911ba445b3b...
 2      I   issued_1    CAP1                                                                5b9a52b6ce3fb...
```

在 CAP 设备的 *Certificate* 菜单中，可以看到两个已获取的证书：

```
[admin@CAP1] /interface/wireless> /certificate/print 
Flags: K - private-key, D - dsa, L - crl, C - smart-card-key, A - authority, I - issued, R - revoked, 
E - expired, T - trusted 
 #          NAME        COMMON-NAME      SUBJECT-ALT-NAME                                   FINGERPRINT     
 0   L A  T cert_exp... CA                                                                  752775b457a37...
 1 K      T CAP1        CAP1                                                                5b9a52b6ce3fb...
```
