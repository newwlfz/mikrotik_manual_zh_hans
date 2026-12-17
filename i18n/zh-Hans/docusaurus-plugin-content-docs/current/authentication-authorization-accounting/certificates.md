---
sidebar_key: "authentication-authorization-accounting/certificates"
sidebar_position: 1
title: "Certificates"
description: 'Certificates in MikroTik RouterOS: create a certificate authority and sign certificates on the router, use them for services, export and import them, trust other authorities, request certificates, check revocation lists, enrol with SCEP and get public certificates with ACME.'
tags:
  - 'certificate'
  - 'crl'
  - 'trust-store'
  - 'letsencrypt'
  - 'acme'
  - 'scep'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/certificates
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T11:55:27.088Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 将证书及其私钥保存在 `/certificate` 菜单中。诸如通过 HTTPS 访问的 WebFig、API、VPN 服务器和客户端、CAPsMAN、RADIUS 和 Fetch 等服务，均通过证书名称引用证书，并使用该菜单信任的颁发机构来验证其他设备的证书。

本页涵盖以下任务：

- 在路由器上创建证书颁发机构（CA），并签发服务器和客户端证书。
- 为服务分配证书。
- 为其他设备导出证书，并导入证书和密钥。
- 信任另一台设备的证书颁发机构。
- 从路由器外部的颁发机构请求证书。
- 吊销证书并检查证书吊销列表（CRL）。
- 备份证书颁发机构、恢复该机构，并将其迁移到另一台路由器。
- 使用 Simple Certificate Enrollment Protocol（SCEP）自动注册证书。
- 使用 Automatic Certificate Management Environment（ACME）客户端获取公共证书。

这些示例使用两台设备。路由器 `192.168.88.1` 是证书颁发机构，也是名称为 `router.example.com` 的 HTTPS 服务器。同一网络中的第二台 RouterOS 设备是客户端。

## 创建证书颁发机构并签发证书 {#create-a-certificate-authority-and-sign-certificates}

证书最初是一个模板。`add` 命令使用主题和密钥设置创建模板，`sign` 命令生成密钥并将模板转换为同名证书。不带 `ca` 参数签发的模板会成为自签名证书。使用 `ca` 时，由指定的颁发机构签发。

在每个模板中设置 `key-usage`。未设置该项的模板会获得所有默认用途，其中包括签发其他证书的权限。颁发机构具有 `key-cert-sign` 和 `crl-sign`，服务器证书具有 `tls-server`，客户端证书具有 `tls-client`。

客户端会将连接所用的名称或地址与服务器证书的 `subject-alt-name` 进行比较。列出访问该服务器所用的所有 DNS 名称和 IP 地址。

创建证书颁发机构、路由器 HTTPS 服务器的证书，以及一个客户端的证书：

```ros
/certificate
add name=ca common-name="Example Root CA" days-valid=3650 \
    key-usage=key-cert-sign,crl-sign
sign ca ca-crl-host=192.168.88.1
add name=router common-name=router.example.com \
    subject-alt-name=DNS:router.example.com,IP:192.168.88.1 \
    key-usage=digital-signature,key-encipherment,tls-server
sign router ca=ca
add name=client1 common-name=client1 key-usage=tls-client
sign client1 ca=ca
```

`ca-crl-host` 参数使证书颁发机构发布证书吊销列表。路由器通过 HTTP 在此地址提供该列表，且证书颁发机构的证书包含指向该列表的链接。由证书颁发机构签发的证书不包含该链接。导入证书颁发机构证书的设备可通过此链接找到该列表。路由器的 `www` 服务在 TCP 端口 80 上提供该列表：请保持该服务启用，并确保检查该列表的设备能够访问。

检查结果：

```ros
[admin@MikroTik] > /certificate/print where name~"ca|router|client1"
Flags: K - PRIVATE-KEY; L - CRL; A - AUTHORITY; I - ISSUED; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#       NAME     TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
1 KLA T ca       all          Example Root CA
2 K  I  router   all          router.example.com  DNS:router.example.com
                                                  IP:192.168.88.1
3 K  I  client1  all          client1
```

