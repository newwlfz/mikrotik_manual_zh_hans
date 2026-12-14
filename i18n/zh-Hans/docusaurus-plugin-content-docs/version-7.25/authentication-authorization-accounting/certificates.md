---
title: "证书"
description: "本页说明 MikroTik RouterOS 中的 Certificate management 菜单，涵盖证书模板创建、密钥大小和用途等配置属性，以及包含 ACME 客户端集成在内的证书管理。"
tags:
  - 'certificate'
  - 'crl'
  - 'trust-store'
  - 'letsencrypt'
source: https://manual.mikrotik.com/docs/7.25/authentication-authorization-accounting/certificates
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T11:29:00.716Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "证书"
---

## 概述 {#overview}

**子菜单：** `/certificate`

该常规菜单用于管理证书、添加模板、签发证书，以及管理 CRL 和 SCEP 客户端。

### 证书模板 {#certificate-template}

证书模板用于准备所需的证书以供签名。

证书签名后或执行证书请求命令后，证书模板会立即被删除。

```ros
/certificate
add name=CA-Template common-name=CAtemp key-usage=key-cert-sign,crl-sign
add name=Server common-name=server
add name=Client common-name=client
```

要打印证书：

```ros
[admin@4k11] /certificate> print detail 
Flags: K - private-key; L - crl; C - smart-card-key; A - authority; I - issued, R - revoked; E - expired; T - trusted 
 0         name="CA-Template" key-type=rsa common-name="CAtemp" key-size=2048 subject-alt-name="" days-valid=365 key-usage=key-cert-sign,crl-sign 

 1         name="Server" key-type=rsa common-name="server" key-size=2048 subject-alt-name="" days-valid=365 
           key-usage=digital-signature,key-encipherment,data-encipherment,key-cert-sign,crl-sign,tls-server,tls-client 

 2         name="Client" key-type=rsa common-name="client" key-size=2048 subject-alt-name="" days-valid=365 
           key-usage=digital-signature,key-encipherment,data-encipherment,key-cert-sign,crl-sign,tls-server,tls-client 
```

#### 证书模板属性 {#certificate-template-properties}

在证书模板创建过程中，可以定义并配置多个参数以满足特定需求。

| 属性 | 说明 |
| :-- | :-- |
| **common-name** (*string*) | 证书通用名称 |
| **copy-from**(*name*) | 用于复制通用设置的证书名称 |
| **country** (*string*) | 证书颁发者国家 |
| **days-valid** (*days* 默认值：**365**) | 签名后证书的有效天数 |
| **digest-algorithm** (*md5 \| sha1 \| sha256 \| sha384 \| sha512* 默认值：**sha256**) | 用于为证书签名的哈希算法。 |
| **key-size** (*1024* \| *1536* \| *2048* \| *4096* \| *8192* \| *prime256v1* \| *secp384r1* \| *secp521r1* 默认值：**2048**) | 证书公钥大小 |
| **key-usage** (*code-sign* \| *crl-sign* \| *decipher-only* \| *dvcs* \| *encipher-only* \| *key-cert-sign* \| *ocsp-sign* \| *tls-client* \| *content-commitment* \| *data-encipherment* \| *digital-signature* \| *email-protect* \| *key-agreement* \| *key-encipherment* \| *timestamp* \| *tls-server* 默认值：**digital-signature,key-encipherment,data-encipherment,key-cert-sign,crl-sign,tls-server,tls-client)** | 证书用途 |
| **locality** (*string*) | 证书颁发者所在地 |
| **name** (*string*) | 证书名称 |
| **organization** (*string*) | 证书颁发者组织 |
| **state** (*string*) | 证书颁发者所在州或省 |
| **subject-alt-name** (*DNS: \| IP: \| email:*) | 证书主题备用名称 |
| **trusted** (*no \| yes*) | 是否信任证书。如果为 *yes*，证书将用于主机证书验证。 |
| **trust-store**(*all* \| *capsman* \| *dns* \| *email* \| *ipsec* \| *mqtt* \| *openflow* \| *radius* \| *sstp* \| *userman* \| *www* \| *api* \| *container* \| *dot1x* \| *fetch* \| *lora* \| *netwatch* \| *ovpn* \| *tr069* \| *wpa-eap* \| *wiliot* \| *logging* 默认值：**all**) | 指定可使用特定证书进行证书验证或创建信任链的服务（www、sstp）。 |
| **unit** (*string*) | 证书颁发者组织单位 |

