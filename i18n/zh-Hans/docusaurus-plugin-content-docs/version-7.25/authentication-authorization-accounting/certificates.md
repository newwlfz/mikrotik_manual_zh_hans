---
title: "Certificates"
description: 'This page documents the Certificate management menu in MikroTik RouterOS, covering certificate template creation, configuration properties such as key size and usage, and certificate management including ACME client integration.'
tags:
  - 'certificate'
  - 'crl'
  - 'trust-store'
  - 'letsencrypt'
source: https://manual.mikrotik.com/docs/7.25/authentication-authorization-accounting/certificates
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-14T10:12:59.177Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

| Property | Description |
| :-- | :-- |
| **name** (*string* Default: **file-name\_number**) | A certificate name that will be shown in the certificate manager |
| **file-name** (*string*) | A file name that will be imported |
| **passphrase** (*string* Default: **none**) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | File passphrase if there is one |
| **trusted** (*yes \| no* Default: yes) | Adds *trusted* flag for the imported certificate |
| **trust-store**(*all* \| *capsman* \| *dns* \| *email* \| *ipsec* \| *mqtt* \| *openflow* \| *radius* \| *sstp* \| *userman* \| *www* \| *api* \| *container* \| *dot1x* \| *fetch* \| *lora* \| *netwatch* \| *ovpn* \| *tr069* \| *wpa-eap* \| *wiliot* \| *logging*  Default: **all**) | Specify the service which can use a specific certificate for certificate verification or trust-chain creation (www, sstp). |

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
Certificates with a weak RSA public exponent (7 or lower) continue to work, but are flagged with the comment `key uses insecure RSA public exponent!` in the print output of `/certificate/print`. Replace such a certificate with one that uses a stronger key.
:::

### CRL

RouterOS supports Certificate Revocation List (CRL) checking.

By default, CRL is not utilized, and certificates are not verified for revocation status.

