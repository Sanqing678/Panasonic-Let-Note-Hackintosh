# 💻 PANASONIC CFLV8-1T · OpenCore Hackintosh

**Intel Core i5-8365U · UHD Graphics 620 · Whiskey Lake · macOS Ventura 13 · OpenCore 1.0.x**

<div align="center">

![CPU](https://img.shields.io/badge/CPU-i5_8365U_Whiskey_Lake-0071C5?style=flat-square)
![GPU](https://img.shields.io/badge/GPU-UHD_620-0071C5?style=flat-square)
![RAM](https://img.shields.io/badge/RAM-16_GB_DDR4-8B5CF6?style=flat-square)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.x-9cf?style=flat-square)
![Chipset](https://img.shields.io/badge/Chipset-Cannon_Point_LP-00A3E0?style=flat-square)
![macOS](https://img.shields.io/badge/macOS-Ventura_13-0071BC?style=flat-square)
![Status](https://img.shields.io/badge/Status-Working-brightgreen?style=flat-square)

**[🖥️ 硬件配置](#-硬件配置) · [⚙️ BIOS 设置](#%EF%B8%8F-bios-设置) · [✅ 驱动状态](#-驱动状态) · [📦 EFI 配置](#-efi-配置) · [🚀 快速开始](#-快速开始) · [🖱️ 触控板说明](#%EF%B8%8F-触控板说明)**

</div>

---

## 🖥️ 硬件配置

| 组件 | 型号 | 规格 | 驱动情况 |
|:-----|:-----|:-----|:--------:|
| **型号** | 松下 Let's note (Panasonic CFLV8-1T) | 日系商务笔记本 | ✅ |
| **主板** | PANASONIC CFLV8-1T | Cannon Point-LP | ✅ |
| **CPU** | Intel Core i5-8365U | 4C/8T @ 1.60-4.10 GHz | ✅ 睿频正常 |
| **核显** | Intel UHD Graphics 620 | 8086-3EA0 | ✅ 硬件加速 |
| **内存** | 板载 DDR4 | 16 GB | ✅ |
| **系统盘** | NT-1TB 2280 | 1 TB NVMe SSD | ✅ |
| **声卡** | Realtek ALC295 | HDA: 10EC-0295 | ✅ |
| **有线网卡** | Intel I219-LM | 8086-15BD | ✅ |
| **Wi-Fi** | Intel Wireless-AC 9560 | 8086-9DF0 | ⚠️ 需 AirportItlwm |
| **蓝牙** | Intel 无线 Bluetooth | | ⚠️ 需 IntelBluetoothFirmware |
| **触控板** | Synaptics I2C HID | SYNA0100 | ⚠️ 仅基础 |
| **键盘** | PS/2 日语键盘 | MAT0024 | ✅ |
| **显示屏** | 14" IPS | 1920×1080 | ✅ |

---

## ✅ 驱动状态

| 功能 | 状态 | 功能 | 状态 |
|:-----|:---:|:-----|:---:|
| **UHD 620 核显** | ✅ | **GPU 硬件加速** | ✅ |
| **Realtek ALC295 声卡** | ✅ | **Intel I219-LM 有线网卡** | ✅ |
| **USB 2.0/3.0** | ✅ | **NVMe SSD** | ✅ |
| **CPU 睿频** | ✅ | **XCPM 电源管理** | ✅ |
| **1920×1080 屏幕** | ✅ | **睡眠/唤醒** | ✅ |
| **NVRAM** | ✅ | **PS/2 键盘** | ✅ |
| **Wi-Fi (Intel 9560)** | ⚠️ | **蓝牙** | ⚠️ |
| **触控板 (Synaptics I2C)** | ⚠️ 仅基础 | | |

---

## ⚙️ BIOS 设置

| 设置 | 值 | 说明 |
|:-----|:---:|:-----|
| **Secure Boot** | Disabled | macOS 不支持 |
| **Fast Boot** | Disabled | 避免启动问题 |
| **VT-x** | Enabled | 虚拟机支持 |
| **VT-d** | Disabled | 或添加 `dart=0` |
| **UEFI Boot** | Enabled | |
| **SATA Mode** | AHCI | |

> 进入松下 BIOS 方法：开机按 F2

---

## 📦 EFI 配置

### Kexts 清单

```
EFI/OC/Kexts/
├── Lilu.kext                   ✅ 内核补丁框架
├── VirtualSMC.kext             ✅ SMC 模拟
├── WhateverGreen.kext          ✅ GPU 补丁
├── AppleALC.kext               ✅ 声卡驱动
├── IntelMausiEthernet.kext     ✅ 有线网卡驱动
├── AirportItlwm.kext           ✅ Intel 9560 Wi-Fi
├── IntelBluetoothFirmware.kext ✅ Intel 蓝牙
├── IntelBTPatcher.kext         ✅ 蓝牙补丁
├── BlueToolFixup.kext          ✅ 蓝牙修复
├── USBToolBox.kext             ✅ USB 工具盒
├── UTBMap.kext                 ✅ USB 定制映射
├── VoodooI2C.kext              ✅ I2C 控制器
├── VoodooI2CHID.kext           ✅ I2C HID 触控板
├── VoodooPS2Controller.kext    ✅ PS/2 键盘
├── BrightnessKeys.kext         ✅ 亮度按键
├── SMCBatteryManager.kext      ✅ 电池传感器
├── SMCProcessor.kext           ✅ CPU 传感器
├── SMCSuperIO.kext             ✅ 风扇/温度
├── SMCLightSensor.kext         ✅ 环境光传感器
└── XHCI-unsupported.kext       ✅ XHCI 兼容
```

### SSDT 热补丁

```
EFI/OC/ACPI/
├── SSDT-PLUG.aml       ✅ CPU 电源管理 (XCPM)
├── SSDT-EC.aml         ✅ EC 仿冒 (Whiskey Lake 必需)
├── SSDT-PNLF.aml       ✅ 背光控制
├── SSDT-SBUS.aml       ✅ SMBus 支持
├── SSDT-MCHC.aml       ✅ MCHC 仿冒
├── SSDT-PMC.aml        ✅ NVRAM PMC 补丁
├── SSDT-RTCAWAC.aml    ✅ RTC AWAC 兼容
├── SSDT-XOSI.aml       ✅ OSI 补丁 (I2C 触控板)
└── SSDT-ALSD.aml       ✅ 环境光传感器
```

---

## 🖱️ 触控板说明

本机触控板为 **Synaptics I2C HID (SYNA0100)**，当前配置：

| 功能 | 状态 |
|:-----|:----:|
| **光标移动** | ✅ |
| **单指点击** | ✅ |
| **双指手势** | ⚠️ 不完善 |
| **三指/四指** | ❌ 不支持 |

**说明**：Synaptics I2C 触控板在 macOS 下通过 VoodooI2C + VoodooI2CHID 驱动，多指手势支持有限。这是由于 Synaptics 固件与 macOS 手势引擎的兼容性限制。

**尝试改善**：
- 更换为 **VoodooRMI.kext**（针对 Synaptics 优化，部分机型多指效果更好）
- 检查 GPIO 引脚配置和 SSDT-GPI0 补丁
- 在 config.plist 中调整 `VoodooI2C` 的 `Supported Gestures` 参数

---

## 🚀 快速开始

### 1️⃣ BIOS 配置

1. 开机按 F2 进入 BIOS
2. **Security → Secure Boot** → Disabled
3. 按 F10 保存退出

### 2️⃣ EFI 部署

```bash
diskutil list
sudo diskutil mount diskXs1
cp -R EFI /Volumes/EFI/
```

### 3️⃣ 生成三码（重要！）

使用 GenSMBIOS 或 OCAT 生成自己的 SMBIOS 序列号（建议 MacBookPro15,2），不要直接使用本仓库的三码。

### 4️⃣ 安装 macOS Ventura 13

1. 制作 macOS Ventura 安装 U 盘
2. 替换 U 盘 EFI 分区中的 EFI 文件夹
3. 从 USB 启动 → 选择「Install macOS」
4. 按提示完成安装（约 2-3 次重启）

---

## 🔧 注意事项

- **松下 Let's note** 是日系商务笔记本，Whiskey Lake 平台，做工精良
- Synaptics I2C 触控板多指手势有限，可尝试 VoodooRMI 替代 VoodooI2C
- Intel AC 9560 Wi-Fi 使用 **AirportItlwm**（需对应 Ventura 版本的构建）
- Realtek ALC295 声卡 layout-id 已配置
- PS/2 日语键盘布局可能需在 macOS 中调整
- ⚠️ **自行生成三码后再使用，不要直接使用本仓库的序列号**

---

## 📄 许可证

MIT License — 仅供学习和研究

> ⚠️ 在非 Apple 硬件上安装 macOS 可能违反 Apple EULA

---

<p align="center">
  <b>为 Hackintosh 社区贡献 ❤️</b><br/>
  <sub>松下 Let's note · OpenCore 1.0.x · macOS Ventura 13</sub>
</p>