### 证书属性 {#certificate-properties}

对于已签名的证书，大多数属性为只读，*name*、*trusted* 和 *trust-store* 除外。

| 属性 | 说明 |
| :-- | :-- |
| **acme-status** *(string)* | ACME 客户端状态 |
| **common-name** (*string*) | 证书通用名称 |
| **copy-from**(*name*) | 要从中复制常规设置的证书名称 |
| **country** (*string*) | 证书签发者所在国家 |
| **days-valid** (*days*) | 签署后证书的有效天数 |
| **digest-algorithm** (*md5 \| sha1 \| sha256 \| sha384 \| sha512*) | 用于签署证书的哈希算法 |
| **directory-url** *(string)* | ACME 客户端目录 URL |
| **domain-names** *(string)* | ACME 客户端使用的域名 |
| **key-size** (*1024* \| *1536* \| *2048* \| *4096* \| *8192* \| *prime256v1* \| *secp384r1* \| *secp521r1*) | 证书公钥大小 |
| **key-usage** (*code-sign* \| *crl-sign* \| *decipher-only* \| *dvcs* \| *encipher-only* \| *key-cert-sign* \| *ocsp-sign* \| *tls-client* \| *content-commitment* \| *data-encipherment* \| *digital-signature* \| *email-protect* \| *key-agreement* \| *key-encipherment* \| *timestamp* \| *tls-server*) | 证书用途 |
| **locality** (*string*) | 证书签发者所在地 |
| **organization** (*string*) | 证书签发者组织 |
| **revoked** *(date)* | 证书吊销时间（仅适用于在特定设备上签署并吊销的证书） |
| **state** (*string*) | 证书签发者所在州/省 |
| **subject-alt-name** (*DNS \| IP \| email*) | 证书主体备用名称 |
| **trusted** (*no \| yes*) | 是否信任该证书。若为 *yes*，证书将用于主机证书验证。 |
| **trust-store**(*all* \| *capsman* \| *dns* \| *email* \| *ipsec* \| *mqtt* \| *openflow* \| *radius* \| *sstp* \| *userman* \| *www* \| *api* \| *container* \| *dot1x* \| *fetch* \| *lora* \| *netwatch* \| *ovpn* \| *tr069* \| *wpa-eap* \| *wiliot* \| *logging*) | 指定可使用特定证书进行证书验证或信任链创建的服务（www、sstp）。 |
| **unit** (*string*) | 证书签发者组织单位 |
| **serial-number** (*string*) | 证书序列号 |
| **fingerprint** (*string*) | 证书指纹 |
| **akid** (*string*) | 证书颁发机构 ID |
| **skid** (*string*) | 证书主体 ID |
| **issuer** (*string*) | 证书颁发机构 |
| **invalid-before** *(date)* | 证书尚未生效的日期和时间（有效期开始日期）。 |
| **invalid-after** *(date)* | 证书不再有效的日期和时间（到期日期）。 |
| **expires-after** *(time)* | 距离到期剩余时间 |
| **key-type** (*string*) | 私钥类型 |
| **ca** *(string*) | CA 证书名称（仅对在特定设备上签署的证书显示） |

:::warning
如果删除 CA 证书，则该链中所有已签发的证书也会被删除。
:::

### 签署证书 {#sign-certificate}

证书应进行签署。以下示例将签署证书，并为服务器证书添加 CRL URL：

```ros
/certificate 
sign CA-Template 
sign Client      
sign Server ca-crl-host=192.168.88.1 name=ServerCA

```

检查证书是否已签名：

```ros
[admin@MikroTik] /certificate> print
Flags: K - private-key; L - crl; A - authority; T - trusted
Columns: NAME, COMMON-name, FINGERPRINT
#        NAME         COMMON  FINGERPRINT                                                     
0  K AT  CA-Template  CAtemp  0c7aaa7607a4dde1bbf33deaae6be7bac9fe4064ba47d64e8a73dcefad6cfc38
1  K AT  Client       client  b3ff25ecb166ea41e15733a7493003f3ea66310c10390c33e98fe32364c3659f
2  KLAT  ServerCA     server  152b88c9d81f4b765a59e2302e01efd1fbf11ceeed6e59f4974e87787a5bb980

```