该证书颁发机构具有标志 `K`（私钥位于路由器上）、`L`（发布吊销列表）、`A`（证书颁发机构）和 `T`（受信任）。RouterOS 信任其自行创建的自签名证书颁发机构。已签发的证书具有标志 `I`（已签发），且不会被信任为证书颁发机构。

不含 `key-size` 和 `days-valid` 的模板会获得 2048 位 RSA 密钥，有效期为 365 天。对于椭圆曲线密钥，请将 `key-size` 设置为曲线名称，例如 `key-size=prime256v1`。

:::warning
删除 CA 证书时，RouterOS 也会删除它签发的所有证书。
:::

## 为服务分配证书 {#assign-a-certificate-to-a-service}

服务按名称使用证书。使用服务器证书启用路由器的 HTTPS 服务：

```ros
/ip/service
set www-ssl certificate=router disabled=no
```

检查该服务是否已配置证书：

```ros
[admin@MikroTik] > /ip/service/print where name=www-ssl
Columns: NAME, PORT, PROTO, CERTIFICATE, VRF, MAX-SESSIONS
# NAME     PORT  PROTO  CERTIFICATE  VRF   MAX-SESSIONS
0 www-ssl   443  tcp    router       main            20
```

其他服务也以相同方式引用证书。若要通过浏览器访问路由器，请参阅 [WebFig](/docs/management-tools/webfig#enable-https)。

## 导出证书 {#export-certificates}

其他设备需要证书颁发机构的证书来验证路由器，客户端则需要带有私钥的自身证书。请导出不含密钥的颁发机构证书，并以 PKCS12 文件导出带密钥的客户端证书：

```ros
/certificate
export-certificate ca file-name=example-ca
export-certificate client1 type=pkcs12 file-name=client1 \
    export-passphrase=Use-a-long-passphrase
```

文件会出现在文件列表中：

```ros
[admin@MikroTik] > /file/print where name~"example-ca|client1"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME            TYPE       SIZE  LAST-MODIFIED
1 client1.p12     .p12 file  3316  2026-11-16 09:09:18
2 example-ca.crt  .crt file  1155  2026-11-16 09:09:18
```

- 未指定 `export-passphrase` 时，该命令仅导出证书，导出为扩展名为 `.crt` 的 PEM 文件。私钥仍保留在路由器上。
- 指定 `export-passphrase` 且使用默认 `type=pem` 时，该命令还会将私钥写入 `.key` 文件，并使用该密码短语加密。
- 使用 `type=pkcs12` 时，该命令会写入一个 `.p12` 文件，其中包含证书、其私钥以及证书颁发机构的证书，并使用密码短语加密（AES-256）。
- 未指定 `file-name` 时，文件命名为 `cert_export_<certificate name>`。

`export-certificate` 命令需要 `sensitive` 用户策略。使用 [Files](/docs/system-information-and-utilities/files) 中的一种方法下载这些文件，然后从路由器中删除它们。

## 信任证书颁发机构 {#trust-a-certificate-authority}

设备只有在信任签发证书的机构时才会验证该证书。在第二台设备上，从路由器下载并启用证书校验时会失败，并提示 `no trusted CA certificate found`，直到导入该机构证书为止。

将 `example-ca.crt` 上传到第二台设备并导入：

```ros
/certificate

     certificates-imported: 1
     private-keys-imported: 0
            files-imported: 0
       decryption-failures: 0
  keys-with-no-certificate: 0
```

导入操作会删除该文件。证书已存入证书库，并带有 `T`（受信任）标志：

```ros
[admin@MikroTik] > /certificate/print where name=example-ca
Flags: L - CRL; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#    NAME        TRUST-STORE  COMMON-NAME
0 LT example-ca  all          Example Root CA
```

设备必须能够解析路由器的名称。当没有 DNS 服务器知道该名称时，请添加一条静态条目：

```ros
/ip/dns/static
add name=router.example.com address=192.168.88.1
```

确认设备现在会验证路由器。仅当证书颁发机构受信任，且 URL 中的名称位于证书中时，下载才会成功：

```ros
/tool/fetch url=https://router.example.com/ output=none \
    check-certificate=yes
```

```text
  status: connecting

      status: finished
        code: 200
  downloaded: 1KiB
       total: 1KiB
    duration: 1s
```

如果 URL 中的名称不在证书中，则会失败并显示 `name verification failed`。

### 将信任限制到部分服务 {#limit-the-trust-to-some-services}

导入的证书会受所有服务信任。`trust-store` 属性可将其限制为仅受所列服务信任，而 `trusted=no` 会移除信任。只允许 `fetch` 和 `www` 服务使用该颁发机构：

```ros
/certificate
set example-ca trust-store=fetch,www
```

```ros
[admin@MikroTik] > /certificate/print where name=example-ca
Flags: L - CRL; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#    NAME        TRUST-STORE  COMMON-NAME
0 LT example-ca  fetch        Example Root CA
                 www
```

不在列表中的服务会拒绝由该机构签发的证书。

导入不是证书颁发机构的证书时，请在 `import` 命令中添加 `trusted=no`。

### 粘贴证书 {#paste-a-certificate}

可以将 PEM 格式的证书直接粘贴到命令行中，而无需作为文件上传。请将完整文本连同换行符放在引号中，置于 `pem=` 之后：

```ros
/certificate
add name=example-ca pem="-----BEGIN CERTIFICATE-----
MIIDKTCCAhGgAwIBAgIIYSWvMzKnLtQwDQYJKoZIhvcNAQELBQAwGjEYMBYGA1UE
...
+Aw0thQcxQIt2pwFk4LLhEQODijRmWjMPrjujInd9bMmzVJoBDeTZtCV39zv
-----END CERTIFICATE-----"
```

The example shows only the first and the last line of the certificate, with `...` for the lines between them. Paste your own certificate with all its lines. Without the line breaks the command fails with `bad PEM data`.

## 导入证书及其私钥 {#import-a-certificate-with-its-private-key}

PKCS12 文件包含证书、其密钥和证书颁发机构。将 `client1.p12` 上传到设备，并使用导出时所用的口令导入：

```ros
/certificate

    passphrase=Use-a-long-passphrase trusted=no
     certificates-imported: 1
     private-keys-imported: 1
            files-imported: 1
       decryption-failures: 0
  keys-with-no-certificate: 0
```

该证书带有 `K` 标志，因此设备可以使用它来标识自身：

```ros
[admin@MikroTik] > /certificate/print where name~"client1|example"
Flags: K - PRIVATE-KEY; L - CRL; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#     NAME        TRUST-STORE  COMMON-NAME
1  LT example-ca  all          Example Root CA
2 K   client1     all          client1
```

如果证书和密钥分别位于不同的 PEM 文件中，请先导入证书，再导入密钥文件。密钥会添加到其所属的证书中。加密的密钥需要 `passphrase` 参数。

`pem=` 参数也接受密钥，并且一个字符串中可以包含证书及其后的密钥。`/certificate/import` 命令可接受加密的密钥以及 `passphrase`。`/certificate/add` 命令仅接受未加密的密钥。

要将导入的私钥保留在设备上，请在 `import` 命令中添加 `no-key-export=yes`。此后使用密码短语导出该证书时，会失败并提示 `Private key export is disallowed for this entry!`。

## 从其他证书颁发机构申请证书 {#request-a-certificate-from-another-authority}

当证书颁发机构位于设备外部时，设备会生成密钥和证书请求，并由颁发机构对请求进行签名。私钥保留在设备上。

在需要证书的设备上创建模板和请求：

```ros
/certificate
add name=office common-name=office.example.com \
    subject-alt-name=DNS:office.example.com \
    key-usage=digital-signature,key-encipherment,tls-server
create-certificate-request template=office \
    key-passphrase=Use-a-long-passphrase
```

该命令写入两个文件：请求，以及使用 `key-passphrase` 加密的私钥：

```ros
[admin@MikroTik] > /file/print where name~"certificate-request"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                         TYPE       SIZE  LAST-MODIFIED
0 certificate-request_key.pem  .pem file  1834  2026-11-16 09:11:20
1 certificate-request.pem      .pem file  1017  2026-11-16 09:11:20
```

将 `certificate-request.pem` 发送给证书颁发机构。将密钥文件保留在设备上。

当颁发机构为 RouterOS 路由器时，将请求上传到该路由器（此处为 `office.csr`），并对其进行签名：

```ros
/certificate
sign-certificate-request file-name=office.csr ca=ca
```

新证书以请求的通用名称作为其名称：

```ros
[admin@MikroTik] > /certificate/print where name~"office"
Flags: I - ISSUED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#   NAME                TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
1 I office.example.com  all          office.example.com  DNS:office.example.com
```

将其导出：

```ros
/certificate
export-certificate office.example.com file-name=office
```

回到请求设备，上传已签名的证书（此处为 `office.crt`）。先导入证书，再导入密钥文件，然后删除模板：

```ros
/certificate

    passphrase=Use-a-long-passphrase
remove office
```

证书包含其私钥：

```ros
[admin@MikroTik] > /certificate/print where name~"office"
Flags: K - PRIVATE-KEY
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#   NAME         TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
0 K office-cert  all          office.example.com  DNS:office.example.com
```

## 吊销证书并检查吊销状态 {#revoke-a-certificate-and-check-revocation}

配置了 `ca-crl-host` 的证书颁发机构会列出其已吊销的证书。其他设备仅在启用吊销检查时使用该列表。证书颁发机构自身也仅在 `crl-use=yes` 时使用其吊销信息，例如用于其 VPN 服务器的客户端：在默认设置下，其 VPN 服务器会接受已吊销的客户端证书。

在客户端上，启用检查并下载列表：

```ros
/certificate/settings
set crl-use=yes crl-download=yes
/certificate/crl
download
```

当导入的权威证书包含指向其列表的链接时，RouterOS 会动态添加该权威的列表。当 `crl-use=yes` 时，只要该权威的列表尚未下载，连接就会失败并提示 `crl not found`。`crl-download` 设置允许设备自行下载和更新这些列表，而 `download` 命令会立即获取它们。

在权威上吊销证书：

```ros
/certificate
issued-revoke router
```

该证书现在带有 `R`（已吊销）标志：

```ros
[admin@MikroTik] > /certificate/print where name=router
Flags: K - PRIVATE-KEY; R - REVOKED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#    NAME    TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
0 KR router  all          router.example.com  DNS:router.example.com
                                              IP:192.168.88.1
```

在客户端下载更新后的列表。`REVOKED` 列显示该列表包含多少张证书：

```ros
/certificate/crl
download
```

```ros
[admin@MikroTik] > /certificate/crl/print
Flags: D - DYNAMIC
Columns: CERT, TRUST-STORE, LAST-UPDATE, NUM, REVOKED
#   CERT        TRUST-STORE  LAST-UPDATE          NUM  REVOKED
0 D example-ca  all          2026-11-16 14:07:24    1        1
```

检查客户端现在是否拒绝已吊销的证书：

```ros
/tool/fetch url=https://router.example.com/ output=none \
    check-certificate=yes
```

```text
  status: connecting

      status: failed
  downloaded: 0KiB

failure: SSL: ssl: cert is revoked by crl - "CN=router.example.com" (6) (/tool/fetch; line 1)
```

权威机构的 HTTPS 服务仍在使用已吊销的证书。签发新证书并将其提供给该服务：

```ros
/certificate
add name=router2 common-name=router.example.com \
    subject-alt-name=DNS:router.example.com,IP:192.168.88.1 \
    key-usage=digital-signature,key-encipherment,tls-server
sign router2 ca=ca
/ip/service
set www-ssl certificate=router2
```

客户端接受新证书：

```ros
[admin@MikroTik] > /tool/fetch url=https://router.example.com/ output=none \
    check-certificate=yes
  status: connecting

      status: finished
        code: 200
  downloaded: 1KiB
       total: 1KiB
    duration: 1s
```

由发布吊销列表的证书颁发机构签发的证书无法从该机构移除，只能吊销。

## 备份证书颁发机构 {#back-up-the-certificate-authority}

证书颁发机构的私钥、其签发的证书及其吊销信息仅保存在路由器上。[配置导出](/docs/getting-started/configuration-management#export-the-configuration)不包含证书。若要在同一路由器上恢复，请将证书颁发机构保存到二进制[备份](/docs/getting-started/configuration-management/backup)中，并使用密码加密该备份，因为其中包含私钥：

```ros
/system/backup
save name=ca-backup password=Use-a-long-password
```

该命令会创建文件 `ca-backup.backup`：

```ros
[admin@MikroTik] > /file/print where name~"ca-backup"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME              TYPE    SIZE     LAST-MODIFIED
0 ca-backup.backup  backup  36.6KiB  2026-12-02 16:50:31
```

下载文件并将其保存在路由器之外，请参阅 [Files](/docs/system-information-and-utilities/files)。在签发或吊销证书后，保存新的备份。备份仅会在创建它的路由器上恢复私钥；对于其他硬件，还要保留“将证书颁发机构迁移到另一台路由器”一节中所述的已导出密钥。

要在同一台路由器上恢复证书颁发机构，例如在证书颁发机构证书被删除后，请将文件上传到路由器并加载。路由器会使用备份的完整配置重启，因此备份后所做的更改将丢失：

```ros
/system/backup
load name=ca-backup password=Use-a-long-password
```

重启后，证书颁发机构、它签发的证书及其吊销信息都会恢复：

```ros
[admin@MikroTik] > /certificate/print where name~"ca|router|client1"
Flags: K - PRIVATE-KEY; L - CRL; A - AUTHORITY; I - ISSUED, R - REVOKED
       T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#       NAME     TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
0 KLA T ca       all          Example Root CA
1 K  R  router   all          router.example.com  DNS:router.example.com
                                                  IP:192.168.88.1
2 K  I  client1  all          client1
3 K  I  router2  all          router.example.com  DNS:router.example.com
                                                  IP:192.168.88.1
```

路由器会再次在同一地址提供吊销列表，并且该列表仍包含已吊销的证书。在客户端上，下载该列表：

```ros
/certificate/crl
download
```

```ros
[admin@MikroTik] > /certificate/crl/print
Flags: D - DYNAMIC
Columns: CERT, TRUST-STORE, LAST-UPDATE, NUM, REVOKED
#   CERT        TRUST-STORE  LAST-UPDATE          NUM  REVOKED
0 D example-ca  all          2026-12-02 16:51:26    2        1
```

`NUM` 是列表的编号。恢复后的证书颁发机构会重新创建该列表，因此编号会比恢复前更高，而 `REVOKED` 仍会计入已吊销的证书。

### 将证书颁发机构迁移到另一台路由器 {#move-the-authority-to-another-router}

路由器使用与自身硬件绑定的密钥加密证书的私钥。在另一台路由器上恢复备份时，证书会带着 `K` 标志恢复，但其私钥在那里无法使用：

- 带 `export-passphrase` 的 `export-certificate` 会失败，并提示 `only certificate exported!`。
- 证书颁发机构执行 `issued-revoke` 时会失败，并提示 `bad CA key!`，既不签发证书，也不提供吊销列表。

要迁移证书颁发机构，请将其与路由器使用的证书及其私钥一起导出，然后在新路由器上导入这些文件。请在旧路由器仍正常工作时连同备份一起导出，并在为路由器使用的证书签名后再次导出：

```ros
/certificate
export-certificate ca file-name=ca \
    export-passphrase=Use-a-long-passphrase
export-certificate router2 file-name=router2 \
    export-passphrase=Use-a-long-passphrase
```

该命令会创建文件 `ca.crt`、`ca.key`、`router2.crt` 和 `router2.key`。请下载这些文件，与备份一同保存，并将其从路由器上删除，参见 [Files](/docs/system-information-and-utilities/files)。

将这些文件上传到新路由器。如果新路由器从旧路由器的备份中获取了配置，请先删除已恢复的证书颁发机构，因为其私钥已不可用。删除该证书颁发机构也会删除其签名的证书：

```ros
/certificate
remove ca
```

导入这些文件。请以 `trusted=no` 导入服务器证书，如同任何非证书颁发机构的证书一样：

```ros
/certificate

```

在使用该证书的每项设置中重新选择导入的证书，例如 `www-ssl` 服务：

```ros
/ip/service
set www-ssl certificate=router2
```

证书颁发机构和证书的私钥现在又可用了：

```ros
[admin@MikroTik] > /certificate/print where name=ca or name=router2
Flags: K - PRIVATE-KEY; L - CRL; A - AUTHORITY; I - ISSUED; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#       NAME     TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
1 KLA T ca       all          Example Root CA
2 K  I  router2  all          router.example.com  DNS:router.example.com
                                                  IP:192.168.88.1
```

证书颁发机构证书及其密钥与旧路由器上相同，因此信任该证书颁发机构的设备无需更改。迁移不会保留以下内容：

- 吊销信息。导入的证书颁发机构的吊销列表不包含迁移前已吊销的证书。
- 证书颁发机构签发但未导入的证书，例如 `client1`。证书颁发机构不再列出这些证书。
- 吊销列表的地址。导入的证书颁发机构没有 `ca-crl-host`，并且仅在其吊销证书后才提供列表。列表地址包含证书颁发机构的内部编号，该编号会随导入而变化，因此与证书颁发机构证书中的链接不同。通过该链接检查列表的设备找不到列表，并且在 `crl-use=yes` 时会拒绝该证书颁发机构的证书。

## Enrol certificates with SCEP

使用简单证书注册协议（SCEP）时，设备自行生成密钥，通过 HTTP 向授权机构发送请求，并接收已签名的证书，无需传输文件。RouterOS 路由器既可以充当 SCEP 服务器，也可以充当 SCEP 客户端。

在授权机构上，为授权机构证书添加 SCEP 服务器：

```ros
/certificate/scep-server
add ca-cert=ca path=/scep/example days-valid=365
```

客户端通过 `http://192.168.88.1/scep/example` 访问服务器。SCEP 服务器还使用 TCP 端口 80 上的 `www` 服务。如果该服务已禁用，客户端上的证书会显示 `requesting-ca-capabilities-failed` 状态。

为要注册的设备生成一次性密码。带有有效密码的请求无需确认即可签名：

```ros
[admin@MikroTik] > /certificate/scep-server/otp/generate minutes-valid=30
  password: a0209edb24f942297d5e
```

在客户端上，创建模板并使用密码注册它：

```ros
/certificate
add name=branch common-name=branch.example.com \
    key-usage=digital-signature,key-encipherment,tls-client
add-scep template=branch challenge-password=a0209edb24f942297d5e \
    scep-url=http://192.168.88.1/scep/example
```

检查客户端是否拥有带有其密钥的证书：

```ros
[admin@MikroTik] > /certificate/print where name=branch
Flags: K - PRIVATE-KEY; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#    NAME    TRUST-STORE  COMMON-NAME
0 KT branch  all          branch.example.com
```

在授权机构上，该请求显示为已授权：

```ros
[admin@MikroTik] > /certificate/scep-server/requests/print
Columns: AUTHORITY, STATUS, COMMON-NAME, CREATED
#  AUTHORITY  STATUS      COMMON-NAME         CREATED
0  ca         authorized  branch.example.com  2026-11-16 09:12:37
```

没有密码的请求保持 `pending` 状态。在授权机构上使用 `/certificate/scep-server/requests/grant` 批准它。客户端下次向服务器请求时会获取证书。

## ACME client

ACME 客户端从公共证书颁发机构获取证书，并自动续期。浏览器和其他设备无需导入任何内容即可信任此类证书。

### Let's Encrypt 证书 {#lets-encrypt-certificate}

`add-acme` 命令用于请求证书。未指定 `directory-url` 时，客户端使用 Let's Encrypt。

对于路由器的 [IP Cloud](/docs/network-management/cloud#ddns) 名称，客户端通过 DNS 证明对该名称的所有权，因此无需从互联网开放任何端口。请先启用 IP Cloud DDNS 服务，然后请求证书：

```ros
/certificate
add-acme name=cloud-name domain-names=[/ip/cloud/get dns-name]
```

证书会显示在 `/certificate` 中，带有 `K` 和 `a` 标志（由 ACME 管理）。请检查其状态。证书签发后，状态中会显示下次续期的时间：

```ros
[admin@MikroTik] > :put [/certificate/get cloud-name acme-status]
next update at 2027.01.27-07:09:16
```

该命令也接受 IP Cloud 名称的通配符 `*.<name>.sn.mynetname.net`。此时证书对 IP Cloud 名称下的所有名称均有效。

当证书有效期已过 80% 时，客户端会续订证书。如需立即续订，请使用 `/certificate/acme-renew cloud-name`。

### 自有域名的证书 {#certificate-for-your-own-domain-name}

对于不是 IP Cloud 名称的名称，证书颁发机构通过 HTTP 验证该名称。必须满足三个条件：

- 该名称解析到路由器的公网地址。
- `www` 服务已在 TCP 端口 80 上启用。
- 路由器的 TCP 端口 80 可从互联网访问。

申请证书：

```ros
/certificate
add-acme name=public-name domain-names=router.example.com
```

以与 IP Cloud 名称相同的方式检查状态。验证失败时，该条目会保留在 `/certificate` 中，并以错误作为其注释，例如 `http-01 challenge validation failed`。删除该条目，修正原因，然后再次运行 `add-acme`。

:::warning
开放的 TCP 端口 80 还会使路由器的 WebFig 登录页面可从互联网访问。当 IP Cloud 名称已足够时，请使用它：它不需要开放端口。
:::

## 内置信任存储证书颁发机构 {#built-in-trust-store-authorities}

RouterOS 内置一份公共根证书颁发机构列表。各项服务使用该列表验证公共服务器，无需导入证书，例如使用 `check-certificate=yes` 的 [Fetch](/docs/system-information-and-utilities/fetch) 或 [DNS over HTTPS](/docs/network-management/dns)。

这些证书颁发机构列于 `/certificate/builtin` 中。

### 设置 {#settings}

The `builtin-trust-store` setting in `/certificate/settings` selects the services that use the list:

- `default` - the services in the read-only `current-defaults` setting: `fetch`, `mqtt`, `email`, `netwatch`, `container`, `lora`, `wiliot`, `dns`, `www` and `reverse-proxy`.
- A list of services, for example `fetch,dns` - only these services.
- `untrusted` - no service. Every authority then has to be imported.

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

## Technical details

- The `sign` command keeps the name of the template.
- An imported certificate is trusted unless the `import` command has `trusted=no`.
- The `import` command reports how many certificates and private keys it imported.
- A certificate with a weak RSA public exponent (7 or lower) continues to work. It is marked with the comment `key uses insecure RSA public exponent!` in `/certificate/print`. Replace such a certificate with one that has a stronger key.
- Certificate checks compare the validity dates with the clock of the device. Set the clock, for example with the [NTP client](/docs/system-information-and-utilities/ntp), before you rely on them.

For all properties and commands, see [`/certificate`](/docs/cli-reference/certificate), [`/certificate/settings`](/docs/cli-reference/certificate/settings), [`/certificate/crl`](/docs/cli-reference/certificate/crl), [`/certificate/builtin`](/docs/cli-reference/certificate/builtin) and [`/certificate/scep-server`](/docs/cli-reference/certificate/scep-server) in the CLI reference.