Enable `crl-use=yes` in [certificate setting](#settings) to have the system verify every certificate in a chain against its CRL, and set `crl-download=yes` to let RouterOS automatically download and update CRLs.

CRL can be added manually by providing the CRL URL, or dynamically when importing a certificate that contains a CRL Distribution Point.

| Property | Description |
| :-- | :-- |
| **akid** (*string*) | CRL authority ID |
| **cert**(*string*) | Certificate (from certificate store) from which the CRL Distribution Point was added |
| **dynamic** (*flag*) | If CRL is dynamically added |
| **expired** (*flag*) | If CRL is expired |
| **fingerprint** (*string*) | CRL fingerprint |
| **Invalid** (*flag*) | If CRL is invalid (not updated) |
| **last-update** (*date*) | Date and time of last CRL update |
| **next-update** (*date*) | Date and time of next CRL update |
| **num** (*integer*) | CRL number |
| **removed** (*integer*) | Count of revoced certificates |
| **signature** (*string*) | CRL signature |
| **url** (*string*) | CRL URL |
| **num** (*integer*) | CRL number |

### Settings

`/certificate/settings` allows configuring [Certificate Revocation List](#crl) and [built-in trust store](#built-in-trust-store-authorities) settings.

| Property | Description |
| :-- | :-- |
| **builtin-trust-store** (*all* \| *default* \| *capsman* \| *dns* \| *email* \| *ipsec* \| *mqtt* \| *openflow* \| *radius* \| *sstp* \| *userman* \| *www* \| *api* \| *container* \| *dot1x* \| *fetch* \| *lora* \| *netwatch* \| *ovpn* \| *tr069* \| *wpa-eap* \| *wiliot* \| *logging* \| *untrusted* Default: **default**) | Services that can use <a href="#built-in-trust-store-authorities">built-in trust store authorities</a> for certificate verification. <br/> The current defaults: <ul><li>fetch</li><li>mqtt</li><li>email</li><li>netwatch</li><li>container</li><li>lora</li><li>dns</li><li>www</li><li>reverse-proxy</li></ul> |
| **crl-download** (*yes \| no* Default: **no**) | Whether to automatically download/update CRL |
| **crl-store** (*ram \| system* Default: **ram**) | Where to store downloaded CRL information <br/> CRL will be automatically renewed every hour for certificates which have "trusted=yes" using http protocol (ldap and ftp are currently unsupported) |
| **crl-use** (*yes \| no* Default: **no**) | Whether to use CRL |

:::warning
If *`/certificate/settings/set crl-use`* is set to *`yes`*, RouterOS will check CRL for each certificate in a certificate chain, therefore, an entire certificate chain should be installed into a device - starting from Root CA, intermediate CAs (if there are such), and certificate that is used for a specific service.
:::

An [example](http://youtube.com/watch?v=q9oMO3_jvBU) on importing a root certificate.

## ACME client

The ACME client automates the acquisition and renewal of multiple TLS certificates via ACME.

To add a new ACME client via CLI, use the command `/certificate/add-acme`.

Existing ACME clients appear in the Certificates view and are marked with the `a` (acme-manage) flag.

Domain names must resolve to the router, and TCP port 80 must be accessible from the WAN (the HTTP-01 challenge is used). For an IP Cloud `<id>.sn.mynetname.net` domain name, the DNS-01 challenge is used instead.

Certificates are automatically renewed when 80% of their validity period has elapsed.

If the certificate is not retrieved during the initial setup, a new ACME client must be added.

### Properties

| Property | Description |
| :-- | :-- |
| **directory-url** (*string*) | ACME directory URL |
| **domain-names** (*string*) | comma-separated list of domain names |
| **eab-hmac-key** (*string*) | HMAC key for ACME External Account Binding |
| **eab-kid** (*string*) | Key identifier |
| **name** (*string*) | ACME client name |

### Manual ACME renewal

To manually trigger ACME certificate renewal:

```ros
/certificate/acme-renew [name]
```

For example:

```ros
/certificate/acme-renew numbers=0
```

### Let's Encrypt certificate

To retrieve a Let's Encrypt certificate with automatic certificate renewal, you must manually provide a domain name with the `domain-names` parameter:

```ros
/certificate/add-acme domain-names=router.example.com
```

To generate a Let's Encrypt certificate for an [IP Cloud](/docs/network-management/cloud#ddns) name (for example, `example.sn.mynetname.net`), provide the `dns-name` from the `/ip/cloud` menu as the domain name, or read it inline with `[/ip/cloud/get dns-name]`:

```ros
/certificate/add-acme domain-names=[/ip/cloud/get dns-name]
```

:::info
The Let's Encrypt directory is used if `directory-url` is not provided.
:::

:::note
A certificate cannot be removed while its update is in progress. If an ACME certificate fails to renew and remains in an error state, the `remove` command fails with `cannot remove certificate while acme update is in progress`. Restart the router, and remove the certificate afterwards.
:::

## SCEP

SCEP is using the HTTP protocol and base64 encoded GET requests. Most of the requests are without authentication and cipher, however, important ones can be protected if necessary (ciphered or signed using a received public key).

SCEP client in RouterOS will:

- Get CA certificate from CA server or RA (if used).
- User should compare the fingerprint of the CA certificate or if it comes from the right server.
- Generate a self-signed certificate with a temporary key.
- Send a certificate request to the server.
- If the server responds with status x, then the client keeps requesting until the server sends an error or approval.

The SCEP server supports the issuance of one certificate only. RouterOS also supports renew and next-ca options:

- renew - the possibility to renew the old certificate automatically with the same CA.
- next-ca - the possibility to change the current CA certificate to the new one.

The client polls the server for any changes, if the server advertises that the next-ca is available, then the client may request the next CA or wait until the CA almost expires and then request the next-ca.

The RouterOS client by default will try to use POST, AES, and SHA256 if the server advertises that. If the above algorithms are not supported, then the client will try to use 3DES, DES and SHA1, MD5.

:::warning
The SCEP client supports only RSA keys.
:::

SCEP certificates are renewed when 3/4 of their validity time has passed.

## Built-in trust store authorities

RouterOS contains a list of built-in root certificate authorities that specific services can use for host certificate verification.

SMIPS devices have a [reduced built-in CA trust store](#smips-built-in-cas).

The list of services that can use built-in root certificate authorities can be found in the [Settings](#settings) section.

It is possible to use [DoH](/docs/network-management/dns) with certificate validation without the need to manually import the relevant root certificate.

The list of built-in root certificate authorities is accessible in System → Certificates → Built In CA, or at `/certificate/builtin/`.

### List of built-in CAs

The following list of built-in CAs is available on all architectures except SMIPS.

| Organization | Common Name | Subject ID |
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

### SMIPS built-in CAs

SMIPS devices have a reduced built-in CA trust store:

| Organization | Common Name | Subject ID |
| :-- | :-- | :-- |
| DigiCert Inc | DigiCert Global Root G2 | `4E2254201895E6E36EE60FFAFAB912ED06178F39` |
| Internet Security Research Group | ISRG Root X1 | `79B459E67BB6E5E40173800888C81A58F6E99B6E` |
| Internet Security Research Group | ISRG Root X2 | `7C4296AEDE4B483BFA92F89E8CCF6D8BA9723795` |
| ISRG | Root YE | `A3C8265A8EA14CD03563FC9B23C83AAE56F34F56` |
| ISRG | Root YR | `DEE75B60D0226D40287D3F0D01FEA4B552B45194` |