视频示例，请点击[此处](http://youtube.com/watch?v=i2A3YIQKfwY)。

:::warning
密钥签名过程所需时间取决于特定证书的密钥大小。当值为 4k 或更高时，在性能较弱的基于 CPU 的设备上签署该特定证书可能需要相当长的时间。
:::

### 导出证书 {#export-certificate}

支持以两种格式导出带密钥的客户端证书和 CA 证书：PEM 或 PKCS12。

| 属性 | 说明 |
| :-- | :-- |
| **export-passphrase** (*string* 默认值：**none**) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于对导出的证书私钥进行加密的密码短语。 |
| **file-name** (*string* 默认值：**cert\_export\_[certificate name].crt/key/pkcs12**) | 导出的证书文件名。 |
| **type** (*pem \| pkcs12* 默认值：**pem**) | 导出的证书类型。 <br/> 对于 PEM，证书将以 CRT 扩展名导出；如果指定了 export-passphrase，还将导出加密的私钥 KEY 文件。 <br/> 对于 PKCS12，证书将以 P12 扩展名导出；如果指定了 export-passphrase，导出的证书将包含加密的私钥。PKCS12 文件使用 AES 加密。 |

```ros
/certificate 
export-certificate CA-Template 
export-certificate ServerCA export-passphrase=yourpassphrase
export-certificate Client export-passphrase=yourpassphrase
```

导出的证书位于 */file* 菜单下：

```ros
[admin@MikroTik] > file print
Columns: NAME, TYPE, SIZE, CREATION-TIME
#  NAME                         TYPE        SIZE  CREATION-TIME       
0  skins                        directory         2019-01-19 00:00:04
1  flash                        directory         2019-01-19 01:00:00
2  pub                          directory         2019-01-19 02:42:16
3  cert_export_CA-Template.crt  .crt file   1119  2019-01-19 04:15:21
4  cert_export_ServerCA.crt     .crt file   1229  2019-01-19 04:15:42
5  cert_export_ServerCA.key     .key file   1858  2019-01-19 04:15:42
6  cert_export_Client.crt       .crt file   1164  2019-01-19 04:15:55
7  cert_export_Client.key       .key file   1858  2019-01-19 04:15:55
```

:::warning
导出证书需要 “sensitive” 用户策略。
:::

### 导入证书 {#import-certificate}

要导入证书，必须使用一种文件上传方法将证书上传到设备。

证书必须以文件形式导入。

支持 PEM、DER、CRT、PKCS12 格式。PKCS12 导入支持 AES 和 3DES 解密。

| 属性 | 描述 |
| :-- | :-- |
| **name** (*string* Default: **file-name\_number**) | 证书名称，将显示在证书管理器中 |
| **file-name** (*string*) | 要导入的文件名 |
| **passphrase** (*string* Default: **none**) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 文件口令（如有） |
| **trusted** (*yes \| no* Default: yes) | 为导入的证书添加 *trusted* 标记 |
| **trust-store**(*all* \| *capsman* \| *dns* \| *email* \| *ipsec* \| *mqtt* \| *openflow* \| *radius* \| *sstp* \| *userman* \| *www* \| *api* \| *container* \| *dot1x* \| *fetch* \| *lora* \| *netwatch* \| *ovpn* \| *tr069* \| *wpa-eap* \| *wiliot* \| *logging*  Default: **all**) | 指定可使用特定证书进行证书验证或信任链创建的服务（www、sstp）。 |

```ros
[admin@MikroTik] > /certificate/import file-name=certificate_file_name name=name_example passphrase=file_passphrase
     certificates-imported: 2
     private-keys-imported: 1
            files-imported: 1
       decryption-failures: 0
  keys-with-no-certificate: 0

[admin@MikroTik] > /certificate/print 
Flags: K - PRIVATE-KEY; T - TRUSTED
Columns: NAME, COMMON-NAME
#    NAME            COMMON-NAME                                                  
0 KT name_example    cert    
1  T name_example_1  ca   
```

:::info
具有较弱 RSA 公钥指数（7 或更低）的证书仍可继续使用，但会在 `/certificate/print` 的打印输出中带有 `key uses insecure RSA public exponent!` 注释标记。请使用更强密钥的证书替换此类证书。
:::

### CRL

RouterOS 支持证书吊销列表（CRL）检查。

默认情况下，不使用 CRL，也不验证证书的吊销状态。

在[证书设置](#settings)中启用 `crl-use=yes`，使系统对链中的每个证书按其 CRL 进行验证；并设置 `crl-download=yes`，让 RouterOS 自动下载并更新 CRL。

CRL 可通过提供 CRL URL 手动添加，也可在导入包含 CRL 分发点的证书时动态添加。

| 属性 | 说明 |
| :-- | :-- |
| **akid** (*string*) | CRL 颁发机构 ID |
| **cert**(*string*) | 从中添加 CRL 分发点的证书（来自证书存储） |
| **dynamic** (*flag*) | CRL 是否动态添加 |
| **expired** (*flag*) | CRL 是否已过期 |
| **fingerprint** (*string*) | CRL 指纹 |
| **Invalid** (*flag*) | CRL 是否无效（未更新） |
| **last-update** (*date*) | 上次 CRL 更新的日期和时间 |
| **next-update** (*date*) | 下次 CRL 更新的日期和时间 |
| **num** (*integer*) | CRL 编号 |
| **removed** (*integer*) | 已吊销证书的数量 |
| **signature** (*string*) | CRL 签名 |
| **url** (*string*) | CRL URL |
| **num** (*integer*) | CRL 编号 |

### 设置 {#settings}

`/certificate/settings` 用于配置[证书吊销列表](#crl)和[内置信任存储](#built-in-trust-store-authorities)的设置。

| 属性 | 描述 |
| :-- | :-- |
| **builtin-trust-store** (*all* \| *default* \| *capsman* \| *dns* \| *email* \| *ipsec* \| *mqtt* \| *openflow* \| *radius* \| *sstp* \| *userman* \| *www* \| *api* \| *container* \| *dot1x* \| *fetch* \| *lora* \| *netwatch* \| *ovpn* \| *tr069* \| *wpa-eap* \| *wiliot* \| *logging* \| *untrusted* 默认值：**default**) | 可用于证书验证、且能使用<a href="#built-in-trust-store-authorities">内置信任存储证书颁发机构</a>的服务。 <br/> 当前默认值： <ul><li>fetch</li><li>mqtt</li><li>email</li><li>netwatch</li><li>container</li><li>lora</li><li>dns</li><li>www</li><li>reverse-proxy</li></ul> |
| **crl-download** (*yes \| no* 默认值：**no**) | 是否自动下载/更新 CRL |
| **crl-store** (*ram \| system* 默认值：**ram**) | 存储已下载的 CRL 信息的位置 <br/> 对于具有“trusted=yes”的证书，CRL 将每小时使用 HTTP 协议自动续订（目前不支持 ldap 和 ftp） |
| **crl-use** (*yes \| no* 默认值：**no**) | 是否使用 CRL |

:::warning
如果将 *`/certificate/settings/set crl-use`* 设置为 *`yes`*，RouterOS 将检查证书链中每张证书的 CRL，因此，应将整条证书链安装到设备中，从根 CA、中间 CA（如果有）开始，一直到特定服务所使用的证书。
:::

关于导入根证书的[示例](http://youtube.com/watch?v=q9oMO3_jvBU)。

## ACME 客户端 {#acme-client}

ACME 客户端通过 ACME 自动完成多个 TLS 证书的获取与续订。

要通过 CLI 添加新的 ACME 客户端，请使用命令 `/certificate/add-acme`。

现有 ACME 客户端会显示在 Certificates 视图中，并带有 `a`（acme-manage）标志。

域名必须解析到路由器，并且 TCP 端口 80 必须可从 WAN 访问（使用 HTTP-01 质询）。对于 IP Cloud `<id>.sn.mynetname.net` 域名，则改用 DNS-01 质询。

证书在有效期已过 80% 时会自动续期。

如果在初始设置期间未获取证书，则必须添加新的 ACME 客户端。

### 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **directory-url** (*string*) | ACME 目录 URL |
| **domain-names** (*string*) | 以逗号分隔的域名列表 |
| **eab-hmac-key** (*string*) | 用于 ACME 外部账户绑定（External Account Binding）的 HMAC 密钥 |
| **eab-kid** (*string*) | 密钥标识符 |
| **name** (*string*) | ACME 客户端名称 |

### 手动 ACME 续期 {#manual-acme-renewal}

手动触发 ACME 证书续期：

```ros
/certificate/acme-renew [name]
```

例如：

```ros
/certificate/acme-renew numbers=0
```

### Let's Encrypt 证书 {#lets-encrypt-certificate}

如需获取 Let's Encrypt 证书并自动续期，必须通过 `domain-names` 参数手动提供域名：

```ros
/certificate/add-acme domain-names=router.example.com
```

要为 [IP Cloud](/docs/network-management/cloud#ddns) 名称（例如 `example.sn.mynetname.net`）生成 Let's Encrypt 证书，请将 `/ip/cloud` 菜单中的 `dns-name` 作为域名提供，或使用 `[/ip/cloud/get dns-name]` 内联读取：

```ros
/certificate/add-acme domain-names=[/ip/cloud/get dns-name]
```

:::info
如果未提供 `directory-url`，则使用 Let's Encrypt 目录。
:::

:::note
证书更新进行中时无法删除证书。如果 ACME 证书续期失败并一直处于错误状态，`remove` 命令会失败并提示 `cannot remove certificate while acme update is in progress`。请重启路由器，然后再删除该证书。
:::

## SCEP

SCEP 使用 HTTP 协议和 base64 编码的 GET 请求。大多数请求不带认证和加密，但必要时可以保护重要的请求（使用收到的公钥进行加密或签名）。

RouterOS 中的 SCEP 客户端将：

- 从 CA 服务器或 RA（如使用）获取 CA 证书。
- 用户应比对 CA 证书的指纹，或确认其是否来自正确的服务器。
- 使用临时密钥生成自签名证书。
- 向服务器发送证书请求。
- 如果服务器以状态 x 响应，客户端会持续请求，直到服务器返回错误或批准。

SCEP 服务器仅支持签发一个证书。RouterOS 还支持 renew 和 next-ca 选项：

- renew：使用同一 CA 自动续订旧证书的功能。
- next-ca：将当前 CA 证书更换为新 CA 证书的功能。

客户端会轮询服务器以获取任何更改；如果服务器通告 next-ca 可用，则客户端可以请求下一个 CA，或等到 CA 即将过期时再请求 next-ca。

默认情况下，如果服务器通告支持这些算法，RouterOS 客户端会尝试使用 POST、AES 和 SHA256。如果上述算法不受支持，则客户端会尝试使用 3DES、DES 和 SHA1、MD5。

:::warning
SCEP 客户端仅支持 RSA 密钥。
:::

SCEP 证书在其有效期过去 3/4 后续订。

## 内置信任存储证书颁发机构 {#built-in-trust-store-authorities}

RouterOS 包含一个内置根证书颁发机构列表，特定服务可使用这些机构进行主机证书验证。

SMIPS 设备具有[精简的内置 CA 信任存储](#smips-built-in-cas)。

可使用内置根证书颁发机构的服务列表见[设置](#settings)章节。

无需手动导入相关根证书，即可使用带证书验证的 [DoH](/docs/network-management/dns)。

内置根证书颁发机构列表可在 System → Certificates → Built In CA 中查看，也可通过 `/certificate/builtin/` 访问。

### 内置 CA 列表 {#list-of-built-in-cas}

以下内置 CA 列表适用于除 SMIPS 之外的所有架构。

| 组织 | 通用名称 | 主体 ID |
| :-- | :-- | :-- |
| Amazon | Amazon Root CA 1 | `8418CC8534ECBC0C94942E08599CC7B2104E0A08` |
| DigiCert Inc | DigiCert Assured ID Root CA | `45EBA2AFF492CB82312D518BA7A7219DF36DC80F` |
| DigiCert Inc | DigiCert Assured ID Root G2 | `CEC34AB99955F2B8DB60BFA97EBD56B59736A7D6` |
| DigiCert Inc | DigiCert Assured ID Root G3 | `CBD0BDA9E1980551A14D37A28379CE8D1D2AE484` |
| DigiCert Inc | DigiCert Global Root CA | `03DE503556D14CBB66F0A3E21B1BC397B23DD155` |
| DigiCert Inc | DigiCert Global Root G2 | `4E2254201895E6E36EE60FFAFAB912ED06178F39` |
| DigiCert Inc | DigiCert Global Root G3 | `B3DB48A4F9A1C5D8AE3641CC1163696229BC4BC6` |
| DigiCert Inc | DigiCert High Assurance EV Root CA | `B13EC36903F8BF4701D498261A0802EF63642BC3` |
| DigiCert, Inc. | DigiCert TLS ECC P384 Root G5 | `C151455059AB3EE72C5AFA2022120780887C116A` |
| DigiCert, Inc. | DigiCert TLS RSA4096 Root G5 | `51331CED3640AF17D325CD6968F2AF4E233EB341` |
| DigiCert Inc | DigiCert Trusted Root G4 | `ECD7E382D2715D644CDF2E673FE7BA98AE1C0F4F` |
| GlobalSign | GlobalSign | `3DE629489BEA07CA21444A26DE6EDED283D09F59` |
| GlobalSign nv-sa | GlobalSign Root CA | `607B661A450D97CA89502F7D04CD34A8FFFCFD4B` |
| GlobalSign | GlobalSign | `8FF04B7FA82E4524AE4D50FA639A8BDEE2DD1BBC` |
| GlobalSign | GlobalSign | `AE6C05A39313E2A2E7E2D71CD6C7F07FC86753A0` |
| GlobalSign nv-sa | GlobalSign Root E46 | `310A908FB6C69DD2444B80B5A2E61FB1124F1B95` |
| GlobalSign nv-sa | GlobalSign Root R46 | `035CAB738187A8CCB0A6D594E2369649FF05992C` |
| GoDaddy.com, Inc. | Go Daddy Root Certificate Authority - G2 | `3A9A8507106728B6EFF6BD05416E20C194DA0FDE` |
| SSL Corporation | SSL.com Root Certification Authority ECC | `82D1857330E73504D38E0292FBE5A4D1C421E8CD` |
| Sectigo Limited | Sectigo Public Server Authentication Root E46 | `D122DA4C59F14B5F2638AA9DD6EEEB0DC3FBA961` |
| Sectigo Limited | Sectigo Public Server Authentication Root R46 | `5673586495F9921AB0122A046279A14015882149` |
| The USERTRUST Network | USERTrust ECC Certification Authority | `3AE10986D4CF19C29676744976DCE035C663639A` |
| The USERTRUST Network | USERTrust RSA Certification Authority | `5379BF5AAA2B4ACF5480E1D89BC09DF2B20366CB` |
| Internet Security Research Group | ISRG Root X1 | `79B459E67BB6E5E40173800888C81A58F6E99B6E` |
| Internet Security Research Group | ISRG Root X2 | `7C4296AEDE4B483BFA92F89E8CCF6D8BA9723795` |
| ISRG | Root YE | `A3C8265A8EA14CD03563FC9B23C83AAE56F34F56` |
| ISRG | Root YR | `DEE75B60D0226D40287D3F0D01FEA4B552B45194` |

### SMIPS 内置 CA {#smips-built-in-cas}

SMIPS 设备具有精简的内置 CA 信任存储：

| 组织 | 通用名称 | 主体 ID |
| :-- | :-- | :-- |
| DigiCert Inc | DigiCert Global Root G2 | `4E2254201895E6E36EE60FFAFAB912ED06178F39` |
| Internet Security Research Group | ISRG Root X1 | `79B459E67BB6E5E40173800888C81A58F6E99B6E` |
| Internet Security Research Group | ISRG Root X2 | `7C4296AEDE4B483BFA92F89E8CCF6D8BA9723795` |
| ISRG | Root YE | `A3C8265A8EA14CD03563FC9B23C83AAE56F34F56` |
| ISRG | Root YR | `DEE75B60D0226D40287D3F0D01FEA4B552B45194` |
