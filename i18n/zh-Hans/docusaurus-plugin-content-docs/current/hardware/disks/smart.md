---
sidebar_key: "hardware/disks/smart"
sidebar_position: 1
title: "S.M.A.R.T. 信息"
description: "RouterOS 中的 S.M.A.R.T. 磁盘健康监控：使用 `/disk smart-info` 命令读取磁盘健康状况、温度、使用和错误计数，以及所报告属性的含义。"
tags:
  - 'storage'
  - 'smart'
  - 'cli'
source: https://manual.mikrotik.com/docs/hardware/disks/smart
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:46:58.961Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "S.M.A.R.T. 信息"
---

[*S.M.A.R.T. info CLI Reference*](/docs/cli-reference/disk/smart-info)

S.M.A.R.T.（Self-Monitoring, Analysis and Reporting Technology）是一种内置于现代存储驱动器的监控系统。通过它可以读取驱动器的诊断信息：整体健康状态、温度、使用情况、错误计数器，对于 NVMe 驱动器，还可读取 SMART/Health 属性。

:::info
S.M.A.R.T. 信息需要 [Storage](/docs/storage) 软件包。
:::

对于任何支持 S.M.A.R.T. 的已连接存储设备，使用 `/disk/smart-info` 命令读取诊断信息：

```ros
[admin@MikroTik] > /disk/smart-info nvme1
```

```ros
[admin@R2DUTRDS22162XG4S4XS2XQ20DISKS] > disk/smart-info nvme1
Columns: OUTPUT
OUTPUT                                                                     
smartctl 7.1 2019-12-30 r5022 [aarch64-linux-5.6.3] (local build)          
Copyright (C) 2002-19, Bruce Allen, Christian Franke, www.smartmontools.org
=== START OF INFORMATION SECTION ===                                       
Model Number:                       U.2 SSD 4TG2-P                         
Serial Number:                      <S/N>                      
Firmware Version:                   E21T4C                                 
PCI Vendor/Subsystem ID:            0x1bc0                                 
IEEE OUI Identifier:                0x24693e                               
Controller ID:                      0                                      
Number of Namespaces:               1                                      
Namespace 1 Size/Capacity:          960,197,124,096 [960 GB]               
Namespace 1 Formatted LBA Size:     512                                    
Namespace 1 IEEE EUI-64:            <EUI-64>                  
Firmware Updates (0x02):            1 Slot                                 
Optional Admin Commands (0x0017):   Security Format Frmw_DL Self_Test      
Optional NVM Commands (0x0054):     DS_Mngmt Sav/Sel_Feat Timestmp         
Maximum Data Transfer Size:         512 Pages                              
Warning  Comp. Temp. Threshold:     100 Celsius                            
Critical Comp. Temp. Threshold:     110 Celsius                            
Supported Power States                                                     
St Op     Max   Active     Idle   RL RT WL WT  Ent_Lat  Ex_Lat             
 0 +    20.00W       -        -    0  0  0  0        5       5             
Supported LBA Sizes (NSID 0x1)                                             
Id Fmt  Data  Metadt  Rel_Perf                                             
 0 +     512       0         0                                             
=== START OF SMART DATA SECTION ===                                        
SMART overall-health self-assessment test result: PASSED                   
SMART/Health Information (NVMe Log 0x02)                                   
Critical Warning:                   0x00                                   
Temperature:                        33 Celsius                             
Available Spare:                    100%                                   
Available Spare Threshold:          10%                                    
Percentage Used:                    0%                                     
Data Units Read:                    5,774,165 [2.95 TB]                    
Data Units Written:                 10,770,860 [5.51 TB]                   
Host Read Commands:                 75,868,764                             
Host Write Commands:                61,379,337                             
Controller Busy Time:               22                                     
Power Cycles:                       579                                    
Power On Hours:                     4,203                                  
Unsafe Shutdowns:                   105                                    
Media and Data Integrity Errors:    0                                      
Error Information Log Entries:      0                                      
Warning  Comp. Temperature Time:    0                                      
Critical Comp. Temperature Time:    0                                      
Temperature Sensor 1:               45 Celsius                             
Temperature Sensor 2:               33 Celsius                             
Temperature Sensor 3:               33 Celsius                             
Temperature Sensor 4:               34 Celsius                             
Temperature Sensor 5:               34 Celsius                             
Temperature Sensor 6:               35 Celsius                             
Temperature Sensor 7:               32 Celsius                             
Temperature Sensor 8:               31 Celsius                             
Error Information (NVMe Log 0x01, max 64 entries)                          
No Errors Logged      
```

## 读取输出 {#reading-the-output}

磁盘健康状态的重要指标：

- `SMART overall-health self-assessment test result`：磁盘会报告其是否认为自身健康。报告 `FAILED` 的磁盘应予以更换。
- `Temperature`：磁盘的当前温度。警告阈值和临界阈值列在信息部分中。
- `Available Spare`：磁盘在无法重新映射坏块之前还剩多少备用容量。当其降至 `Available Spare Threshold` 时，表明磁盘寿命即将耗尽。
- `Percentage Used`：基于制造商标称耐久度估算的磁盘已使用寿命。达到 100% 时，磁盘已达到标称寿命。
- `Unsafe Shutdowns` 和 `Media and Data Integrity Errors`：磁盘意外断电的次数，以及检测到的数据错误数量。反复发生非正常断电会增加数据损坏风险。

输出与 Linux 上 `smartctl` 的报告相同，因此磁盘厂商的 S.M.A.R.T. 文档同样适用。

:::note
某些 USB 外接盒无法透传 S.M.A.R.T. 信息。如果磁盘通过这种外接盒连接，即使磁盘本身支持 S.M.A.R.T.，`/disk/smart-info` 也会报告错误。
:::

## Related

- [磁盘](/docs/hardware/disks)  -  格式化、挂载和管理驱动器。
