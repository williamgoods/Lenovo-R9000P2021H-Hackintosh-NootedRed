# Lenovo R9000P 2021H Hackintosh (Ventura / Experimental NootedRed)

> [!CAUTION]
> 这是个人测试用 EFI，不是通用安装包。当前配置主要针对 Lenovo R9000P
> 2021H（Legion 5 Pro）与 macOS Ventura 13.7.8（22H730）。使用前必须
> 生成并填写你自己的 SMBIOS 信息，同时保留一份可以启动的 EFI 备份。

本仓库基于
[long-zuyang/Lenovo-R9000P2021H-Hackintosh](https://github.com/long-zuyang/Lenovo-R9000P2021H-Hackintosh)
的 EFI 与 README 整理，并针对当前机器的 Ventura 环境进行了调整。

仓库中的 EFI 已做公开发布脱敏：没有上传历史备份、旧配置、日志、序列号、
MLB、SystemUUID 或 ROM。详细内容见 [SANITIZATION.md](SANITIZATION.md)。

## 当前状态

- 测试系统：macOS Ventura 13.7.8（22H730）
- SMBIOS 型号：`MacBookPro16,3`
- 核显：AMD Radeon Vega 8，通过 NootedRed 驱动
- 独显：NVIDIA RTX 3060 Laptop，macOS 下禁用
- Wi-Fi / 蓝牙：Intel AX210
- 声卡：ALC287，`layout-id=13`
- 屏幕：2560 × 1600；当前配置以 60 Hz 稳定性为主
- 睡眠/唤醒：仍不可靠，不建议在没有备用启动方案时启用

内存、硬盘序列号、网卡 MAC 地址以及其他唯一设备标识没有在仓库中公开。

## 使用前必须填写 SMBIOS

公开版本的以下字段为空：

- `PlatformInfo -> Generic -> SystemSerialNumber`
- `PlatformInfo -> Generic -> MLB`
- `PlatformInfo -> Generic -> SystemUUID`
- `PlatformInfo -> Generic -> ROM`

请使用 GenSMBIOS、OCAT 或其他可信的 OpenCore 工具，在本地为
`MacBookPro16,3` 生成你自己的值。不要使用本仓库作者或其他人的 SMBIOS
身份信息。字段为空时，本 EFI 不是可直接登录 Apple 服务的完整配置。

## 主要 Kext

| Kext | 版本/说明 |
| --- | --- |
| Lilu | 1.7.3，包含实验性 DirectMemory 支持 |
| NootedRed | 0.9.0，Ventura Raven GFX9 实验构建 |
| AirportItlwm | 2.3.0 |
| AppleALC | 1.9.7 |
| VirtualSMC | 1.3.7 |
| VoodooI2C | 2.9.1 |

`Lilu.kext` 和 `NootedRed.kext` 是配对构建，不要只替换其中一个，也不要与
官方发行版混用。实验构建和源码位于
[williamgoods/NootedRed](https://github.com/williamgoods/NootedRed)，对应的
[测试版 Release](https://github.com/williamgoods/NootedRed/releases/tag/v0.9.0-ventura-raven-gfx9-exp1)
提供了相同来源的配对 Kext。

## Chromium / Electron 花屏

当前 EFI 使用的实验性 NootedRed 构建，在这台机器上暂时缓解了新版 Chrome、
Chromium 和部分 Electron 应用的颜色异常、花屏与卡顿问题，但它仍处于测试
阶段，不能视为 NootedRed 上游的正式修复。

实验方向来自
[ChefKissInc/NootedRed Issue #158](https://github.com/ChefKissInc/NootedRed/issues/158)。
其中 NootedRed 作者
[VisualEhrmanntraut](https://github.com/VisualEhrmanntraut)
先说明找到了一个尚未充分测试、当时也无法正确实现的潜在方案：
[原始评论](https://github.com/ChefKissInc/NootedRed/issues/158#issuecomment-4956347445)。
随后其指出部分图形函数缺少对 iGPU 的处理逻辑，可能错误使用了 Vega dGPU
参数：
[原因说明](https://github.com/ChefKissInc/NootedRed/issues/158#issuecomment-4956933150)。

更早的讨论还指出双源混合及其他 blending 路径可能导致图形损坏：
[相关评论](https://github.com/ChefKissInc/NootedRed/issues/158#issuecomment-2308900749)。
因此，即使使用本 EFI，某些 Chromium 版本仍可能需要：

```text
--use-angle=gl
--enable-angle-features=disableBlendFuncExtended
```

这些参数和实验 Kext 都只是临时措施。若再次出现 GPU process 崩溃、
`SharedImage failed`、颜色异常或界面卡顿，请先恢复到可启动的 EFI 备份。

## 已知限制

- 睡眠后可能无法唤醒，建议暂时关闭自动睡眠。
- NVIDIA 独显无法在 macOS 下正常驱动，必须保持混合显卡模式并禁用独显。
- NootedRed 的 VCN/视频硬件解码支持并不完整；部分编码可能回退到 CPU。
- 不同 Chrome、Chromium、Electron 或 QQ 版本的表现可能不同。
- 本配置没有在 macOS Sonoma、Sequoia 或 Tahoe 上验证。
- R9000K、R9000X 或不同网卡、屏幕、硬盘配置需要自行调整。

## 安装

1. 在 BIOS 中开启混合显卡模式。
2. 备份当前能启动的 EFI，并准备一个带备用 EFI 的 U 盘。
3. 下载或克隆本仓库。
4. 在 `EFI/OC/config.plist` 中填写你自己的四项 SMBIOS 身份字段。
5. 将 `EFI` 目录复制到 EFI 分区。
6. 首次启动或大幅修改配置后，按需执行 Reset NVRAM。

不要把本仓库中空白的 SMBIOS 配置直接用于登录 iCloud、iMessage 或其他
Apple 服务。

## AI 处理说明

本仓库的文件筛选、EFI 脱敏、配置审计、README 编写，以及实验版
NootedRed/Lilu 的构建与 GitHub CI/Release 整理，均由 OpenAI Codex
（AI）协助完成。硬件测试结果来自仓库所有者的实际机器；AI 生成或修改的
内容不构成稳定性保证。

## 致谢

- [long-zuyang/Lenovo-R9000P2021H-Hackintosh](https://github.com/long-zuyang/Lenovo-R9000P2021H-Hackintosh)
- [ChefKissInc/NootedRed](https://github.com/ChefKissInc/NootedRed)
- [VisualEhrmanntraut](https://github.com/VisualEhrmanntraut)
- [williamgoods/NootedRed](https://github.com/williamgoods/NootedRed)
- [Acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)

各 EFI 驱动、Kext 和资源仍遵循其各自上游项目的许可证。本仓库仅用于学习、
测试与问题复现，使用风险由使用者自行承担。
