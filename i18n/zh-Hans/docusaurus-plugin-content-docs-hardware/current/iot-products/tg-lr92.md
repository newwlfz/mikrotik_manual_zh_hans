---
title: "TG-LR92"
slug: /tg-lr92
source: https://manual.mikrotik.com/hardware/tg-lr92
captured_at: '2026-12-21T10:04:38.427Z'
translated_at: "2026-12-21T12:00:37.413Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/tg-lr92-8a6d0117f62f9c262e34369cb2d654fe.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![TG-LR92](/img/e353c3e4f15fd23d.jpg)

双频（915MHz 和 2.4GHz），专为美国使用设计。完整规格和宣传册请参阅 [TG-LR92 产品页面](https://mikrotik.com/product/tg_lr92)。
具备 NIST 可追溯性的 LoRa® 高精度温度传感器节点

## 文档 {#documentation}

- [TG-LR82 / TG-LR92 User Manual](./hardware/tg-lr-setup-guide/)
- [Quick Start Guide](./hardware/tg-lr-setup-guide/#quickstart-guide)
- [Device Commands](./hardware/tg-lr-setup-guide/#device-commands)
- [Hardware Specifications](./hardware/tg-lr92/#overview)
- [Safety Warnings](./hardware/tg-lr92/#safety-warnings)
- [Regulatory Information](./hardware/tg-lr92/#federal-communication-commission-interference-statement)

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 在任意墙面安装接入点的所有安装方式均须获得当地主管部门认可。
- 设备的安装必须符合当地和国家的电气规范。
- 未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 概述 {#overview}

| | TG-LR92 |
| --- | --- |
| 温度范围 | -10°C 至 +70°C |
| IP 等级 | IP67 |
| 电池 | 1100mAh LiMn02 |
| 安装方式 | 绑带固定、M4 螺丝安装 |
| 温度传感器精度 | 在 -20°C 至 +70°C 范围内为 +/-0.3°C（最大值），具有 NIST 可追溯性 |
| 传感器 | TMP116N, HDC2010, LIS2DW12 |
| 内置加速度计 | 是 |
| 磁铁激活 | 是 |
| 尺寸 | 74 x 45 x 19mm |
| LoRa® 915MHz | 900.0 - 928.0 MHz |
| LoRa® 2.4GHz | 是 |

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| TG-LR92 | TV7-TGLR92 |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC mark](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增加设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
**FCC 警告：** 未经负责合规的一方明确批准的任何更改或修改，可能会导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

*注：本设备已使用带屏蔽的线缆与外设进行测试。必须使用带屏蔽的线缆连接本设备，以确保符合要求。*

## 加拿大创新、科学和经济发展部 {#innovation-science-and-economic-development-canada}

| Model | IC |
| --- | --- |
| TG-LR92 | 7442A-TGLR92 |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)
