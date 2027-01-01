<div align="center">

# XiaoyiM1-reverse（小蚁 M1 逆向与固件开发组织）

### 固件复现 · `3.2+ 增强版（ext32plus）` · 社区 Mod（TNCS / LUT / 峰值对焦） · BetterM1 洁净室开发栈 · BOOT USB 救砖

围绕 **小蚁 M1（型号代码 `C59Y1`，Xacti C59 平台）** 微单相机的第三方固件逆向工程、功能增强、色彩/LUT/拍摄界面 Mod、洁净室裸机驱动与固件开发、动态调试工具、真机 NAND 备份与 **BOOT USB 救砖** 的开源协作组织。

[项目总入口](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/docs/current-project-guide.md) · [文档树（85 份）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/docs/TREE.md) · [ext32plus 技术说明](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/notes/ext32plus_mta_uvc.md) · [DogCheck Mod 特性](https://github.com/XiaoyiM1-reverse/YI-MI-MOD-DogCheck/blob/main/docs/FEATURES.md) · [BOOT USB 救砖入口](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/rescue/README.md) · [许可范围](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/LICENSES.md)

</div>

> [!WARNING]
> **刷机与救砖红线**：主固件恢复请只使用官方小蚁 M1 `3.2-cn`（`11,704,832 B`），严禁向 `BOOT`（`0x66`）或 `IPL`（`0x64`）写入任何内容；实验性主固件升级中断可能导致无法开机，无独立恢复手段前请先了解 BOOT USB 救砖流程。所有功能验证严格区分 **【真机】/【模拟】/【代码】/【推断】** 证据层级，不以构建或模拟通过替代真机验证。

---

## 仓库生态一览

本组织当前围绕小蚁 M1 并行推进两条互补路线：**官方固件复现 / 社区功能增强 Mod / 救援归档**，以及 **BetterM1 洁净室裸机开发与动态调试栈**。

### 1. 官方固件复现、社区功能增强与救援归档

| 仓库 | 定位 | 说明 |
|---|---|---|
| [`yim1-m1-repro`](https://github.com/XiaoyiM1-reverse/yim1-m1-repro) | 基线复现 / `ext32plus` / 救砖 | 完整复现原作者 `3.2-f1 / 3.2-f2 / 3.2+ (3.2-f3)` 工具链与 PC 模拟器；维护 **`3.2+ 增强版（ext32plus）`**（一加/ColorOS 与荣耀 Magic5/MagicOS 安卓互传 MTA、Live 图录音恢复、4 模式非阻塞 USB、UVC `YI-M1` `720p/480p @30fps`、4 条拔线防重启链、3.2+ 新界面取景与触摸、常驻 Wi-Fi、安全 OTA）与 **`3.2-l1`** 洁净室加载底座；归档官方 `3.2-cn.zip`、原版 `3.2+` 安装包、真机 16 分区 NAND Dump `dump/DUMP.zip` 及社区实测 BOOT USB 救砖套件与原始笔记 `rescue/`（MIT 适用范围详见 [`LICENSES.md`](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/LICENSES.md)） |
| [`YI-MI-MOD-DogCheck`](https://github.com/XiaoyiM1-reverse/YI-MI-MOD-DogCheck) | 拍摄界面 / LUT / TNCS Mod | 基于 `3.2-f3` 与 `3.2+ v149` 的社区修改项目：改进拍摄界面、曝光预览、软件峰值对焦、自定义外置 LUT 与 Windows LUT 转换工具、多页 LUT、七色 HSL、六种画幅、回放多选安卓互传及 HDMI 分辨率选择；并将 **@番茄君** 的 **TNCS 色彩、降噪与自动白平衡方案** 从 `3.1-cn` 移植到 `3.2-f3`（含 V58 半按横纹修复、V59/V60 低 ISO 录像横纹排查、V61 全景回放修复等源码与离线验证报告） |
| [`yi-mirrorless-firmware-tools`](https://github.com/XiaoyiM1-reverse/yi-mirrorless-firmware-tools) | 历史拆包参考 | Fork 自 `protyposis/yi-mirrorless-firmware-tools`（GPL-3.0），早期小蚁 M1 固件解包工具与历史参考档案 |

### 2. BetterM1 洁净室裸机固件与动态调试开发栈

| 仓库 | 定位 | 说明 |
|---|---|---|
| [`BetterM1-Firmware`](https://github.com/XiaoyiM1-reverse/BetterM1-Firmware) | 裸机固件 | 小蚁 M1 洁净室裸机 ARM ELF32 产品固件（正式启动代码、应用、板级集成与 CMake/Ninja 构建） |
| [`BetterM1-SDK`](https://github.com/XiaoyiM1-reverse/BetterM1-SDK) | 驱动库 | 面向小蚁 M1 的洁净室 C11 板级支持库（外设驱动、文件系统与诊断组件，按需静态链接） |
| [`YILoader`](https://github.com/XiaoyiM1-reverse/YILoader) | 开发期引导器 | 基于 `3.2-f2` 与 SD 独立加载机制的开发期加载器，提供目标内存容量检查与 ELF32 隔离装载，无需烧录闪存即可测试自制代码 |
| [`YILink`](https://github.com/XiaoyiM1-reverse/YILink) | 调试上位机 | 配合 `YILoader` 的动态调试与综合验收上位机（自动驻留、内存读写回读、DBG2 步进与 JSONL 会话验收） |
| [`BetterM1-Labs`](https://github.com/XiaoyiM1-reverse/BetterM1-Labs) | 实验与模型 | 洁净室主机测试、ARM 模型、二进制报告工具与实机值守实验归档（如 `MON-01` CDC 遥测、USB SDK 配对实验） |

---

## 快速导航

- **入门与权威索引**：[项目总入口（`current-project-guide.md`）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/docs/current-project-guide.md) · [全仓库文档树（`TREE.md`，85 份）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/docs/TREE.md)
- **`3.2+ 增强版` 专题**：[`ext32plus` 技术说明](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/notes/ext32plus_mta_uvc.md) · [`3.2-f3` vs `3.2-f2` 与 `3.2-l1` 底座分析](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/notes/fw_32f3_vs_32f2.md) · [2026-12 研发与真机踩坑全记录](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/notes/session_log_2026_12.md)
- **DogCheck Mod & TNCS 专题**：[项目演进记录](https://github.com/XiaoyiM1-reverse/YI-MI-MOD-DogCheck/blob/main/docs/PROJECT_HISTORY.md) · [拍摄与调色操作](https://github.com/XiaoyiM1-reverse/YI-MI-MOD-DogCheck/blob/main/docs/FEATURES.md) · [外置 LUT 格式](https://github.com/XiaoyiM1-reverse/YI-MI-MOD-DogCheck/blob/main/docs/LUT_FORMAT.md) · [历次发布](https://github.com/XiaoyiM1-reverse/YI-MI-MOD-DogCheck/releases)
- **BOOT USB（`296b:0001`）救砖**：[救砖总入口（`rescue/README.md`）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/rescue/README.md) · [五步救砖指南](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/rescue/kit/%E6%95%91%E7%A0%96%E6%8C%87%E5%8D%97.md) · [USB 逆向原始笔记与脚本（`usb_notes/`）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/rescue/usb_notes/README.md)
- **开发规范与许可边界**：[AI Coding Agent 开发约束（`AGENTS.md`）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/AGENTS.md) · [协作流程（`WORKFLOW.md`）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/WORKFLOW.md) · [MIT 许可适用范围与第三方例外（`LICENSES.md`）](https://github.com/XiaoyiM1-reverse/yim1-m1-repro/blob/main/LICENSES.md)

---

## 致谢与贡献者

- **原作者**：小蚁 M1 固件修改资料（教程、工具链、模拟器、`3.2-f1`、`3.2-f2` 与 `3.2+ / 3.2-f3` 基础）原作者为 **@李叶（小红书 `@奶狗酸奶`）**。
- **救砖实测、色彩方案与逆向贡献**：
  - **饿的薛定猫（[`E1emen-1`](https://github.com/E1emen-1)）**：BOOT USB 独立逆向成果、跨平台安全救砖套件与 `usb_notes/` 原始笔记归档；
  - **ر番茄君ر（@番茄君）**：Windows + Zadig BOOT USB 救砖完整文档，以及 `3.1-cn` TNCS 色彩/降噪/自动白平衡方案。
- **组织成员与项目协作者**：感谢 `Phiedeir`、`DogCheck`、`xiaobaiwud12`、`Razewang`、`psacal`、`E1emen-1` 等成员与贡献者在 `ext32plus`、`YI-MI-MOD-DogCheck`、`BetterM1`、`YILoader/YILink`、文档治理与许可澄清上的持续推进。
- **上游参考项目**：`protyposis/yi-mirrorless-firmware-tools`、`zeroa234/XIAOYI_M1`、`bullbin/xiaoyi_m1_re_liveview`、`andreavolpato/spektrafilm`、`sherotree/gif-to-livephoto-py`。

---

## 协作方式

所有核心仓库默认分支均已启用 **Ruleset 保护（仅组织 Owner 可直接推送）**。欢迎通过 **分支 / Fork + Pull Request** 提交修复、文档改进、真机测试报告或新功能；提交前请先阅读 [`CONTRIBUTING.md`](https://github.com/XiaoyiM1-reverse/.github/blob/main/CONTRIBUTING.md) 与对应仓库的 `AGENTS.md` / `WORKFLOW.md`。
